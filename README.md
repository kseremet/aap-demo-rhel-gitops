![Status](https://img.shields.io/badge/Status-WIP-yellow)
![Red Hat AAP](https://img.shields.io/badge/AAP-2.6+-red)
![CasC](https://img.shields.io/badge/CasC-infra.aap__configuration-blue)
![Collection](https://img.shields.io/badge/Collection-redhat.rhel__system__roles-certified)

# RHEL GitOps: Declarative Fleet Management with System Roles

## Introduction

This demo shows Linux administrators how to replace imperative server configuration (manual SSH commands, ad-hoc scripts) with a GitOps workflow where RHEL state is declared entirely in Git via Red Hat Certified System Roles, and Ansible Automation Platform acts as the reconciliation engine.

The mental model mirrors how Kubernetes operators already manage infrastructure: **Linux = K8s**, **RHEL System Roles = CRDs/Operators**, and **AAP = ArgoCD**. Instead of running commands on each server, admins declare the desired configuration in Git, and AAP continuously reconciles the fleet to that declared state.

## Quick start

### Lab/dev mode (fully self-sufficient)

```bash
cp ansible.cfg.example ansible.cfg
ansible-galaxy collection install -r collections/requirements.yml -p collections
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml
cp vault.yml.example vault.yml && ansible-vault encrypt vault.yml
# Edit demo_variables.yml and vault.yml with your values
ansible-playbook playbooks/setup/01_generate_keys.yml
ansible-playbook playbooks/setup/02_provision_vms.yml --vault-id @prompt
ansible-playbook playbooks/setup/03_populate_facts.yml --vault-id @prompt
# Set static internal IPs in each host_vars/<host>/network.yml
git add . && git commit -m "Populated VM facts" && git push
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
# Launch JT - RHEL GitOps Reconciliation from the AAP UI
```

### Customer/PoC mode (pre-existing VMs)

```bash
cp ansible.cfg.example ansible.cfg
ansible-galaxy collection install -r collections/requirements.yml -p collections
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml
# Set demo_manage_infrastructure: false
cp vault.yml.example vault.yml && ansible-vault encrypt vault.yml
# Edit inventory.yml with existing VM IPs
# Edit host_vars/*/network.yml with MACs and internal IPs
ansible-playbook site.yml
```

See [docs/setup.md](docs/setup.md) for detailed environment requirements and configuration.

## Scenario overview

A Linux team manages a fleet of RHEL 9 servers serving three distinct roles:

| Role | Hosts | System Roles controlling state |
|---|---|---|
| Web servers | web-01, web-02 | firewall, storage, kernel_settings |
| Database servers | db-01 | firewall, storage, kernel_settings |
| Application servers | app-01 | firewall, storage, kernel_settings |

All hosts share a fleet-wide baseline (SSH hardening, sudo, chrony, kernel baseline, standard `/data` volume). Each role then declares group-specific configuration on top: web servers open HTTP/HTTPS and tune TCP parameters; database servers restrict PostgreSQL access, tune shared memory, and provision WAL volumes; application servers open REST ports and raise file descriptor limits. Individual hosts declare their unique identity (static IPs, disk bindings).

The three-tier variable hierarchy maps directly to GitOps layering:

| Tier | Ansible layer | K8s analogy |
|---|---|---|
| Fleet baseline | `group_vars/all/` | Cluster-wide defaults (CRD defaults) |
| Role-specific | `group_vars/<group>/` | Namespace-level config |
| Host identity | `host_vars/<host>/` | Pod-level specifics |

## Architecture

```mermaid
flowchart TD
    subgraph Git["Git Repository"]
        direction TB
        GV["group_vars/<br/>all / web_servers / database_servers / app_servers"]
        HV["host_vars/<br/>web-01 / web-02 / db-01 / app-01"]
        INV["inventory.yml"]
        SP["site.yml"]
        SETUP["playbooks/setup/<br/>01_generate_keys<br/>02_provision_vms<br/>03_populate_facts"]
        CLNUP["playbooks/cleanup/<br/>01_remove_vms"]
    end

    subgraph OCP["OpenShift / KubeVirt"]
        direction LR
        W1VM["web-01-gitops<br/>VirtualMachine"]
        W2VM["web-02-gitops<br/>VirtualMachine"]
        D1VM["db-01-gitops<br/>VirtualMachine"]
        A1VM["app-01-gitops<br/>VirtualMachine"]
        DS["RHEL9 DataSource"]
    end

    subgraph AAP["Ansible Automation Platform"]
        direction TB
        PRJ["Project<br/>rhel-gitops-repo"]
        INV2["Inventory<br/>RHEL Fleet"]
        JTR["Job Template<br/>JT - RHEL GitOps Reconciliation"]
        JT_PROV["Job Templates (infra)<br/>Generate Keys · Provision VMs<br/>Populate Facts · Remove VMs"]
        CRED["Credential<br/>RHEL SSH Key"]
        PRJ --> JTR
        PRJ --> JT_PROV
        INV2 --> JTR
        INV2 --> JT_PROV
        CRED --> JTR
        CRED --> JT_PROV
    end

    subgraph Fleet["RHEL 9 Fleet"]
        direction LR
        subgraph WS["web_servers"]
            W1["web-01<br/>HTTP/HTTPS<br/>web kernel tuning<br/>lv_www"]
            W2["web-02<br/>HTTP/HTTPS<br/>web kernel tuning<br/>lv_www"]
        end
        subgraph DS2["database_servers"]
            D1["db-01<br/>PostgreSQL port<br/>DB kernel tuning<br/>lv_db_data / lv_db_wal"]
        end
        subgraph AS["app_servers"]
            A1["app-01<br/>Ports 8080/9090<br/>High file-max<br/>lv_app_data"]
        end
    end

    subgraph Roles["RHEL System Roles"]
        direction LR
        R1["timesync"]
        R2["network"]
        R3["storage"]
        R4["sshd"]
        R5["sudo"]
        R6["firewall"]
        R7["kernel_settings"]
    end

    Git -- "git push triggers<br/>scm_update_on_launch" --> AAP
    AAP -- "setup playbooks<br/>provision VMs" --> OCP
    OCP -- "VMs become<br/>target hosts" --> Fleet
    AAP -- "site.yml applies<br/>System Roles" --> Fleet
    Fleet -- "drift detected<br/>on next reconciliation" --> AAP
    AAP -- "imports" --> Roles
```

### Provisioning flow (lab/dev mode)

| Step | Playbook | Action |
|---|---|---|
| 1 | `01_generate_keys.yml` | Generates ED25519 SSH keypair into `files/` (gitignored) |
| 2 | `02_provision_vms.yml` | Creates 4 KubeVirt VMs from RHEL DataSource, injects public key via cloud-init |
| 3 | `03_populate_facts.yml` | Queries VMs for MACs, auto-populates `host_vars/<host>/network.yml` |
| — | Manual | Update `inventory.yml` management IPs, set static internal IPs |

The reconciliation loop works as follows:

1. An admin commits a change to group_vars or host_vars in Git (e.g., opening a new firewall port for web servers).
2. AAP syncs the project and launches the reconciliation job template.
3. `site.yml` runs: `tasks/prepare_vars.yml` merges baseline, group, and host dicts into role-compatible lists.
4. Each RHEL System Role applies its declared state to every host in the fleet.
5. The fleet converges to match the Git state. Any manual drift is undone.

## Repository structure

| Directory | Purpose |
|---|---|
| `group_vars/all/` | Fleet-wide baseline (SSH, sudo, chrony, firewall, kernel, storage) and CasC variables |
| `group_vars/web_servers/` | Web server group overlay (HTTP, web kernel tuning, web volume) |
| `group_vars/database_servers/` | Database group overlay (PostgreSQL, DB kernel tuning, DB volumes) |
| `group_vars/app_servers/` | App server group overlay (app ports, file descriptor tuning, app volume) |
| `host_vars/` | Host-specific identity (static IPs, MAC addresses, disk-by-id bindings) |
| `templates/` | Jinja2 templates (host network config auto-population) |
| `tasks/` | Variable preparation — dict-to-list merge and transform layer |
| `playbooks/setup/` | VM provisioning playbooks (key generation, VM creation, fact collection) |
| `playbooks/cleanup/` | VM teardown |
| `playbooks/` | AAP CasC apply/remove, verification smoke tests |
| `collections/` | Collection dependencies |
| `docs/` | Setup, procedures, verification, testing log |

## Prerequisites

| Requirement | Details |
|---|---|
| AAP version | 2.6+ |
| RHEL version | 9.3+ on all targets (provisioned from OpenShift DataSource `rhel9` or `rhel10`) |
| OpenShift | Cluster with KubeVirt / OpenShift Virtualization (lab/dev mode) |
| VMs | 4: web-01, web-02, db-01, app-01 (auto-provisioned in lab/dev mode) |
| Storage | Second disk on each VM for group-specific LVM volumes |
| Network | AAP execution environment reachable to OpenShift API and all VMs |
| Git | Remote repository reachable from AAP for project sync |

### Collections

| Collection | Tier | Purpose |
|---|---|---|
| `redhat.rhel_system_roles` | certified | Declarative OS configuration roles |
| `infra.aap_configuration` | validated | AAP Configuration as Code |
| `ansible.controller` | certified | Direct AAP object management (cleanup) |
| `kubevirt.core` | certified | KubeVirt VM provisioning and fact queries |
| `kubernetes.core` | certified | OpenShift API connectivity (`k8s_info`) |
| `community.crypto` | community | SSH keypair generation |

## Step-by-step deployment

1. Clone this repository to your AAP project source.
2. Copy and edit configuration files (see [docs/setup.md](docs/setup.md)).
3. Encrypt secrets with `ansible-vault encrypt vault.yml`.
4. Run `ansible-playbook playbooks/aap_config.yml --vault-id @prompt` to create AAP objects.
5. Launch **JT - RHEL GitOps Reconciliation** from the AAP UI or API.

For manual CLI-driven runs, see [docs/procedures.md](docs/procedures.md).

## Running the demo

### CLI mode

```bash
ansible-playbook site.yml
```

### AAP mode

After CasC is applied, launch the job template from **Resources > Templates > JT - RHEL GitOps Reconciliation**. The job runs `site.yml` against all hosts defined in `inventory.yml`.

### Demo phases

1. **Baseline** — All hosts converge to the same fleet-wide state.
2. **Group specialization** — Each group declares role-specific config in Git; AAP applies it.
3. **Host identity** — Individual static IPs and disk bindings are assigned.
4. **Drift correction** — Simulate a manual change on a host; re-run the job to prove GitOps state wins.

Full step-by-step instructions in [docs/procedures.md](docs/procedures.md).

## Deployment modes

This demo supports two modes controlled by `demo_manage_infrastructure` in `demo_variables.yml`:

| Mode | Flag | AAP objects created |
|---|---|---|
| Lab/dev | `true` (default) | Provisioning, teardown, and reconciliation job templates |
| Customer/PoC | `false` | Reconciliation job template only |

In customer/PoC mode, VMs are expected to already exist. Only the reconciliation job template is created. The OpenShift connection variables and `vault_openshift_token` are not required.

## Job templates

### Core (always deployed)

| Name | Playbook | Purpose |
|---|---|---|
| JT - RHEL GitOps Reconciliation | `site.yml` | Reconcile fleet to declared Git state |

### Infrastructure (lab/dev only — `demo_manage_infrastructure: true`)

| Name | Playbook | Purpose |
|---|---|---|
| JT - Generate SSH Keypair | `playbooks/setup/01_generate_keys.yml` | Generate ED25519 keypair for VM access |
| JT - Provision RHEL VMs | `playbooks/setup/02_provision_vms.yml` | Create 4 KubeVirt VMs from DataSource |
| JT - Populate VM Facts | `playbooks/setup/03_populate_facts.yml` | Query MACs and IPs, populate host_vars |
| JT - Remove RHEL VMs | `playbooks/cleanup/01_remove_vms.yml` | Delete all demo VMs |

## Workflows

This demo uses a single job template. No workflow is required — the reconciliation is a single-playbook operation. The `scm_update_on_launch: true` setting on the project ensures the latest Git state is always used.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `kubevirt_vm` fails with "Unauthorized" | OpenShift token expired or invalid | Regenerate token: `oc whoami -t` and update `vault_openshift_token` in vault.yml |
| VM stuck in "Provisioning" state | DataVolume not bound to PVC | Check DataVolume status in OpenShift: `oc get dv -n <namespace>` |
| Network role fails with "no matches for kind" | nmstate provider not installed | Install `nmstate` on target: `dnf install nmstate` |
| Storage role fails with "no disks found" | Disk by-id path incorrect | Verify with `ls -la /dev/disk/by-id/` on the host and update `host_vars/<host>/storage.yml` |
| Firewall role reports duplicate entries | Dict key collision from merge | Add a unique key suffix to the group or host overlay dict entry |
| SSH connection hangs after network role | Interface change interrupted connectivity | The site.yml `wait_for_connection` task handles this; increase timeout if needed |
| `03_populate_facts.yml` returns empty MACs | VM interfaces not yet reported by KubeVirt agent | Wait for guest agent to report; re-run the playbook |

## License

Refer to the repository's top-level license file.

## Cleanup

Remove AAP objects created by this demo:

```bash
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```
