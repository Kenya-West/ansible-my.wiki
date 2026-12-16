## Requirements

Read this page before you buy anything. It lists the machines, accounts and credentials that the rest of the [user path](Home#user-path) asks for.

### Machines

The project uses three kinds of machine:

| Machine | What it is | Required? |
|---------|------------|-----------|
| **Controller** | The computer you run Ansible on: your laptop, a WSL distribution, or a small management VM. Nothing is installed on it except Ansible and this repository. | Always |
| **Server** | A central host in one or more *server groups*: `vpn_server_remnawave` (the Remnawave panel), `analytics_server` (Prometheus, Grafana, VictoriaMetrics, ...), `backup_restic_server`, `matrix_server`. One server can be in several of these groups. | For any `vpn_caddy` node |
| **Node** | A host running workloads or supporting services, either a public IPv4 node or a [private HTTP origin](Deploying-a-private-node) such as a LAN host/NAT VPS. | Depends on the deployment |

A host with only the base setup (`general_vps_prepare`) needs no server. A **`vpn_caddy` node always needs both** an `analytics_server` and a `vpn_server_remnawave` panel in the inventory:

- the Caddy role asserts that an analytics server is resolved for the node, and reads Caddy's metrics credentials from it;
- the node's domain names are built from the base domains of its panel.

For a [private node](Deploying-a-private-node), Caddy still needs an analytics server **in the inventory** for its credentials, but no panel or public domain is required. The controller needs an SSH route: direct LAN/private routing, a forwarded port, or a separately provisioned jump host.

The smallest full public setup is therefore **one server in both `analytics_server` and `vpn_server_remnawave`, plus one or more nodes**. See [Inventory and groups](Inventory-and-groups) for the group list.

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

For a **public** deployment, obtain a static public IPv4 address. For any host, arrange SSH access from the controller as `root` or an account with sudo. You need either a provider-installed key or the initial login password. The controller's standard-user key must work before the profile disables passwords. Keep out-of-band console access for bootstrapping and firewall changes.

The project disables SSH password authentication during [Run VPS prepare](Run-VPS-prepare). After that you log in with your SSH key only.

### Accounts and credentials

Collect these before you start [Initial configuration](Initial-configuration). Each row says which setup needs it.

| Item | Needed for | Notes |
|------|------------|-------|
| SSH key pair | Everything | `ansible.cfg` uses `~/.ssh/id_rsa` by default. Every public key you list goes to every host. |
| NetBox instance and API token | Everything (the inventory) | NetBox 4.5+ (self-hosted or NetBox Cloud) holds the hosts and their groups. Create a v2 token (`nbt_...`) with write access for the setup wizards; read access is enough to run playbooks. See [Inventory sources](Inventory-and-groups#inventory-sources). |
| Username for the hosts | Everything | Lowercase Linux username, for example `alice`. Ansible creates it on each host with passwordless `sudo` and connects as it. |
| E-mail address | Everything | Used for domain contacts and for Let's Encrypt (ACME). |
| GitHub API token | **Required** | A token without any scopes, from [github.com/settings/tokens](https://github.com/settings/tokens). [VPS bootstrap](Run-VPS-prepare) downloads the binary tools on the controller through `eget` and **fails if the token is empty**. The token also raises the GitHub API rate limit from 60 to 5000 requests per hour. |
| Domain name and DNS hosting | Public services | Cloudflare is supported for automatic record management and DNS-01. For other DNS providers, manage records yourself and choose a supported public ACME challenge; see [DNS records](Domains-and-host-relations#dns-records). |
| Cloudflare API token | Managed Cloudflare DNS / DNS-01 | Give the token access to the relevant zones and DNS records. |
| Remnawave base domains | VPN | A base domain for the panel and its services, plus a base domain for the node (Xray) domains. They can be the same. See [Domains and host relations](Domains-and-host-relations). |
| Telegram bot token | Optional, analytics | For alert notifications through Telepush. |
| Cloud storage credentials | Optional, backup | Any storage `rclone` supports (S3, Backblaze B2, Google Drive, ...), or your own Restic REST server in `backup_restic_server`. |

> [!TIP]
> To try the project, start with one host and the base setup only ([Run VPS prepare](Run-VPS-prepare)): an SSH key, a username, an e-mail address and a GitHub token are enough. Add a domain, a server and the node groups later.

Next: [Preparing Ansible environment](Preparing-Ansible-environment).
