Welcome to the **ansible-my** wiki.

[ansible-my](https://github.com/Kenya-West/ansible-my) is an opinionated Ansible project for a fleet of VPS. Each host is a self-sufficient, hardened Docker platform with Caddy in front. Optional groups add VPN/proxy (Remnawave, FRP, WireGuard), monitoring and backups. A few central servers run the Remnawave panel and the analytics stack.

Ansible configures **the project itself** as well: interactive playbooks write the inventory, the secrets and each host's settings, so you don't edit hundreds of variables by hand.

### Terms

| Term | Meaning |
|------|---------|
| **Controller** | The machine you run Ansible on |
| **Server** | A central host in `vpn_server_remnawave`, `analytics_server`, `backup_restic_server` or `matrix_server` |
| **Node** | A host serving users: `vpn_caddy`, `analytics_node`, `backup_restic_node` |
| **Group** | One capability; a host gets it by being in that inventory section ([Inventory and groups](Inventory-and-groups)) |
| **Host relation** | Which server a host belongs to ([Domains and host relations](Domains-and-host-relations)) |
| **VPN** | Used loosely for proxies too (VLESS/REALITY clients are usually called VPN clients) |

### User path

Follow the pages in this order. Each one links to the next.

```mermaid
flowchart TD
    R[Requirements] --> E[Preparing Ansible environment<br/><i>controller, once</i>]
    E --> I[Initial configuration<br/><i>controller, once</i>]
    I --> S[Adding a server<br/><i>controller</i>]
    S --> N[Adding a node<br/><i>controller, per node</i>]
    N --> P[Run VPS prepare<br/><i>every host</i>]
    P --> RW[Deploying the Remnawave panel<br/><i>server</i>]
    P --> AN[Deploying the analytics server<br/><i>server</i>]
    RW --> D[Deploying a node<br/><i>per node</i>]
    AN --> D
    D --> G[Generate panel setup<br/><i>server, after each new node</i>]
```

| # | Page | Where | What you do |
|---|------|-------|-------------|
| 1 | [Requirements](Requirements) | — | Machines, domains, tokens |
| 2 | [Preparing Ansible environment](Preparing-Ansible-environment) | controller | Install Ansible, clone, install Galaxy dependencies |
| 3 | [Initial configuration](Initial-configuration) | controller | Inventory, standard user, shared secrets, SSH keys |
| 4 | [Adding a server](Adding-a-server) | controller | Register the panel/analytics server and its secrets |
| 5 | [Adding a node](Adding-a-node) | controller | Register each node |
| 6 | [Run VPS prepare](Run-VPS-prepare) | every host | Users, SSH hardening, packages, Docker |
| 7 | [Deploying the Remnawave panel](Deploying-the-Remnawave-panel) | server | Caddy, panel, tokens |
| 8 | [Deploying the analytics server](Deploying-the-analytics-server) | server | Prometheus, Grafana, ... |
| 9 | [Deploying a node](Deploying-a-node) | node | DNS, firewall, Caddy, VPN, exporters, backups |
| 10 | [Deploying the Remnawave panel, step 4](Deploying-the-Remnawave-panel#step-4-generate-nodes-hosts-and-profiles) | server | Generate nodes, hosts and profiles in the panel |

> [!TIP]
> **Just trying it out?** Do steps 1–3, add one host with no optional groups (step 5, type a single comma at the groups prompt) and run step 6. You get a hardened host with Docker and the full tool set, and no server or domain is needed.

### Minimum setup

| Where | What you do by hand | What Ansible does |
|-------|---------------------|-------------------|
| **Controller** | Install `git`, `pipx`, `sshpass`, `rsync`, Ansible (core ≥ 2.19) with `passlib` and `bcrypt`; clone; `ansible-galaxy install`; paste your public SSH key into `ssh_keys.yaml`; fill in the placeholders it lists | Writes the inventory, users, every generated password, host and server `host_vars` |
| **Any host** | Buy it with Ubuntu 24.04+, a static IPv4 and root SSH access | Everything else ([Run VPS prepare](Run-VPS-prepare)) |
| **Server** | Add it to `[vpn_caddy]` with `caddy_occupy_HTTPS: true`; create the admin, API key, API token, node secret key and REALITY keys in the panel and copy them into `host_vars` | Caddy, panel, analytics stack, panel objects generated from the inventory |
| **Node** | Nothing beyond the prompts of [Adding a node](Adding-a-node) | DNS records, firewall, Caddy, Remnawave node, exporters, backups |

### Reference

- [Inventory and groups](Inventory-and-groups): all groups, variable layers, hostnames
- [Domains and host relations](Domains-and-host-relations): how domains are derived and servers are found
- [Playbooks](Playbooks): every playbook by directory
- [Paths](Paths): URLs served through Caddy
- [Ports](Ports): open ports and the firewall
- [Group description – General VPS Prepare](Group-description-General-VPS-Prepare) and [Group description – VPN (Caddy)](Group-description-VPN-Caddy)
- [Ansible-my dependencies up-to-date status](Ansible-my-dependencies-up-to-date-status)

### Operations and development

- [Maintenance](Maintenance): updates, tags, adding nodes, rotating secrets, removal, troubleshooting
- [Deploying other servers](Deploying-other-servers): Restic REST server, Matrix Synapse
- [Adding groups to project](Adding-groups-to-project): extending the project
