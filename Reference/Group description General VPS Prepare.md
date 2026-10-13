## General VPS Prepare group

Code name: `general_vps_prepare`

This is the base group. It turns a fresh, minimal VPS into a secure host with Docker and a full CLI/TUI tool set, which every other group builds on. Every server and node is in it: [Adding a node](Adding-a-node) and [Adding a server](Adding-a-server) add it automatically.

To run it, follow [Run VPS prepare](Run-VPS-prepare). This page describes **what** gets installed.

### Shortcut playbooks

| Playbook | Contents |
|----------|----------|
| `playbooks/scenarios/0_start_step1.yaml` | Users, SSH keys, SSH ports, SSH hardening, Fail2Ban |
| `playbooks/scenarios/0_start_step2.yaml` | APT mirrors, system update, reboot |
| `playbooks/scenarios/0_start_step3.yaml` | Packages, binaries, Docker, shell and tool configuration |
| `playbooks/profile/bootstrap.yaml` | Steps 1–3 in one run, plus `backup_show_keys` |
| `playbooks/profile/bootstrap_minimal.yaml` | Same, without PowerShell modules and profile |
| `playbooks/scenarios/0_start.yaml` | Update plus base setup in one run, without mirrors or reboot. Binaries are installed on each host instead of synced from the controller (for hosts already bootstrapped) |
| `playbooks/scenarios/0_start_local.yaml` | Keys, SSH, update and base setup for a local machine |
| `playbooks/profile/local.yaml` | Base packages and configuration only, for a local machine |
| `playbooks/scenarios/install_mirrors_on_node.yaml` | APT, Python and Docker mirrors only |

### What it does

#### 1. Users and SSH

