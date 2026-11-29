## Deploying the Remnawave panel

This page deploys the [Remnawave](https://remna.st) panel, which manages the Xray nodes, on a `vpn_server_remnawave` server. It then fills the panel with nodes, hosts and profiles generated from your inventory.

> [!NOTE]
> Previous steps: [Adding a server](Adding-a-server), including the manual `vpn_caddy` step, and [Run VPS prepare](Run-VPS-prepare) on the server. Related: [Deploying a node](Deploying-a-node), [Domains and host relations](Domains-and-host-relations).

Replace `hetzner-nl-1` with your server's hostname. All files mentioned below are under `inventory/host_vars/hetzner-nl-1/`.

### Overview

| # | Where | What |
|---|-------|------|
| 1 | controller | Check DNS, host relations, and application settings |
| 2 | server | DNS, Caddy, firewall and panel; the panel play generates missing credentials |
| 3 | panel UI | Verify portal/MFA and panel login; finish any setup not managed by the credentials role |
| 4 | controller | After deploying the nodes, preview and apply panel objects |

### Before you start

Check the placeholders printed by [Adding a server](Adding-a-server). `configure_remnawave_panel_credentials` fills the missing panel, database, portal and consumer credentials that it manages. Leave its marked placeholders in place. Set your application metadata and any external bot/notification tokens for the add-ons you actually use. Keep the controller's inventory writable for credential write-back and protect the files and their backups as secrets. The controller must be able to reach the panel's public HTTPS endpoint for portal API key verification and later panel operations.

### Step 1: DNS

```bash
ansible-playbook -i inventory/production.ini playbooks/dns/set_record_host.yaml --limit=hetzner-nl-1
```

This creates A records for the server's main and service domains. If DNS is managed outside the project, create the records with your DNS provider instead. For a dedicated server, check the [public Caddy setup](Adding-a-server#public-caddy-on-a-new-server).

### Step 2: Caddy and the panel

```bash
ansible-playbook -i inventory/production.ini playbooks/reverse_proxy/caddy.yaml      --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/networking/ufw_docker.yaml    --limit=hetzner-nl-1
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remna.yaml --limit=hetzner-nl-1
```

`remna.yaml` deploys the backend, PostgreSQL, Valkey and the authentication portal behind the host's Caddy. It fills missing install-time secrets before rendering the stack. After startup it registers or verifies the panel superadmin, obtains missing per-consumer panel API tokens and the node `SECRET_KEY`, and configures the portal credentials and MFA. Existing values are not blindly rotated. The [credentials role](https://github.com/Kenya-West/ansible-my/tree/master/roles/configure_remnawave_panel_credentials) documents `--tags credentials`, recovery, and write-back (including `remna_credentials.yaml` for variables without a defining file).

### Step 3: First login and tokens

Use `https://rw.<base>/<vpn_server_remnawave_custom_login_route_route>` (substitute the actual panel domain). Use the portal's `vpn_server_remnawave_custom_login_route_user` and `vpn_server_remnawave_custom_login_route_password`, and import the written `vpn_server_remnawave_custom_login_route_mfa_uri` into your authenticator. Sign in to Remnawave with the separate panel superadmin credentials. Treat the TOTP URI like a password. Verify the controller now has `vpn_server_remnawave_node_secret_key` before deploying nodes.

The credentials role also fills `vpn_server_remnawave_inbounds_private_keys` when it is missing. It adopts keys from existing panel profiles where possible and asks the panel to generate keys for new inbound tags. By default it saves them in `vpn_server_remnawave/inbounds_private_keys.yaml` under the panel's host variables. Back up that file securely and do not regenerate it to troubleshoot a live profile: a new private key changes the public key clients need.

Review the internal squads (the standard setup expects `Default-Squad`) and finish the outbound settings in `vpn_server_remnawave/remna_setup.yaml` before generating chains. `service_user_id` is the UUID of the panel user the chain outbounds authenticate as. Despite its name, `vpn_server_remnawave_xray_reality_password` must be the X25519 **public key** matching the destination inbound, not a random password. The shipped templates read one value for all chain outbounds. If their destination inbounds use different key pairs, adapt the outbound templates before enabling those chains.

> [!IMPORTANT]
> Panel generation and verification run **from the controller**, which must be able to reach the public panel URL. Initial superadmin setup during panel installation instead talks to the backend on the panel host.

### Step 4: Generate nodes, hosts and profiles

[Register and deploy the nodes](Deploying-a-node) first, with `host_relations` pointing to this panel. Run these commands **against the panel**:

```bash
# Preview panel changes without writing inventory
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_generate_all.yaml --limit=hetzner-nl-1 --check

# Apply
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_generate_all.yaml --limit=hetzner-nl-1

# Report consistency without writing inventory
ansible-playbook -i inventory/production.ini playbooks/anti_censorship/server/remnawave_verify.yaml --limit=hetzner-nl-1 --check
```

Generation and verification both try to fill missing inbound keys before building the model. In `--check` those keys are temporary and consistency problems are reported without failing the play. Once keys are saved, run verification without `--check` if you want consistency problems to fail the command. Keep any `--diff` output private: a profile diff can contain private keys.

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

**Review before applying:**

- Everything the role creates is tagged `MANAGED_BY:ANSIBLE` and `ENVIRONMENT:<inventory file name>`. Untagged objects and objects of another inventory (`staging.ini`) are left alone.
- The tracked inventory sets `vpn_server_remnawave_nodes_publish_state` and `vpn_server_remnawave_hosts_publish_state` to `enabled`. Set both to `disabled` before generating objects that must not start serving until later; rerun with the intended publish state once ready.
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

### Reconcile external squads

Optional: configure `vpn_server_remnawave_squads_sync` in `inventory/group_vars/vpn_server_remnawave/squads_sync.yaml` and preview `playbooks/anti_censorship/server/remnawave_sync_squads.yaml --limit=hetzner-nl-1 --check`. The first matching internal-squad rule wins. An empty external name clears the assignment; `remove` prune mode also clears assignments to managed external squads for users no longer matched. Review the affected users, exclusion settings and conflicts before applying. This is separate from generation and only changes external squad assignments. See the [squad sync role](https://github.com/Kenya-West/ansible-my/tree/master/roles/configure_remnawave_panel_sync_squads).

### Add-ons (optional)

All of these run on the panel host. Fill in their files in `vpn_server_remnawave/` first.

| Add-on | Playbook | Domain | Needs |
|--------|----------|--------|-------|
| Subscription page | `anti_censorship/server/remna_subpage.yaml` | `sub.<base>` | Run the panel's credentials phase first; review subscription metadata |
| Telegram mini app | `anti_censorship/server/remna_tg_miniapp.yaml` | `miniapp.<base>` | `remna_miniapp.yaml`: panel API token, portal API key, buy link; also set `vpn_server_remnawave_tg_miniapp_bot_token` (not in the template) |
| Bedolaga bot | `anti_censorship/server/remna_tgbot_bedolaga.yaml` | `bot.<base>` | `remna_bot_bedolaga.yaml`: bot token, admin IDs, panel API key, `remnawave_api_url` (no scheme) |
| Bedolaga cabinet | `anti_censorship/server/remna_tgbot_bedolaga_cabinet.yaml` | `account.<base>` | `remna_bot_bedolaga_cabinet.yaml`: `cabinet_jwt_secret`, shared with the bot. Deploy together with the bot |
| Jolymmiels shop bot | `anti_censorship/server/remna_tgbot_jolymmiels.yaml` | `bot.<base>` | `remna_bot_jolymmiels.yaml`: bot token, pricing, payment providers, panel and portal tokens |

> [!NOTE]
> Both bots default to the same `bot.<base>` domain. Use only one of them, or change one domain key in `0_all/1_domains.yaml`.

### Backups of the panel

- `anti_censorship/server/remnawave_get_backup.yaml` makes a fresh dump and downloads it to `temp/`. The host needs `backup_restic_node` membership and an installed PostgreSQL backup runner and target. Enroll it via the panel play's `--tags declare_backups` and [configure scheduled backups](Backups-and-scheduled-jobs).
- `remna.yaml --tags backup_controller` requests only the controller backup; do not assume a regular update takes a dump. Run it separately before updating.

### Reset a development panel

> [!CAUTION]
> This deletes the panel database and issues new panel tokens and a new node key. It is for disposable development panels, not routine updates. The portal and its MFA are preserved.

Preview `playbooks/maintenance/remnawave_panel_reset.yaml` with `--limit=<staging-panel> -e remnawave_panel_reset_confirm=<staging-panel> --check` against your staging inventory. The real run requires the same hostname confirmation and downloads a database backup by default. Keep that backup and the old inventory copy. After reset, regenerate the panel objects and redeploy the nodes and add-ons that use its replaced credentials. See the [reset role](https://github.com/Kenya-West/ansible-my/tree/master/roles/configure_remnawave_panel_reset).

### Removing

> [!CAUTION]
> `anti_censorship/server/remove_remnawave.yaml` stops the panel **with its volumes** and deletes its directories: the database, the subscription page and the bots. Download a backup first.

`remnawave_clean_hosts.yaml`, `remnawave_clean_nodes.yaml` and `remnawave_clean_config_profiles.yaml` delete the role's tagged objects from the panel after you type `yes`.
