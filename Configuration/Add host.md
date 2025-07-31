## Adding hosts to Ansible Inventory

### Prerequisites

- If you plan to use VPS as website or VPN server, you need to set A record for the (sub)domain name you want to use. It should point to the public IP address of the server you want to add;
- The VPS must be accessible via SSH from the public Internet;
- White static IP address is required for the server you want to add. If you have a dynamic IP address, you can use a dynamic DNS service to update the DNS records automatically.

### Running playbook

Launch shell in the root of the cloned repository. Then, you need to run:

```bash
ansible-playbook ./initial_configure_add_host.yaml
```

This will prompt you to enter the following variables:
- **`host_name`**: The name of the host you want to add to the Ansible inventory. This should be a unique name that identifies the host. The value is necessary;
- **`host_ip`**: The public IP address of the host you want to add. This is the address that Ansible will use to connect to the host. The value is necessary;
- **`domain_website`**: The domain name of the host you want to add. This is used for Let's Encrypt SSL certificate generation and other purposes. You can skip this (for now) by pressing Enter;
- **`domain_website_dns_balancing`**: The DNS balancing method for the domain name. Enter domain name here.

Next, it will add necessary variables to the Ansible inventory file and create a new directory for the host in the `hosts` directory. This directory will contain all the necessary files and configurations for the host.

You're good to go! You can now [run playbooks](Run-VPS-prepare) for the newly added host.