## Adding a node

A **public node** is a host with a public IPv4 address, managed independently of the central services it uses. This page only registers it on the controller. For a LAN host or VPS that serves as a private HTTP origin, use [Deploying a private node](Deploying-a-private-node) instead.

> [!NOTE]
> Previous step: [Initial configuration](Initial-configuration), and [Adding a server](Adding-a-server) if the node will use one. Next step: [Run VPS prepare](Run-VPS-prepare).

### Before you run it

- [Initial configuration](Initial-configuration) is complete, including the SSH keys and, if you use backups, the backup remotes.
- If the node will be a VPN node (`vpn_caddy`) or send metrics (`analytics_node`), the server it relates to is already [in the inventory](Adding-a-server).
- You know the node's public IPv4 address.
- For a node outside `vpn_caddy`: a base name to form `<hostname>.<base>`. The wizard still asks for it on a base-only host; it need not be a registered domain if you decline managed DNS and don't serve public traffic.

### Run it

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/node/add_host_initial.yaml
```

The questions:

1. **Hosting provider**, lowercase letters and digits only, for example `hetzner`.
2. **Infrastructure provider/account keys**, independently of the hostname prefix, plus optionally a verified amount, currency and a supported interval (1 hour/day/month/year/once or 3 months). See [Infrastructure providers and billing](Infrastructure-providers-and-billing). Unknown prices are omitted; API export starts disabled.
3. **Country**, a two-letter ISO code such as `de`. It sets `country_code` and, through `inventory/group_vars/all/0_defaults/regions.yaml`, the deployment region (`de` → `europe`, `sg` → `asia`, `ru` → `russia`). The playbook warns you if the country matches no region.
4. **Index**, defaulting to the next free number for that country. The hostname becomes `<provider>-<country>-<index>`, for example `hetzner-de-1`.
5. **IPv4 address**, checked against the addresses already in use.
6. **Optional groups**: `vpn_caddy`, `analytics_node`, `backup_restic_node` (all three by default). Type the numbers separated by commas, or a single comma for none.
   - `general_vps_prepare` is always joined. `domain_management` is joined only when you opt into managed Cloudflare DNS. The wizard does not add region-specific inventory groups.
7. The **default relation host**, chosen from the hosts in `analytics_server` and `vpn_server_remnawave`. This is chosen before domains; for a `vpn_caddy` node the panel relation determines the domain catalog.
8. **Domain names**: for a node outside `vpn_caddy`, choose the base of its main domain (optionally add aliases). For a `vpn_caddy` node, select the main and Xray bases from the panel's catalog, then choose location indexes and the node protocol. Nodes that share an index and base share a DNS name.
9. Whether DNS is **managed through Cloudflare** (`dns_managed`), and, for a `vpn_caddy` node, whether to use **Cloudflare DNS-01** (`remna_use_dns01_cloudflare`, defaults to the DNS answer). If you host DNS elsewhere, answer no to both and [create records yourself](Domains-and-host-relations#dns-records).

You can also answer everything up front:

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/node/add_host_initial.yaml \
  -e prompting_engine_interactive=false \
  -e '{"setup_node_prompt_answers": {"provider": "hetzner", "country_code": "de", "index": 1,
       "ip_address": "203.0.113.10", "groups": ["vpn_caddy", "analytics_node", "backup_restic_node"],
       "net_location_index": 1, "chain_location_index": 1,
       "default_relation_host_choice": "hetzner-nl-1"}}'
```

### What it writes

- A NetBox virtual machine in the environments of the inventory you ran with: the provider's cluster and site, `eth0` with `<ip>/32` as primary IPv4, and the tags `env:<env>`, `group:<group>` for every joined group, `provider:`, `country:`, `region:` and `type:vps`. See [Inventory sources](Inventory-and-groups#netbox-inventory).
- `inventory/host_vars/<hostname>/`:

```
host_vars/<hostname>/
├── 0_all/
│   ├── 1_domains.yaml          # vpn_caddy: domains_node (location indexes) + host_relations
│   │                           # other:     domains_keys.main + host_relations
│   ├── 2_domains.yaml          # commented documentation: extra DNS records, host_relations
│   └── 3_infrastructure.yaml   # provider/account reference, optional billing policy, export disabled
├── vpn_caddy/
│   ├── remna.yaml              # remna_node_primary_protocol_type
│   └── caddy.yaml              # caddy_occupy_HTTPS (commented out)
└── backup_restic_node/
    └── backup_restic_node.yaml # postgres backup location, one restic key per remote
```

A `vpn_caddy` node has no literal domain names in its `host_vars`. `inventory/group_vars/vpn_caddy/domain_generator.yaml` builds `domains_keys` from the location indexes and the base domains of the related panel. See [Domains and host relations](Domains-and-host-relations).

> [!IMPORTANT]
> `backup_restic_node.yaml` contains the restic repository password of this host for each remote. Losing it means losing access to the backups. Keep a copy of `host_vars/` somewhere safe.

Infrastructure geography uses the existing runtime `country_code_upper`, not a
second country field in the host file. Billing relations resolve through
`analytics_server/components/infra_billing`, then group/default fallbacks.
Complete provider definitions belong in the private catalog, or source host_vars
for `ansible/infrastructure/regenerate_providers.yaml`; merely adding the node
does not write records to a billing API.

### Check the result

```bash
ansible-inventory -i inventory/production.yml --graph

# Domains it will use
ansible-playbook -i inventory/production.yml playbooks/ansible/node/list_host_domains.yaml --limit=hetzner-de-1
```

Other helpers:

- `playbooks/ansible/node/show_domains_keys.yaml` prints the raw `domains_keys` (`-e target_hosts=<host>`).
- `playbooks/ansible/node/find_domain_host.yaml -e search_domain=<part>` finds which host owns a domain.

> [!NOTE]
> The playbook refuses to run for a hostname whose `host_vars/` directory already exists.

Next: choose a profile in [Run VPS prepare](Run-VPS-prepare). Use `all_minimal.yaml` when the node prerequisites are already in place; otherwise bootstrap first.
