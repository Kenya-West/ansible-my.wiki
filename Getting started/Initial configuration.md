## Initial configuration

This page configures **the project itself** on the controller: the NetBox inventory file, the user created on every host, and the secrets the nodes share. Ansible does all of it through interactive playbooks that run against `localhost`, so you don't have to write hundreds of variables by hand.

> [!NOTE]
> Previous step: [Preparing Ansible environment](Preparing-Ansible-environment). Next step: [Adding a server](Adding-a-server) or [Adding a node](Adding-a-node).

You do steps 1–3 **once** per project. Afterwards you only add hosts.

### How the prompts work

The setup playbooks ask questions through the [`ansible-prompting-engine`](https://github.com/kenya-west/ansible-prompting-engine) role:

- press **Enter** to accept the default shown;
- secret inputs (tokens) are hidden and never logged;
- a review screen at the end lets you change answers before anything is written;
- **Ctrl+C**, then **A**, aborts without writing.

Every questionnaire can also run unattended with `-e prompting_engine_interactive=false` and preset answers. Each role's README in `roles/setup/` shows the syntax.

### Where things are written

All generated files land in the `inventory/` directory, which git ignores except for the shared `group_vars`:

```
inventory/
├── production.yml                         # reads your hosts and their groups from NetBox (git-ignored)
├── group_vars/
│   ├── all/0_defaults/                    # tracked defaults (domains, regions, protocols, ...)
│   ├── all/z_common_hosts_secrets/        # secrets shared by all nodes (git-ignored)
│   └── <group>/                           # tracked per-group settings
└── host_vars/<hostname>/                  # per-host settings and server secrets (git-ignored)
```

> [!IMPORTANT]
> NetBox, `group_vars/all/z_common_hosts_secrets/` and `host_vars/<hostname>/` hold every credential of your infrastructure. They are git-ignored, so `git pull` never touches them, but they are also **not backed up by git**. Back them up yourself, for example in an encrypted archive or a private repository.

### Step 1: Inventory and standard user

The hosts and their groups live in [NetBox](https://netboxlabs.com/). You need a NetBox 4.5+ instance and an API token **with write access**: the setup playbooks create the NetBox records.

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/initial_configure_step1.yaml
```

It runs even if `inventory/production.yml` does not exist yet: Ansible warns that it cannot parse the inventory, and the playbook creates the file. The playbook:

1. Asks for the **NetBox URL** if `inventory/production.yml` is missing, and writes the file. The file name is the environment: this inventory reads the virtual machines tagged `env:production`. If `netbox_token` is not set yet, it also asks for the **NetBox API token** (hidden) and writes it to `inventory/group_vars/all/z_common_hosts_secrets/0_all/1_inventory.yaml`, where the inventory reads it.
2. Adds `localhost` to NetBox (cluster `Local`, `ansible_connection: local` and `ansible_become: false` in its config context) with `group:` tags for `general_vps_prepare`, `vpn_node`, `analytics_node`, `analytics_server`, `proxy_client`, `backup_restic_server` and `backup_restic_node`. Missing tags, roles, clusters and sites are created. The later setup playbooks need this, because they read those groups' variables on the controller.
3. Asks for the **standard username**. Ansible creates this user on every host, gives it passwordless `sudo` and connects as it. The playbook writes the name into `inventory/group_vars/general_vps_prepare/users.yaml`, keeping a backup of the old file.
4. Writes `inventory/group_vars/all/z_common_hosts_secrets/1_general_vps_prepare/user.yaml` with `standard_user` and a generated `root_password`, and `0_all/0_connection.yaml`, which uses that password as `ansible_become_pass`.

> [!WARNING]
> Because of step 2, `localhost` is a member of almost every group. **Always run deployment playbooks with `--limit=<hostname>`.** Without it, a playbook also runs against your controller.

### Step 2: Shared secrets

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/initial_configure_step2.yaml
```

It asks for:

| Prompt | Used for |
|--------|----------|
| Main e-mail address | Contacts (not used by roles yet) |
| E-mail address for the domains | Domain-related configs; defaults to the main address |
| GitHub API token for eget | Binary downloads on the controller. **Required for the download-based VPS bootstrap profiles**. See [Run VPS prepare](Run-VPS-prepare) |
| GitHub API token for deb-get | Same; Enter reuses the eget token |
| ACME e-mail address | Let's Encrypt account; defaults to the domains address |
| Cloudflare API token | DNS records and DNS-01 certificates (optional) |

Then it generates passwords for every node component (exporters, FRP, wg-easy, Docker autodiscovery basic auth, rclone, ...) and renders `inventory/group_vars/all/z_common_hosts_secrets/`:

```
z_common_hosts_secrets/
├── 0_all/                  3_emails.yaml, 4_emails_recalculated.yaml
├── 1_general_vps_prepare/  user.yaml, ssh_keys.yaml, api_tokens.yaml, docker.yaml
├── analytics_node/         exporter credentials
├── backup_restic_node/     backup_restic_node.yaml, rclone.yaml, backup_mongotools_node.yaml
├── proxy_client/           proxy_client.yaml
└── vpn_caddy/              vpn_caddy.yaml, vpn_frp.yaml, vpn_wg.yaml, vpn_zapret.yaml
```

Server secrets (panel, Prometheus, Grafana, ...) are **not** written here. They go into the server's own `host_vars/` when you [add a server](Adding-a-server), so that nodes never load them.

> [!CAUTION]
> Running step 2 again **regenerates every password**. If secret files already exist, the first question asks whether to replace them all; answer **no** to keep them. To add or refresh the secrets of one group without rotating the others, use `playbooks/ansible/initial_configure_group.yaml` (see [Maintenance](Maintenance#regenerating-the-secrets-of-one-group)).

### Step 3: Manual edits

Ansible cannot guess the following values. Edit the files by hand before you deploy anything:

#### SSH public keys (required)

`inventory/group_vars/all/z_common_hosts_secrets/1_general_vps_prepare/ssh_keys.yaml` contains a placeholder key. Replace it with your real public key(s), one list item per key:

```yaml
---
authorized_keys:
  - "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC... alice@laptop"
  - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... alice@desktop"
```

Ansible installs these keys for the standard user. The standalone SSH hardening play tries to install the configured keys if `~/.ssh/authorized_keys` is missing or shorter than 100 bytes, and aborts if the file is still missing or too short. This is not a login test: the current [bootstrap profiles](Run-VPS-prepare#bootstrap-with-the-provider-account-then-switch-to-your-key) test the standard-user connection before hardening.

#### Backup remotes (only if you will use `backup_restic_node`)

`inventory/group_vars/all/z_common_hosts_secrets/backup_restic_node/backup_restic_node.yaml` defines where nodes back up to. Replace the `your_location_name` placeholders with the names of your rclone remotes. Do this **before adding nodes**: [Adding a node](Adding-a-node) generates one restic repository password per remote listed in `backup_restic_node_remotes_base`.

```yaml
backup_restic_node_locations_base:
  home_user:
    from: "/home/{{ standard_user }}"
    to:
      - b2
    cron: "0 */2 * * *"
    options:
      tobereplacedwith: "complete_options"
  # ...
backup_restic_node_remotes_base:
  b2:
    type: rclone
    path: "b2:/my-bucket/{{ inventory_hostname }}/"
```

`backup_restic_node/rclone.yaml` carries your rclone configuration, encrypted with the generated `rclone_password`. On the controller (with `rclone` installed):

1. Run `rclone config`, create your remotes (named as in `backup_restic_node_remotes_base`), and choose **Set configuration password**, entering the value of `rclone_password`.
2. Copy everything after the line `RCLONE_ENCRYPT_V0:` in `~/.config/rclone/rclone.conf` into `rclone_encrypted_string`.
3. Set `rclone_password_obscured` to the output of `rclone obscure '<rclone_password>'`.
4. Add `rclone_password_base64` (no template creates it, but the restic helper scripts need it), set to the output of `printf '%s' '<rclone_password>' | base64 -w0`.

The backup playbooks are covered in [Backups and scheduled jobs](Backups-and-scheduled-jobs).

#### Proxy client (only if you will use `proxy_client`)

Set `proxy_client_frpc_client_auth_token` in `proxy_client/proxy_client.yaml`.

### Check

```bash
ansible-inventory -i inventory/production.yml --graph
```

You should see `localhost` in the groups listed in step 1 and no errors. See [Inventory sources](Inventory-and-groups#inventory-sources) for the NetBox tags.

Next:

- For `vpn_caddy` nodes, [add a server](Adding-a-server) **first**, in `analytics_server` and `vpn_server_remnawave`. Nodes take their domains and credentials from the server they relate to.
- For a private HTTP origin, go to [Deploying a private node](Deploying-a-private-node).
- For a host with only the base setup, go to [Adding a node](Adding-a-node), deselect all optional groups (type a single comma) and choose `bootstrap_minimal.yaml`.
