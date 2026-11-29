## VPN (Caddy) group

Code name: `vpn_caddy`

This group makes a host a web server, proxy and VPN node. [Caddy](https://caddyserver.com) is the front for everything published over HTTPS. Behind it, the group can run the Remnawave node (Xray), FRP, wg-easy and anti-censorship tools. Servers are in this group too, because their services are published through the same Caddy.

To deploy it, see [Deploying a node](Deploying-a-node). This page describes **what** the group contains.

### Requirements

- [`general_vps_prepare`](Group-description-General-VPS-Prepare) is applied ([Run VPS prepare](Run-VPS-prepare)).
- `host_relations` resolves to a host in `analytics_server` (asserted by the Caddy role) and, for Remnawave nodes, to a host in `vpn_server_remnawave` (see [Domains and host relations](Domains-and-host-relations)).
- `cloudflare_api_token_dns` is set if `remna_node_use_dns01_cloudflare: true` (the group default).

### Components

| Component | Playbook | Role | What it is |
|-----------|----------|------|------------|
| Caddy | `reverse_proxy/caddy.yaml` | `install_vpn_caddy_caddy` | [caddy-docker-proxy with Cloudflare DNS](https://github.com/homeall/caddy-reverse-proxy-cloudflare): routes come from container labels. Creates the `caddy` Docker network, the internal paths, Docker autodiscovery and a decoy static site |
| FRP server | `reverse_proxy/frp.yaml` | `install_vpn_caddy_frp` | [frp](https://github.com/fatedier/frp) server for TCP/HTTP tunnels, dashboard on port 48510 |
| wg-easy | `vpn/wg.yaml` | `install_vpn_caddy_wg` | [WireGuard](https://github.com/wg-easy/wg-easy) with a web UI |
| Remnawave node | `anti_censorship/node/remna.yaml` | `install_vpn_caddy_remna` | Xray core managed by the panel. VLESS + REALITY on 443 (TCP or XHTTP), with fallback to Caddy. A user systemd timer restarts it periodically |
| zapret | `anti_censorship/node/zapret.yaml` | `install_vpn_caddy_zapret` | [ss-zapret2](https://hub.docker.com/r/vernette/ss-zapret2) DPI bypass, started only when YouTube is unreachable |
| MicroWARP | `vpn/warp.yaml` or `proxy/microwarp.yaml` | `install_vpn_caddy_microwarp` | Cloudflare WARP as a local SOCKS5 proxy (`127.0.0.1:1080`), used as an outbound by the Remnawave snippets. Endpoint rotated daily |
| tblocker | `anti_censorship/node/tblocker.yaml` | `install_vpn_caddy_tblocker` | [xray-torrent-blocker](https://github.com/kutovoys/xray-torrent-blocker); install with `--tags update_executable` |
| certcopy | `reverse_proxy/certcopy.yaml` | `install_webfeatures_certcopy` | A user timer copies Caddy certificates and private keys to `/etc/ssl/shared`; review the [default permissions](Backups-and-scheduled-jobs#migrate-older-schedules) |
| ufw-docker | `networking/ufw_docker.yaml` | `install_ufw_docker` | Makes UFW apply to containers; ports open only for labelled containers (see [Ports](Ports#how-the-firewall-works)) |

Prefer [the public node profiles](Deploying-a-node). The legacy-named component bundles are still useful on prepared hosts: `scenarios/install_vpn_caddy.yaml` installs the network-service stack, and `scenarios/install_vpn_caddy_finalize.yaml` applies Caddy, the node, certcopy and cover only. Neither runs bootstrap or DNS.

### Two front-line modes

```
Remnawave node on the host (default):
  Users ──443──► Xray ──fallback──► nginx cover ──► Caddy ──► app routes

No Remnawave node (caddy_occupy_HTTPS: true, e.g. servers):
  Users ──443──► Caddy ──► sites, internal paths
```

Set `caddy_occupy_HTTPS: true` in `host_vars/<host>/vpn_caddy/caddy.yaml` for the second mode. The Remnawave node role then only stops the node container.

On an existing fleet, check the [cover rollout notes](https://github.com/Kenya-West/ansible-my/tree/master/roles/install_vpn_caddy_caddy#rolling-it-out) before changing the shared panel configuration. Certificate copies and service names determine which routes nginx can serve; run `reverse_proxy/cover.yaml` after `certcopy.yaml`. The [private Caddy mode](Deploying-a-private-node) is separate and does not use TLS or the cover.

### Main settings

| Variable | File | Default | Meaning |
|----------|------|---------|---------|
| `caddy_occupy_HTTPS` | host_vars `vpn_caddy/caddy.yaml` | undefined (false) | Caddy owns 443 |
| `caddy_fake_static_files_template_name` | `install_vpn_caddy_caddy` role defaults; override in host vars | `""` (random, then kept) | Decoy site template |
| `path_to_internal_services_base` | same | `internal-network` | Base of the internal paths ([Paths](Paths)) |
| `remna_node_primary_protocol_type` | host_vars `vpn_caddy/remna.yaml` | `vless_reality_tcp` | Primary protocol of the node |
| `remna_node_use_dns01_cloudflare` | `group_vars/vpn_caddy/remna.yaml` | `true` | Node certificates through DNS-01 |
| `remna_node_control_port` | same | `48540` | Port the panel connects to |
| `remna_node_external_ports` | host_vars | `[]` | Extra public Xray ports |
| `remna_node_container_image_pinned_version` | host_vars | `latest` | Pin the node image |
| `frp_web_external_port` | `group_vars/vpn_caddy/frp.yaml` | `48510` | FRP dashboard port |

### Files

| Location | Content |
|----------|---------|
| `inventory/group_vars/caddy/` | Shared `caddy.yaml`, `z_caddy.yaml`, `cover.yaml`, `docker_network.yaml` and `project.yaml` |
| `inventory/group_vars/vpn_caddy/` | Public-node settings: `domain_generator.yaml`, `frp.yaml`, `remna.yaml`, `warp.yaml`, `zapret.yaml` |
| `inventory/group_vars/all/z_common_hosts_secrets/vpn_caddy/` | `vpn_caddy.yaml`, `vpn_frp.yaml`, `vpn_wg.yaml`, `vpn_zapret.yaml`; create `vpn_warp.yaml` (`warp_socks5_pass_secret`) and `vpn_tblocker.yaml` (`tblocker_webhook`) by hand if you use those |
| `inventory/host_vars/<host>/vpn_caddy/` | `remna.yaml`, `caddy.yaml` |
| `assets/hosts-list/common/vpn-caddy/` and `web-features-caddy/` | Templates (Caddyfile, compose files, decoy sites) |
| `assets/hosts-list/<host>/vpn-caddy/` | Per-host overrides (git-ignored) |

On the host, projects live in `~/vpn-caddy/` and `~/web-features-caddy/`.

### Removing

| Playbook | Removes |
|----------|---------|
| `anti_censorship/node/remove_vpn.yaml` | All `vpn_caddy` project directories and their UFW ports |
| `anti_censorship/node/remove_tblocker.yaml` | tblocker service and binary |
| `reverse_proxy/remove.yaml` | `web-features-caddy` directories and certificate-copy scheduling |
| `proxy/microwarp.yaml -e role_state=absent` | MicroWARP |
