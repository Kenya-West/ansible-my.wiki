## Playbooks

Every playbook lives in `playbooks/`, grouped by purpose. Run them from the repository root with `-i inventory/production.ini` and, for anything that touches hosts, `--limit=<host>`.

Marks: **(D)** is destructive, **(R)** reboots or restarts critical services, and *ctl* means the playbook runs on the controller only.

### Profiles and bundles

See [Run VPS prepare](Run-VPS-prepare) for profile selection and the SSH handoff.

| Playbook | Contents |
|----------|----------|
| `profile/all_minimal.yaml` | Recommended fast path: minimal bootstrap (R) and minimal public node |
| `profile/all_full.yaml` | Full bootstrap (R) and full public node |
| `profile/bootstrap_minimal.yaml` / `profile/bootstrap_full.yaml` | SSH handoff, OS upgrade (R), required packages and Docker; full adds operator tools and log/cache maintenance |
| `profile/bootstrap_essentials.yaml` | Add operator tools after minimal bootstrap; includes log truncation and backup key display |
| `profile/node_minimal.yaml` / `profile/node_full.yaml` | Node-only deployment; full adds remaining monitoring, FRP, wg-easy and backups |
| `profile/node_essentials.yaml` | Add omitted node services; no DNS, Caddy or firewall rerun |
| `profile/node_private.yaml` | HTTP Caddy, opt-in lid-close policy, monitoring and backups for a private node |
| `profile/local.yaml` | Base configuration on a deliberately targeted local machine |
| `scenarios/0_start*.yaml` | Legacy entry points; prefer profiles for fresh hosts |
| `scenarios/install_vpn_caddy.yaml` | Caddy, FRP, wg-easy, Remnawave node, zapret, MicroWARP, certcopy, cover, UFW-Docker |
| `scenarios/install_vpn_caddy_finalize.yaml` | Caddy, Remnawave node, certcopy and cover |
| `scenarios/install_analytics_on_node.yaml` | node_exporter, fail2ban_exporter, logporter, docker_exporter, vector, pushgateway |
| `scenarios/install_analytics_on_server.yaml` | prometheus, victoriametrics, blackbox, xray_checker, mongodb, alertmanager, telepush, pushgateway, victorialogs, grafana |
| `scenarios/install_backup_on_node.yaml` | rclone → PostgreSQL → MongoDB → Autorestic |
| `scenarios/install_mirrors_on_node.yaml` | APT, Python and Docker mirrors |
| `scenarios/backup_show_keys.yaml` | Displays repository keys; keep console output private |

### `ansible/`: project setup (ctl)

| Playbook | Purpose |
|----------|---------|
| `ansible/initial_configure_step1.yaml` | Inventory file, `localhost` in sections, standard user |
| `ansible/initial_configure_step2.yaml` | Shared node secrets (rotates all of them on re-run) |
| `ansible/initial_configure_group.yaml` | Secrets of one group, keeping existing values |
| `ansible/server/add_server_initial.yaml` | Register a server or add server groups to an existing host |
| `ansible/node/add_host_initial.yaml` | Register a public IPv4 node |
| `ansible/node/add_host_private.yaml` | Register a private node with a separate SSH port |
| `ansible/infrastructure/regenerate_providers.yaml` | Regenerate private provider YAML from configured host sources; reports used/skipped hosts, supports `--check`, backs up changed files ([guide](Infrastructure-providers-and-billing)) |
| `ansible/infrastructure/add_host_to_billing.yaml` | Add/adopt one host on its related billing server, choose project by name/UUID, save service/project IDs; preview/confirmation and backups |
| `ansible/node/list_host_domains.yaml` | Domains of each host |
| `ansible/node/show_domains_keys.yaml` | Raw `domains_keys` (`-e target_hosts=`) |
| `ansible/node/find_domain_host.yaml` | Find a host by domain (`-e search_domain=`) |
| `ansible/node/vpn/add_domains_to_list_caddy.yaml` | Add a domain to `domains_node.remna_node_extra` |
| `ansible/node/vpn/remove_domains_from_list_caddy.yaml` | Remove it |
| `ansible/migrations/node/vpn/*.yaml` | One-time migrations of older inventories and role tags |

### `bootstrap/` (`general_vps_prepare`)

