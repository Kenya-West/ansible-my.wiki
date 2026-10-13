## Playbooks

Every playbook lives in `playbooks/`, grouped by purpose. Run them from the repository root with `-i inventory/production.ini` and, for anything that touches hosts, `--limit=<host>`.

Marks: **(D)** is destructive, **(R)** reboots or restarts critical services, and *ctl* means the playbook runs on the controller only.

### Shortcuts

| Playbook | Contents |
|----------|----------|
| `scenarios/0_start_step1.yaml` | bootstrap: users, keys, ssh_ports, disable_password_auth, fail2ban |
| `scenarios/0_start_step2.yaml` | deb_mirrors, update, reboot (R) |
| `scenarios/0_start_step3.yaml` | base packages, binaries, Docker, shell, configs |
| `scenarios/0_start.yaml` | update + base setup without mirrors and reboot |
| `scenarios/0_start_local.yaml` | keys, SSH, update + base setup for a local machine |
| `scenarios/install_vpn_caddy.yaml` | caddy, frp, wg, remna node, zapret, warp, certcopy, ufw_docker |
| `scenarios/install_vpn_caddy_finalize.yaml` | caddy, remna node, certcopy |
| `scenarios/install_analytics_on_node.yaml` | node_exporter, fail2ban_exporter, logporter, docker_exporter, vector, pushgateway |
| `scenarios/install_analytics_on_server.yaml` | prometheus, victoriametrics, blackbox, xray_checker, mongodb, alertmanager, telepush, pushgateway, victorialogs, grafana |
| `scenarios/install_backup_on_node.yaml` | rclone, restic |
| `scenarios/install_mirrors_on_node.yaml` | deb, python and docker mirrors |
| `scenarios/backup_show_keys.yaml` | Prints the restic repository keys of `backup_restic_node` hosts |
| `profile/bootstrap.yaml` | steps 1–3 with a pause after reboot, then backup_show_keys |
| `profile/bootstrap_minimal.yaml` | same without PowerShell modules and profile |
| `profile/local.yaml` | base setup for a local machine |
| `profile/node_full.yaml` | DNS, Caddy, all exporters, FRP, wg, remna, zapret, certcopy, warp, backups, ufw_docker |
| `profile/node_minimal.yaml` | DNS, node_exporter, pushgateway, Caddy, FRP, remna, zapret, certcopy, backups, ufw_docker |

### `ansible/`: project setup (ctl)

| Playbook | Purpose |
|----------|---------|
| `ansible/initial_configure_step1.yaml` | Inventory file, `localhost` in sections, standard user |
| `ansible/initial_configure_step2.yaml` | Shared node secrets (rotates all of them on re-run) |
| `ansible/initial_configure_group.yaml` | Secrets of one group, keeping existing values |
| `ansible/server/add_server_initial.yaml` | New server: inventory sections + `host_vars` with its secrets |
| `ansible/node/add_host_initial.yaml` | New node: inventory sections + `host_vars` |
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
| `disabled_suspend_after_lid_close.yaml` | Laptops (`mylaptops` group): ignore lid close |

### `base/` (`general_vps_prepare`)

`packages`, `eget`, `packages_binary_manual`, `packages_binary_concurrent`, `packages_eget_inherelab`, `debget`, `packages_deb`, `packages_python_concurrent`, `docker` (R: restarts Docker), `docker_mirrors`, `deb_mirrors`, `python_mirrors`, `ohmyposh`, `bash_default`, `bash`, `powershell_modules`, `powershell_profile`, `editor`, `doas`, `micro`, `broot`, `btop`, `hostname`, `journals`, `locale`, `logs`, `dns` (dnscrypt-proxy), and `clear_cache` (cleans package caches and **truncates every file under `/var/log`**).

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
| `ufw.yaml` | Enable UFW, allow SSH/80/443 and project ports |
| `ufw_docker.yaml` | ufw-docker + ufw-docker-automated (UFW must be active) |
| `ufw_migrate_to_ufw_docker_automated.yaml` | **(D)** delete every non-SSH UFW rule (backed up) |
| `ufw_docker_full.yaml` | **(D)** migrate + ufw_docker + redeploy Caddy, remna, exporters |

### `reverse_proxy/`, `vpn/`, `proxy/`, `anti_censorship/node/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `reverse_proxy/caddy.yaml` | vpn_caddy | Caddy |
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
| `remna.yaml` | Panel (`--tags backup_controller` downloads a dump first) |
| `remna_subpage.yaml`, `remna_tg_miniapp.yaml` | Subscription page, Telegram mini app |
| `remna_tgbot_bedolaga.yaml`, `remna_tgbot_bedolaga_cabinet.yaml`, `remna_tgbot_jolymmiels.yaml` | Telegram bots |
| `remnawave_generate_all.yaml` | All generation stages + verify (supports `--check --diff`) |
| `remnawave_generate_{snippets,config_profiles,squads,nodes,hosts}.yaml` | One stage each |
| `remnawave_verify.yaml` | Read-only check |
| `remnawave_clean_{hosts,nodes,config_profiles}.yaml` | **(D)** delete tagged objects (asks `yes`) |
| `remnawave_get_backup.yaml` | Download the panel DB dump to `temp/` |
| `remove_remnawave.yaml` | **(D)** remove the panel and its volumes |

### `observability/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `observability/node/{node_exporter,docker_exporter,fail2ban_exporter,logporter,vector,pushgateway}.yaml` | analytics_node | Exporters |
| `observability/node/remove.yaml` | **all** | **(D)** remove analytics_node projects. Always `--limit` |
| `observability/server/{prometheus,victoriametrics,victorialogs,grafana,alertmanager,blackbox,pushgateway,xray_checker,telepush,mongodb}.yaml` | analytics_server | Monitoring stack (`prometheus.yaml --tags update_targets` refreshes targets) |

### `backup/` and `messaging/`

| Playbook | Hosts | Purpose |
|----------|-------|---------|
| `backup/node/rclone.yaml` | backup_restic_node | rclone with encrypted config |
| `backup/node/restic.yaml` | backup_restic_node | Autorestic + cron |
| `backup/node/postgres.yaml` | backup_restic_node | pg_dump of the panel and bot databases |
| `backup/node/mongodb.yaml` | backup_restic_node | MongoDB dumps (`mongotools_mongodb_endpoints`) |
| `backup/node/git_sync.yaml`, `remove_git_sync.yaml` | git_sync | Git mirrors |
| `backup/node/remove_restic.yaml` | backup_restic_node | **(D)** remove Autorestic |
| `backup/server/restic.yaml` | backup_restic_server | Restic REST server |
| `messaging/server/matrix_synapse.yaml` | matrix_server | Synapse (`--tags recreate_config` is **(D)**) |
