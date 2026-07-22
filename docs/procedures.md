# Procedures

## Demo flow

### Phase 0: Environment setup (lab/dev mode)

When `demo_manage_infrastructure: true`, start by provisioning the demo infrastructure:

```bash
ansible-playbook playbooks/setup/01_generate_keys.yml
ansible-playbook playbooks/setup/02_provision_vms.yml --vault-id @prompt
ansible-playbook playbooks/setup/03_populate_facts.yml --vault-id @prompt
```

Edit each host's `host_vars/<host>/network.yml` to set the static internal IP, then push to Git and configure AAP:

```bash
git add . && git commit -m "Populated VM facts and network config" && git push
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

All subsequent phases run from the AAP UI by launching **JT - RHEL GitOps Reconciliation**. The VMs are on the pod network and AAP reaches them via their pod IPs.

### Phase 1: Baseline deployment (fleet-wide state)

Launch **JT - RHEL GitOps Reconciliation** from the AAP UI.

Expected outcome: All four hosts have identical core configuration.

### Phase 2: Group-specific state (role-based divergence)

Each group declares its role-specific requirements in `group_vars/<group>/`. The playbook merges these with the baseline.

- `web_servers`: HTTP/HTTPS firewall rules, web-optimized kernel tuning (`tcp_tw_reuse`, high `somaxconn`), `/var/www` LVM volume
- `database_servers`: PostgreSQL port restricted to the app subnet, database-optimized kernel tuning (shared memory, dirty pages), `/var/lib/pgsql` and WAL volumes
- `app_servers`: Ports 8080/9090, high `file-max` and `nr_open`

Commit the group_vars changes and push, then launch the job template from AAP.

Expected outcome: Each host now reflects its role-specific configuration on top of the baseline.

### Phase 3: Host-specific overrides (individual identity)

Each host declares its unique identity: MAC addresses, static internal IPs, and specific disk bindings. Commit, push, and launch the job template.

### Phase 4: Git push triggers reconciliation

Push the repository to Git and launch **JT - RHEL GitOps Reconciliation** from the AAP UI. The job runs `site.yml` against all hosts. Any drift since the last run is corrected.

### Phase 5: Demonstrate drift correction

Simulate unauthorized manual change:

```bash
ssh web-01 sudo firewall-cmd --add-port=6666/tcp
```

Re-run reconciliation:

```bash
ansible-playbook site.yml
```

The unauthorized port is removed — Git state wins.
