# Architecture

## Infrastructure Automation Stack

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Control Node (local / CI)                    │
│                     ansible-infrastructure-automation               │
└──────────────┬──────────────────────────────────┬───────────────────┘
               │ SSH (key auth)                   │ SSH (key auth)
    ┌──────────▼──────────┐             ┌─────────▼──────────┐
    │     webservers      │             │     dbservers       │
    │  web-01 / web-02    │             │  db-01 (primary)    │
    │  nginx + docker     │             │  db-02 (replica)    │
    │  node_exporter :9100│             │  node_exporter :9100│
    └─────────────────────┘             └────────────────────-┘
               │                                  │
               └──────────────┬───────────────────┘
                              │ scrape :9100
                   ┌──────────▼──────────┐
                   │      monitoring     │
                   │      mon-01         │
                   │  Prometheus+Grafana │
                   │  (infra-monitoring- │
                   │       stack)        │
                   └─────────────────────┘
```

## Role Dependencies

```
site.yml
├── common          → base packages, sysctl, NTP, MOTD, logging
├── security-hardening
│   ├── ssh         → sshd_config hardening
│   ├── ufw         → firewall rules from group_vars
│   ├── auditd      → CIS audit rules
│   ├── fail2ban    → brute force protection
│   └── pam         → password policy
├── node-exporter   → Prometheus metrics agent
└── docker          → Docker CE (webservers only)
```

## Execution Order

1. `bootstrap.yml` — run once with cloud provider default user
2. `hardening.yml` — CIS baseline (or via `site.yml`)
3. `site.yml` — full idempotent apply (can re-run safely)
4. `monitoring-agents.yml` — after Prometheus is up
5. `patch-management.yml` — scheduled (cron / CI) for security updates

## Vault Structure

```
group_vars/
├── all.yml              # plaintext vars
├── production/
│   ├── vars.yml         # plaintext production vars
│   └── vault.yml        # ansible-vault encrypted secrets
└── staging/
    ├── vars.yml
    └── vault.yml
```
