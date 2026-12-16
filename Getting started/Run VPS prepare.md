## Run VPS prepare

For a new **public node** whose service prerequisites are ready, use **`playbooks/profile/all_minimal.yaml`**. It prepares the OS and deploys the minimal node stack in one run. To prepare only the OS and Docker (for example, on a dedicated panel, analytics server, or private origin), use **`bootstrap_minimal.yaml`** instead. Register the host first: [public node](Adding-a-node), [server](Adding-a-server), or [private node](Deploying-a-private-node).

### Choose a profile

All files in this table are under `playbooks/profile/`. Imported plays still filter by group. The minimal profiles do **not** deploy FRP, wg-easy (WireGuard), Fail2Ban/Docker exporters, LogPorter, Vector, or backups. Joining `backup_restic_node` alone does not install or schedule a backup.

| Profile | Use it when | What it runs |
|---------|-------------|--------------|
| `all_minimal.yaml` | **Preferred for a fresh public node** | Minimal bootstrap, DNS, node_exporter and PushGateway setup, Caddy, Remnawave node, zapret, certcopy, cover, MicroWARP and UFW-Docker |
| `all_full.yaml` | Fresh public node that needs the full toolset and all selected node services | Full bootstrap and full node deployment; adds FRP, wg-easy, remaining exporters and log shipping, and the backup stack |
| `bootstrap_minimal.yaml` | Base host, central server, or first half of a split deployment | Users and keys, SSH hardening, Fail2Ban, IPv4 preference, regional APT setup, upgrade and conditional reboot; required APT/external-repo/PPA/binary selections, Docker and mirrors, hostname and locale |
| `bootstrap_full.yaml` | Same base setup, with the full operator toolset | Adds the optional package lists, deb-get and Python tools, Bash/PowerShell and CLI configuration, Docker prune timer and log/journal setup. Includes `clear_cache` (truncates `/var/log` files) and can display Restic keys |
| `bootstrap_essentials.yaml` | Add operator tools after a successful minimal bootstrap | Extra packages, binaries and configuration; no user handoff, OS upgrade/reboot or Docker install. Also includes `clear_cache` and backup key display |
| `node_minimal.yaml` / `node_full.yaml` | Deploy services to an already prepared public node | The corresponding node portion, without the SSH/OS bootstrap. See [Deploying a node](Deploying-a-node) |
| `node_essentials.yaml` | Add services omitted by `node_minimal.yaml` | Observability stack (including reruns of node_exporter and PushGateway), FRP, wg-easy and rclone → PostgreSQL → MongoDB → Autorestic for eligible hosts. It does not rerun DNS/Caddy or the firewall; review access before exposing new services |
| `node_private.yaml` | Deploy to a prepared LAN host or private HTTP origin | Private Caddy, optional lid-close policy, observability and backups. See [Deploying a private node](Deploying-a-private-node) |
| `local.yaml` | Deliberately manage the controller or a local workstation | Base packages and operator configuration, not private-node deployment. Review the package/config changes and target explicitly |

The old `profile/bootstrap.yaml` name was replaced by `bootstrap_full.yaml`. The `scenarios/0_start*.yaml` files remain for compatibility, but are not the recommended fresh-host workflow. In particular, the legacy first step does not switch users and test key login before hardening SSH.

### Before the first run

- Use a supported Ubuntu host with Python 3, reachable over SSH from the controller. Have console access in case the SSH listener or firewall changes.
- Set real `authorized_keys` and the controller's matching private key. Set `github_api_token_eget`: controller-side binary downloads require it even with the minimal package list. See [Initial configuration](Initial-configuration#step-3-manual-edits).
- If using an `all_*` profile, finish the [node prerequisites](Deploying-a-node#before-you-start) first. These profiles do not install the central panel, analytics stack or Restic server.
- Check the exact target and SSH endpoint. `localhost` is in several deployment groups; an unscoped play can change your controller. Review `--list-hosts` with the same `--limit` before applying to a new inventory.

### Bootstrap with the provider account, then switch to your key

Replace `hetzner-de-1` and `root` as appropriate. Use the provider password only if required:

```bash
ansible-playbook -i inventory/production.yml playbooks/profile/all_minimal.yaml \
  --limit=hetzner-de-1 -e bootstrap_user=root --ask-pass
```

For a provider-installed key, omit `--ask-pass`. If you already have key access as `standard_user`, omit both options. Use `bootstrap_minimal.yaml` in the same command for the base-only path.

If the provider account needs a password for `sudo`, use the [separate user and key setup plays](Deploying-a-private-node#2-bootstrap-over-ssh) first; the same SSH procedure works for a public host. Then run the selected profile as `standard_user`.

**Do not use `-e ansible_user=…` with `all_*` or `bootstrap_{minimal,full}`.** Extra variables would override the profile's switch to `standard_user`. The profile creates the account and installs the keys, drops the bootstrap connection, then pings the host as `standard_user` **before** changing SSH ports and disabling password authentication. If the key check fails, fix it before hardening. After a partial run that already disabled password login, reconnect with the standard user's key instead of trying the initial password again.

The upgrade may trigger a reboot. `reconnect_initial_delay`, `reconnect_sleep` and `reconnect_timeout` are configurable; `inventory/group_vars/general_vps_prepare/reconnect.yaml` currently sets 45, 10 and 180 seconds. Verify a fresh SSH session and `sudo -n id -u` (expect `0`) after preparation. The firewall in an `all_*` flow is also worth checking from a fresh session.

### Add what you need next

- Base-only server: deploy [Remnawave](Deploying-the-Remnawave-panel), [analytics](Deploying-the-analytics-server) or [another server service](Deploying-other-servers) separately.
- Base-only public node: start at [Deploying a node](Deploying-a-node); if the `all_*` profile already ran, skip the node profile and verify the deployment.
- Private node: finish with `node_private.yaml` as described in [Deploying a private node](Deploying-a-private-node).

### Optional: encrypted DNS

`playbooks/base/dns.yaml` is not part of these profiles. It switches resolution to local dnscrypt-proxy and changes systemd-resolved/cloud-init DNS handling. Test this separately with console access, especially on a private network with internal DNS requirements. See the [dns_stack role](https://github.com/Kenya-West/ansible-my/tree/master/roles/dns_stack).
