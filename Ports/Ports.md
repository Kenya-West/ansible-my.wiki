| Status        | Group        | Project(s)        | External port(s) | Internal ports | Comment |
|--------------|--------------|-------------------|------------------|----------------|---------|
| stable        | web_features | caddy    | 80          | 443           |         |
| stable        | analytics    | node_exporter     | 443            |                |         |
| stable        | analytics    | docker_exporter   | 443            |                |         |
| stable        | analytics    | caddy_exporter    | 443            |                |         |
| stable        | analytics    | logporter         | 443            |                |         |
| stable        | analytics    | fail2ban_exporter | 443            | 9191           |         |
| stable        | analytics    | vector_exporter   | 443            | 9598           |         |
| stable        | vpn          | frp - web         | 48510            | 7500           |         |
| stable        | vpn          | wg - web          | 443            |                |         |
| stable        | vpn          | remna (node) - mTLS       | 48540            |                |         |
| stable        | vpn          | remna (node) - main port (default: VLESS+XTLS-Reality on TCP)       | 443            |                |         |
| experimental  | vpn          | remna (node) - secondary port (default: VLESS+XTLS-Reality on TCP, external port)       | 49981            |                |         |
| experimental  | vpn          | remna (node) - secondary port (default: VLESS+XTLS-Reality on gRPC)       | 49982            |                |         |
| experimental  | vpn          | remna (node) - secondary port (default: VLESS+XTLS-Reality on xHTTP)       | 49983            |                |         |
| experimental  | vpn          | remna (node) - secondary port (default: ShadowSocks-2022)       | 49989            |                |         |
| stable        | vpn          | remna (server) - web       | 443            |                |         |
| stable        | matrix_server | synapse          | 443            | 8008           |         |
