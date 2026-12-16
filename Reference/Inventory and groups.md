## Inventory and groups

Each capability of a host is an **inventory group**. You add or remove a capability by adding the host to the group or removing it, then running the group's playbooks. [Adding a node](Adding-a-node) and [Adding a server](Adding-a-server) put hosts in the right groups for you.

### Inventory sources

An inventory file holds one **environment**, named after the file: `inventory/production.yml` is `production`, `inventory/staging.yml` is `staging`. The environment name is used to tag DNS records (`environment=production`) and Remnawave objects (`ENVIRONMENT:PRODUCTION`). `group_vars/` and `host_vars/` next to the file apply whatever kind of file it is.

| | NetBox (default) | Static INI file |
|---|---|---|
| File | `inventory/<env>.yml`, a config of the project's `netbox_vars` plugin (`netbox.netbox.nb_inventory` + group_vars) | `inventory/<env>.ini`, written by hand |
| Hosts and groups live in | NetBox virtual machines and their tags | the file's sections |
| Setup wizards ([Initial configuration](Initial-configuration), [Adding a node](Adding-a-node), [Adding a server](Adding-a-server)) | create the NetBox records | **not supported**; they need NetBox |
| Needs | NetBox 4.5+, an API token in `netbox_token`, `pynetbox` 7.6+ on the controller | nothing |

#### NetBox inventory

Step 1 of [Initial configuration](Initial-configuration) asks for the NetBox URL and API token. It writes `inventory/production.yml` and keeps the token with the other secrets:

```yaml
# inventory/group_vars/all/z_common_hosts_secrets/0_all/1_inventory.yaml (git-ignored)
netbox_token: nbt_xxxxxxxx.yyyyyyyy     # read access is enough for playbooks; the wizards need write access
```

```bash
ansible-inventory -i inventory/production.yml --graph
```

Ansible parses an inventory **before** it loads `group_vars`, so the stock `netbox.netbox.nb_inventory` plugin would see `{{ netbox_token }}` as empty: NetBox answers *Permission denied* on `/api/status/`, and the plugin fails with `'netbox-version'`. The inventory files therefore use `plugin: netbox_vars` (`inventory_plugins/netbox_vars.py`, registered in `ansible.cfg`). It is the same plugin, but it first loads `group_vars/all/` next to the inventory file. The option `vars_files` changes which files are loaded, and `-e netbox_token=...` still wins.

Every run reads NetBox once, which takes a few seconds. Only virtual machines with status **Active** are read. Tags set the rest:

| Tag | Meaning |
|-----|---------|
| `env:<env>` | The host is in the `<env>` inventory. A host can be in several, for example one analytics server used by production and staging. |
| `group:<group>` | The host is in `<group>` in every environment it is in. |
| `group:<group>@<env>` | The host is in `<group>` in `<env>` only. Use it on a host shared by several environments: `play2go-nl-3` is `group:vpn_node@production` but `group:analytics_server`, so staging sees it as its analytics server and not as one of its nodes. |
| `provider:`, `country:`, `region:`, `type:` | Descriptive, written by the wizards; the inventory does not read them. |

Other rules:

- `web` needs no tag. Every host in `vpn_node` or `web_private` is in it, plus hosts tagged `group:web` directly (servers running Caddy). This replaces `[web:children]` of an INI file.
- The primary IPv4 is `ansible_host`.
- Per-host connection settings go into the VM's **local config context** under `ansible`, for example `{"ansible": {"ansible_port": "2222", "ansible_become_exe": "sudo.ws"}}`. The keys read are `ansible_host` (a DNS name; it wins over the primary IPv4), `ansible_port`, `ansible_connection`, `ansible_become` and `ansible_become_exe`.
- NetBox fields are available as `netbox_*` host variables: `netbox_site`, `netbox_cluster`, `netbox_tags`, `netbox_inventory_groups`, and so on. The prefix keeps NetBox names such as `regions` or `tags` from overriding the project's variables.

