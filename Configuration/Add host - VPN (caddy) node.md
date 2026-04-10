## Adding hosts to Ansible Inventory - VPN (Caddy) node

### Prerequisites

- You must add at least one host by [this playbook](Add-host).

### Running playbook

Launch shell in the root of the cloned repository. Then, you need to run:

```bash
ansible-playbook -i ./inventory/production.ini ./initial_configure_add_host_vpn_caddy.yaml
```

This will prompt you to enter the following variables:
- **`hostname`**: The name of the host you want to add to the Ansible inventory. This should be a unique name that identifies the host. The value is necessary.

It will add necessary variables to the Ansible inventory file, making your hostname available for Ansible playbooks in `vpn-caddy` group.

You're good to go! You can now [run VPN (caddy) node](Run-VPN-(caddy)-node) playbooks for the newly configured host.