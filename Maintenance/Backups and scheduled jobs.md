## Backups and scheduled jobs

Use this runbook for new backup nodes, existing cron-based deployments, and restore checks. Backups are **not** installed by `all_minimal.yaml` or `node_minimal.yaml` even if the host has joined `backup_restic_node`.

### New backup node

1. Configure backup locations, encrypted rclone config and remotes on the controller ([Initial configuration](Initial-configuration#backup-remotes-only-if-you-will-use-backup_restic_node)). Add the host to `backup_restic_node` and provide a per-remote repository password in its host variables. The node wizard generates these for configured remotes. Store them offline with the inventory; the remote data alone cannot be restored without the key.
2. For database hosts, deploy the services or publish their backup declarations first. A declaration identifies an actual database target, not just the presence of a container or an exporter. The `postgres.yaml` and `mongodb.yaml` backup plays reconcile declarations already published on that host.
3. Run `all_full.yaml` for a fresh public host, `node_full.yaml` after bootstrap, or just the backup bundle below on an already prepared host. Private nodes can run it via `node_private.yaml`. The bundle's order is rclone, PostgreSQL, MongoDB, then Autorestic.

```bash
ansible-playbook -i inventory/production.yml playbooks/scenarios/install_backup_on_node.yaml --limit=hetzner-de-1
```

If remote storage is the project's [Restic REST server](Deploying-other-servers), bring it up and test access before turning on client backups. Do not share a repository password in logs or tickets. `scenarios/backup_show_keys.yaml` is specifically for displaying keys to an authorized operator.

### PostgreSQL and MongoDB: add targets and verify the output

- **PostgreSQL**: compatible application playbooks (panel, applicable bots, infra-billing and Matrix) can publish without redeploying the application: run the relevant playbook first with `--tags declare_backups --check`, then apply the same scoped command without `--check`. Repeat for each installed producer on the host. Run `playbooks/backup/node/postgres.yaml` to reconcile all published targets. By default the Docker user's registry is `~/.config/ansible-backup/postgres.d`; dumps go under `/etc/postgres/db_backup`. Check the [PostgreSQL role](https://github.com/Kenya-West/ansible-my/tree/master/roles/install_backup_node_postgres) for Docker socket/context and unavailable-container policy.
- **MongoDB**: publish a local Compose or remote target with `kwtoolset/declare_mongodb_backup`. For an existing explicit `mongotools_mongodb_endpoints` list, run `playbooks/backup/node/mongodb.yaml --check` and review the migration before applying. It creates a separate legacy producer with output at `/etc/mongodb/db_backup/legacy/<out_file>` and leaves old dumps alone; explicit `[]` retires that producer's schedules. The MongoDB monitoring exporter does **not** declare a backup. See the [MongoDB role](https://github.com/Kenya-West/ansible-my/tree/master/roles/install_backup_node_mongodb) for remote credentials and restore examples.
- **Existing hosts:** check that Autorestic locations include both database output roots you use. Standard new-host backup vars include these locations; a home-only backup will not capture `/etc` dumps. Reconcile Autorestic when adding a location. Allow time for the dump to complete before inspecting the corresponding snapshot.

These database timers run in **user scope**, generally as the Docker/backup user; connect as that account when checking status. Deployment may enable a persistent timer without explicitly starting a dump, and a skipped run is not a new archive. Check timestamps and journals, not just service exit status.

```bash
systemctl --user list-timers 'ansible-postgres-backup-*' 'ansible-mongodb-backup-*'
systemctl --user start ansible-postgres-backup-remnawave-panel-db.service  # example published target
journalctl --user -u ansible-postgres-backup-remnawave-panel-db.service
sudo systemctl list-timers 'autorestic-*'
sudo journalctl -u autorestic-backup.service
```

### Migrate older schedules

`playbooks/ansible/migrations/node/backup_restic_node/20261101_migrate_cron_to_systemd.yaml` imports **Git sync, Autorestic, MicroWARP and certcopy**, in that order. Use `--limit=<host>` and inspect `--list-hosts` first. This runs the component playbooks, not just a cron deletion; use the individual playbooks if only one component should change, especially on a private origin. It does **not** migrate PostgreSQL or MongoDB declarations. Those roles migrate qualifying legacy cron entries as their producers are enrolled, so another producer's legacy backups can keep running until it is migrated.

| Job | Scope and default units | Notes |
|-----|-------------------------|-------|
| Autorestic | root: `autorestic-backup.timer`, `autorestic-forget.timer` | Backup tick every half hour with up to five minutes' jitter, forget at 00:16 host time. Autorestic's `cron:` fields and `autorestic --ci cron` are still its *internal* due-location selector; do not remove them |
| PostgreSQL / MongoDB | user: `ansible-postgres-backup-*`, `ansible-mongodb-backup-*` | Per-target journals and archives; verify every deployed producer got a timer |
| Git sync | user: `git-sync-*` | `backup/node/git_sync.yaml`; use `--tags update_systemd_timer` for scheduling changes |
| Certificate copy | user: `certcopy.timer` | `reverse_proxy/certcopy.yaml`; the copied private keys in `/etc/ssl/shared` are `0644` by default. Review local access and nginx/other consumers before changing permissions |
| MicroWARP rotation | user: `microwarp-rotate.timer` | `vpn/warp.yaml` or `proxy/microwarp.yaml`; `--tags update_systemd_timer` changes scheduling |
| Docker prune (optional) | root: `docker-prune.timer` | `base/docker_prune_timer.yaml`; enabled by the full base profile, weekly by default, volumes excluded |

Check new timers, then verify only the intended old cron entries disappeared. Persistent timers may catch up after downtime. For settings and removal details, see the corresponding [role READMEs](https://github.com/Kenya-West/ansible-my/tree/master/roles).

### Verify a restore before relying on backups

Run the role's helpers on the backup node. For example, to restore one file from the `home_user` location to a new directory (replace `alice` and the file path):

```bash
cd /home/alice/backup-restic-node/autorestic/scripts
sudo ./list.sh
restore_dir=$(sudo mktemp -d /var/tmp/autorestic-restore.XXXXXX)
sudo ./restore-specific.sh --location home_user --tag latest \
  --include /home/alice/report.txt --to "$restore_dir"
sudo find "$restore_dir" -type f
```

Check the restored contents and test database import against a disposable instance of the appropriate version. A fresh local dump, a successful push to remote storage and a working restore are three separate checks. For Remnawave, the [controller backup](Deploying-the-Remnawave-panel#backups-of-the-panel) is an additional copy, not a replacement for scheduled storage.
