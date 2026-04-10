## VPN (Caddy) Group

Code name: `vpn_caddy`

**The Foundation of Your Infrastructure Automation**

The `VPN (Caddy)` group allows VPS to act as webserver, proxy and VPN.

> [!NOTE]
> This is a base group. Without it, you cannot run any other groups. It is required to run this group first after successful [initial configuration](Initial-configuration).

## What it does

The following playbooks and roles install the stuff sequentially:

### 1. Caddy (web)server

Sets up webserver that will act as frontline (without Remnawave node) or backline, using XRay core fallback mechanism.

### 2. FRP (Fast Reverse Proxy) server

Sets up a lightweight proxy server instance for public and internal services, with dashboard available.

### 3. Wireguard (wg-easy)

Sets up a simple VPN server powered by WireGuard, with dashboard available.

### 4. Remnawave node

Sets up XRay core managed by Remnawave panel. You need to configure the Remnawave panel separately. Disabled by default.

#### Configuration Templates and Files

The role deploys comprehensive configuration files for installed tools:

**Application Configurations:**
- **Caddy (web)server**: Frontline web solution for project on VPS;
- **FRP server**: Lightweight proxy server instance for public and internal services;
- **Wireguard (wg-easy)**: Simple VPN server powered by WireGuard;
- **Remnawave node**: XRay core managed by Remnawave panel.

**Template Assets:**
- Configuration templates located in `assets/hosts-list/common/vpn-caddy/`
- Customizable per-host configurations in `assets/hosts-list/<hostname>/vpn-caddy/`
- Git-ignored host-specific directories for sensitive configurations

## Basic Usage

### Inventory requirements

1. **Add your server to inventory** with the `vpn_caddy` group:
```ini
[vpn_caddy]
your-server-hostname ansible_host=YOUR_SERVER_IP
```

### Basic running example

```bash
ansible-playbook install_vpn_caddy.yaml
```

For detailed usage, please refer to the [Run VPS prepare](Run-VPS-prepare) wiki page.

## Group structure

### Shortcut/combined playbook list:

- **`install_vpn_caddy.yaml`** - All-in-one.

### Individual Playbook Functions

| Playbook | Function |
|----------|----------|
| `install_vpn_caddy_caddy.yaml` | Caddy (web)server |
| `install_vpn_caddy_frp.yaml` | FRP server |
| `install_vpn_caddy_remna.yaml` | Remnawave node |
| `install_vpn_caddy_wg.yaml` | wg-easy |
| `install_ufw.yaml` | Allow specific ports using UFW |

### Variables and files locations

#### Group variables

- **`group_vars/vpn_caddy`** - Group-specific user definitions;
- **`group_vars/all/z_common_hosts_secrets/vpn_caddy`** - Shared secrets and configurations for all hosts in the group, ignored by git for security;

#### Per-host variables

- **`host_vars/<hostname>/vpn_caddy`** - Host-specific variables and configurations, ignored by git for security;

#### Common assets 

- **`assets/hosts-list/common/vpn-caddy/`** - Common configuration templates for all hosts;

#### Per-host assets

- **`assets/hosts-list/<hostname>/vpn-caddy/`** - Host-specific configuration templates, ignored by git for security.

## Templates for initial configuration

- **`initial_configure_add_host_vpn_caddy.yaml`** - Deploys `vpn_caddy` group;
- **`initial_configure_add_host_remna_server_caddy.yaml`** - Deploys `vpn_remna_server_caddy` group.

Learn more about the templates in the [Initial configuration](Initial-configuration) wiki page.

## Requirements

### Software requirements

This group requires the following steps to be completed before running the playbooks:

1. **[Prepare Ansible environment](Preparing-Ansible-environment)** - Ensure your server is listed in the inventory file with the correct group;
2. **[Initial configuration](Initial-configuration)** - Run the initial configuration playbooks to set up the server for Ansible management.

### Hardware requirements

Refer to the [Requirements](Requirements) wiki page for detailed hardware requirements.

> [!NOTE]
> Despite the requirements page state for 2 GB of RAM and 20+ GB of storage, if you plan to only deploy this group, you can use a VPS with 1 GB of RAM and 10+ GB of storage. However, it is recommended to have at least 2 GB of RAM and 20+ GB of storage for future use because... who knows what you will need in the future? It is better to have more resources than needed, especially when the current prices are low.
