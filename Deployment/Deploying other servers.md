## Deploying other servers

Register the optional `backup_restic_server` or `matrix_server` group with [Adding a server](Adding-a-server), then run the [base bootstrap](Run-VPS-prepare). Only Matrix needs the public Caddy steps below.

### Restic REST server (`backup_restic_server`)

A [restic REST server](https://github.com/restic/rest-server) to back up to, as an alternative or in addition to cloud storage.

Replace `hetzner-nl-1` in the examples with the inventory hostname of the server you are deploying.

```bash
ansible-playbook -i inventory/production.ini playbooks/backup/server/restic.yaml --limit=hetzner-nl-1
```

- Users come from `restic_server_users` in `host_vars/<server>/backup_restic_server/backup_restic_server.yaml` (user `vps` with a generated password). `data/.htpasswd` is rebuilt on every run.
- The server listens on `127.0.0.1:8010` (`restic_server_port`). It has no Caddy route. If backup clients are on other machines, provide an authenticated, encrypted route to that listener and verify it from the clients.
- Nodes don't use it automatically. Configure an Autorestic REST backend in `backup_restic_node_remotes_base`, point the intended backup locations at it, and provide the corresponding repository keys. Follow [Backups and scheduled jobs](Backups-and-scheduled-jobs) for the client setup and restore check.
- Prometheus has a "Restic REST server" job. Put the backup server's password into the analytics server's `analytics_server_prometheus.yaml`.

### Matrix Synapse (`matrix_server`)

Follow [Public Caddy on a new server](Adding-a-server#public-caddy-on-a-new-server) for a dedicated Matrix host. If DNS, Caddy and the firewall are already configured on the host, skip those plays.

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/reverse_proxy/caddy.yaml --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/networking/ufw_docker.yaml --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/messaging/server/matrix_synapse.yaml --limit=hetzner-nl-1
```

- Deploys Synapse and PostgreSQL 14. Synapse is served at `https://matrix.<base>/_matrix/*`, and `/.well-known/matrix/*` on `matrix_server_root_domain`.
- On the first run the role generates `homeserver.yaml`, with `server_name` = `matrix_server_root_domain`.
- Settings are in `host_vars/<server>/matrix_server/matrix_server.yaml`.
- The admin account (`matrix_server_id`) is **not** created automatically. Register it yourself, for example with `docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008`.

> [!CAUTION]
> `--tags recreate_config` deletes the Synapse `data` directory.
