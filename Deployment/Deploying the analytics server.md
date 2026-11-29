## Deploying the analytics server

This page deploys the monitoring stack on an `analytics_server` server: Prometheus, VictoriaMetrics, VictoriaLogs, Grafana, Alertmanager, Blackbox exporter, PushGateway, XRay checker, Telepush and the MongoDB exporter. Prometheus scrapes every `analytics_node` host through its Caddy.

> [!NOTE]
> Previous steps: [Adding a server](Adding-a-server), including the manual `vpn_caddy` step, and [Run VPS prepare](Run-VPS-prepare). If the same server hosts the panel, steps 1–2 of [Deploying the Remnawave panel](Deploying-the-Remnawave-panel) already covered DNS, UFW and Caddy.

Replace `hetzner-nl-1` with your server's hostname. Files below are under `inventory/host_vars/hetzner-nl-1/analytics_server/`.

### Before you start

Fill in the placeholders that [Adding a server](Adding-a-server) listed:

| File | What to fill | Required? |
|------|--------------|-----------|
| `analytics_server_telepush.yaml` | `telepush_bot_token` (a [@BotFather](https://t.me/BotFather) token, if you skipped the prompt), `telepush_whitelist` (your Telegram user ID) | for alerts |
| `analytics_server_alertmanager.yaml` | Telepush token, Telegram `chat_id` / `message_thread_id`, bot token | for alerts |
| `analytics_server_prometheus.yaml` | FRPS job password (the nodes' `frp_dashboard_password`), Restic job password (from the backup server), optional remote_write credentials | per job |
| `analytics_server_xray_checker.yaml` | `xray_checker_subscription_urls`: a subscription URL of the panel to test | for XRay checker |
| `analytics_server_mongodb_exporter.yaml` | MongoDB endpoint name and user | for MongoDB exporter |

Jobs whose placeholders you leave unfilled fail to scrape. Everything else still works.

### Deploy

If this server is not also the panel server, start with DNS and Caddy:

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml   --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/reverse_proxy/caddy.yaml   --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/networking/ufw_docker.yaml --limit=hetzner-nl-1
```

Then deploy the stack:

```bash
ansible-playbook -i inventory/production.ini playbooks/scenarios/install_analytics_on_server.yaml --limit=hetzner-nl-1
```

It imports `playbooks/observability/server/*.yaml` in this order:

| Playbook | Service | URL |
|----------|---------|-----|
| `prometheus.yaml` | Prometheus; remote-writes to VictoriaMetrics, alerts to Alertmanager | `https://prometheus.<base>` |
| `victoriametrics.yaml` | Long-term metric storage | `https://victoriametrics.<base>` |
| `blackbox.yaml` | HTTP probes of every node's main domain | internal |
| `xray_checker.yaml` | Tests the proxies of a subscription | `https://<main>/internal-network/predefined/xray-checker/` |
| `mongodb.yaml` | MongoDB exporter | internal |
| `alertmanager.yaml` | Alert routing (default receiver: Telepush) | internal |
| `telepush.yaml` | Self-hosted Telegram relay for alerts | `https://<main>/internal-network/predefined/telepush/` |
| `pushgateway.yaml` | PushGateway and cleaner; nodes push cron job results | `https://pushgateway.<base>` |
| `victorialogs.yaml` | VictoriaLogs behind vmauth; nodes ship logs with Vector | `https://victorialogs.<base>` |
| `grafana.yaml` | Grafana | `https://grafana.<base>` |

Credentials for each URL are listed on [Paths](Paths#analytics_server).

### How nodes are scraped

- Prometheus uses `file_sd` target files, rendered on the controller from **every host in the `analytics_node` group**. Hosts whose main domain contains `example.tld` are skipped.
- Public nodes normally serve exporters at `https://<node main>/internal-network/predefined/<exporter>/metrics` with basic auth via Caddy. Minimal installs only node_exporter and PushGateway support, so checks for other components may fail until they are installed. [Private origins](Deploying-a-private-node) serve HTTP by default: the controller's SSH route does not give Prometheus access. Make their names resolvable and routes reachable from Prometheus, then configure scrape scheme and port (or use an upstream HTTPS proxy). The generated direct Caddy and node-exporter targets use `domains_keys.main`. Credentials (`prometheus_server_scrape_credentials` in `analytics_server_prometheus.yaml`) come from the related analytics server in inventory.
- Nodes don't contact the server at deploy time. Their deployment only needs this server to be in the inventory. Pushing to PushGateway and shipping logs need it to be **running**.

**After adding or removing nodes**, refresh the targets without a full redeploy:

```bash
ansible-playbook -i inventory/production.ini playbooks/observability/server/prometheus.yaml --limit=hetzner-nl-1 --tags update_targets
```

### Grafana

Grafana starts without data sources or dashboards. Log in to `https://grafana.<base>` and add data sources:

- **Prometheus:** `http://prometheus:9090`, with basic auth user `grafana` and its password from `prometheus_server_basic_auth_users`;
- **VictoriaMetrics** / **VictoriaLogs**, if you want, with their `httpauth` credentials.

A dashboard for the backup and cron jobs is in the repository: `dashboards/grafana/vps_jobs.json`.

### Infra-billing (optional, separate from monitoring deployment)

Deploy with `playbooks/observability/server/infra_billing.yaml --limit=<server>`.
Server setup provides `domains_keys.infra_billing` (`ib.<base>`), encryption key
and Postgres password in `analytics_server_infra_billing.yaml`. Create the API
token in the application and keep it in the server's ignored/vault host_vars.

Record management is separate: `infra_billing_read.yaml` uses GETs only;
`infra_billing_show.yaml` prints project UUIDs and grouped services to the console.
`ansible/infrastructure/add_host_to_billing.yaml` selects one host and project,
previews its registration and saves the resulting identifiers.
`infra_billing_sync.yaml --check` previews additive providers/accounts/services,
and an apply writes only infra-billing. Host exports require explicit opt-in;
unknown costs stay unknown. There are no Remnawave writes or top-up/payment
transactions. The controller's provider YAML can be regenerated independently
with `ansible/infrastructure/regenerate_providers.yaml` (reports sources,
check mode and backup support). See [Infrastructure providers and billing](Infrastructure-providers-and-billing)
for the model, source configuration and supported fixed billing periods.

### Known issues

> [!WARNING]
> The Alertmanager template defines the receiver `telegram` twice. Alertmanager rejects duplicate receiver names. If it fails to start, remove one of them in your copy of `analytics_server_alertmanager.yaml`.

Next: [Deploying a node](Deploying-a-node) for your nodes, then check `https://prometheus.<base>/targets`.
