## Deploying a node

This page deploys the node groups (`vpn_caddy`, `analytics_node`, `backup_restic_node`) onto a host that has finished [Run VPS prepare](Run-VPS-prepare).

> [!NOTE]
> Previous step: [Run VPS prepare](Run-VPS-prepare) on this node, and [Deploying the Remnawave panel](Deploying-the-Remnawave-panel) on its server. To learn what the group contains, see [Group description – VPN (Caddy)](Group-description-VPN-Caddy).

Replace `hetzner-de-1` with your node's hostname in every command.

### Before you start

On the controller:

- The node's `host_relations.default` points to a server in **both** `analytics_server` and `vpn_server_remnawave` ([Adding a node](Adding-a-node)). The Caddy role stops if no analytics server is resolved, and the domain names come from the panel.
- The panel is running, and `vpn_server_remnawave_node_secret_key` is filled in on the panel's `host_vars` ([Deploying the Remnawave panel](Deploying-the-Remnawave-panel)). The Remnawave node cannot start without it.
- `cloudflare_api_token_dns` is set. The DNS playbooks use it, and so do the node certificates (DNS-01 is on by default).
- For backups: the rclone config and remotes are set ([Initial configuration, step 3](Initial-configuration#step-3-manual-edits)).

Check the domains the node will get:

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/node/list_host_domains.yaml --limit=hetzner-de-1
```

### Step 1: DNS records

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml --limit=hetzner-de-1
```

This creates the node's A records in Cloudflare: its main domain and every Remnawave node domain, pointing at `ansible_host`. Only records tagged `managed-by=ansible` are ever changed. A record you created by hand with the same name makes the playbook fail instead of being overwritten. Run this **before Caddy**: the main domain's certificate uses the HTTP-01 challenge, which needs the record to resolve.

### Step 2: Enable the firewall

`networking/ufw_docker.yaml`, the last step of every node profile, **requires UFW to be active**, and the base setup doesn't enable it. On a fresh node, run once:

```bash
ansible-playbook -i inventory/production.ini playbooks/networking/ufw.yaml --limit=hetzner-de-1
```

This enables UFW with `limit ssh`, `80/tcp`, `443/tcp` and `443/udp`, plus any extra `Port` lines from `sshd_config`.

### Step 3: Deploy

#### Option A: a profile (one command)

```bash
# Everything: Caddy, all exporters, FRP, wg-easy, Remnawave node, zapret, MicroWARP, certcopy, backups, ufw-docker
ansible-playbook -i inventory/production.ini playbooks/profile/node_full.yaml --limit=hetzner-de-1

# Lighter: Caddy, node_exporter + PushGateway, FRP, Remnawave node, zapret, certcopy, backups, ufw-docker
ansible-playbook -i inventory/production.ini playbooks/profile/node_minimal.yaml --limit=hetzner-de-1
```

Both profiles start with the DNS step. A play runs only on hosts in its group, so if the node is not in `backup_restic_node`, for example, the backup plays are skipped.

#### Option B: group by group

```bash
# Web server and VPN
ansible-playbook -i inventory/production.ini playbooks/scenarios/install_vpn_caddy.yaml --limit=hetzner-de-1

# Exporters (analytics_node)
ansible-playbook -i inventory/production.ini playbooks/scenarios/install_analytics_on_node.yaml --limit=hetzner-de-1

# Backups (backup_restic_node)
ansible-playbook -i inventory/production.ini playbooks/scenarios/install_backup_on_node.yaml --limit=hetzner-de-1
```

`install_vpn_caddy.yaml` runs, in order:

| Playbook | Installs | Notes |
|----------|----------|-------|
| `reverse_proxy/caddy.yaml` | Caddy ([caddy-docker-proxy](https://github.com/lucaslorentz/caddy-docker-proxy) with Cloudflare DNS), Docker network `caddy`, decoy static site | Must run first: the other services attach to its network |
| `reverse_proxy/frp.yaml` | FRP server | Dashboard on `https://<main domain>:48510` |
| `vpn/wg.yaml` | wg-easy | UI at `/internal-network/predefined/wg/` |
| `anti_censorship/node/remna.yaml` | Remnawave node (Xray) | Takes port 443; traffic that is not VPN falls back to Caddy |
| `anti_censorship/node/zapret.yaml` | zapret (ss-zapret2) | Started **only** when a YouTube reachability check times out, i.e. on censored networks |
| `vpn/warp.yaml` | MicroWARP (Cloudflare WARP as SOCKS5 on `127.0.0.1:1080`) | Same role as `proxy/microwarp.yaml` |
| `reverse_proxy/certcopy.yaml` | Daily copy of Caddy's certificates to `/etc/ssl/shared` | For services outside Docker |
| `networking/ufw_docker.yaml` | ufw-docker + ufw-docker-automated | Published container ports are blocked unless the container is labelled `UFW_MANAGED` |

`install_analytics_on_node.yaml` installs node_exporter (a host binary on `172.17.0.1:9100`), fail2ban exporter, logporter, Docker metrics, Vector and the PushGateway cron wrapper. Caddy exposes them under `/internal-network/predefined/<exporter>/` with basic auth (see [Paths](Paths)). The analytics server scrapes them, so they work even before it is deployed.

`install_backup_on_node.yaml` installs rclone, with its encrypted config, and Autorestic with backup and forget cron jobs. At the end it prints the restic repository passwords. **Save them.** They are also in `host_vars/<host>/backup_restic_node/backup_restic_node.yaml`.

### Step 4: Register the node in the panel

The Remnawave node only serves users after the panel knows it. Generate the panel's nodes, hosts and profiles from the inventory, as described in [Deploying the Remnawave panel, step 4](Deploying-the-Remnawave-panel#step-4-generate-nodes-hosts-and-profiles). Run it again every time you add a node.

### Optional extras

| Playbook | Group | What it does |
|----------|-------|--------------|
| `anti_censorship/node/tblocker.yaml --tags update_executable` | `vpn_caddy` | xray-torrent-blocker. The binary is installed **only** with this tag (or `update_image_hard`). Set `tblocker_webhook` in `z_common_hosts_secrets/vpn_caddy/vpn_tblocker.yaml` to get notifications |
| `backup/node/postgres.yaml` | `backup_restic_node` | `pg_dump` of the Remnawave panel and jolymmiels bot databases |
| `backup/node/mongodb.yaml` | `backup_restic_node` | MongoDB dumps. Requires `mongotools_mongodb_endpoints` |
| `backup/node/git_sync.yaml` | `git_sync` | Mirrors Git repositories |
| `reverse_proxy/frpc.yaml` | `proxy_client` | FRP client connecting to an FRP server |
| `base/dns.yaml` | `general_vps_prepare` | dnscrypt-proxy as the local resolver |

### Caddy and port 443

On a node with a Remnawave node, the Xray container owns `443`. Connections that are not VPN connections go to `caddy:443`, which serves your sites and the decoy page. On a host **without** a Remnawave node, for example a dedicated panel or analytics server, Caddy must own 443 itself. Set this in `host_vars/<host>/vpn_caddy/caddy.yaml`:

```yaml
caddy_occupy_HTTPS: true
```

With `caddy_occupy_HTTPS: true` the Remnawave node role only stops the node container.

### Known issues

> [!WARNING]
> - **wg-easy (`51920/udp`) and FRP (`7000`, `22501–22589/tcp`) have no `UFW_MANAGED` label.** Once ufw-docker is installed, those published ports are blocked from the Internet. Allow them by hand with `sudo ufw-docker allow <container> <port>/<proto>` until the labels are added.
> - zapret and MicroWARP both bind `127.0.0.1:1080`. `node_full.yaml` installs both, which only matters on hosts where zapret actually starts.
> - `backup/node/postgres.yaml` references `backup_restic_node_project_structure_end_dirs.postgres`, which is not defined anywhere, so it may fail.

### Verify

```bash
ssh <standard_user>@<node ip> 'docker ps --format "table {{.Names}}\t{{.Status}}"'
curl -I https://<node main domain>/                     # decoy page
curl -u <user>:<pass> https://<node main domain>/internal-network/predefined/node_exporter/metrics
```

Next: [Deploying the analytics server](Deploying-the-analytics-server) to see the node's metrics, or [Maintenance](Maintenance).
