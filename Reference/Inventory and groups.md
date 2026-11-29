## Inventory and groups

Each capability of a host is an **inventory group**. You add or remove a capability by adding or removing the host from a section of `inventory/production.ini`, then running the group's playbooks. [Adding a node](Adding-a-node) and [Adding a server](Adding-a-server) put hosts in the right sections for you.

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

[Initial configuration](Initial-configuration) adds `localhost` to most sections so that the setup playbooks can read group variables on the controller. That means:

> [!WARNING]
> Run every deployment playbook with `--limit=<hostname>` (or a group). Without it, the playbook also targets the controller.

To manage a local machine on purpose, review `playbooks/profile/local.yaml` and target it explicitly. This is not the private-node workflow.

To add your own group, see [Adding groups to project](Adding-groups-to-project).
