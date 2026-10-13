## Adding a server

A **server** is a central host in one or more server groups. This page registers it in the inventory on the controller. Nothing is deployed to the machine yet.

> [!NOTE]
> Previous step: [Initial configuration](Initial-configuration) (steps 1–3). Next step: [Adding a node](Adding-a-node), or [Run VPS prepare](Run-VPS-prepare) for this server.

### Do I need a server?

| You want | Server group needed |
|----------|---------------------|
| Only the base setup on a host | None, skip to [Adding a node](Adding-a-node) |
| Any `vpn_caddy` node (Caddy, FRP, wg-easy, Remnawave node) | `analytics_server` **and** `vpn_server_remnawave`. The Caddy role asserts an analytics server, and node domains come from the panel |
| Metrics and logs from nodes | `analytics_server` |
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
ansible-playbook -i inventory/production.ini playbooks/ansible/server/add_server_initial.yaml
```

The questions:

1. **Hosting provider**, **country** (two-letter ISO code) and **index**. The hostname is `<provider>-<country>-<index>`, for example `hetzner-nl-1`. The country sets `country_code` and the deployment region. The index defaults to the next free one.
2. **IPv4 address**, checked against addresses already in the inventory.
3. **Server groups**, at least one (default: `analytics_server`). `general_vps_prepare` and `domain_management` are always added.
4. **Base domain** of the server's own domain, chosen from the base domains already in use or typed in.
5. For each chosen group with service domains, the **base domain of its services** (defaults to the server's own base domain).
6. For `vpn_server_remnawave`, the **base domain of the nodes' Xray domains** (`vpn_server_remnawave_node_base_domains.xray`).
7. For `matrix_server`, the **admin account**. For `analytics_server`, the optional **Telepush bot token** (hidden).
8. The **default relation host**: the server itself if it joins `analytics_server` or `vpn_server_remnawave`, otherwise one of those hosts.

### What it writes

- The hostname with `ansible_host=<ip>` in the sections of each chosen group in `inventory/production.ini`. The file is backed up once.
- `inventory/host_vars/<hostname>/`:

```
host_vars/<hostname>/
├── 0_all/
│   ├── 1_domains.yaml        # domains_keys (main + service domains), host_relations.default
│   └── 2_domains.yaml        # commented documentation: extra DNS records, host_relations
├── analytics_server/         # Prometheus users and scrape credentials, PushGateway, VictoriaLogs,
│                             # VictoriaMetrics, MongoDB exporter, XRay checker, Alertmanager,
│                             # Telepush, Grafana
├── vpn_server_remnawave/     # panel, custom login route, mini app, bots, node secret key
├── backup_restic_server/     # users of the Restic REST server
└── matrix_server/            # Synapse settings and database password
```

Only the directories of the groups you chose are created. Every password is generated for this server only.

At the end the playbook **lists the files that still contain `<placeholders>`**. Fill those in by hand. Typical ones are tokens of external services and `vpn_server_remnawave_node_secret_key`, which you can only get after the panel is running (see [Deploying the Remnawave panel](Deploying-the-Remnawave-panel)).

> [!NOTE]
> The playbook refuses to run for a hostname whose `host_vars/` directory already exists. To redo a server, move its directory away first.

### Required manual step: put the server in `vpn_caddy`

Every server service (panel, Grafana, Prometheus, Synapse, ...) is published through the **Caddy** container of the host and joins its external `caddy` Docker network. Caddy is installed by the `vpn_caddy` group, which `add_server_initial.yaml` does **not** add. Do it by hand:

1. Add the hostname to the `[vpn_caddy]` section of `inventory/production.ini`:

   ```ini
   [vpn_caddy]
   hetzner-nl-1 ansible_host=203.0.113.20
   ```

2. Let Caddy own port 443, since there is no Remnawave node on this host. Create `inventory/host_vars/<hostname>/vpn_caddy/caddy.yaml`:

   ```yaml
   caddy_occupy_HTTPS: true
   ```

The server's own `domains_keys` (written by this playbook) override the node domain generator of `vpn_caddy`, so nothing else changes.

### A server that is also a node

A server can also run `analytics_node` (its own metrics) or `backup_restic_node` (its own backups, needed for the panel database backup). `add_host_initial.yaml` refuses a host whose `host_vars/` exists, so add those groups **by hand**:

1. Add the hostname to the `[analytics_node]` and/or `[backup_restic_node]` sections of `inventory/production.ini`.
2. Copy the matching directories from `roles/setup/node/templates/host/` (for example `backup_restic_node/`) into `host_vars/<hostname>/`. Render the `.j2` values yourself, using a node's files as a reference.

Running a Remnawave **node** on the panel host is possible, but then Caddy can't own 443. Prefer separate machines.

Next: fill in the placeholders you need now (see [Deploying the Remnawave panel](Deploying-the-Remnawave-panel#before-you-start)), then [add your nodes](Adding-a-node) and prepare the server with [Run VPS prepare](Run-VPS-prepare).
