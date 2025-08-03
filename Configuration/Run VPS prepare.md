## Preparing VPS

Imagine you have just bought a VPS and want to set it up for your needs. This section will guide you through the initial configuration of your VPS, including setting up some security features (like SSH keys authentication), installing necessary software, configuring shell and environment variables.

### Group and roles information

> [!NOTE]
> This is a page only about running playbooks to configure VPS. If you want to learn more about this group, go to [Group description - General VPS Prepare](Group_description_-_General_VPS_Prepare) wiki page.

### Requirements

> [!NOTE]
> Be advised that server must meet requirements for this project. Check them [here](Requirements).

- An SSH access to the server from public Internet. Check the hosting provider documentation on how to access your server via SSH, configure the firewall if needed;
- Root user or user with `sudo` privileges is enabled (99.9% is `root`);
- The password authentication is required to be enabled for the first time configuration, and you know the password. After that, this project will disable password auth.

### Step 1: Creating users, adding SSH keys, setuping Fail2Ban

Run the following command:

```bash
ansible-playbook -i ./inventory/production.ini ./0_start_step1.yaml --limit=<YOUR_HOST_NAME> -e ansible_user=root --ask-pass
```

\- and enter the password for the `root` user when prompted.

This will create a new user, add your SSH public keys to the `authorized_keys` file, and set up Fail2Ban for basic security.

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