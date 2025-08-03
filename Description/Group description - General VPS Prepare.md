## General VPS Prepare Group

Code name: `general_vps_prepare`

**The Foundation of Your Infrastructure Automation**

The `General VPS Prepare` group is the cornerstone of the ansible-my infrastructure automation suite. It transforms a fresh, minimal VPS into a fully-equipped, secure, and production-ready server platform that serves as the foundation for all other specialized roles and services.

> [!NOTE]
> This is a base group. Without it, you cannot run any other groups. It is required to run this group first after successful [initial configuration](Initial-configuration).

## What it does

The following playbooks and roles install the stuff sequentially:

### 1. Users

- Based on `group_vars/all/z_common_hosts_secrets/1_general_vps_prepare/user.yaml` and `group_vars/general_vps_prepare/users.yaml`, it creates a set of users with predefined roles and permissions.

### 2. SSH Security

Done mostly using [dev-sec](https://github.com/dev-sec/ansible-collection-hardening) roles.

- Implements strict SSH security measures, including disabling password authentication, restricting root login, and configuring allowed users;
- Sets up SSH key-based authentication for secure access;
- Sets up Fail2Ban for intrusion prevention, monitoring SSH logs, and banning suspicious IPs.

### 3. Updates and Package Management

- Updates the system packages to the latest versions;
- Reboots the server if necessary to apply updates.

### 4. Package Installation - `apt`

**Base System Tools:**
- `bash`, `curl`, `wget`, `unzip` - Core utilities
- `ncdu`, `tree`, `lsof`, `net-tools` - System analysis tools
- `gpg`, `gettext-base`, `acl` - Security and permissions
- `rsync`, `bc`, `moreutils` - Data synchronization and utilities
- `locales`, `snapd`, `cron` - System services

**Python Dependencies for Ansible:**
- `python3-docker` - [Docker module support](https://docs.ansible.com/ansible/latest/collections/community/docker/)
- `python3-passlib` - [Password hashing](https://pypi.org/project/passlib/)
- `python3-bcrypt` - [Encryption support](https://pypi.org/project/bcrypt/)

**Modern System Utilities:**
- [`neofetch`](https://github.com/dylanaraps/neofetch) - System information display
- [`bat`](https://github.com/sharkdp/bat) - Enhanced `cat` with syntax highlighting
- [`fd-find`](https://github.com/sharkdp/fd) - Modern `find` replacement
- [`httpie`](https://github.com/httpie/httpie) - Human-friendly HTTP client
- [`hstr`](https://github.com/dvorka/hstr) - Bash history suggest box
- [`duf`](https://github.com/muesli/duf) - Modern `df` replacement
- [`jq`](https://github.com/jqlang/jq) - JSON processor
- [`ripgrep`](https://github.com/BurntSushi/ripgrep) - Fast text search
- [`micro`](https://github.com/zyedidia/micro) - Modern terminal text editor
- [`btop`](https://github.com/aristocratos/btop) - Resource monitor
- [`sqlite3`](https://www.sqlite.org/) - Database engine
- [`nala`](https://github.com/volitank/nala) - Enhanced APT frontend
- [`doas`](https://github.com/Duncaen/OpenDoas) - Lightweight sudo alternative

### 5. Package Installation - `snap`

- [`procs`](https://github.com/dalance/procs) - Modern `ps` replacement
- [`trippy`](https://github.com/fujiapple852/trippy) - Network diagnostic tool

### 6. Package Installation - `deb-get`

**Deb-get Integration:**
- [`deb-get`](https://github.com/wimpysworld/deb-get) - Automated .deb package installation
- GitHub API token integration for enhanced rate limits
- Additional packages installed via deb-get:
  - [`powershell`](https://github.com/PowerShell/PowerShell) - Cross-platform PowerShell
  - [`zenith`](https://github.com/bvaisvil/zenith) - System monitor with zoom capabilities

### 7. Package Installation - `eget`

The role uses [`eget`](https://github.com/zyedidia/eget) to install the latest versions of modern CLI tools directly from GitHub releases:

**NOTE:** The role includes [`debget`](https://github.com/wimpysworld/deb-get) installation as a prerequisite for deb-get functionality.

**File and Directory Management:**
- [`eza`](https://github.com/eza-community/eza) - Modern `ls` replacement with icons and git integration
- [`erdtree`](https://github.com/solidiquis/erdtree) - Multi-threaded file-tree visualizer
- [`otree`](https://github.com/fioncat/otree) - Command-line file tree display
- [`broot`](https://dystroy.org/broot/) - Interactive directory tree viewer
- [`dua-cli`](https://github.com/Byron/dua-cli) - Disk usage analyzer
- [`gomi`](https://github.com/babarot/gomi) - Safe rm with trash functionality

**Development and Git Tools:**
- [`fzf`](https://github.com/junegunn/fzf) - Fuzzy finder for command-line
- [`lazydocker`](https://github.com/jesseduffield/lazydocker) - Docker management TUI
- [`lazygit`](https://github.com/jesseduffield/lazygit) - Git management TUI
- [`gitui`](https://github.com/extrawurst/gitui) - Fast terminal UI for git

**Data Processing and Analysis:**
- [`yq`](https://github.com/mikefarah/yq) - YAML/JSON/XML processor
- [`jl`](https://github.com/koenbollen/jl) - JSON log viewer
- [`jless`](https://github.com/PaulJuliusMartinez/jless) - Command-line JSON viewer
- [`gron`](https://github.com/tomnomnom/gron) - JSON grep tool
- [`xan`](https://github.com/medialab/xan) - CSV/TSV data toolkit

**Network and System Utilities:**
- [`xh`](https://github.com/ducaale/xh) - HTTP client (HTTPie-like)
- [`gping`](https://github.com/orf/gping) - Ping with graph visualization
- [`doggo`](https://github.com/mr-karan/doggo) - DNS lookup tool
- [`pping`](https://github.com/wzv5/pping) - Pretty ping tool

**Log and Text Processing:**
- [`lnav`](https://github.com/tstack/lnav) - Log file navigator and analyzer
- [`lazyjournal`](https://github.com/Lifailon/lazyjournal) - Systemd journal viewer
- [`tailspin`](https://github.com/bensadeh/tailspin) - Log file highlighter
- [`riff`](https://github.com/walles/riff) - Diff tool with syntax highlighting
- [`loggo`](https://github.com/aurc/loggo) - Log aggregation tool

**File Transfer and Backup:**
- [`termscp`](https://github.com/veeso/termscp) - Terminal file transfer client
- [`rclone`](https://rclone.org/) - Cloud storage synchronization
- [`autorestic`](https://github.com/cupcakearmy/autorestic) - Backup automation wrapper for restic

**System Administration:**
- [`killport`](https://github.com/jkfran/killport) - Kill processes by port
- [`systemctl-tui`](https://github.com/rgwood/systemctl-tui) - Systemd service management TUI
- [`tufw`](https://github.com/peltho/tufw) - UFW firewall management TUI
- [`wait4x`](https://github.com/wait4x/wait4x) - Wait for various conditions
- [`zoxide`](https://github.com/ajeetdsouza/zoxide) - Smart cd command
- [`isd`](https://github.com/isd-project/isd) - System information tool

### 8. Shell and Terminal Enhancement

**Oh My Posh:**
- [`Oh My Posh`](https://github.com/JanDeDobbeleer/oh-my-posh) - Cross-platform prompt theme engine
- Default theme: `illusi0n` for bash, `jandedobbeleer` for PowerShell
- Custom bash profiles with enhanced functionality and modern features
- PowerShell profile configuration with advanced prompt customization

**PowerShell Integration:**
- It installs [`PowerShell`](https://github.com/PowerShell/PowerShell) - Cross-platform PowerShell
- PowerShell modules via PowerShell Gallery:
  - [`PSReadline`](https://github.com/PowerShell/PSReadLine) - Enhanced command-line editing
  - [`PSScriptTools`](https://github.com/jdhitsolutions/PSScriptTools) - PowerShell scripting utilities
  - [`posh-git`](https://github.com/dahlbyk/posh-git) - Git integration for PowerShell
  - [`PSFzf`](https://github.com/kelleyma49/PSFzf) - Fuzzy finder integration
- PowerShell profile setup with custom functions and aliases

### 9. 🐳 Docker Platform Setup

The role establishes a complete Docker platform:

**Docker Installation and Configuration:**
- Latest Docker Engine from official repositories
- Docker daemon configuration with metrics enabled
- User permissions for Docker operations
- Docker service optimization

**Docker Mirrors and Optimization:**
- Regional mirror configuration (especially for `RU` region)
- Registry mirrors: Timeweb Cloud, Mirror GCR, DaoCloud, 163.com
- Performance optimization settings
- Metrics endpoint exposure on `172.17.0.1:9323`

**Docker Features:**
- Containerd snapshotter enabled
- Metrics collection configured
- Service health monitoring
- Automatic service restart and verification

#### Intrusion Prevention

**Fail2ban Configuration:**
- [`oefenweb.fail2ban`](https://github.com/Oefenweb/ansible-fail2ban) role implementation
- Systemd backend integration
- Automated IP banning for suspicious activities
- Custom jail configurations
- Log monitoring and alerting

### 10. 🛠️ System Configuration and Optimization

#### Locale and Internationalization
- System locale configuration
- UTF-8 encoding setup

#### Logging and Journal Management
- Systemd journal configuration
- Log rotation policies
- Persistent logging setup
- Journal cleanup and optimization

#### Performance Optimization
- System cache management and cleanup

#### Default Editor Configuration
- `micro` text editor as system default

#### Configuration Templates and Files

The role deploys comprehensive configuration files for installed tools:

**Application Configurations:**
- **`micro` Editor**: Enhanced configuration with plugins and keybindings
- **`doas`**: Lightweight sudo alternative configuration for secure privilege escalation
- **`broot`**: Directory tree viewer configuration with custom shortcuts
- **`bash`**: Enhanced bash profile with modern aliases and functions
- **`powerShell`**: Custom PowerShell profile with module integration and prompt customization

**Template Assets:**
- Configuration templates located in `assets/hosts-list/common/general-machine-prepare/`
- Customizable per-host configurations in `assets/hosts-list/<hostname>/`
- Git-ignored host-specific directories for sensitive configurations

## Basic Usage

### Inventory requirements

1. **Add your server to inventory** with the `general_vps_prepare` group:
```ini
[general_vps_prepare]
your-server-hostname ansible_host=YOUR_SERVER_IP
```

### Basic running example

```bash
ansible-playbook 0_start_step1.yaml
```

For detailed usage, please refer to the [Run VPS prepare](Run-VPS-prepare) wiki page.

## Group structure

### Shortcut/combined playbook list:

- **`0_start.yaml`** - All-in-one without reboot interrupt;
- **`0_start_step1.yaml`** - Core system preparation;
- **`0_start_step2.yaml`** - Package installation and tools;
- **`0_start_step3.yaml`** - Configuration and optimization;
- **`0_start_local.yaml`** - Setup for local devices;

The main shortcut playbook list for VPS preparation is:
- **`0_start_step1.yaml`**;
- **`0_start_step2.yaml`**;
- **`0_start_step3.yaml`**;

### Individual Playbook Functions

| Playbook | Function |
|----------|----------|
| `general_vps_prepare_add_users.yaml` | User management |
| `general_vps_prepare_add_keys.yaml` | SSH key management |
| `general_vps_prepare_add_ssh_ports.yaml` | SSH port configuration |
| `general_vps_prepare_disable_password_auth.yaml` | Disable password authentication |
| `general_vps_prepare_secure.yaml` | General security hardening |
| `general_vps_prepare_fail2ban.yaml` | Intrusion prevention |
| `general_vps_prepare_update.yaml` | System package updates |
| `general_vps_prepare_reboot.yaml` | Reboot the system |
| `general_vps_prepare_install_packages.yaml` | Install base packages |
| `general_vps_prepare_install_eget.yaml` | Install eget for tool management |
| `general_vps_prepare_install_packages_binary.yaml` | Install binary packages |
| `general_vps_prepare_install_debget.yaml` | Install deb-get for .deb packages |
| `general_vps_prepare_install_packages_deb.yaml` | Install .deb packages |
| `general_vps_prepare_install_powershell_modules.yaml` | Install PowerShell modules |
| `general_vps_prepare_install_docker.yaml` | Install Docker platform |
| `general_vps_prepare_install_docker_mirrors.yaml` | Configure Docker mirrors |
| `general_vps_prepare_install_ohmyposh.yaml` | Install Oh My Posh for prompt customization |
| `general_vps_prepare_install_bash_default.yaml` | Install default bash profile |
| `general_vps_prepare_install_bash_profile.yaml` | Install custom bash profile |
| `general_vps_prepare_install_powershell_profile.yaml` | Install PowerShell profile |
| `general_vps_prepare_configure_default_editor.yaml` | Configure default editor |
| `general_vps_prepare_clear_cache.yaml` | Clear system cache |
| `general_vps_prepare_configure_journals.yaml` | Configure systemd journals |
| `general_vps_prepare_configure_locale.yaml` | Configure system locale |

### Variables and files locations

#### Group variables

- **`group_vars/general_vps_prepare`** - Group-specific user definitions;
- **`group_vars/all/z_common_hosts_secrets/1_general_vps_prepare`** - Shared secrets and configurations for all hosts in the group, ignored by git for security;

#### Per-host variables

- **`host_vars/<hostname>/1_general_vps_prepare`** - Host-specific variables and configurations, ignored by git for security;

#### Common assets 

- **`assets/hosts-list/common/general-machine-prepare/`** - Common configuration templates for all hosts;

#### Per-host assets

- **`assets/hosts-list/<hostname>/general-machine-prepare/`** - Host-specific configuration templates, ignored by git for security.

## Templates for initial configuration

- **`initial_configure_step1.yaml`** - Common templates for all hosts;
- **`initial_configure_step2.yaml`** - Common templates for all hosts.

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
