## Domains and host relations

Two mechanisms connect hosts without the hosts knowing each other at runtime:

- **Host relations** say which server a host belongs to (its panel, analytics server, backup server). They are resolved **on the controller** at deploy time.
- **The domain model** derives public node names from the hostname, location indexes and the related panel's domain catalog. Dedicated servers and private origins use literal domain values.

### Host relations

Every host has `host_relations` in `inventory/host_vars/<host>/0_all/1_domains.yaml`. The setup playbooks write the `default` entry for you.

```yaml
host_relations:
  default:                       # used for anything not overridden below
    hosts:
      - host: hetzner-nl-1
```

Overrides per server group and per component are possible:

```yaml
host_relations:
  default:
    hosts:
      - host: hetzner-nl-1
  analytics_server:              # all analytics components go to another server...
    hosts:
      - host: ovh-fr-1
    components:
      pushgateway:               # ...except PushGateway
        hosts:
          - host: ovh-fr-2
  vpn_server_remnawave:          # two panels: the first by priority supplies the node secret key,
    hosts:                       # both may reach the node control port
      - host: hetzner-nl-1
        priority: 10
      - host: ovh-sg-1
        priority: 20
```

**Resolution** (`roles/kwtoolset/resolve_host_relations`): for a group and a component, take the first non-empty list of

1. `host_relations.<group>.components.<component>.hosts`
2. `host_relations.<group>.hosts`
3. `host_relations.default.hosts`

then sort it by `priority` (lower first, default `100`). A component that needs one upstream uses the first host. A component that supports several uses all of them. Every `host` must exist in the inventory, and every relation must be a mapping with `hosts:`, not a bare list. Otherwise the play fails.

The roles then read the server's variables through `hostvars[<server>]`. For example, a node's exporters take their credentials from `prometheus_server_scrape_credentials` of the analytics server, and the Remnawave node takes `vpn_server_remnawave_node_secret_key` from the panel. Server secrets therefore live only in the server's `host_vars`, and nodes never store them.

`0_all/2_domains.yaml` carries this documentation as comments. Defining `host_relations` there replaces the one in `1_domains.yaml` as a whole.

### The domain model

#### Keys

| Variable | Where | Meaning |
|----------|-------|---------|
| `domains_keys.main` | every host | The host's own domain, `<hostname>.<base>`. Caddy serves it, and the internal paths live on it |
| `domains_keys.<service>` | servers | Service domains: `rw`, `sub`, `miniapp`, `bot`, `account`, `prometheus`, `grafana`, `victoriametrics`, `victorialogs`, `pushgateway`, `matrix` (+ `.<base>`) |
| `domains_keys.remna_node` | `vpn_caddy` nodes | List of `{domain, type}`: the Xray domains of the node |
| `domains` | every host | Flat list of all the above, used by the DNS playbooks (`group_vars/all/0_defaults/domains.yaml`) |
| `vpn_server_remnawave_node_base_domains` | panel | Catalog of `main` (node service names) and `xray` (node protocol names) bases, each a string or a non-empty list |
| `domains_node` | `vpn_caddy` nodes | Optional `base_domains` selections, `net_location_index`, `chain_location_index`, `remna_node_types`, and `remna_node_extra` |

Servers have literal `domains_keys` in their `host_vars`. For `vpn_caddy` nodes, `inventory/group_vars/vpn_caddy/domain_generator.yaml` **builds** `domains_keys` from `domains_node` and the related panel's base domains. A node that defines `domains_keys` itself overrides the generator.