The wizards build records like this:

| Host | Cluster | Site | Role | Address |
|------|---------|------|------|---------|
| VPS `hetzner-de-1` | `hetzner` (type `vps-provider`), reused if one exists with that name in any letter case | `<cluster> DE`, with the region of another German site | `VPS` | `eth0` with `203.0.113.10/32` as primary IPv4 |
| Private or local machine | `Local` | `Home` | `Workstation` | the same, or `ansible_host` in the config context for a DNS name |

Missing tags, roles, cluster types, clusters and sites are created; existing ones are left as they are. A host that is already in NetBox keeps its tags and gets the new ones. If it is also in another environment, its new groups are written as `group:<group>@<env>`.

To edit hosts by hand, use the NetBox UI or API and check the result with `ansible-inventory -i inventory/<env>.yml --graph`.

#### Static inventory

An INI file still works for any playbook. Every host needs `ansible_host`, and `ansible_user` comes from `group_vars/all/0_defaults/connection.yaml`:

```ini
[general_vps_prepare]
hetzner-de-1 ansible_host=203.0.113.10

[domain_management]
hetzner-de-1 ansible_host=203.0.113.10

[vpn_node]
hetzner-de-1 ansible_host=203.0.113.10

[web_private]

# Every host running Caddy.
[web:children]
vpn_node
web_private
```

```bash
ansible-playbook -i inventory/production.ini playbooks/profile/node_full.yaml --limit=hetzner-de-1
```

Limits:

- The setup wizards write only to NetBox. Write `host_vars/<hostname>/` yourself, or run the wizard against a NetBox inventory and copy the result.
- `playbooks/dns/sync_state.yaml` requires every `inventory/*.yml` to be loaded. With INI files, list them yourself: `-e '{"dns_sync_inventories": ["inventory/production.ini", "inventory/staging.ini"]}'`.
- A host in two INI files takes its environment from the first `-i`.

The project switched to NetBox in December 2026. To move an existing pair of INI files into NetBox, create the virtual machines with their `env:` tags, then run `playbooks/ansible/migrations/inventory/20261215_netbox_groups_from_ini.yaml`. It derives the `group:` tags from the INI files, environment by environment. Run it with `--check --diff` first.

### Groups

#### Base

| Group | Joined by | Purpose | Variables |
|-------|-----------|---------|-----------|
| `general_vps_prepare` | every host (automatic) | Users, SSH hardening, packages, Docker, shell. See [Group description – General VPS Prepare](Group-description-General-VPS-Prepare) | `group_vars/general_vps_prepare/` |
| `domain_management` | public hosts with managed DNS | DNS records through the Cloudflare API (`playbooks/dns/*`). Public node registration can omit it for manual DNS | `group_vars/domain_management/dns.yaml` |

#### Node groups

| Group | Purpose | Variables |
|-------|---------|-----------|
| `vpn_caddy` | Caddy web server, FRP, wg-easy, Remnawave node (Xray), zapret, WARP, UFW-Docker. See [Group description – VPN (Caddy)](Group-description-VPN-Caddy) | `group_vars/vpn_caddy/` |
| `analytics_node` | node_exporter, Docker metrics, fail2ban exporter, logporter, Vector, PushGateway client; scraped by the analytics server | `group_vars/analytics_node/` |
| `backup_restic_node` | rclone + Restic/Autorestic backups, PostgreSQL/MongoDB dumps | `group_vars/backup_restic_node/` |
| `private_caddy` | Plain HTTP on a LAN host or private origin; no public DNS/TLS or `vpn_caddy` membership. See [Deploying a private node](Deploying-a-private-node) | `group_vars/private_caddy/` |
| `keep_running_on_lid_close` | Opt-in for laptops that should not suspend on lid close | `playbooks/bootstrap/disabled_suspend_after_lid_close.yaml` |
| `proxy_client` | FRP client (`frpc`) connecting to an FRP server | `group_vars/proxy_client/` |
| `git_sync` | Syncs Git repositories on the host | `group_vars/git_sync/` |

