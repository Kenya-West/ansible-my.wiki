## Ports

Ports a host listens on, and whether they are reachable from the Internet. Most services have no published port: they are reached through Caddy on 443 (see [Paths](Paths)).

### Public ports

| Group | Service | Port | Variable | Firewall |
|-------|---------|------|----------|----------|
| all | SSH | `22/tcp`, plus `ssh_ports_to_add` | `ssh_ports_to_add` (`group_vars/general_vps_prepare/ssh_ports.yaml`) | UFW `limit` |
| vpn_caddy | Caddy or nginx cover HTTP (ACME, redirects) | `80/tcp` | `caddy_external_ports_allowlist__base` | `UFW_MANAGED` label |
| vpn_caddy | Remnawave node (Xray, VLESS + REALITY over TCP or XHTTP) | `443/tcp` | inbound `port` in `group_vars/vpn_server_remnawave/config_profiles.yaml`; protocol from `remna_node_primary_protocol_type` | `UFW_MANAGED` label |
| vpn_caddy | Caddy HTTPS (only with `caddy_occupy_HTTPS: true`, i.e. without a Remnawave node) | `443/tcp` | `caddy_occupy_HTTPS` | `UFW_MANAGED` label |
| vpn_caddy | FRP dashboard and web tunnels (through Caddy) | `48510/tcp` | `frp_web_external_port` | `UFW_MANAGED` label (`caddy_external_ports_allowlist__frp`) |
| vpn_caddy | Remnawave node control (mTLS from the panel) | `48540/tcp` → container `2220` | `remna_node_control_port`, `remna_node_app_port` | **panel IPs only** (`UFW_ALLOW_FROM`) |
| vpn_caddy | Extra Xray inbounds (optional) | as listed | `remna_node_external_ports` (empty by default) | `UFW_MANAGED` label, public |
| vpn_caddy | FRP server bind | `7000/tcp` | `frp_server_port` | published, **no label: blocked by ufw-docker** |
| vpn_caddy | FRP TCP tunnel range | `22501–22589/tcp` | `frp_range_ports_2_start` / `_end` | published, **no label: blocked by ufw-docker** |
| vpn_caddy | wg-easy (WireGuard) | `51920/udp` | `wg_server_port` | published, **no label: blocked by ufw-docker** |
| analytics_server | Prometheus, PushGateway (through Caddy) | `443/tcp` | `prometheus_server_external_port`, `pushgateway_server_external_port` | host `ufw allow` |

> [!WARNING]
> FRP and wg-easy publish their ports without the `UFW_MANAGED` label, so with ufw-docker active they can't be reached from outside. Until the labels are added to the roles, open them by hand, for example `sudo ufw-docker allow wg 51920/udp`.

Optional `*_external_port` variables (`grafana_external_port`, `matrix_server_external_port`, `vpn_server_remnawave_external_port`, bot ports, ...) open extra ports. All of them are undefined by default.

### Private origins

`private_caddy` publishes HTTP over `80/tcp` by default, without public TLS or UFW-Docker provisioning. Restrict it to the intended private network or upstream reverse proxy. The inventory's `ansible_port` is the SSH port the controller dials and can differ from the port sshd listens on inside a NAT guest. See [Deploying a private node](Deploying-a-private-node).

### Internal ports

Not reachable from the Internet:

| Group | Service | Bind | Variable |
|-------|---------|------|----------|
| general_vps_prepare | Docker daemon metrics | `172.17.0.1:9323` | `docker_metrics_addr` |
| analytics_node | node_exporter (systemd) | `172.17.0.1:9100` | `node_exporter_web_listen_address_*` |
| analytics_node | fail2ban exporter, logporter, Vector | container `9191`, `9333`, `9598` | role defaults |
| vpn_caddy | FRP dashboard, vhost HTTP/HTTPS | container `7500`, `8080`, `8443` | `frp_dashboard_port`, `frp_vhost_*_port` |
| vpn_caddy | FRP web tunnel range | container `22001–22089` | `frp_range_ports_1_*` |
| vpn_caddy | wg-easy UI | container `51821` | `wg_dashboard_port` |
| vpn_caddy | MicroWARP SOCKS5 | `127.0.0.1:1080` | `warp_socks5_port` |
| vpn_caddy | zapret (Shadowsocks, SOCKS) | `127.0.0.1:8388`, `127.0.0.1:1080` | fixed in the role |
| vpn_server_remnawave | Panel, panel metrics, PostgreSQL | `127.0.0.1:3000`, `:3001`, `:6767` | fixed |
| vpn_server_remnawave | Subscription page, mini app | `127.0.0.1:3010`, `:3020` | fixed |
| analytics_server | Prometheus, Grafana, VictoriaMetrics, VictoriaLogs, PushGateway, XRay checker | container `9090`, `3000`, `8428`, `9428`, `9091`, `2112` | role defaults |
| matrix_server | Synapse | container `8008` | — |
| proxy_client | frpc dashboard | `7400` | `proxy_client_frpc_client_dashboard_port` |

UFW allows `172.16.0.0/12` to reach `9100/tcp` and `9323/tcp`, so Caddy's container can read the host-level exporters.

### How the firewall works

Public nodes use **UFW** together with [ufw-docker](https://github.com/chaifeng/ufw-docker) and [ufw-docker-automated](https://github.com/kevinf100/ufw-docker-automated), the kevinf100 fork:

- Docker normally bypasses UFW. ufw-docker adds `DOCKER-USER` rules so that published container ports are **blocked by default**.
- ufw-docker-automated watches containers and opens a port when the container has the label `UFW_MANAGED: "TRUE"`. `UFW_ALLOW_FROM: "<cidr>-<port>-<comment>;..."` restricts the sources.
- Host services (SSH, node_exporter) use ordinary UFW rules.

| Playbook | When |
|----------|------|
| `playbooks/networking/ufw_docker.yaml` | Installs ufw-docker and the automation service. Last step of the minimal/full public node profiles, not part of the private or essentials profiles |
| `playbooks/networking/ufw_docker_full.yaml` | Migrating an older host: backs up `/etc/ufw/user*.rules` to `/var/backups/ufw`, **deletes every non-SSH rule**, installs ufw-docker, then redeploys Caddy, the Remnawave node and the exporters. Supports `--check` |
| `playbooks/maintenance/update_ufw_docker.yaml` | Updates the ufw-docker-automated binary and restarts it |

To open a port for your own container, add the labels to its compose file:

```yaml
labels:
  UFW_MANAGED: "TRUE"
  UFW_ALLOW_FROM: "0.0.0.0/0-8443-MyService"
```

To publish another port through Caddy, add a `caddy_external_ports_allowlist__<name>` list in `group_vars` or `host_vars`. It is merged automatically.