| Playbook | Purpose |
|----------|---------|
| `users.yaml` | Users from `users_to_set`, passwordless sudo for `role: super` |
| `keys.yaml` | `authorized_keys` |
| `ssh_ports.yaml` | Extra SSH ports (R: restarts sshd) |
| `disable_password_auth.yaml` | devsec SSH hardening, key-only. Refuses if no key is on the host |
| `fail2ban.yaml` | Fail2Ban |
| `secure.yaml` | devsec OS hardening (not in step 1) |
| `disabled_suspend_after_lid_close.yaml` | Laptops (`keep_running_on_lid_close` group): ignore lid close |

### `base/` (`general_vps_prepare`)

`packages`, `eget`, `packages_binary_manual`, `packages_binary_concurrent`, `packages_eget_inherelab`, `debget`, `packages_deb`, `packages_python_concurrent`, `docker` (R: restarts Docker), `docker_mirrors`, `deb_mirrors`, `python_mirrors`, `ohmyposh`, `bash_default`, `bash`, `powershell_modules`, `powershell_profile`, `editor`, `doas`, `micro`, `broot`, `btop`, `hostname`, `journals`, `locale`, `logs`, `dns` (dnscrypt-proxy), and `clear_cache` (cleans package caches and **truncates every file under `/var/log`**).

Other base components: `packages_extrepo.yaml`, `packages_ppa.yaml`, `mise.yaml`, `gai_prefer_ipv4.yaml` and `docker_prune_timer.yaml`. See [General VPS Prepare](Group-description-General-VPS-Prepare).

`base/remove_user.yaml` **(D)**: `hosts: all`, prompts for a user, stops its compose projects and deletes it.

