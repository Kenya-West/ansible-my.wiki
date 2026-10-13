## Adding groups to project

How to add a new capability (an inventory group) to the project so that it fits the existing conventions. To add **hosts**, use [Adding a node](Adding-a-node) or [Adding a server](Adding-a-server) instead.

### 1. Inventory section

Add a section to your inventory and put hosts in it:

```ini
[mygroup]
hetzner-de-1 ansible_host=203.0.113.10
```

If the group replaces one of the `vpn_*` groups on a host, make sure the host is not also in the group it replaces.

To have [Adding a node](Adding-a-node) offer the group at its prompt, add it to `setup_node_groups_optional` in `roles/setup/node/defaults/main.yml`. For a server group, use `setup_server_groups_optional` in `roles/setup/server/defaults/main.yml`.

### 2. Group variables and project paths

Create `inventory/group_vars/mygroup/project.yaml`. Every group declares where its projects live in the standard user's home:

```yaml
---
mygroup:
  project:
    root: my-group
    paths:
      myservice: "{{ mygroup.project.root }}/myservice"
```

Other settings go in further files of the same directory. `networking/ufw.yaml` and the remove playbooks find a group's directories through `<group>.project`.

### 3. Secrets

Secrets never go into tracked files. Pick the place by who needs them:

| Secret shared by all hosts of a node group | Secret of one server, read by its nodes |
|---------------------------------------------|-----------------------------------------|
| Template: `roles/setup/secrets/templates/group_vars/all/z_common_hosts_secrets/mygroup/*.yaml.j2` | Template: `roles/setup/server/templates/host/mygroup/*.yaml.j2` |
| Written to: `inventory/group_vars/all/z_common_hosts_secrets/mygroup/` | Written to: `inventory/host_vars/<server>/mygroup/` |
| Generated passwords: add a `name` to `setup_secrets_generated_passwords` and use `initial_configure_generated_password_<name>` | Same with `setup_server_generated_passwords` |

`.j2` files are rendered and other files are copied as they are, so Jinja meant for the inventory survives in plain `.yaml` files. Existing users write the new group's secrets without rotating anything else:

```bash
ansible-playbook -i inventory/production.ini playbooks/ansible/initial_configure_group.yaml
```

Per-host files written when a node or server is added go in `roles/setup/node/templates/host/mygroup/` or `roles/setup/server/templates/host/mygroup/`.

### 4. Domains (optional)

If the group needs its own domain:

- for a server group, add `mygroup: {key: label}` to `setup_server_service_domains` in `roles/setup/server/defaults/main.yml`. The domain becomes `domains_keys.key = label.<base>`;
- for a host, add a key to `domains_keys` in its `host_vars/<host>/0_all/1_domains.yaml`.

`domains` and the DNS playbooks pick it up automatically.

### 5. Files to upload

Files that roles template to hosts go in:

- `assets/hosts-list/common/<project root>/`, for all hosts;
- `assets/hosts-list/<hostname>/<project root>/`, for per-host overrides (git-ignored).

The `kwtoolset/copy_files_templating` role merges both, using the `template_tree` action plugin.

### 6. Role

Follow the existing `install_*` roles:

- `docker-compose.yml.j2` attaches to the external `caddy` network and publishes through `caddy.*` labels instead of host ports (see [Paths](Paths)). A port that must be public gets `UFW_MANAGED: "TRUE"` (see [Ports](Ports)).
- Use the `kwtoolset` roles: `create_dirs`, `copy_files_templating`, `compose_pull`, `compose_down`, `compose_up`, `compose_restart`.
- Tag tasks with `update_image_soft/hard` and `update_config_soft/hard` the way the other roles do (see [Maintenance](Maintenance#updating-services-tags)).

### 7. Playbook

Put it in the matching directory of `playbooks/`, restrict it to the group, and resolve the related server first if the role needs one:

```yaml
---
- name: Install my service
  hosts: mygroup
  become: false
  become_user: "{{ standard_user }}"

  roles:
    - name: kwtoolset/resolve_host_relations
      vars:
        resolve_host_relations_group: analytics_server   # the server group it relates to
        resolve_host_relations_component: myservice
    - install_mygroup_myservice
```

The role then reads the server's variables through `hostvars[resolve_host_relations_host]` (see [Domains and host relations](Domains-and-host-relations)).

Finally, add the playbook to the right scenario or profile, and document it in [Playbooks](Playbooks), [Paths](Paths), [Ports](Ports) and [Inventory and groups](Inventory-and-groups).
