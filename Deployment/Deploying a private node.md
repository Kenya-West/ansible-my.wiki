## Deploying a private node

Use this path for a LAN host, laptop, or VPS that should serve **private HTTP**, such as an origin behind another reverse proxy. Whether a host has a public IPv4 address does not determine its role: the controller still needs a working SSH route. Use the [public-node workflow](Adding-a-node) for an IPv4 origin that terminates its own public TLS or runs Remnawave. A public IPv6-only origin isn't covered by that wizard or turned into one by this profile.

### 1. Register the host on the controller

Complete [Initial configuration](Initial-configuration), including the SSH keys. Register an [analytics server](Adding-a-server) in the inventory first: Caddy resolves its scrape credentials even if you don't deploy exporters. The server needn't be running just to look up those inventory values.

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/node/add_host_private.yaml
```

| Prompt | What to enter |
|--------|---------------|
| Hostname and country | A full inventory name such as `home-lab-1`, and an ISO country code. The wizard writes `country_code` explicitly; it does not infer it from the name or generate provider/billing metadata |
| SSH address and port | A bare IPv4/IPv6 address or DNS name (no scheme, port or IPv6 brackets) and a separate port, default `22`. For a forwarded VPS, enter the external port the controller dials. Two hosts can use one address with distinct ports |
| Domain suffix | `local` by default; use your internal DNS suffix if appropriate. The wizard builds `domains_keys.main` as `<hostname>.<suffix>`; it does **not** create DNS or mDNS records |
| Relation | The analytics host supplying credentials |
| Optional groups | None by default. Select `analytics_node` for monitoring, `backup_restic_node` for backups, or `keep_running_on_lid_close` only on a laptop you want to keep running with its lid closed |

The wizard adds `general_vps_prepare` and `private_caddy`, not `domain_management` or `vpn_caddy`, and registers `private_caddy` under `[caddy:children]`. In an older inventory, check that `[caddy:children]` also lists `vpn_caddy`, move any old `local_caddy` members to `private_caddy`, and move laptops that should stay awake into `keep_running_on_lid_close`. Review the result with `ansible-inventory -i inventory/production.ini --graph`.

For routing through a jump host, set `ansible_ssh_common_args: '-o ProxyJump=jumpuser@bastion.example'` in a separate file under `inventory/host_vars/<hostname>/0_all/`, and enter an endpoint reachable **from the jump host**. If networks overlap, use distinct SSH aliases. The wizard does not provision the jump host, routes or port forwards. For a LAN address, use a DHCP reservation or stable name if the endpoint must survive a reboot.

### 2. Bootstrap over SSH

Replace `home-lab-1` with your inventory name. If the provider supplied password-only SSH or a sudo account that requires a password, you can run `playbooks/bootstrap/users.yaml` and then `playbooks/bootstrap/keys.yaml` with `--limit=home-lab-1 -e ansible_user=<provider-user>`. Add `--ask-pass` for password-based SSH and `--ask-become-pass` for password-based sudo. The generated inventory sets `ansible_become_pass` from `root_password`; if using the sudo prompt, temporarily comment out that assignment for these two runs so it does not override the prompt. Do not put the provider password in the inventory or command line.

These individual plays do not switch users. Verify a **fresh** key login as `standard_user` and `sudo -n id -u` returning `0`; rsync needs noninteractive sudo. On Ubuntu 26.04, if password-based become times out with sudo-rs and `/usr/bin/sudo.ws` is installed, try `-e ansible_become_exe=/usr/bin/sudo.ws` for the initial connection rather than changing system-wide sudo.

Keep console access. Before hardening, check `ssh_server_ports` and `ssh_listen_to` against the **guest** listener: `ansible_port=22051` through a forward does not mean sshd should listen on `22051`. For an IPv6-only connection, retain an IPv6 listener (for example `ssh_listen_to: ['::']`, `network_ipv6_enable: true`) and check the host can reach package and registry mirrors.

```bash
ansible-playbook -i inventory/production.ini playbooks/profile/bootstrap_minimal.yaml --limit=home-lab-1
```

See [Run VPS prepare](Run-VPS-prepare) for the bootstrap-user handoff and reboot handling.

### 3. Deploy Caddy and optional services

```bash
ansible-playbook -i inventory/production.ini playbooks/profile/node_private.yaml --limit=home-lab-1
```

This installs Caddy in plain HTTP mode without requiring a matching Host header, then runs the selected group plays. It does not configure public DNS, certificates, a VPN, a relay, or UFW-Docker. By default Docker publishes port **80 on all host interfaces**: restrict reachability with a Docker-aware firewall or provider network policy. Do not assume UFW alone filters published ports. Leave public DNS and TLS on the upstream proxy if using one; make sure that proxy can reach the origin over HTTP. An SSH port forward is not HTTP ingress.

From an intended LAN client or upstream proxy, verify `curl -I http://<origin-address>/`. On the host, inspect `docker compose ls` and `docker ps`. If you opted into analytics, test resolution and scrape reachability **from the analytics server**. Direct Prometheus Caddy and node-exporter targets use `domains_keys.main`, not `ansible_host`. The default scrape jobs assume HTTPS; use an upstream HTTPS proxy or configure separate HTTP scrape jobs for private targets in `prometheus_server_scrape_configs`. Apply scrape job changes with the Prometheus playbook; `--tags update_targets` refreshes target files but does not change the job definitions. Then check `/targets`. For backups, configure remotes first and follow [Backups and scheduled jobs](Backups-and-scheduled-jobs).

Prefer `bootstrap_minimal.yaml` followed by `node_private.yaml`. If you already ran `all_minimal.yaml` or `all_full.yaml` on this private host, don't repeat bootstrap. Verify Caddy; run `node_private.yaml` if you need the lid-close play or selected monitoring and backup plays that did not run. Note that the `all_*` profiles also select the shared certificate-copy play for `analytics_node`, even though private Caddy does not issue certificates. The `local.yaml` workstation profile is a different workflow.

See the [setup/node role](https://github.com/Kenya-West/ansible-my/tree/master/roles/setup/node#private-hosts) for unattended LAN and NAT examples using `setup_node_prompt_answers`.
