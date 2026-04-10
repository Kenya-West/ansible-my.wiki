## Preparing VPS

Set webserver, VPN and proxy support using `vpn_caddy` group, roles and playbooks.

### Group and roles information

> [!NOTE]
> This is a page only provides step-by-step guid about running playbooks to setup VPN. If you want to learn more about this group itself, go to [Group description - VPN (Caddy)](Group_description_-_VPN_(Caddy)) wiki page.

### Requirements

> [!NOTE]
> Be advised that server must meet requirements for this project. Check them [here](Requirements).

- The node host must be in `vpn_caddy` group and must be configured using [Run VPS prepare](Run_VPS_prepare) page.
- Then the node host must be configured using [Add host - VPN (caddy) node](Add-host-VPN-(caddy)-node) page.

### Step 0: What is server, what is node

VPN (Caddy) node can work in two modes: with Caddy as frontline proxy or Remnawave node (XRay) first, then Caddy.

Consider the following scheme:

Option 1:
```
Users -> Caddy <- VPS
```

Option 2:
```
Users -> Remnawave (XRay) -> Caddy <- VPS
```

The first option is simpler and does not require centralized Remnawave server and it is easier to use. This docs page will cover this case only.

### Step 1: Setup a VPN (caddy) node

Run the following command:

```bash
ansible-playbook -i ./inventory/production.ini ./install_vpn_caddy.yaml --limit=<YOUR_HOST_NAME>
```

Since VPN (Caddy) group uses/can use Remnawave node, you may need to configure centralized server.

### Step 2: Preparing Ansible Environment

Run the following command:

```bash
ansible-playbook -i ./inventory/production.ini ./0_start_step2.yaml --limit=<YOUR_HOST_NAME>
```

This will update the system and existing packages, then will reboot the machine. Wait some time, like 10-30 seconds, and then run the next command.

### Step 3: Finalizing the configuration

Run the following command:

```bash
ansible-playbook -i ./inventory/production.ini ./0_start_step3.yaml --limit=<YOUR_HOST_NAME>
```

This will finalize the configuration of your VPS, including setting up the environment variables, installing necessary software, and configuring the shell.

Since this repository is opinionated, it will install some software that you may not need. Explore the playbooks and roles to understand what is being installed and configured. You can modify the playbooks to suit your needs.