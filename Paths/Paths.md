Paths that are served under webserver:

Universal resource access path base is: `internal-network` (default).

For pre-defined paths (that is created by playbooks in this repo), it is: `internal-network/predefined` (default).

E.g. `https://<YOUR_DOMAIN>/internal-network/predefined/node_exporter/metrics`

Every Docker container that exist in `caddy` network, could also be accessed with `internal-network/autodiscovery` path, like `https://<YOUR_DOMAIN>/internal-network/autodiscovery/<CONTAINER_ID or CONTAINER_NAME>/?autodiscovery-options_port=<PORT>` or `https://<YOUR_DOMAIN>/internal-network/autodiscovery/node_exporter/metrics?autodiscovery-options_port=9100`.

| Group        | Project(s)        | External path(s) | Internal path(s) | Comment |
|--------------|-------------------|------------------|----------------|---------|
| web_features | certbot, caddy    | `/`          | `/` |         |
| analytics    | node_exporter     | `/internal-network/predefined/node_exporter/metrics`            | /metrics |         |
| analytics    | docker_exporter   | `/internal-network/predefined/docker_exporter/metrics`            | /metrics |         |
| analytics    | caddy_exporter    | `/internal-network/predefined/caddy_exporter/metrics`            | /metrics |         |
| analytics    | logporter         | `/internal-network/predefined/logporter/metrics`            | /metrics |         |
| analytics    | fail2ban_exporter | `/internal-network/predefined/fail2ban_exporter/metrics`            | /metrics |         |
| analytics    | vector_exporter   | `/internal-network/predefined/vector_exporter/metrics`            | /metrics |         |
| vpn          | frp - web         | `/metrics`            | `/metrics` |         |
| vpn          | wg - web          | `/metrics`            | `/metrics` |         |
| matrix_server | synapse          | `/internal-network/predefined/matrix/*`            | / |         |
