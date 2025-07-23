## Adding group entities

### Inventory

1. Add new group in .ini file in `inventory` directory. For development purposes, it is `staging.ini`, for production, it is `production.ini`. A group contains square brackets and name inside it `[mygroup]`. Full example:

    ```ini
    [mygroup]
    host-1 ansible_host=192.168.0.2 # some comment if necessary
    ```

    ⚠️ Note that if you create a group that should replace `vpn` ones, you need to make sure the host is not in other `vpn`-like groups!

### Variables

- Create 

Optional:

- If the group requires an additional domain entry (even if it still utilizes the same main domain), modify:
    - `group_vars/all/domains.yaml`, add key to `domains_keys`;
    - The same for `host_vars/example/0_all/1_domains.yaml` just for example purposes.

### Files

All files that should be uploaded, must be placed in:

- `assets/hosts-list/common` for files that are typical for all hosts in a group
- `assets/hosts-list/<hostname>` for files that are host-specific

    ℹ️ For convenience purposes, please 

### Playbook

- Restrict your playbook with group name in `hosts` key:

    ```yaml
    ---
    - name: My playbook
    hosts: mygroup
    ```