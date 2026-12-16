## Preparing Ansible environment

This page sets up the **controller**, the machine you run Ansible from. You do it once. Nothing here touches your servers yet.

> [!NOTE]
> Previous step: [Requirements](Requirements). Next step: [Initial configuration](Initial-configuration).

### 1. System packages

On Ubuntu/Debian (also inside WSL):

```bash
sudo apt update
sudo apt install -y git pipx sshpass rsync
pipx ensurepath
```

- `git` clones the repository and the Git-hosted Galaxy dependencies.
- `pipx` installs Ansible in its own virtual environment.
- `sshpass` is needed only for the first connection to a fresh host with a root password (`--ask-pass`).
- `rsync` pushes the binary tools from the controller to the hosts.

Open a new shell after `pipx ensurepath` so `~/.local/bin` is on your `PATH`.

### 2. Ansible

The setup roles use the `ansible-prompting-engine` role, which needs **ansible-core 2.19 or newer**. The setup templates hash passwords with bcrypt, so the controller also needs `passlib` and `bcrypt`:

```bash
pipx install --include-deps ansible
pipx inject ansible passlib bcrypt
ansible --version   # must show "core 2.19" or newer
```

Optional development tools:

```bash
pipx install ansible-dev-tools
pipx install ansible-lint
pipx inject --include-apps ansible-lint ansible
```

### 3. The repository

Clone the repository. Then create a branch of your own so that your changes to tracked files (for example `group_vars/general_vps_prepare/users.yaml`, which step 1 edits) stay separate from upstream:

```bash
git clone https://github.com/Kenya-West/ansible-my.git
cd ansible-my
git switch -c my-infra
```

Run every later command from the repository root, because `ansible.cfg` there sets the role paths, the action plugins and the log file (`logs/ansible-log.log`).

### 4. Galaxy roles and collections

```bash
ansible-galaxy install -r roles/requirements.yaml
```

The inventory lives in NetBox and is read by the `netbox.netbox` collection. Its modules need `pynetbox` 7.6 or newer for the Python that Ansible runs on; older versions cannot use NetBox v2 tokens (`nbt_...`):

```bash
pip install --user 'pynetbox>=7.6'      # add --break-system-packages on Debian/Ubuntu's system Python
```

This installs the external roles (`geerlingguy.docker`, `linux-system-roles.journald`, `oefenweb.fail2ban`, `0x0I.systemd`, `ansible-prompting-engine`) and collections (`community.general`, `ansible.posix`, `prometheus.prometheus`, `devsec.hardening`, `remnawave-ansible-collection`, `netbox.netbox`). Run it again with `--force` after pulling upstream changes.

### 5. SSH key

`ansible.cfg` points Ansible to `~/.ssh/id_rsa`. If you don't have that key yet, create it:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa
```

If you prefer another key (for example `ed25519`), change `private_key_file` in `ansible.cfg` or pass `--private-key` on each run. You will put the **public** half into the inventory during [Initial configuration](Initial-configuration).

### What `ansible.cfg` does

| Setting | Value | Meaning |
|---------|-------|---------|
| `host_key_checking` | `False` | New hosts are accepted without a `known_hosts` prompt. |
| `private_key_file` | `~/.ssh/id_rsa` | Default key for every host. |
| `log_path` | `logs/ansible-log.log` | Every run is logged here (git-ignored). |
| `roles_path` | `~/.ansible/roles:roles` | Galaxy roles plus the project roles. |
| `action_plugins` | `action_plugins` | Includes `template_tree`, used to template whole asset directories. |

`ansible.cfg` sets **no default inventory**. Pass `-i inventory/production.yml` to every command, with `NETBOX_TOKEN` exported. See [Inventory sources](Inventory-and-groups#inventory-sources); a static INI file works too.

Next: [Initial configuration](Initial-configuration).
