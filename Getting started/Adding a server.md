## Adding a server

A **server** is a central host in one or more server groups. The wizard can register a new one or add server roles to an existing inventory host. Nothing is deployed to the machine yet.

> [!NOTE]
> Previous step: [Initial configuration](Initial-configuration) (steps 1–3). Next step: [Adding a node](Adding-a-node), or [Run VPS prepare](Run-VPS-prepare) for this server.

### Do I need a server?

| You want | Server group needed |
|----------|---------------------|
| Only the base setup on a host | None, skip to [Adding a node](Adding-a-node) |
| Any `vpn_caddy` node (Caddy, FRP, wg-easy, Remnawave node) | `analytics_server` **and** `vpn_server_remnawave`. The Caddy role asserts an analytics server, and node domains come from the panel |
| Caddy on a [private HTTP origin](Deploying-a-private-node) | `analytics_server` in the inventory for its scrape credentials; no Remnawave panel |
| Backups to your own Restic REST server | `backup_restic_server` (cloud storage through rclone needs no server) |
| Matrix chat | `matrix_server` |

**Add servers before the nodes that use them.** A new node asks which host it relates to (`host_relations.default`), and a `vpn_caddy` node builds its domain names from that panel's base domains. If the server is not in the inventory yet, there is nothing to choose.

One machine can be in several server groups. **`analytics_server` + `vpn_server_remnawave` on one machine is the recommended start.** Choose both at the groups prompt.

### Before you run it

- Steps 1 and 2 of [Initial configuration](Initial-configuration) are done. The playbook reads `standard_user`, `emails` and the internal paths from `group_vars/all`.
- You know the server's public IPv4 address.
- You have chosen the base domains (see [Domains and host relations](Domains-and-host-relations)):
  - the server's own domain, `<hostname>.<base>`;
  - the base for service subdomains: `prometheus.<base>`, `grafana.<base>`, the panel domain, `matrix.<base>`, ...;
  - for `vpn_server_remnawave`: the base domain for the Xray domains of the nodes that will relate to this panel.

