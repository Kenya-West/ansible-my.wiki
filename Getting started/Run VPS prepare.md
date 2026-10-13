## Run VPS prepare

This page turns a freshly bought VPS into a hardened base host. Ansible creates your user, installs your SSH keys, disables password login, sets up Fail2Ban, updates and reboots the system, and installs the tool set, Docker and shell profiles. It applies the [`general_vps_prepare`](Group-description-General-VPS-Prepare) group, which every server and node is in.

> [!NOTE]
> Previous step: [Adding a server](Adding-a-server) or [Adding a node](Adding-a-node). Next step: [Deploying the Remnawave panel](Deploying-the-Remnawave-panel), [Deploying the analytics server](Deploying-the-analytics-server) or [Deploying a node](Deploying-a-node).

### Minimum on the host

You don't install anything on the host by hand. Make sure that:

- the host runs Ubuntu 24.04+ and has Python 3 (stock cloud images do);
- you can SSH in as `root` (or a `sudo` user) from the controller, with a password or with a key the provider installed;
- the hostname is in the inventory ([Adding a node](Adding-a-node) / [Adding a server](Adding-a-server));
- your real public key is in `ssh_keys.yaml` ([Initial configuration, step 3](Initial-configuration#step-3-manual-edits)).

Test the connection first (replace `hetzner-de-1` with your hostname):

```bash
ansible -i inventory/production.ini hetzner-de-1 -m ping -e ansible_user=root --ask-pass
```

Leave out `--ask-pass` if root already accepts your key.

> [!WARNING]
> Always pass `--limit=<hostname>`. `localhost` is in `general_vps_prepare`, so a run without a limit also hardens your controller.

### One shot

When root already accepts your SSH key, the profile playbook runs all three steps in one go, with a 30-second pause after the reboot:

```bash
ansible-playbook -i inventory/production.ini playbooks/profile/bootstrap.yaml \
  --limit=hetzner-de-1 -e ansible_user=root
```

`playbooks/profile/bootstrap_minimal.yaml` does the same without the PowerShell modules and profile, and waits 60 seconds after the reboot. Both end with `scenarios/backup_show_keys.yaml`, which prints the restic keys of a `backup_restic_node` host.

> [!CAUTION]
> Don't use the one-shot profile with `--ask-pass`. After the reboot root can no longer log in with a password, and the run stops halfway. Use the step-by-step way below in that case.

### Step by step (more control)

Use this when the provider gives you a root **password**, or when you want to run and check each part yourself. The first step runs as root, and the next two run as your new user with your key, after password login is disabled.

#### Step 1: Users, SSH keys, SSH hardening, Fail2Ban

```bash
ansible-playbook -i inventory/production.ini playbooks/scenarios/0_start_step1.yaml \
  --limit=hetzner-de-1 -e ansible_user=root --ask-pass
```

Enter the root password when prompted. `0_start_step1.yaml` imports:

| Playbook | What it does |
|----------|--------------|
| `bootstrap/users.yaml` | Creates the users in `users_to_set` (your standard user) with passwordless `sudo` |
| `bootstrap/keys.yaml` | Adds `authorized_keys` to each user |
| `bootstrap/ssh_ports.yaml` | Adds extra `Port` lines from `ssh_ports_to_add` (empty by default, so SSH stays on 22) and restarts SSH |
| `bootstrap/disable_password_auth.yaml` | `devsec.hardening.ssh_hardening`: key-only login, `AllowUsers` limited to your users and root. Aborts if your key is not on the host |
| `bootstrap/fail2ban.yaml` | `oefenweb.fail2ban` with the systemd backend |

Before you go on, check that key login works: `ssh <standard_user>@<ip>`.

#### Step 2: Mirrors, update, reboot

```bash
ansible-playbook -i inventory/production.ini playbooks/scenarios/0_start_step2.yaml --limit=hetzner-de-1
```

It sets regional APT mirrors (only on hosts whose country code is `ru`), upgrades all packages and reboots. Wait 10–30 seconds for the host to come back.

#### Step 3: Packages, Docker, shell

```bash
ansible-playbook -i inventory/production.ini playbooks/scenarios/0_start_step3.yaml --limit=hetzner-de-1
```

It installs the apt/snap packages, `eget` and about 55 binary tools, `deb-get` packages (PowerShell, zenith), Python tools with `uv`, Docker with metrics on `172.17.0.1:9323`, Oh My Posh, the bash and PowerShell profiles, and configuration for `micro`, `doas`, `broot` and `btop`. It also sets the hostname to the inventory name and configures journald, locale and logrotate for `~/logs`. The full list is in [Group description – General VPS Prepare](Group-description-General-VPS-Prepare).

This is the longest step. The controller downloads the binaries once, with your GitHub token, and syncs them to the host with rsync, so the controller needs Internet access. The step **fails if `github_api_token_eget` is empty**. Add the token ([Initial configuration](Initial-configuration#step-2-shared-secrets)) and run it again. Every playbook can safely run again.

### Optional: encrypted DNS

`playbooks/base/dns.yaml` is **not** part of the steps above. It replaces the system resolver with `dnscrypt-proxy` on `127.0.0.1:53` (upstreams Cloudflare, Google, Yandex, with plain-DNS fallbacks), and disables `systemd-resolved` and cloud-init DNS management. Run it separately if you want it:

```bash
ansible-playbook -i inventory/production.ini playbooks/base/dns.yaml --limit=hetzner-de-1
```

### Result

You can now log in as `<standard_user>` with your key. The host has Docker, the CLI tool set and a configured shell. Password login is disabled.

Next, depending on the host's groups:

- a `vpn_server_remnawave` server: [Deploying the Remnawave panel](Deploying-the-Remnawave-panel);
- an `analytics_server` server: [Deploying the analytics server](Deploying-the-analytics-server);
- a node: [Deploying a node](Deploying-a-node).