### `maintenance/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `update.yaml` | general_vps_prepare | apt upgrade |
| `reboot.yaml` | general_vps_prepare | Reboot if required (R) |
| `copy_binaries_to_hosts.yaml` | general_vps_prepare | Download binaries on the controller, rsync to hosts. Needs `github_api_token_eget` |
| `docker_prune.yaml` | vpn_caddy | **(D)** prune everything unused, volumes included |
| `update_ufw_docker.yaml` | vpn_caddy | Update ufw-docker-automated |
| `set_registries_mirrors_regional.yaml` | general_vps_prepare | All mirrors |
| `update_linuxcore_ubuntu2204.yaml` | general_vps_prepare | Kernel 6.x on 22.04 (R) |
| `benchmarks.yaml` | general_vps_prepare | Run selected benchmarks and collect screenshots/logs; see [Benchmark one host](Maintenance#benchmark-one-host) |
| `remnawave_panel_reset.yaml` | vpn_server_remnawave | **(D)** [Reset a development panel](Deploying-the-Remnawave-panel#reset-a-development-panel) |

### `dns/` (`domain_management`, runs on the controller through the Cloudflare API)

| Playbook | Purpose |
|----------|---------|
| `set_record_host.yaml` | Create or update the host's records |
| `delete_record_host.yaml` | **(D)** delete the host's managed records |
| `validate_host_records.yaml` | Read-only audit |
| `sync_state.yaml` | **(D)** group-wide sync. Run without `--limit`; `-e dns_sync_dry_run=true` first |
| `get_all_records.yaml` | List records (`domain_controller` group) |

### `networking/` (`vpn_caddy`)

| Playbook | Purpose |
|----------|---------|
| `ufw_docker.yaml` | ufw-docker + ufw-docker-automated |
| `ufw_migrate_to_ufw_docker_automated.yaml` | **(D)** delete every non-SSH UFW rule (backed up) |
| `ufw_docker_full.yaml` | **(D)** migrate + ufw_docker + redeploy Caddy, remna, exporters |

### `reverse_proxy/`, `vpn/`, `proxy/`, `anti_censorship/node/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `reverse_proxy/caddy.yaml` | caddy | Public HTTPS or private HTTP |
| `reverse_proxy/cover.yaml` | vpn_caddy | Refresh the nginx cover configuration and certificate availability |
| `reverse_proxy/frp.yaml` | vpn_caddy | FRP server |
| `reverse_proxy/frpc.yaml` | proxy_client | FRP client |
| `reverse_proxy/certcopy.yaml` | vpn_caddy, analytics_node | Copy certificates to `/etc/ssl/shared` |
| `reverse_proxy/remove.yaml` | vpn_caddy | **(D)** remove web-features projects |
| `vpn/wg.yaml` | vpn_caddy | wg-easy |
| `vpn/warp.yaml`, `proxy/microwarp.yaml` | vpn_caddy | MicroWARP (`-e role_state=absent` removes it) |
| `anti_censorship/node/remna.yaml` | vpn_caddy | Remnawave node |
| `anti_censorship/node/zapret.yaml` | vpn_caddy | zapret |
| `anti_censorship/node/tblocker.yaml` | vpn_caddy | tblocker (`--tags update_executable` to install the binary) |
| `anti_censorship/node/remove_vpn.yaml` | vpn_caddy | **(D)** remove all vpn_caddy projects |
| `anti_censorship/node/remove_tblocker.yaml` | vpn_caddy | **(D)** remove tblocker |

### `anti_censorship/server/` (`vpn_server_remnawave`)

| Playbook | Purpose |
|----------|---------|
| `remna.yaml` | Panel; `--tags credentials` manages credentials, `--tags backup_controller` requests a standalone dump |
| `remna_subpage.yaml`, `remna_tg_miniapp.yaml` | Subscription page, Telegram mini app |
| `remna_tgbot_bedolaga.yaml`, `remna_tgbot_bedolaga_cabinet.yaml`, `remna_tgbot_jolymmiels.yaml` | Telegram bots |
| `remnawave_generate_all.yaml` | All generation stages + verify; preview with `--check` |
| `remnawave_generate_{snippets,config_profiles,squads,nodes,hosts}.yaml` | One stage each |
| `remnawave_verify.yaml` | Verify panel consistency; use `--check` to report without saving missing inbound keys to inventory |
| `remnawave_sync_squads.yaml` | Reconcile internal-to-external squad mappings; preview with `--check` |
| `remnawave_clean_{hosts,nodes,config_profiles}.yaml` | **(D)** delete tagged objects (asks `yes`) |
| `remnawave_get_backup.yaml` | Download the panel DB dump to `temp/` |
| `remove_remnawave.yaml` | **(D)** remove the panel and its volumes |

### `observability/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `observability/node/{node_exporter,docker_exporter,fail2ban_exporter,logporter,vector,pushgateway}.yaml` | analytics_node | Exporters |
| `observability/node/remove.yaml` | **all** | **(D)** remove analytics_node projects. Always `--limit` |
| `observability/server/{prometheus,victoriametrics,victorialogs,grafana,alertmanager,blackbox,pushgateway,xray_checker,telepush,mongodb}.yaml` | analytics_server | Monitoring stack (`prometheus.yaml --tags update_targets` refreshes targets) |
| `observability/server/infra_billing.yaml` | analytics_server | Deploy infra-billing (separate from record management) |
| `observability/server/infra_billing_read.yaml` | analytics_server | Controller-only GETs; private provider/account/service/project facts |
| `observability/server/infra_billing_domains.yaml` | analytics_server | Standalone domain reconciliation only; scopes to enabled registrar accounts, no node collection, `--check` first |
| `observability/server/infra_billing_show.yaml` | analytics_server | Native console report of project/service/provider/account UUIDs and costs; GET only |
| `observability/server/infra_billing_sync.yaml` | analytics_server | Controller-only additive record reconciliation; `--check` first, explicit host export opt-in; never changes Remnawave |
| `observability/server/infra_billing_pull.yaml` | analytics_server | Pull selected billing fields into existing controller host vars; preview with `--check --diff` |

### `backup/` and `messaging/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `backup/node/rclone.yaml` | backup_restic_node | rclone with encrypted config |
| `backup/node/restic.yaml` | backup_restic_node | Autorestic with system timers |
| `backup/node/postgres.yaml` | backup_restic_node | User timers from published PostgreSQL targets |
| `backup/node/mongodb.yaml` | backup_restic_node | User timers from published MongoDB targets; optional legacy endpoint migration |
| `backup/node/git_sync.yaml`, `remove_git_sync.yaml` | git_sync | Git mirrors |
| `backup/node/remove_restic.yaml` | backup_restic_node | **(D)** remove Autorestic |
| `backup/server/restic.yaml` | backup_restic_server | Restic REST server |
| `messaging/server/matrix_synapse.yaml` | matrix_server | Synapse (`--tags recreate_config` is **(D)**) |
