## Deploying other servers

Optional server groups: `backup_restic_server` and `matrix_server`. Add the server with [Adding a server](Adding-a-server), including the manual `vpn_caddy` step, and prepare it with [Run VPS prepare](Run-VPS-prepare) first.

### Restic REST server (`backup_restic_server`)

A [restic REST server](https://github.com/restic/rest-server) to back up to, as an alternative or in addition to cloud storage.

```bash
ansible-playbook -i inventory/production.ini playbooks/backup/server/restic.yaml --limit=<server>
```

- Users come from `restic_server_users` in `host_vars/<server>/backup_restic_server/backup_restic_server.yaml` (user `vps` with a generated password). `data/.htpasswd` is rebuilt on every run.
- The server listens on `127.0.0.1:8010` (`restic_server_port`) only. It has no Caddy route, so expose it yourself, for example through an FRP tunnel.
- Nodes don't use it automatically. Backups go to the rclone remotes in `backup_restic_node_remotes_base`. To use this server, add a `rest:` remote there by hand.
- Prometheus has a "Restic REST server" job. Put the backup server's password into the analytics server's `analytics_server_prometheus.yaml`.

### Matrix Synapse (`matrix_server`)

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml               --limit=<server>
ansible-playbook -i inventory/production.ini playbooks/messaging/server/matrix_synapse.yaml   --limit=<server>
```

- Deploys Synapse and PostgreSQL 14. Synapse is served at `https://matrix.<base>/_matrix/*`, and `/.well-known/matrix/*` on `matrix_server_root_domain`.
- On the first run the role generates `homeserver.yaml`, with `server_name` = `matrix_server_root_domain`.
- Settings are in `host_vars/<server>/matrix_server/matrix_server.yaml`.
- The admin account (`matrix_server_id`) is **not** created automatically. Register it yourself, for example with `docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008`.

> [!CAUTION]
> `--tags recreate_config` deletes the Synapse `data` directory.
