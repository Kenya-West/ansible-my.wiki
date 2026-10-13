## Paths

URLs served through Caddy. Services are exposed as paths on a host's main domain, or on a service subdomain of a server. Container ports are not published directly.

Related: [Ports](Ports), [Domains and host relations](Domains-and-host-relations).

### Path scheme

Defined in `inventory/group_vars/vpn_caddy/caddy.yaml`:

| Variable | Default |
|----------|---------|
| `path_to_internal_services_base` | `internal-network` |
| `path_to_internal_services_predefined_full` | `internal-network/predefined` |
| `path_to_internal_services_autodiscovery_full` | `internal-network/autodiscovery` |
| `path_to_internal_services_autodiscovery_searchparams_prefix_base` | `autodiscovery-options` |

- `/internal-network/predefined/<service>/...` is a fixed route created by a role, through `caddy.handle_path` Docker labels or the Caddyfile.
- `/internal-network/autodiscovery/<container>/...` reaches **any** container on the `caddy` Docker network.
- **Every other path** on a node's main domain returns a decoy static site: an SNI template, picked at random and then kept. Pin one with `caddy_fake_static_files_template_name`.

#### Autodiscovery

```
https://<main domain>/internal-network/autodiscovery/<container name>/<path>?autodiscovery-options_port=<port>
```

| Query parameter | Meaning | Default |
|-----------------|---------|---------|
| `autodiscovery-options_port` | Upstream port | `80` (`443` with TLS) |
| `autodiscovery-options_tls` | `1`/`true`/`yes`: connect to the upstream over HTTPS (certificate not verified) | off |

Caddy removes the prefix, the container name and both parameters before proxying, so the upstream sees `/<path>`. Basic auth is always required, with the users in `docker_autodiscovery_basic_auth_users` (`z_common_hosts_secrets/1_general_vps_prepare/docker.yaml`, user `service_account_1`).

Example: `https://hetzner-de-1.example.com/internal-network/autodiscovery/vector_exporter/metrics?autodiscovery-options_port=9598`

### Node paths (`vpn_caddy`, `analytics_node`)

`<main>` is the node's `domains_keys.main`. `P` stands for `/internal-network/predefined`.

| Group | Service | URL | Upstream | Auth |
|-------|---------|-----|----------|------|
| vpn_caddy | Decoy site | `https://<main>/*` | static files | none |
| vpn_caddy | Caddy metrics | `https://<main>P/caddy_exporter/metrics` | Caddy `metrics` | basic: `prometheus` (scrape credentials of the analytics server), `client` (`vpn_caddy_caddy_metrics_client_user_password`) |
| vpn_caddy | wg-easy UI | `https://<main>P/wg/` | `wg:51821` | wg-easy password (`wg_password`) |
| vpn_caddy | FRP dashboard | `https://<main>:48510/` | `frps:7500` | `frp_dashboard_user` / `frp_dashboard_password` |
| vpn_caddy | FRP metrics | `https://<main>:48510P/frps_exporter/metrics` | `frps:7500` | FRP dashboard auth |
| vpn_caddy | FRP web tunnels | `https://<main>:48510P/frps/proxy/web/<port>/` for ports 22001–22089 | `frps:<port>` | none |
| vpn_caddy (Remnawave node) | Fallback site of the Xray domains | `https://<net-/chain-… domain>/*` | static files | none |
| analytics_node | node_exporter | `https://<main>P/node_exporter/metrics` | `host.docker.internal:9100` | basic: `node_exporter_basic_auth_users_for_caddy` + scrape credentials |
| analytics_node | Docker metrics | `https://<main>P/docker_exporter/metrics` | `host.docker.internal:9323` (dockerd) | basic: `docker_exporter_server_users` + scrape credentials |
| analytics_node | fail2ban exporter | `https://<main>P/fail2ban_exporter/metrics` | `:9191` | basic: `install_analytics_node_fail2ban_exporter_users` |
| analytics_node | logporter | `https://<main>P/logporter/metrics` | `logporter:9333` | basic: `logporter_server_users` + scrape credentials |
| analytics_node | Vector | `https://<main>P/vector_exporter/metrics` | `vector_exporter:9598` | basic: `install_analytics_node_vector_users` |

The node-side PushGateway is not a web service. It is a cron wrapper that pushes job results to the analytics server.

### Server paths

`<base>` is the service base domain chosen in [Adding a server](Adding-a-server). The subdomain labels come from `setup_server_service_domains` in `roles/setup/server/defaults/main.yml`.

#### `vpn_server_remnawave`

| Service | URL | Upstream | Auth |
|---------|-----|----------|------|
| Remnawave panel | `https://rw.<base>/` | `remnawave-caddy` → `remnawave:3000` | Caddy auth portal. The login page is the secret route `/<vpn_server_remnawave_custom_login_route_route>`. `/api/*` needs the admin role or an API key |
| Subscription page | `https://sub.<base>/internal-network/predefined/sub/...` | `remnawave-subscription-page:3010` | public |
| Telegram mini app | `https://miniapp.<base>/` | `:3020` | public |
| Jolymmiels bot | `https://bot.<base>P/remnawave-telegram-tgbot-jolymmiels-<i>/` | `:3033` | none (health check) |
| Bedolaga bot | `https://bot.<base>P/remnawave-telegram-tgbot-bedolaga-<i>/` (webhook `/webhook`) | `:<web_api_port>` (8080) | webhook secret token |
| Bedolaga cabinet | `https://account.<base>/` (`/api/*` → bot API) | `:80` | application login |

#### `analytics_server`

| Service | URL | Upstream | Auth |
|---------|-----|----------|------|
| Prometheus | `https://prometheus.<base>/` | `prometheus:9090` | basic: `prometheus_server_basic_auth_users` |
| Grafana | `https://grafana.<base>/` | `grafana:3000` | Grafana login |
| VictoriaMetrics | `https://victoriametrics.<base>/` | `:8428` | `victoriametrics_server_httpauth_username` / `_password` |
| VictoriaLogs | `https://victorialogs.<base>/` | `vmauth` → `victorialogs:9428` | `victorialogs_server_httpauth_username` / `_password` |
| PushGateway | `https://pushgateway.<base>/` | `:9091` | basic: `prometheus` / `client` |
| XRay checker | `https://<main>P/xray-checker/` | `:2112` | basic: `xray_checker_server_users` |
| Telepush | `https://<main>P/telepush/` | `:8080` | application whitelist |

Alertmanager, Blackbox exporter and the MongoDB exporter are **not exposed**. They are reachable only on the `caddy` Docker network.

#### `matrix_server`

| Service | URL | Upstream |
|---------|-----|----------|
| Synapse | `https://matrix.<base>/_matrix/*`, `/_synapse/client/*` | `synapse:8008` |
| Well-known | `https://<matrix_server_root_domain>/.well-known/matrix/{client,server}` | static response |

### Credentials

All passwords above are generated during [Initial configuration](Initial-configuration) (node secrets in `group_vars/all/z_common_hosts_secrets/`) and [Adding a server](Adding-a-server) (server secrets in `host_vars/<server>/`). To find one:

```bash
grep -rn '<variable name>' inventory/group_vars/all/z_common_hosts_secrets inventory/host_vars/<host>
```
