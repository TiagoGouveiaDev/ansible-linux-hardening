# Automated Linux Hardening with Ansible

Idempotent Ansible playbook to provision and harden fresh Ubuntu Server nodes from a dedicated control node. Built to eliminate repetitive manual setup and ensure every new VM in my homelab starts from a consistent, locked-down baseline.

## Lab Architecture
* **Control Node:** `homelab-ubuntu-main` (Ubuntu Server running Ansible)
* **Managed Node:** `target-srv-01` (Fresh Ubuntu Server VM on a VirtualBox bridged network)

## What It Automates
* **Base Provisioning:** Updates the `apt` cache and installs essential sysadmin tools (`curl`, `git`, `htop`, `tmux`).
* **SSH Hardening:** Disables direct root login (`PermitRootLogin no`) and password authentication (`PasswordAuthentication no`), enforcing key-based access only. Validates config syntax with `sshd -t` before restarting the service to prevent lockouts.
* **Firewall (UFW):** Sets default policies to deny incoming and allow outgoing, explicitly opening SSH (`22/tcp`) before enabling the firewall.
* **Intrusion Prevention (Fail2ban):** Configures and enables a custom `sshd` jail (`maxretry = 5`, `bantime = 1h`).
* **Automated Security Updates:** Ensures `unattended-upgrades` is enabled and running.

## Repository Structure
```text
.
├── ansible.cfg          # Ansible defaults (inventory path, host key checking)
├── inventory/
│   └── hosts.ini        # Target server inventory
├── assets/              # Execution and verification screenshots
└── playbook.yml         # Main provisioning and hardening playbook
```

## Usage
```bash
# Test SSH & Ansible connectivity
ansible all -m ping

# Run the hardening playbook (prompts for the target's sudo password)
ansible-playbook playbook.yml -K
```

## Verification & Proof of Execution

### 1. Idempotency Check (`changed=0`)
Re-running the playbook against an already hardened node produces zero changes (`ok=12`, `changed=0`, `unreachable=0`, `failed=0`), confirming full idempotency.

![Ansible Idempotency Check](assets/idempotency-check.png)

### 2. Live Hardening Verification
Ad-hoc verification on `target-srv-01` confirming UFW is active (allowing only `22/tcp`), Fail2ban's `sshd` jail is running, and SSH hardening directives are applied.

![Hardening Verification](assets/hardening-verification.png)
