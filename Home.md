Welcome to the **ansible-my** wiki.

[ansible-my](https://github.com/Kenya-West/ansible-my) provisions Ubuntu VPS and private hosts. Start with a hardened Docker host; add public Caddy, Remnawave, monitoring or backups where needed.

Ansible configures **the project itself** as well: interactive playbooks write the inventory, the secrets and each host's settings, so you don't edit hundreds of variables by hand.

### Terms

| Term | Meaning |
|------|---------|
| **Controller** | The machine you run Ansible on |
| **Server** | A central host in `vpn_server_remnawave`, `analytics_server`, `backup_restic_server` or `matrix_server` |
| **Node** | A public node (`vpn_caddy`), a private HTTP origin (`private_caddy`), or a host running monitoring or backups |
| **Group** | One capability; a host gets it by being in that inventory section ([Inventory and groups](Inventory-and-groups)) |
| **Host relation** | Which server a host belongs to ([Domains and host relations](Domains-and-host-relations)) |
| **VPN** | Used loosely for proxies too (VLESS/REALITY clients are usually called VPN clients) |

### User path

Start with [Requirements](Requirements), [Preparing Ansible environment](Preparing-Ansible-environment), and [Initial configuration](Initial-configuration) on the controller. Then choose the path for your host:

| Goal | What to run |
|------|-------------|
| **Bring up a public node quickly** | [Register it](Adding-a-node), check [the node prerequisites](Deploying-a-node#before-you-start), then run **`playbooks/profile/all_minimal.yaml`** as described in [Run VPS prepare](Run-VPS-prepare). If you need all the optional node services on day one, choose `all_full.yaml`. |
| **Prepare just the OS and Docker** | Register the host without optional services and run `bootstrap_minimal.yaml`. No panel or public domain is required for base setup. |
| **Set up central services** | [Add a server](Adding-a-server) and run `bootstrap_minimal.yaml`. Then deploy [Remnawave](Deploying-the-Remnawave-panel), [analytics](Deploying-the-analytics-server), or [other servers](Deploying-other-servers). A new fleet should set up its central services before deploying public nodes that depend on them. |
| **Set up a LAN host or NAT VPS** | [Deploy a private node](Deploying-a-private-node): register its actual SSH endpoint, run `bootstrap_minimal.yaml`, then `node_private.yaml`. |

After deployment, use [Deploying a node](Deploying-a-node#check-the-deployment) for public node verification and [Backups and scheduled jobs](Backups-and-scheduled-jobs) if you enabled backups.

### Reference

- [Inventory and groups](Inventory-and-groups): all groups, variable layers, hostnames
- [Domains and host relations](Domains-and-host-relations): how domains are derived and servers are found
- [Infrastructure providers and billing](Infrastructure-providers-and-billing): private provider/account data, billing policies, API sync and controller-only catalog regeneration
- [Playbooks](Playbooks): every playbook by directory
- [Paths](Paths): URLs served through Caddy
- [Ports](Ports): open ports and the firewall
- [Group description – General VPS Prepare](Group-description-General-VPS-Prepare) and [Group description – VPN (Caddy)](Group-description-VPN-Caddy)
- [Ansible-my dependencies up-to-date status](Ansible-my-dependencies-up-to-date-status)

### Operations and development

- [Maintenance](Maintenance): updates, tags, adding nodes, rotating secrets, removal, troubleshooting
- [Deploying other servers](Deploying-other-servers): Restic REST server, Matrix Synapse
- [Adding groups to project](Adding-groups-to-project): extending the project
