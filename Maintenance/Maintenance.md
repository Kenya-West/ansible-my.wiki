## Maintenance

Day-two operations: updating, adding hosts, rotating secrets, removing services and troubleshooting.

### Updating the project

```bash
git fetch origin
git rebase origin/master                         # or merge, on your own branch
ansible-galaxy install -r roles/requirements.yaml --force
```

Your inventory (`production.ini`, `host_vars/`, `z_common_hosts_secrets/`) is git-ignored, so pulls never touch it. Tracked files you edited, such as `group_vars/general_vps_prepare/users.yaml` or the package lists, may conflict.

### Updating services: tags

Service roles are tagged so that you can update one aspect without a full redeploy:

| Tag | Effect |
|-----|--------|
| `update_image_soft` | Pull new images and `docker compose up` (recreates only changed containers) |
| `update_image_hard` | Pull, `compose down`, `compose up` |
| `update_config_soft` | Re-render the config files and restart the containers |
| `update_config_hard` | Re-render the config files, `compose down`, `compose up` |

```bash
# New Caddy image on one node
ansible-playbook -i inventory/production.ini playbooks/reverse_proxy/caddy.yaml --limit=hetzner-de-1 --tags update_image_soft

# Changed Remnawave node settings on all nodes, one by one
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/node/remna.yaml --limit=vpn_caddy --tags update_config_hard --forks 1
```

Other tags: `update_targets` (Prometheus targets), `update_executable` (tblocker binary), `backup_controller` (panel DB dump before update), `recreate_config` (Synapse, destructive).

### System maintenance

| Playbook | What it does |
|----------|--------------|
| `maintenance/update.yaml` | `apt update && apt upgrade` |
| `maintenance/reboot.yaml` | Reboots only if `/var/run/reboot-required` exists |
| `maintenance/docker_prune.yaml` | **Removes all unused** containers, images, networks, volumes and build cache (`vpn_caddy`) |
| `maintenance/update_ufw_docker.yaml` | Updates the ufw-docker-automated binary and restarts it |
| `maintenance/copy_binaries_to_hosts.yaml` | Re-downloads the binary tools on the controller and syncs them to the hosts |
| `maintenance/set_registries_mirrors_regional.yaml` | Re-applies APT, pip/uv and Docker mirrors |
| `maintenance/update_linuxcore_ubuntu2204.yaml` | Kernel 6.x on Ubuntu 22.04 hosts only |

```bash
ansible-playbook -i inventory/production.ini playbooks/maintenance/update.yaml --limit=hetzner-de-1
ansible-playbook -i inventory/production.ini playbooks/maintenance/reboot.yaml --limit=hetzner-de-1
```

### Adding another node

1. [Adding a node](Adding-a-node) on the controller.
2. [Run VPS prepare](Run-VPS-prepare) on the host.
3. [Deploying a node](Deploying-a-node).
4. On the panel: `remnawave_generate_all.yaml` ([step 4](Deploying-the-Remnawave-panel#step-4-generate-nodes-hosts-and-profiles)), then enable the node.
5. On the analytics server: `prometheus.yaml --tags update_targets`.

### Regenerating the secrets of one group

Running `initial_configure_step2.yaml` again rotates **every** shared credential. To write, or complete, the secrets of one group only:

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/initial_configure_group.yaml
```

It asks for the group and whether to **keep existing values** (default: yes). Only fields that templates added since the last run get new values. Changed files keep a `.bak` copy next to them. After a real rotation, redeploy that group's services on every host with `--tags update_config_hard`.

### Removing services

| Playbook | Removes |
|----------|---------|
| `anti_censorship/node/remove_vpn.yaml` | All `vpn_caddy` projects and their UFW ports |
| `anti_censorship/node/remove_tblocker.yaml` | tblocker |
| `reverse_proxy/remove.yaml` | `web-features-caddy` projects, certcopy cron |
| `observability/node/remove.yaml` | All `analytics_node` projects, stops node_exporter. **Targets `hosts: all`: always use `--limit`** |
| `backup/node/remove_restic.yaml` | Autorestic project and crons |
| `backup/node/remove_git_sync.yaml` | git_sync |
| `anti_censorship/server/remove_remnawave.yaml` | Panel with **its volumes** (database), subscription page, bots |
| `dns/delete_record_host.yaml` | The host's managed DNS records |
| `base/remove_user.yaml` | Prompts for a user, stops its compose projects and deletes it with its home. **`hosts: all`: always use `--limit`** |

To retire a host completely:

1. Run `dns/delete_record_host.yaml` for it.
2. Remove it from every section of `production.ini`.
3. Move `host_vars/<host>/` to an archive. Keep `backup_restic_node.yaml` if you still need its backups.
4. Run `remnawave_generate_all.yaml` on the panel (its node and hosts get disabled) and `prometheus.yaml --tags update_targets`.

### Backing up the inventory

Your inventory is the only copy of every password, restic key and token. Back up at least:

```
inventory/production.ini
inventory/group_vars/all/z_common_hosts_secrets/
inventory/host_vars/
assets/hosts-list/<hostname>/      # if you use per-host overrides
```

For example: `tar czf - inventory/production.ini inventory/host_vars inventory/group_vars/all/z_common_hosts_secrets | gpg -c > ~/ansible-my-inventory-$(date +%F).tgz.gpg`.

### Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| A playbook also changes the controller | Run with `--limit=<host>`; `localhost` is in most groups |
| `No SSH keys found ... Aborting to prevent lockout` | `ssh_keys.yaml` still has the placeholder key ([Initial configuration](Initial-configuration#ssh-public-keys-required)) |
| Step 3 fails at "Ensure that EGET_GITHUB_TOKEN is set" | Set `github_api_token_eget` in `z_common_hosts_secrets/1_general_vps_prepare/api_tokens.yaml` |
| `No analytics_server resolved for <host>` | The node's `host_relations` don't lead to a host in `analytics_server` |
| Node domain generation fails / `domains_keys` undefined | No `vpn_server_remnawave` host in `host_relations`, or the panel's `1_domains.yaml` lacks `vpn_server_remnawave_node_base_domains` |
| `ufw-docker needs active UFW` | Run `networking/ufw.yaml` once first |
| Caddy has no certificate for the main domain | The A record is missing or not propagated; run `dns/set_record_host.yaml` and wait |
| `has no vpn_server_remnawave_inbounds_private_keys` | Create the REALITY keys file on the panel ([step 3](Deploying-the-Remnawave-panel#step-3-first-login-and-tokens)) |
| Cloudflare error 81053/81058 | A record with that name exists without the `managed-by=ansible` tag. Delete it or tag it in Cloudflare |
| wg-easy or FRP unreachable | Their ports have no `UFW_MANAGED` label ([Ports](Ports)) |

Every run is logged to `logs/ansible-log.log`. Add `-vv` for details.
