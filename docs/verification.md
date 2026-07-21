# Verification

## Automated verification

Run the verification playbook to validate the declared state has been applied:

```bash
ansible-playbook playbooks/verify.yml
```

A passing run shows all assertions green with no failures.

## Manual verification

### Check SSH hardening

```bash
ssh web-01 'sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|pubkeyauthentication"'
```

Expected output:
```
permitrootlogin no
passwordauthentication no
pubkeyauthentication yes
```

### Check firewall zones differ per group

```bash
# Web server — HTTP/HTTPS open
ssh web-01 'sudo firewall-cmd --list-services'

# Database server — PostgreSQL port
ssh db-01 'sudo firewall-cmd --list-ports'

# App server — App ports
ssh app-01 'sudo firewall-cmd --list-ports'
```

### Check role-specific kernel parameters

```bash
# Web server — high somaxconn
ssh web-01 'sudo sysctl net.core.somaxconn'

# Database server — low swappiness, high shared memory
ssh db-01 'sudo sysctl vm.swappiness kernel.shmmax'

# App server — high file-max
ssh app-01 'sudo sysctl fs.file-max'
```

### Check role-specific storage mounts

```bash
# Web server
ssh web-01 'df -h /var/www'

# Database server
ssh db-01 'df -h /var/lib/pgsql /var/lib/pgsql/wal'

# App server
ssh app-01 'df -h /opt/app'
```

### Check fleet-wide baseline across all hosts

```bash
# Every host should have /data
ansible -i inventory.yml all -m ansible.builtin.shell -a "df -h /data; chronyc tracking | head -3"
```

## Drift detection verification

1. Manually add a firewall rule on any host: `ssh web-01 sudo firewall-cmd --add-port=9999/tcp`
2. Run `ansible-playbook site.yml`
3. The unauthorized port 9999 should be removed — GitOps state wins

## References

- [redhat.rhel_system_roles collection](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/index.html)
- [redhat.rhel_system_roles.network role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/network_role.html)
- [redhat.rhel_system_roles.storage role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/storage_role.html)
- [redhat.rhel_system_roles.sshd role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/sshd_role.html)
- [redhat.rhel_system_roles.firewall role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/firewall_role.html)
- [redhat.rhel_system_roles.kernel_settings role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/kernel_settings_role.html)
- [redhat.rhel_system_roles.timesync role](https://docs.ansible.com/ansible/latest/collections/redhat/rhel_system_roles/timesync_role.html)