### Run it

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/server/add_server_initial.yaml
```

For a new server, choose **Make a new server** at the first prompt. The remaining questions:

1. **Hosting provider**, **country** (two-letter ISO code) and **index**. The hostname is `<provider>-<country>-<index>`, for example `hetzner-nl-1`. The country sets `country_code` and the deployment region. The index defaults to the next free one.
2. **Infrastructure provider/account keys** (separate from the hostname prefix), and optionally verified amount/currency/interval. The generated billing export is disabled until configured; see [Infrastructure providers and billing](Infrastructure-providers-and-billing).
3. **IPv4 address**, checked against addresses already in the inventory.
4. **Server groups**, at least one (default: `analytics_server`). `general_vps_prepare` and `domain_management` are always added.
5. **Base domain** of the server's own domain, chosen from the base domains already in use or typed in.
6. For each chosen group with service domains, the **base domain of its services** (defaults to the server's own base domain).
7. For `vpn_server_remnawave`, the **node domain catalog**: one or more Xray base domains, and any additional main bases after the server's own base. See [Domains and host relations](Domains-and-host-relations#panel-domain-catalogs).
8. For `matrix_server`, the **admin account**. For `analytics_server`, the optional **Telepush bot token** (hidden).
9. The **default relation host**: the server itself if it joins `analytics_server` or `vpn_server_remnawave`, otherwise one of those hosts.

### What it writes

- A NetBox virtual machine with a `group:<group>` tag for each chosen group, built like a node's (see [Inventory sources](Inventory-and-groups#netbox-inventory)). An existing host keeps its tags and gets the new ones.
- `inventory/host_vars/<hostname>/`:

```
host_vars/<hostname>/
├── 0_all/
│   ├── 1_domains.yaml        # domains_keys (main + service domains), host_relations.default
│   ├── 2_domains.yaml        # commented documentation: extra DNS records, host_relations
│   └── 3_infrastructure.yaml # provider/account reference and optional billing policy (no duplicate country)
├── infrastructure/           # private providers.yaml and standalone domains.yaml (not VPS ownership)
├── analytics_server/         # Prometheus users and scrape credentials, PushGateway, VictoriaLogs,
│                             # VictoriaMetrics, MongoDB exporter, XRay checker, Alertmanager,
│                             # Telepush, Grafana
├── vpn_server_remnawave/     # panel, custom login route, mini app, bots, node secret key
├── backup_restic_server/     # users of the Restic REST server
└── matrix_server/            # Synapse settings and database password
```

Only the directories of the groups you chose are created. Every password is generated for this server only.

For `analytics_server`, setup also writes `domains_keys.infra_billing` (`ib.<base>`),
a 32-byte base64 encryption key and Postgres password, plus the API URL, deferred
token environment lookup and empty provider bindings. The API token itself must
be created in infra-billing after deployment; setup never invents it. Configure
provider source access in server host_vars to use the controller-only catalog
regeneration playbook. Country is supplied by the existing runtime inventory
variable, not stored in `infrastructure` again.

At the end the playbook lists files with `<placeholders>`. Fill values needed by the services you intend to use. Entries marked `<filled by configure_remnawave_panel_credentials>` are handled by the [panel deployment](Deploying-the-Remnawave-panel); external service tokens are not.

> [!NOTE]
> A **new** server cannot reuse an existing hostname or `host_vars` directory. To add services without replacing those files, use the existing-host option below.

### Public Caddy on a new server

Public server apps need the external `caddy` Docker network and a Caddy listener. The server wizard does not add `vpn_caddy` automatically. For a **dedicated public** panel, analytics or Matrix server:

1. Add the `group:vpn_caddy` tag to the server's virtual machine in NetBox (with a [static inventory](Inventory-and-groups#static-inventory), add it to the `[vpn_caddy]` section):

   ```ini
   [vpn_caddy]
   hetzner-nl-1 ansible_host=203.0.113.20
   ```

2. Let Caddy own port 443, since there is no Remnawave node on this host. Create `inventory/host_vars/<hostname>/vpn_caddy/caddy.yaml`:

   ```yaml
   caddy_occupy_HTTPS: true
   ```

The server's literal `domains_keys` override the node domain generator. Make sure `[caddy:children]` contains `vpn_caddy` (older inventories may need this added; see [Inventory and groups](Inventory-and-groups#children-groups)). Verify that the server's `host_relations` resolves to an `analytics_server` for Caddy's scrape credentials, even on a dedicated panel or Matrix host. Run [bootstrap only](Run-VPS-prepare), then the relevant server guide for DNS, Caddy, firewall and the application. A node profile does not install a central server stack.

### Add server roles to an existing node

Run `add_server_initial.yaml` again and select the existing host at the first prompt (`setup_server_prompt_answers.existing_host` for unattended runs). It keeps the SSH endpoint, current files and relations, and offers only server groups the host doesn't already serve. It merges service domain keys into the existing domains file or writes `0_all/4_server_domains.yaml` for generated node domains. It does not replace existing service configuration.

- To move a node onto its own new panel, choose the optional self-relation (`remnawave_node_self_relation`, off by default). It writes a group-specific panel relation without changing the default. Check that any explicit domain selections belong to the new catalog. Otherwise the existing panel relation remains in place.
- To have a node use analytics on the same host, make its `analytics_server` relation resolve to itself; the promotion wizard does not do this automatically.
- To add node capabilities to a server you created first, add the corresponding `analytics_node` or `backup_restic_node` membership and required host variables manually. Prepare per-host backup keys and locations before enabling backup plays. Do not rerun the new-node wizard over an existing `host_vars` directory.

If the same machine still runs a Remnawave node, don't set `caddy_occupy_HTTPS: true` solely because you are adding a server role. Review service subdomains to avoid collisions. The [setup/server role](https://github.com/Kenya-West/ansible-my/tree/master/roles/setup/server) describes merge and validation behavior.

Next: [Run VPS prepare](Run-VPS-prepare) for the new server, or deploy [the panel](Deploying-the-Remnawave-panel), [analytics](Deploying-the-analytics-server) or [other server services](Deploying-other-servers) if it's already prepared.
