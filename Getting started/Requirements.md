## Requirements

Read this page before you buy anything. It lists the machines, accounts and credentials that the rest of the [user path](Home#user-path) asks for.

### Machines

The project uses three kinds of machine:

| Machine | What it is | Required? |
|---------|------------|-----------|
| **Controller** | The computer you run Ansible on: your laptop, a WSL distribution, or a small management VM. Nothing is installed on it except Ansible and this repository. | Always |
| **Server** | A central host in one or more *server groups*: `vpn_server_remnawave` (the Remnawave panel), `analytics_server` (Prometheus, Grafana, VictoriaMetrics, ...), `backup_restic_server`, `matrix_server`. One server can be in several of these groups. | For any `vpn_caddy` node |
| **Node** | A host that serves users: web server, VPN/proxy, exporters, backup client. You can have as many as you want. | At least one |

A host with only the base setup (`general_vps_prepare`) needs no server. A **`vpn_caddy` node always needs both** an `analytics_server` and a `vpn_server_remnawave` panel in the inventory:

- the Caddy role asserts that an analytics server is resolved for the node, and reads Caddy's metrics credentials from it;
- the node's domain names are built from the base domains of its panel.

The smallest full setup is therefore **one server in both `analytics_server` and `vpn_server_remnawave`, plus one or more nodes**. See [Inventory and groups](Inventory-and-groups) for the group list.

#### Hardware

| Machine | CPU | RAM | Storage | Location |
|---------|-----|-----|---------|----------|
| Server (panel + analytics) | 1 core | 4+ GB | 30+ GB, SSD/NVMe preferred | Not in a country under heavy US sanctions (OFAC SDN list): proper work is not guaranteed in Russia, Belarus, Iran, North Korea, Syria, Cuba, Venezuela and similar. |
| Node (VPN, analytics, backup) | 1 core | 2+ GB | 20+ GB | Any |
| Node, base setup only | 1 core | 1 GB | 10+ GB | Any |

#### Operating system

- **Hosts (servers and nodes):** Ubuntu 24.04 or newer. Other Debian-based systems may work but are not tested.
- **Controller:** any Linux distribution, including WSL on Windows. See [Preparing Ansible environment](Preparing-Ansible-environment).

#### Access to a fresh host

The hosting provider must give you:

- a public, static IPv4 address;
- SSH access from the Internet as `root` (or a user with `sudo`);
- either the root password with password authentication enabled, or your SSH key already installed for root.

The project disables SSH password authentication during [Run VPS prepare](Run-VPS-prepare). After that you log in with your SSH key only.

### Accounts and credentials

Collect these before you start [Initial configuration](Initial-configuration). Each row says which setup needs it.

| Item | Needed for | Notes |
|------|------------|-------|
| SSH key pair | Everything | `ansible.cfg` uses `~/.ssh/id_rsa` by default. Every public key you list goes to every host. |
| Username for the hosts | Everything | Lowercase Linux username, for example `alice`. Ansible creates it on each host with passwordless `sudo` and connects as it. |
| E-mail address | Everything | Used for domain contacts and for Let's Encrypt (ACME). |
| GitHub API token | **Required** | A token without any scopes, from [github.com/settings/tokens](https://github.com/settings/tokens). Step 3 of [Run VPS prepare](Run-VPS-prepare) downloads the binary tools on the controller through `eget` and **fails if the token is empty**. The token also raises the GitHub API rate limit from 60 to 5000 requests per hour. |
| Domain name on Cloudflare | `vpn_caddy` nodes, all servers | The DNS playbooks create records through the Cloudflare API, and Caddy can get certificates through the DNS-01 challenge. You can use one base domain for everything or several. |
| Cloudflare API token | Same as above | A token with **Zone → DNS → Edit** permission on your zones, from [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens). |
| Remnawave base domains | VPN | A base domain for the panel and its services, plus a base domain for the node (Xray) domains. They can be the same. See [Domains and host relations](Domains-and-host-relations). |
| Telegram bot token | Optional, analytics | For alert notifications through Telepush. |
| Cloud storage credentials | Optional, backup | Any storage `rclone` supports (S3, Backblaze B2, Google Drive, ...), or your own Restic REST server in `backup_restic_server`. |

> [!TIP]
> To try the project, start with one host and the base setup only ([Run VPS prepare](Run-VPS-prepare)): an SSH key, a username, an e-mail address and a GitHub token are enough. Add a domain, a server and the node groups later.

Next: [Preparing Ansible environment](Preparing-Ansible-environment).
