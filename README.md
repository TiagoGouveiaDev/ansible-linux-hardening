# Automated Linux Hardening & Provisioning with Ansible

Idempotent Ansible playbook designed to provision and harden a fresh Ubuntu Server (`26.04 LTS`) node from a dedicated control node.

## Architecture
- **Control Node:** `homelab-ubuntu-main` (Ubuntu Server running Ansible)
- **Managed Node:** `target-srv-01` (Fresh Ubuntu Server in VirtualBox Bridged network)

## What the Playbook Automates
- **Base Provisioning:** Updates `apt` cache and installs essential sysadmin tools (`curl`, `git`, `htop`, `tmux`).
- **SSH Hardening:** Disables direct root login (`PermitRootLogin no`) and password authentication (`PasswordAuthentication no`), enforcing key-based access only.
- **Firewall (UFW):** Sets default policy to deny incoming / allow outgoing, explicitly allowing SSH (`22/tcp`) before enabling the firewall.
- **Intrusion Prevention (Fail2ban):** Installs and enables a custom `sshd` jail (`maxretry = 5`, `bantime = 1h`).
- **Automated Security Updates:** Ensures `unattended-upgrades` is enabled and running.

## Usage
```bash
# Test connectivity
ansible all -m ping

# Run the hardening playbook
ansible-playbook playbook.yml -K
