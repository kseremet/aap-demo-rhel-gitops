# Testing log

Tracks testing progress for this demo. Update after each session. For procedural verification steps, see [verification.md](verification.md).

**Status values:** `Not tested` · `Pass` · `Partial` · `Fail` · `Blocked`

## Status summary

### Entry playbooks

| Component | Status | Last tested | Notes |
|---|---|---|---|
| CasC apply (`aap_config.yml`) | Not tested | — | |
| CasC cleanup (`aap_cleanup.yml`) | Not tested | — | |
| Smoke test (`verify.yml`) | Not tested | — | |

### Setup playbooks

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Generate keys (`playbooks/setup/01_generate_keys.yml`) | Not tested | — | |
| Provision VMs (`playbooks/setup/02_provision_vms.yml`) | Not tested | — | |
| Populate facts (`playbooks/setup/03_populate_facts.yml`) | Not tested | — | |

### Cleanup playbooks

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Remove VMs (`playbooks/cleanup/01_remove_vms.yml`) | Not tested | — | |

### Site playbook

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Fleet reconciliation (`site.yml`) | Not tested | — | |
| Variable preparation (`tasks/prepare_vars.yml`) | Not tested | — | |

### Execution environments

| Component | Status | Last tested | Notes |
|---|---|---|---|
| EE build and push | Not tested | — | Optional; only needed if default EE lacks kubernetes.core |

### Inventories

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Static inventory (`inventory.yml`) | Not tested | — | 4 hosts across 3 groups |

### Job templates

| Component | Status | Last tested | Notes |
|---|---|---|---|
| JT - RHEL GitOps Reconciliation | Not tested | — | |
| JT - Generate SSH Keypair | Not tested | — | Infra — lab/dev only |
| JT - Provision RHEL VMs | Not tested | — | Infra — lab/dev only |
| JT - Populate VM Facts | Not tested | — | Infra — lab/dev only |
| JT - Remove RHEL VMs | Not tested | — | Infra — lab/dev only |

## Open issues

- None
