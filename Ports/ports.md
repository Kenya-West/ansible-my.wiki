| Group        | Project(s)        | External port(s) | Internal ports | Comment |
|--------------|-------------------|------------------|----------------|---------|
| web_features | caddy    | 80          | 443           |         |
| analytics    | node_exporter     | 443            |                |         |
| analytics    | docker_exporter   | 443            |                |         |
| analytics    | caddy_exporter    | 443            |                |         |
| analytics    | cadvisor          | 443            |                |         |
| analytics    | fail2ban_exporter | 443            | 9191           |         |
| analytics    | vector_exporter   | 443            | 9598           |         |
| vpn          | frp - web         | 48510            | 7500           |         |
| vpn          | wg - web          | 443            |                |         |
| vpn          | remna (node) - mTLS       | 48540            |                |         |
| vpn          | remna (node) - VLESS       | 443            |                |         |
| vpn          | remna (server) - web       | 443            |                |         |
