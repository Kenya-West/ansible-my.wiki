## Inventory and groups

Each capability of a host is an **inventory group**. You add or remove a capability by adding or removing the host from a section of `inventory/production.ini`, then running the group's playbooks. [Adding a node](Adding-a-node) and [Adding a server](Adding-a-server) put hosts in the right sections for you.

### Groups

#### Base

| Group | Joined by | Purpose | Variables |
|-------|-----------|---------|-----------|
| `general_vps_prepare` | every host (automatic) | Users, SSH hardening, packages, Docker, shell. See [Group description – General VPS Prepare](Group-description-General-VPS-Prepare) | `group_vars/general_vps_prepare/` |
| `domain_management` | every host (automatic) | DNS records through the Cloudflare API (`playbooks/dns/*`) | `group_vars/domain_management/dns.yaml` |

#### Node groups

| Group | Purpose | Variables |
|-------|---------|-----------|
| `vpn_caddy` | Caddy web server, FRP, wg-easy, Remnawave node (Xray), zapret, WARP, UFW-Docker. See [Group description – VPN (Caddy)](Group-description-VPN-Caddy) | `group_vars/vpn_caddy/` |
| `analytics_node` | node_exporter, Docker metrics, fail2ban exporter, logporter, Vector, PushGateway client; scraped by the analytics server | `group_vars/analytics_node/` |
| `backup_restic_node` | rclone + Restic/Autorestic backups, PostgreSQL/MongoDB dumps | `group_vars/backup_restic_node/` |
| `proxy_client` | FRP client (`frpc`) connecting to an FRP server | `group_vars/proxy_client/` |
| `git_sync` | Syncs Git repositories on the host | `group_vars/git_sync/` |

#### Server groups

| Group | Purpose | Variables |
|-------|---------|-----------|
| `vpn_server_remnawave` | Remnawave panel and its add-ons (subscription page, mini app, Telegram bots) | `group_vars/vpn_server_remnawave/` + server `host_vars` |
| `analytics_server` | Prometheus, VictoriaMetrics, VictoriaLogs, Grafana, Alertmanager, Blackbox, PushGateway, XRay checker, Telepush, MongoDB exporter | `group_vars/analytics_server/` + server `host_vars` |
| `backup_restic_server` | Restic REST server | `group_vars/backup_restic_server/` + server `host_vars` |
| `matrix_server` | Matrix Synapse | `group_vars/matrix_server/` + server `host_vars` |

#### Region groups

These are added automatically by [Adding a node](Adding-a-node) for hosts in the `russia` deployment region:

| Group | Meaning |
|-------|---------|
| `vps_russia` | The host is in Russia |
| `vpn_caddy_russia_chain` | A `vpn_caddy` host in Russia, used as an entry (chain) node |

Regional APT/pip/Docker mirrors don't depend on these groups. They depend on `country_code`, the second part of the hostname.

#### Children groups

```ini
[servers_vpn:children]
general_vps_prepare
vpn_caddy
analytics_node

[servers_with_domains:children]
vpn_caddy
analytics_node
```

`servers_with_domains` carries the certificate access settings (`group_vars/servers_with_domains/certaccess.yaml`).

### Hostnames

The setup playbooks name hosts `<provider>-<country>-<index>`, for example `hetzner-de-1`. Keep this convention even if you add hosts by hand: `country_code` is parsed from the second part (`inventory/group_vars/all/0_defaults/country_code.yaml`) and drives the deployment region, the domain names and the mirrors. A host whose name doesn't follow it needs `country_code` set in its `host_vars`.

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

[Initial configuration](Initial-configuration) adds `localhost` to most sections so that the setup playbooks can read group variables on the controller. That means:

> [!WARNING]
> Run every deployment playbook with `--limit=<hostname>` (or a group). Without it, the playbook also targets the controller.

To manage a local machine on purpose, use `playbooks/profile/local.yaml` or `playbooks/scenarios/0_start_local.yaml`.

To add your own group, see [Adding groups to project](Adding-groups-to-project).
