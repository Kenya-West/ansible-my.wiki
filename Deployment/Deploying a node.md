## Deploying a node

This page covers **public IPv4 nodes**. For a LAN host or private HTTP origin, see [Deploying a private node](Deploying-a-private-node). Replace `hetzner-de-1` in the commands with your inventory hostname.

### Before you start

- [Add the node](Adding-a-node) and review its group membership. Set the `analytics_server` relation for Caddy/exporter credentials and the `vpn_server_remnawave` relation for domains and the node key. They may resolve to one server or separate hosts; see [Domains and host relations](Domains-and-host-relations).
- For a Remnawave node, [install the panel](Deploying-the-Remnawave-panel) first. Verify the panel's `vpn_server_remnawave_node_secret_key` was written back to its inventory. For a standalone HTTPS server use the [server workflow](Adding-a-server#public-caddy-on-a-new-server) instead.
- With Cloudflare DNS management, set `cloudflare_api_token_dns` and make sure the API token covers every selected zone. With manual DNS, create the records before Caddy and verify the chosen ACME challenge can reach the host. DNS management and DNS-01 are separate settings. See [DNS records](Domains-and-host-relations#dns-records).
- Configure rclone and the repository keys before adding backups. Use the [backup runbook](Backups-and-scheduled-jobs) to enroll any databases; a group alone does not declare them.

Review the names first:

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/node/list_host_domains.yaml --limit=hetzner-de-1
```

### Choose the deployment path

**Fresh and ready:** [Run VPS prepare](Run-VPS-prepare#bootstrap-with-the-provider-account-then-switch-to-your-key) with `all_minimal.yaml`, the recommended combined profile. Choose `all_full.yaml` only when you want the full operator toolset and optional node services. If you already ran either combined profile, skip the node profile below.

**Already bootstrapped:** choose one of the following. Both begin with inventory-managed DNS and end with UFW-Docker. Plays for groups the host has not joined are skipped.

```bash
# Preferred: DNS, node_exporter, PushGateway support, Caddy, Remnawave node,
# zapret play, certificate copy, cover and MicroWARP, then UFW-Docker.
ansible-playbook -i inventory/production.ini playbooks/profile/node_minimal.yaml --limit=hetzner-de-1

# Adds the remaining exporters and Vector, FRP, wg-easy and the backup stack.
ansible-playbook -i inventory/production.ini playbooks/profile/node_full.yaml --limit=hetzner-de-1
```

**Add one capability later:** run `scenarios/install_analytics_on_node.yaml` for the complete exporter and log-shipping stack or `scenarios/install_backup_on_node.yaml` for backups. Use `profile/node_essentials.yaml` for both plus FRP and WireGuard, after minimal deployment. If you need just one role, use its [component playbook](Playbooks). Review exposed ports after changing services. `scenarios/install_vpn_caddy.yaml` remains a VPN component bundle, not a substitute for bootstrap or DNS.

### Check the deployment

1. From a fresh SSH connection, verify that you still have key and sudo access and that `docker ps` shows the expected services. Check the DNS records and visit `https://<node-main-domain>/` from the intended client network.
2. [Generate and verify panel objects](Deploying-the-Remnawave-panel#step-4-generate-nodes-hosts-and-profiles) **on the panel**, not with the node's limit. The tracked settings publish nodes and hosts enabled by default, so review the preview and decide when to publish.
3. If monitoring is enabled, run `playbooks/observability/server/prometheus.yaml --tags update_targets --limit=<analytics-server>`, then inspect `/targets`. Minimal deploys only node_exporter and PushGateway support; do not expect every full-profile scrape job to succeed. See [Deploying the analytics server](Deploying-the-analytics-server#how-nodes-are-scraped).
4. If backups are enabled, check the timer scope, journal and actual restore as described in [Backups and scheduled jobs](Backups-and-scheduled-jobs).

### Caddy, the cover and port ownership

On a Remnawave node, the node owns the public HTTPS port. The default Caddy deployment also runs an nginx cover; its status and certificate readiness are refreshed by `reverse_proxy/cover.yaml` after `certcopy.yaml`. If Caddy's certificates are not ready on the first run, verify DNS and ACME reachability and rerun the cover play once they are available. See the [Caddy role notes](https://github.com/Kenya-West/ansible-my/tree/master/roles/install_vpn_caddy_caddy) when upgrading an existing deployment. For a dedicated public web/server host, `caddy_occupy_HTTPS: true` makes Caddy own 443 and disables the node on that host. Do not use that switch on a combined panel/node that should still serve as a node.

UFW-Docker controls access to published Docker ports on `vpn_caddy` hosts. In particular, check FRP/WireGuard reachability explicitly when you opt into them; publishing a Docker port is not the same as allowing it. See [Ports](Ports).
