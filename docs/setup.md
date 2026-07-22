# Setup

## Environment requirements

- Red Hat Ansible Automation Platform 2.6+
- OpenShift cluster with KubeVirt / OpenShift Virtualization installed
- RHEL 9 DataSource available in OpenShift (default: `rhel9` in `openshift-virtualization-os-images`)
- AAP execution environment with network access to the OpenShift API and provisioned VMs
- Git repository reachable from AAP for project sync

## Install collections

From the artifact root:

```bash
cp ansible.cfg.example ansible.cfg
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

## Configure demo_variables.yml

```bash
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml
```

Edit `group_vars/all/demo_variables.yml`:
- Set `aap_hostname` to your AAP controller URL
- Set `demo_project_scm_url` and `demo_project_scm_branch` for your Git repository
- Set `openshift_api_url` to your OpenShift cluster API URL
- Set `openshift_vm_namespace` to the namespace where VMs will be created
- Optionally change `openshift_vm_datasource_name` (rhel9 or rhel10) and `openshift_vm_storage_size`

### Deployment mode

Set `demo_manage_infrastructure: true` for lab/dev (full provisioning + reconciliation). Set `demo_manage_infrastructure: false` for customer/PoC where VMs already exist — only the reconciliation job template is created in AAP.

## Vault setup

```bash
cp vault.yml.example vault.yml
ansible-vault encrypt vault.yml
```

Edit the encrypted file and set:
- `vault_controller_username` and `vault_controller_password` — AAP credentials
- `vault_openshift_token` — OpenShift API token (required when `demo_manage_infrastructure: true`)

```bash
ansible-vault edit vault.yml
```

Any playbook that reads vault secrets must include the vault decrypt flag:

```bash
ansible-playbook ... --vault-id @prompt
```

## Generate SSH keypair

```bash
ansible-playbook playbooks/setup/01_generate_keys.yml
```

This creates `files/demo_key` and `files/demo_key.pub` (both gitignored). The public key is injected into VMs via cloud-init. The private key path is referenced by the AAP credential.

## Provision VMs (lab/dev mode)

```bash
ansible-playbook playbooks/setup/02_provision_vms.yml --vault-id @prompt
```

Creates four RHEL 9 VMs from the OpenShift DataSource template. Each VM gets two network interfaces:
- `default` — management (DHCP from pod network)
- `internal` — bridge for static intrafleet communication

## Populate facts from provisioned VMs

```bash
ansible-playbook playbooks/setup/03_populate_facts.yml --vault-id @prompt
```

Queries each VM via KubeVirt API and auto-populates:
- `host_vars/<host>/network.yml` — MAC addresses for both interfaces
- `inventory.yml` — management IPs extracted from VMI status (pod network)

## Set static internal IPs

Edit each `host_vars/<host>/network.yml` and replace `CHANGE_ME_INTERNAL_IP/24` with a static IP on the Multus VLAN subnet for the `static_internal` interface.

## Push to Git

After populating facts and setting static IPs, commit and push so AAP can sync the repository:

```bash
git add . && git commit -m "Populated VM facts and network config" && git push
```

## Apply AAP Configuration as Code

```bash
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

Creates organization, inventory, project, credentials, and job templates. When `demo_manage_infrastructure: true`, also creates provisioning and teardown job templates.

The reconciliation runs on AAP, not from your laptop. AAP can reach the VMs over their pod network IPs.

## Launch reconciliation

Open the AAP UI, navigate to **Resources > Templates**, and launch **JT - RHEL GitOps Reconciliation**. The playbook runs `site.yml` against all four hosts in the inventory.

## Cleanup

Remove VMs (lab/dev mode):

```bash
ansible-playbook playbooks/cleanup/01_remove_vms.yml
```

Remove AAP objects:

```bash
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```
