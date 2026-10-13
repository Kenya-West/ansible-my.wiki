## Adding a node

A **node** is a host that serves users: a web server, VPN/proxy, exporters, a backup client. This page registers it in the inventory on the controller. Nothing is deployed to the machine yet.

> [!NOTE]
> Previous step: [Initial configuration](Initial-configuration), and [Adding a server](Adding-a-server) if the node will use one. Next step: [Run VPS prepare](Run-VPS-prepare).

### Before you run it

- [Initial configuration](Initial-configuration) is complete, including the SSH keys and, if you use backups, the backup remotes.
- If the node will be a VPN node (`vpn_caddy`) or send metrics (`analytics_node`), the server it relates to is already [in the inventory](Adding-a-server).
- You know the node's public IPv4 address.
- For a node outside `vpn_caddy`: the base domain for its own domain, `<hostname>.<base>`.

### Run it

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/node/add_host_initial.yaml
```

The questions:

1. **Hosting provider**, lowercase letters and digits only, for example `hetzner`.
2. **Country**, a two-letter ISO code such as `de`. It sets `country_code` and, through `inventory/group_vars/all/0_defaults/regions.yaml`, the deployment region (`de` → `europe`, `sg` → `asia`, `ru` → `russia`). The playbook warns you if the country matches no region.
3. **Index**, defaulting to the next free number for that country. The hostname becomes `<provider>-<country>-<index>`, for example `hetzner-de-1`.
4. **IPv4 address**, checked against the addresses already in use.
5. **Optional groups**: `vpn_caddy`, `analytics_node`, `backup_restic_node` (all three by default). Type the numbers separated by commas, or a single comma for none.
   - `general_vps_prepare` and `domain_management` are always joined.
   - A host in the `russia` region also joins `vps_russia`, plus `vpn_caddy_russia_chain` if it is a `vpn_caddy` host.
6. For a node **outside** `vpn_caddy`: the **base domain** of its own domain.
7. For a **`vpn_caddy`** node:
   - **exit location index**, used in `net-<region>-<index>.<xray base domain>`;
   - **entry (chain) location index**, used in `chain-<region>-<index>.<xray base domain>`. Nodes that share an index share a round-robin DNS name;
   - **primary protocol** of the Remnawave node: `vless_reality_tcp` or `vless_reality_xhttp`;
   - whether certificates use the **Cloudflare DNS-01 challenge** (default: yes).
8. The **default relation host**, chosen from the hosts in `analytics_server` and `vpn_server_remnawave`. A `vpn_caddy` node takes its base domains from this panel.

You can also answer everything up front:

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/node/add_host_initial.yaml \
  -e prompting_engine_interactive=false \
  -e '{"setup_node_prompt_answers": {"provider": "hetzner", "country_code": "de", "index": 1,
       "ip_address": "203.0.113.10", "groups": ["vpn_caddy", "analytics_node", "backup_restic_node"],
       "net_location_index": 1, "chain_location_index": 1,
       "default_relation_host_choice": "hetzner-nl-1"}}'
```

### What it writes

- `<hostname> ansible_host=<ip>` in the section of every joined group in `inventory/production.ini`. The file is backed up once.
- `inventory/host_vars/<hostname>/`:

```
host_vars/<hostname>/
├── 0_all/
│   ├── 1_domains.yaml          # vpn_caddy: domains_node (location indexes) + host_relations
│   │                           # other:     domains_keys.main + host_relations
│   └── 2_domains.yaml          # commented documentation: extra DNS records, host_relations
├── vpn_caddy/
│   ├── remna.yaml              # remna_node_primary_protocol_type
│   └── caddy.yaml              # caddy_occupy_HTTPS (commented out)
└── backup_restic_node/
    └── backup_restic_node.yaml # postgres backup location, one restic key per remote
```

A `vpn_caddy` node has no literal domain names in its `host_vars`. `inventory/group_vars/vpn_caddy/domain_generator.yaml` builds `domains_keys` from the location indexes and the base domains of the related panel. See [Domains and host relations](Domains-and-host-relations).

> [!IMPORTANT]
> `backup_restic_node.yaml` contains the restic repository password of this host for each remote. Losing it means losing access to the backups. Keep a copy of `host_vars/` somewhere safe.

### Check the result

```bash
# Groups of the new host
ansible-inventory -i inventory/production.ini --host hetzner-de-1 | head -n 40

# Domains it will use
ansible-playbook -i inventory/production.ini playbooks/ansible/node/list_host_domains.yaml --limit=hetzner-de-1
```

Other helpers:

- `playbooks/ansible/node/show_domains_keys.yaml` prints the raw `domains_keys` (`-e target_hosts=<host>`).
- `playbooks/ansible/node/find_domain_host.yaml -e search_domain=<part>` finds which host owns a domain.

> [!NOTE]
> The playbook refuses to run for a hostname whose `host_vars/` directory already exists.

Next: [Run VPS prepare](Run-VPS-prepare).
