# Procedures

## Demo flow

### Phase 0: Environment setup (lab/dev mode)

When `demo_manage_infrastructure: true`, start by provisioning the demo infrastructure:

```bash
ansible-playbook playbooks/setup/01_generate_keys.yml
ansible-playbook playbooks/setup/02_provision_vms.yml
ansible-playbook playbooks/setup/03_populate_facts.yml
```

Update `inventory.yml` with the management IPs shown by `03_populate_facts.yml`, then edit each host's `host_vars/<host>/network.yml` to set the static internal IP.

### Phase 1: Baseline deployment (fleet-wide state)

All RHEL VMs are converged to a common baseline. Every host gets identical SSH hardening, sudo policy, chrony, firewall defaults, kernel baseline, and a standard `/data` LVM volume.

```bash
ansible-playbook site.yml
```

Expected outcome: All four hosts have identical core configuration. Confirm by checking SSH config, firewall zones, chrony status, and `/data` mount point on any host.

### Phase 2: Group-specific state (role-based divergence)

Each group declares its role-specific requirements in `group_vars/<group>/`. The playbook merges these with the baseline:

- `web_servers`: HTTP/HTTPS firewall rules, web-optimized kernel tuning (`tcp_tw_reuse`, high `somaxconn`), `/var/www` LVM volume
- `database_servers`: PostgreSQL port restricted to the app subnet, database-optimized kernel tuning (shared memory, dirty pages), `/var/lib/pgsql` and WAL volumes
- `app_servers`: Ports 8080/9090, high `file-max` and `nr_open`

Show the diff in Git before running:

```bash
git diff HEAD~1 -- group_vars/
ansible-playbook site.yml
```

Expected outcome: Each host now reflects its role-specific configuration on top of the baseline.

### Phase 3: Host-specific overrides (individual identity)

Each host declares its unique identity: MAC addresses, static internal IPs, and specific disk bindings.

```bash
ansible-playbook site.yml
```

### Phase 4: AAP reconciliation (GitOps loop)

Push the repository to Git:

```bash
git add . && git commit -m "Declare RHEL fleet state via System Roles" && git push
```

Apply AAP CasC:

```bash
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

In the AAP UI, launch **JT - RHEL GitOps Reconciliation**. The job runs `site.yml` against all hosts. Any drift since the last run is corrected.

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
