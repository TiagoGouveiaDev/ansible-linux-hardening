# Automated Linux Hardening with Ansible

Idempotent Ansible playbook to provision and harden fresh Ubuntu Server nodes from a dedicated control node. Built to stop setting up homelab VMs by hand and ensure every new server starts from a consistent, locked-down baseline.

## Lab Architecture
* **Control Node:** `homelab-ubuntu-main` (Ubuntu Server running Ansible)
* **Managed Node:** `target-srv-01` (Fresh Ubuntu Server VM in VirtualBox on a Bridged network)

## What It Automates
* **Base Provisioning:** Updates the `apt` cache and installs essential sysadmin tools (`curl`, `git`, `htop`, `tmux`).
* **SSH Hardening:** Disables direct root login (`PermitRootLogin no`) and password authentication (`PasswordAuthentication no`), enforcing key-based access only. Validates syntax with `sshd -t` before restarting the service to prevent lockouts.
* **Firewall (UFW):** Sets default policies to deny incoming and allow outgoing, explicitly allowing SSH (`22/tcp`) before enabling the firewall.
* **Intrusion Prevention (Fail2ban):** Configures and enables a custom `sshd` jail (`maxretry = 5`, `bantime = 1h`).
* **Automated Security Updates:** Ensures `unattended-upgrades` is enabled and running.

## How I Built It
1. Spun up two separate Ubuntu Server VMs in VirtualBox using a **Bridged** network so they act like independent hosts on my LAN.
2. Configured **key-based SSH authentication** from `homelab-ubuntu-main` to `target-srv-01` instead of relying on passwords.
3. Wrote `playbook.yml` using idempotent Ansible modules, adding handlers to validate SSH config (`sshd -t`) before restarting `sshd` and opening port `22/tcp` before enabling UFW to avoid lockouts.
4. Verified idempotency by running the playbook a second time (`changed=0`) and checked live service states directly via Ansible ad-hoc commands.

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
