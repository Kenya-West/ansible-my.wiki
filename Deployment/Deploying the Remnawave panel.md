## Deploying the Remnawave panel

This page deploys the [Remnawave](https://remna.st) panel, which manages the Xray nodes, on a `vpn_server_remnawave` server. It then fills the panel with nodes, hosts and profiles generated from your inventory.

> [!NOTE]
> Previous steps: [Adding a server](Adding-a-server), including the manual `vpn_caddy` step, and [Run VPS prepare](Run-VPS-prepare) on the server. Related: [Deploying a node](Deploying-a-node), [Domains and host relations](Domains-and-host-relations).

Replace `hetzner-nl-1` with your server's hostname. All files mentioned below are under `inventory/host_vars/hetzner-nl-1/`.

### Overview

| # | Where | What |
|---|-------|------|
| 1 | controller | Fill in the install-time placeholders |
| 2 | server | DNS, firewall, Caddy, panel |
| 3 | panel UI | Log in, then create the API key, API token and node secret key; copy them into the inventory |
| 4 | controller | Generate nodes, hosts, profiles and squads in the panel |
| 5 | nodes | [Deploy the nodes](Deploying-a-node), then enable them in the panel |

### Before you start

[Adding a server](Adding-a-server) printed the files that still contain `<placeholders>`. These must be filled in **before the first install**:

| File | Variable | Value |
|------|----------|-------|
| `vpn_server_remnawave/remna_server.yaml` | `vpn_server_remnawave_app_secret` | a long random string (the panel's `APP_SECRET`) |
| same | `vpn_server_remnawave_postgres_password` | a random password |
| same | `vpn_server_remnawave_webhook_secret_header` | exactly 64 characters `[a-zA-Z0-9]` |
| same | `vpn_server_remnawave_subscription_meta_title` / `_description` | text shown on subscriptions |
| same | Telegram notification token and chat IDs | optional, for panel notifications |

Generate random values with, for example, `openssl rand -hex 32` (64 characters).

You'll fill the remaining placeholders in step 3, after the panel is running.

### Step 1: DNS

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml --limit=hetzner-nl-1
```

This creates A records for the server's main domain and all service domains (`rw.<base>`, `sub.<base>`, `miniapp.<base>`, ... and the analytics domains if the server is also in `analytics_server`).

### Step 2: Caddy and the panel

```bash
ansible-playbook -i inventory/production.ini playbooks/networking/ufw.yaml           --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/reverse_proxy/caddy.yaml      --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/networking/ufw_docker.yaml    --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remna.yaml --limit=hetzner-nl-1
```

`remna.yaml` deploys the Remnawave backend, PostgreSQL, Valkey and `remnawave/caddy-with-auth`, an authentication portal in front of the panel, behind the host's Caddy.

### Step 3: First login and tokens

The panel is not reachable at a guessable URL:

- **Login page:** `https://rw.<base>/<vpn_server_remnawave_custom_login_route_route>`. The route is a generated secret in `vpn_server_remnawave/remna_custom_login.yaml`.
- **Portal account:** user `standard_user`, e-mail `emails.main`, password `vpn_server_remnawave_custom_login_route_password` (same file).
- The portal **requires MFA**. Set up an authenticator app on first login.

Then create the tokens and copy each one into the inventory:

| # | Where in the UI | Copy to | Used by |
|---|-----------------|---------|---------|
| a | Auth portal → **Settings → API Keys** (`/<login route>/settings/apikeys`) | `vpn_server_remnawave_custom_login_route_api_token` in `remna_custom_login.yaml` | All API calls go through the portal; the subscription page uses it too |
| b | Remnawave → create the **admin** user | — | You |
| c | Remnawave → **API tokens** → new token | `vpn_server_remnawave_api_token` in `remna_server.yaml` | The generate playbooks (step 4) |
| d | Remnawave → **Nodes** → *Create node*: copy the `SECRET_KEY` value from the shown compose snippet, then cancel. It is the same for every node of the panel | `vpn_server_remnawave_node_secret_key` in `remna_server.yaml` | Every Remnawave node relating to this panel |
| e | Remnawave → **Users** → a service user | `service_user_id` (UUID) in `remna_setup.yaml` | Chain outbounds between nodes |
| f | Remnawave → **Internal squads** → create the squads listed in `vpn_server_remnawave_internal_squads_inbounds` (default `Default-Squad`) | — | The squads stage only adds inbounds to existing squads |

Then fill in the REALITY settings, which no template generates:

```yaml
# vpn_server_remnawave/remna_setup.yaml
vpn_server_remnawave_xray_reality_password: <random password>

# vpn_server_remnawave/inbounds_private_keys.yaml (create it)
vpn_server_remnawave_inbounds_private_keys:
  common: <X25519 private key>          # used by every inbound without its own key
  specific:                             # optional, per inbound tag
    - id: VLESS_TCP_REALITY
      privateKey: <X25519 private key>
```

Generate an X25519 key pair with `xray x25519`, for example `docker run --rm ghcr.io/xtls/xray-core x25519`.

> [!IMPORTANT]
> All panel API calls run **from the controller** (`delegate_to: localhost`), so the controller must be able to reach `https://rw.<base>`.

### Step 4: Generate nodes, hosts and profiles

[Add your nodes](Adding-a-node) to the inventory first, with `host_relations` pointing to this panel. Then:

```bash
# Dry run: show what would change
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_generate_all.yaml --limit=hetzner-nl-1 --check --diff

# Apply
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_generate_all.yaml --limit=hetzner-nl-1

# Read-only consistency check
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_verify.yaml --limit=hetzner-nl-1
```

`remnawave_generate_all.yaml` builds a model from the inventory and runs these stages in order. Each stage also has its own playbook:

| Stage | Playbook | Creates |
|-------|----------|---------|
| snippets | `remnawave_generate_snippets.yaml` | Outbounds, routing rules and balancers for chaining between nodes; WARP snippets |
| config_profiles | `remnawave_generate_config_profiles.yaml` | `Default-Profile` (TCP), `Default-xHTTP`, `Reverse-<CC>` profiles per censored region, exclusive profiles for `vps_exclusive` hosts |
| squads | `remnawave_generate_squads.yaml` | Adds the inbounds to the existing internal squads |
| nodes | `remnawave_generate_nodes.yaml` | One panel node per `vpn_caddy` host relating to this panel, at `<node main domain>:48540` |
| hosts | `remnawave_generate_hosts.yaml` | One direct host per exit domain and one chain host per exit × entry pair (entries: nodes in `entry_country_codes`, default `RU`) |
| verify | `remnawave_verify.yaml` | Checks routes, profiles, squads and balancers against the model |

Run the single-stage playbooks in this order. To run only some stages: `-e vpn_server_remnawave_generate_stages='[snippets,hosts]'`.

**Safe by design:**

- Everything the role creates is tagged `MANAGED_BY:ANSIBLE` and `ENVIRONMENT:<inventory file name>`. Untagged objects and objects of another inventory (`staging.ini`) are left alone.
- New nodes and hosts are created **disabled**. Enable them in the UI after the nodes are deployed, or set `vpn_server_remnawave_nodes_publish_state` / `vpn_server_remnawave_hosts_publish_state` in `group_vars/vpn_server_remnawave/`.
- Pruning disables hosts and nodes that are no longer in the inventory. Unused generated config profiles are **deleted**.
- Never rename a live inbound tag.

Run `remnawave_generate_all.yaml` again whenever you add, remove or re-index a node.

The data behind the generation is in `inventory/group_vars/vpn_server_remnawave/`:

| File | Content |
|------|---------|
| `nodes.yaml` | publish state, prune and adopt behaviour of nodes |
| `hosts.yaml` | access mode, relation group, domain-type filters, chains, labels |
| `config_profiles.yaml` | profiles, inbounds, squads, protected profiles |
| `snippets.yaml`, `snippets_warp.yaml`, `snippet_vless_reality_*_001.yaml` | outbound templates and rules |
| `server_names.yaml` | REALITY `serverNames`, built from the Xray base domain |
| `main.yaml` | tags, subscription path |

### Step 5: Deploy the nodes

Follow [Deploying a node](Deploying-a-node). The Remnawave node reads `vpn_server_remnawave_node_secret_key` from this panel's `host_vars`. Only the panel's IPv4 address may reach the node control port (`48540`). Then enable the nodes and hosts in the panel.

### Add-ons (optional)

All of these run on the panel host. Fill in their files in `vpn_server_remnawave/` first.

| Add-on | Playbook | Domain | Needs |
|--------|----------|--------|-------|
| Subscription page | `anti_censorship/server/remna_subpage.yaml` | `sub.<base>` | `vpn_server_remnawave_subscription_api_token` (64 chars), the portal API key |
| Telegram mini app | `anti_censorship/server/remna_tg_miniapp.yaml` | `miniapp.<base>` | `remna_miniapp.yaml`: panel API token, portal API key, buy link; also set `vpn_server_remnawave_tg_miniapp_bot_token` (not in the template) |
| Bedolaga bot | `anti_censorship/server/remna_tgbot_bedolaga.yaml` | `bot.<base>` | `remna_bot_bedolaga.yaml`: bot token, admin IDs, panel API key, `remnawave_api_url` (no scheme) |
| Bedolaga cabinet | `anti_censorship/server/remna_tgbot_bedolaga_cabinet.yaml` | `account.<base>` | `remna_bot_bedolaga_cabinet.yaml`: `cabinet_jwt_secret`, shared with the bot. Deploy together with the bot |
| Jolymmiels shop bot | `anti_censorship/server/remna_tgbot_jolymmiels.yaml` | `bot.<base>` | `remna_bot_jolymmiels.yaml`: bot token, pricing, payment providers, panel and portal tokens |

> [!NOTE]
> Both bots default to the same `bot.<base>` domain. Use only one of them, or change one domain key in `0_all/1_domains.yaml`.

### Backups of the panel

- `anti_censorship/server/remnawave_get_backup.yaml` downloads a database dump to `temp/` in the repository. The host must also be in `backup_restic_node`.
- `remna.yaml --tags backup_controller` downloads a dump before updating.
- `backup/node/postgres.yaml` schedules regular `pg_dump` runs into the restic backups.

### Removing

> [!CAUTION]
> `anti_censorship/server/remove_remnawave.yaml` stops the panel **with its volumes** and deletes its directories: the database, the subscription page and the bots. Download a backup first.

`remnawave_clean_hosts.yaml`, `remnawave_clean_nodes.yaml` and `remnawave_clean_config_profiles.yaml` delete the role's tagged objects from the panel after you type `yes`.