- `bootstrap/users.yaml`: creates the users in `users_to_set` (`inventory/group_vars/general_vps_prepare/users.yaml`). Users with `role: super` get `NOPASSWD` sudo. Passwords never expire.
- `bootstrap/keys.yaml`: installs `authorized_keys` (from `z_common_hosts_secrets/1_general_vps_prepare/ssh_keys.yaml`) for each user.
- `bootstrap/ssh_ports.yaml`: adds the `Port` lines from `ssh_ports_to_add` to `sshd_config` (empty by default).
- `bootstrap/disable_password_auth.yaml`: [`devsec.hardening.ssh_hardening`](https://github.com/dev-sec/ansible-collection-hardening). Key-only authentication, root login without password only, and `AllowUsers` set to your users, `ansible_user` and `root`. It aborts if `authorized_keys` is missing on the host.
- `bootstrap/fail2ban.yaml`: [`oefenweb.fail2ban`](https://github.com/Oefenweb/ansible-fail2ban) with the systemd backend.
- `bootstrap/secure.yaml` (`devsec.hardening.os_hardening`) exists but is **not** part of step 1 because it makes too many changes. Run it yourself if you want it.

#### 2. Updates and mirrors

- `base/deb_mirrors.yaml`: on hosts with `country_code` `ru`, switches Ubuntu to a `mirror+file:` list (mirror.truenetwork.ru, mirror.yandex.ru). On Debian it resets the official repositories.
- `maintenance/update.yaml` and `maintenance/reboot.yaml`.

`country_code` is the second part of the hostname (`hetzner-de-1` → `de`). It can be overridden in `host_vars`.

#### 3. apt and snap packages

From `inventory/group_vars/general_vps_prepare/packages.yaml`:

- **Base:** bash, curl, wget, unzip, ncdu, tree, gpg, gettext-base, snapd, locales, logrotate, rsync, openssh-server, bc, lsof, net-tools, acl, conntrack, parallel, nftables, ufw
- **Extra:** moreutils, neofetch, bat, fd-find, httpie, cron, hstr, duf, jq, whois, ripgrep, micro, sqlite3, nala, doas
- **For Ansible modules:** python3-debian, python3-docker, python3-passlib, python3-bcrypt
- **TermSCP build deps:** libdbus-1-dev, pkg-config, libsmbclient
- **Removed from apt:** fzf and btop, which come from eget and snap instead
- **snap:** btop, procs, trippy, dust; `astral-uv` (classic)

#### 4. Binary tools (eget)

The [inherelab/eget](https://github.com/inherelab/eget) fork is installed to `/usr/local/bin`, and `packages_binary_list` (`packages_binary.yaml`) is installed from GitHub releases:

| Category | Tools |
|----------|-------|
| Files and disk | eza, erdtree (`erd`), otree, broot, dua-cli, gomi, mcdu, cull |
| Git and Docker | fzf, lazydocker, lazygit, gitui, dcv, dtop |
| Data | yq, jl, jless, jnv, gron, xan |
| Network | xh, gping, doggo, pping, snitch, dnscrypt-proxy |
| Logs and text | lnav, lazyjournal, tailspin (`tspin`), riff, loggo, gonzo |
| Backup and transfer | termscp, rclone, autorestic |
| System | killport, systemctl-tui, systemd-manager-tui, isd, aptui, tufw, wait4x, zoxide, vet |
| Firewall and VPN helpers | ufw-docker, ufw-docker-automated (fork), xray-torrent-blocker (`tblocker`) |

`maintenance/copy_binaries_to_hosts.yaml` downloads the set once and syncs it to the hosts. That avoids hitting the GitHub rate limit from each host and helps hosts that can't reach GitHub reliably. Set `github_api_token_eget` to raise the limit.

#### 5. deb-get, uv and PowerShell

- [deb-get](https://github.com/wimpysworld/deb-get): `powershell`, `zenith`.
- `uv tool install`: `sot`, `gruyere`, `netshow`, `dtop`, `twg`. `base/python_mirrors.yaml` configures pip/uv mirrors for `ru` and `cn` hosts.
- PowerShell Gallery modules: PSReadline, PSScriptTools, posh-git, PSFzf.

#### 6. Docker

- `base/docker.yaml`: Docker CE through [`geerlingguy.docker`](https://github.com/geerlingguy/ansible-role-docker). The APT source is a regional mirror for `ru` and `cn`. Your user is added to the `docker` group. `metrics-addr` is set to `172.17.0.1:9323`, which `analytics_node` scrapes through Caddy.
- `base/docker_mirrors.yaml`: on `ru` hosts, adds registry mirrors and enables the containerd snapshotter.

#### 7. Shell and tools configuration

- [Oh My Posh](https://ohmyposh.dev): `tokyo` theme for bash, `1_shell` for PowerShell.
- `base/bash_default.yaml` and `base/bash.yaml`: a default `.bashrc` plus the project profile.
- `base/powershell_profile.yaml`: the PowerShell profile.
- `base/editor.yaml`: `micro` as the default editor. `base/micro.yaml`, `base/doas.yaml`, `base/broot.yaml` and `base/btop.yaml` deploy their configs.
- `base/hostname.yaml`: sets the system hostname to the inventory name, or to `general_vps_prepare_hostname` if set.

#### 8. System

- `base/journals.yaml`: persistent journald, 512 MB max, 2 files, per-user journals (`linux-system-roles.journald`).
- `base/locale.yaml`: `en_US.UTF-8`.
- `base/logs.yaml`: logrotate for `/home/<user>/logs/*/*.log` (daily, 7 kept, 10 MB, compressed).
- `base/clear_cache.yaml`: cleans the package caches.

#### Optional, not in the steps

- `base/dns.yaml`: dnscrypt-proxy as the local resolver (see [Run VPS prepare](Run-VPS-prepare#optional-encrypted-dns)).
- `base/packages_binary_manual.yaml`: installs the binary list directly on each host instead of syncing it from the controller.

### Files and variables

| Location | Content |
|----------|---------|
| `inventory/group_vars/general_vps_prepare/` | Tracked settings: packages, binaries, users, SSH ports, hardening, Docker, Oh My Posh, locale, journals |
| `inventory/group_vars/all/z_common_hosts_secrets/1_general_vps_prepare/` | `user.yaml`, `ssh_keys.yaml`, `api_tokens.yaml`, `docker.yaml` (git-ignored) |
| `inventory/host_vars/<hostname>/general_vps_prepare/` | Per-host overrides, for example `country.yaml` |
| `assets/hosts-list/common/general-machine-prepare/` | Config templates for bash, pwsh, doas, micro, broot, btop, eget, uv, logrotate |
| `assets/hosts-list/<hostname>/general-machine-prepare/` | Per-host template overrides (git-ignored) |

To change what is installed, edit the lists in `inventory/group_vars/general_vps_prepare/` on your branch.

### Hardware

1 GB of RAM and 10 GB of storage are enough for this group alone. See [Requirements](Requirements) for hosts that run more groups.
