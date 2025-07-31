## First time configuration process

After you successfully cloned and installed the requirements for this project, it is time to configure it.

### Initial creds needed!

Before you start, you need to prepare some initial credentials. It depends on your needs you prepare remote servers for.

There is a list of what you need to prepare:
- Just general server prepare without webserver:
  - SSH key pair (public keys), for example, `~/.ssh/id_rsa.pub` or from `%USERPROFILE%\.ssh\id_rsa.pub` on Windows. You will copy each key as a separate line to the `ssh_keys.yaml` file, we will cover it later;
  - Username that will be created in the target servers;
  - [GitHub API key](https://github.com/settings/tokens) (with no special access right) to download binaries from GitHub releases without rate limits;
- VPS with webserver:
  - ➕ Everything from the previous list, and also:
  - Domain name with one subdomain per configured host. It will be used to access the webserver. For example, you can buy one on [Porkbun](https://porkbun.com) or [Namecheap](https://www.namecheap.com);
  - Email address that will be used for Let's Encrypt SSL certificate generation;
- VPN server:
  - ➕ Everything from the previous list, and also:
  - A subdomain for [Remnawave panel](https://remna.st/docs/install/remnawave-panel), like `panel.example.com`, which will be used to access the panel and manage nodes (servers);
  - At least 2 servers with public IP addresses;
  - Cloudflare DNS API key to manage DNS records for Let's Encrypt SSL certificate generation;
- Analytics and monitoring:
  - ➕ Everything from the previous list, and also:
  - Set of subdomains for analytics and monitoring services, like `analytics.example.com`, `monitoring.example.com`, etc. It is required to have separate subdomains for these services;
- Backup and storage (autorestic + rclone):
  - ➕ Everything from the previous list, and also:
  - Account credentials for cloud storage, like AWS S3, Google Cloud Storage, or any other provider you prefer.

### Creating the default user for hosts and Ansible

Launch shell in the root of the cloned repository. Then, you need to run:

```bash
ansible-playbook ./initial_configure_step1.yaml
```

During the first run, you will be prompted to enter some variables:

- **`standard_user`**: The user that will be used to connect to the target servers and is the default. Add there your desired username that , e.g. `kenyawest`. All roles and playbooks will store assets in this user's home directory.

### Populating secrets and variables, shared across all hosts

Most of the time variable set does not change much between hosts. But in this repository, they are many and more than 100 variables that need to be set. To make it easier, you can use the `initial_configure_step2.yaml` playbook:

```bash
ansible-playbook ./initial_configure_step2.yaml
```

This will prompt you to enter the following variables:
- **`emails`**: twice, for contacts and domain management. Your email address, which will be used for Let's Encrypt SSL certificate generation. The second time you can just press Enter to use the same email address;
    
    ℹ️ Even if you do not plan to use Let's Encrypt, it is still needed to set this variable (at least provide a fake or dummy email)

- **`acme_email`**: once, for Cloudlflare's DNS API. To use default email address, you can just press Enter;

- **`cloudflare_api_key`**: once, for Cloudflare's DNS API. Your [Cloudflare API key](https://dash.cloudflare.com/profile/api-tokens) is used to manage DNS records for Let's Encrypt SSL certificate generation;

- **`github_api_key`**: twice, for `eget` and `debget`. Your [GitHub API key](https://github.com/settings/tokens) is used to download binaries from GitHub releases without rate limits. The second time you can just press Enter to use the same key.

### Finalizing the configuration

If you think that we are done with setting up the initial configuration, you are wrong. There is still one more step to do: add SSH keys to the target servers. Go to `group_vars/all/z_common_hosts_secrets/1_general_vps_prepare/ssh_keys.yaml` and add your SSH public key to the `ssh_keys` list. It should look like this:

```yaml
---
authorized_keys:
  - ssh-rsa
    AAAAB3NzaC1fgffgfZL/yNTfggfgffgzZ2z
    YourName@YourHost
  - ssh-rsa
    AAAAB3NzaC1fgffgfZL/yNTfggfgffgzZ2z
    YourName@YourHost2
```

Now, are we ready to run playbooks for some servers? Not really? Ansible is designed to work with remote machines, so you need to add them to the Ansible inventory first.

Proceed to the [next section of the documentation](Add-host) to learn how to run playbooks for remote machines.