A node promoted to a server can add service names in `domains_keys_services` without overriding generated node names. See [Adding a server](Adding-a-server#add-server-roles-to-an-existing-node).

#### Panel domain catalogs

The generator reads the catalog directly from the related panel's `inventory/host_vars/<panel>/0_all/1_domains.yaml`. Exactly `main` and `xray` are expected. For example:

```yaml
vpn_server_remnawave_node_base_domains:
  main: [example.com, example.org]
  xray: [example.net, example.org]
```

Select a subset per node with `domains_node.base_domains`, such as `main: [example.com, example.org]` and `xray: [example.net]`. When a selection key is omitted, only the first catalog entry for that key is used. The first selected main base supplies `domains_keys.main`; the remainder become `domains_keys.main_extra`. Adding an item to the panel catalog does not automatically publish it on existing nodes. Preserve the first entry if older nodes rely on the implicit default.

#### Region

- `country_code` defaults to the second part of a conventional hostname (`hetzner-de-1` → `de`). Private nodes set it explicitly.
- `vpn_deployment_region` comes from `group_vars/all/0_defaults/regions.yaml`: the censorship matchers come first (`ru` → `russia`, `cn` → `china`, `ir` → `iran`, `tm` → `turkmenistan`), then continents (`de` → `europe`, `sg` → `asia`, ...), else `unknown`.
- **Geo:** all continents map to `global`. Censored regions map to themselves.

#### Node domain types

| Type | Pattern | Base |
|------|---------|------|
| `unique` | `<hostname>` | `main` |
| `net-location` | `net-<region>-<net_location_index>` | `xray` |
| `chain-location` | `chain-<region>-<chain_location_index>` | `xray` |
| `net-all` | `net-<geo>-all` | `xray` |
| `net-protocol` | `net-<geo>-<protocol>` (`reality-tcp`, `reality-xhttp`) | `xray` |
| `chain-all` | `chain-<geo>-all` | `xray` |
| `chain-protocol` | `chain-<geo>-<protocol>` | `xray` |

Nodes that share an index share the domain, which makes a round-robin DNS record.

#### Example

A panel `hetzner-nl-1` has:

```yaml
vpn_server_remnawave_node_base_domains:
  main: example.com
  xray: example.net
```

A node `hetzner-de-1` relates to it with:

```yaml
domains_node:
  net_location_index: 2
  chain_location_index: 1
```

`de` → region `europe`, geo `global`, primary protocol `vless_reality_tcp`. The generated domains are:

```yaml
domains_keys:
  main: hetzner-de-1.example.com
  remna_node:
    - {domain: hetzner-de-1.example.com,               type: unique}          # the panel connects here, port 48540
    - {domain: net-europe-2.example.net,               type: net-location}    # direct Remnawave host
    - {domain: chain-europe-1.example.net,             type: chain-location}
    - {domain: net-global-all.example.net,             type: net-all}
    - {domain: net-global-reality-tcp.example.net,     type: net-protocol}
    - {domain: chain-global-all.example.net,           type: chain-all}
    - {domain: chain-global-reality-tcp.example.net,   type: chain-protocol}
```

A node in Russia (`acme-ru-3`) gets `net-russia-N`, `chain-russia-N`, `net-russia-all`, ... instead. Its `chain-russia-N` domain becomes an **entry** for chain hosts, such as "exit in Germany, entered through Russia".

Print the result for any host:

```bash
ansible-playbook -i inventory/production.yml playbooks/ansible/node/list_host_domains.yaml --limit=hetzner-de-1
```

### DNS records

`playbooks/dns/*` (role `domain_management`) manage Cloudflare records through the API, on the controller:

| Playbook | What it does |
|----------|--------------|
| `dns/set_record_host.yaml` | Creates or updates the host's A records from `domains` (value: `ansible_host`) |
| `dns/delete_record_host.yaml` | Deletes the host's managed records |
| `dns/validate_host_records.yaml` | Read-only audit against `domains_settings` |
| `dns/sync_state.yaml` | Group-wide sync: creates missing records, deletes orphans and duplicates. **Run without `--limit`**; `-e dns_sync_dry_run=true` shows the plan |
| `dns/get_all_records.yaml` | Lists all records (runs on the `domain_controller` group) |

- Only records with the comment tag `managed-by=ansible` are touched. Records are also tagged `environment=<inventory file name>`.
- Records are not proxied, TTL 300 (`group_vars/domain_management/dns.yaml`).
- Add or replace records per host with `dns_records_addition` / `dns_records_override` in `0_all/2_domains.yaml`.

Automatic DNS and the ACME challenge are separate. A public node registered with `dns_managed: false` is omitted from `domain_management`, so the DNS plays do not create its records. Publish its A records yourself, including any aliases and node names it shares with other hosts. When Cloudflare DNS-01 is off, make the public ACME challenge reachable at the origin; verify DNS and inbound ports before deploying Caddy. Never put a [private HTTP origin](Deploying-a-private-node) in `domain_management` just to create internal names; configure LAN DNS or a client/ingress alias instead.

### Changing node domains

| Playbook | What it does |
|----------|--------------|
| `playbooks/ansible/node/vpn/add_domains_to_list_caddy.yaml` | Prompts for a domain and adds it to `domains_node.remna_node_extra` of the selected hosts (`--limit`) |
| `playbooks/ansible/node/vpn/remove_domains_from_list_caddy.yaml` | Removes it again |
| `playbooks/ansible/node/find_domain_host.yaml -e search_domain=<part>` | Finds the host that owns a domain |

After changing domains, run `dns/set_record_host.yaml`, `reverse_proxy/caddy.yaml` and `anti_censorship/node/remna.yaml` for the node, and `remnawave_generate_all.yaml` on the panel.
