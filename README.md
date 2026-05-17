# ansible-infrastructure-automation

> Production-grade Ansible automation for Linux infrastructure configuration, security hardening, and application deployment. Designed to complement Terraform-based provisioning ([cloud-infrastructure](https://github.com/YOUR_USERNAME/cloud-infrastructure)).

## Overview

This repository covers the **configuration management** layer of the infrastructure stack — everything that happens *after* a VM is provisioned:

```
Terraform (cloud-infrastructure)  →  Ansible (this repo)  →  Prometheus/Grafana (infra-monitoring-stack)
       [Provision]                        [Configure]                    [Observe]
```

## What's Automated

| Playbook | Purpose |
|---|---|
| `bootstrap.yml` | Initial server setup — user accounts, SSH hardening, hostname, NTP |
| `hardening.yml` | CIS Benchmark Level 1 hardening for Ubuntu 22.04 |
| `monitoring-agents.yml` | Deploy node_exporter + configure Prometheus scrape targets |
| `patch-management.yml` | Unattended security patching with pre/post validation |
| `site.yml` | Full stack orchestration — runs all roles in correct order |

## Role Summary

| Role | Description |
|---|---|
| `common` | Base OS config: packages, users, sysctl tuning, NTP, motd |
| `security-hardening` | SSH, auditd, PAM, UFW firewall, kernel hardening, fail2ban |
| `node-exporter` | Prometheus node_exporter install + systemd service |
| `docker` | Docker CE install, daemon config, log rotation |

## Quick Start

```bash
# 1. Install dependencies
pip install ansible ansible-lint
ansible-galaxy install -r requirements.yml

# 2. Configure inventory
cp inventory/staging/hosts.yml.example inventory/staging/hosts.yml
# Edit with your hosts

# 3. Test connectivity
ansible all -i inventory/staging -m ping

# 4. Bootstrap new servers
ansible-playbook -i inventory/staging playbooks/bootstrap.yml --ask-vault-pass

# 5. Full stack deploy
ansible-playbook -i inventory/production playbooks/site.yml --ask-vault-pass
```

## Vault Usage

Secrets are stored with `ansible-vault`. Never commit plaintext credentials.

```bash
# Encrypt a variable file
ansible-vault encrypt group_vars/production/vault.yml

# Edit in place
ansible-vault edit group_vars/production/vault.yml

# Run playbook with vault
ansible-playbook site.yml --ask-vault-pass
# or with vault password file (CI/CD)
ansible-playbook site.yml --vault-password-file ~/.vault_pass
```

## Requirements

- Ansible >= 2.14
- Python >= 3.10 on control node
- Target: Ubuntu 22.04 LTS / Debian 12
- SSH key-based auth to managed nodes

## Related Repos

- [cloud-infrastructure](https://github.com/YOUR_USERNAME/cloud-infrastructure) — Terraform/GCP provisioning
- [infra-monitoring-stack](https://github.com/YOUR_USERNAME/infra-monitoring-stack) — Prometheus/Grafana
- [incident-runbooks](https://github.com/YOUR_USERNAME/incident-runbooks) — Operational runbooks