#### Server groups

| Group | Purpose | Variables |
|-------|---------|-----------|
| `vpn_server_remnawave` | Remnawave panel and its add-ons (subscription page, mini app, Telegram bots) | `group_vars/vpn_server_remnawave/` + server `host_vars` |
| `analytics_server` | Prometheus, VictoriaMetrics, VictoriaLogs, Grafana, Alertmanager, Blackbox, PushGateway, XRay checker, Telepush, MongoDB exporter | `group_vars/analytics_server/` + server `host_vars` |
| `backup_restic_server` | Restic REST server | `group_vars/backup_restic_server/` + server `host_vars` |
| `matrix_server` | Matrix Synapse | `group_vars/matrix_server/` + server `host_vars` |

#### Regions

The wizard does not add region-specific groups. Domain names use the [computed deployment region](Domains-and-host-relations#region). Regional APT, Python and Docker mirrors use `country_code`; the panel selects entry nodes through `vpn_server_remnawave_hosts_chain.entry_country_codes` in `inventory/group_vars/vpn_server_remnawave/hosts.yaml`.

#### Children groups

```ini
[servers_vpn:children]
general_vps_prepare
vpn_caddy
analytics_node

[servers_with_domains:children]
vpn_caddy
analytics_node

[caddy:children]
vpn_caddy
private_caddy
```

`caddy` is the target of `reverse_proxy/caddy.yaml`. If an existing inventory still declares `[local_caddy]` or has that entry under `[caddy:children]`, migrate its hosts to `private_caddy` and update the child entry. Do not add a second `[caddy:children]` section or regenerate your live inventory just to update its groups.

### Hostnames

The setup playbooks name hosts `<provider>-<country>-<index>`, for example `hetzner-de-1`. Keep this convention even if you add hosts by hand: `country_code` is parsed from the second part (`inventory/group_vars/all/0_defaults/country_code.yaml`) and drives the deployment region, the domain names and the mirrors. A host whose name doesn't follow it needs `country_code` set in its `host_vars`. The private-node wizard does this automatically and stores its SSH port separately from its internal service name.

### Variable layers

Ansible reads variables in this order, and later layers win:

| Layer | Path | Tracked by git |
|-------|------|----------------|
| Defaults for all hosts | `inventory/group_vars/all/0_defaults/` (domains, regions, locations, protocols, certificates, cron, ...) | yes |
| Shared secrets | `inventory/group_vars/all/z_common_hosts_secrets/<group>/` | no |
| Group settings | `inventory/group_vars/<group>/` | yes |
| Host settings and server secrets | `inventory/host_vars/<hostname>/<group>/` | no |

Put your own changes in `host_vars/` where you can. Tracked files cause merge conflicts when you pull upstream updates.

### Assets

Files that roles copy to hosts live in `assets/hosts-list/`:

- `assets/hosts-list/common/<project>/` holds templates for all hosts. The project directories are `general-machine-prepare`, `vpn-caddy`, `web-features-caddy`, `analytics-node`, `analytics-server`, `backup-restic-node`, `backup-restic-server`, `proxy-client`, ...
- `assets/hosts-list/<hostname>/<project>/` holds per-host overrides (git-ignored). Files here are picked up and templated the same way as `common`.

### Controller as a host

[Initial configuration](Initial-configuration) adds `localhost` to most groups so that the setup playbooks can read group variables on the controller. That means:

> [!WARNING]
> Run every deployment playbook with `--limit=<hostname>` (or a group). Without it, the playbook also targets the controller.

To manage a local machine on purpose, review `playbooks/profile/local.yaml` and target it explicitly. This is not the private-node workflow.

To add your own group, see [Adding groups to project](Adding-groups-to-project).
