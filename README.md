# Automated Linux Hardening with Ansible

I built this playbook to stop setting up fresh Ubuntu servers by hand. It takes a clean Ubuntu Server node and handles the basic provisioning and security hardening automatically from a separate Ansible control node.

## Lab Setup
- **Control node:** `homelab-ubuntu-main` (Ubuntu Server running Ansible)
- **Target node:** `target-srv-01` (fresh Ubuntu Server VM on a VirtualBox bridged network)

## What it does
- **Base packages:** updates the `apt` cache and installs a few essentials (`curl`, `git`, `htop`, `tmux`).
- **SSH hardening:** turns off root login (`PermitRootLogin no`) and password authentication (`PasswordAuthentication no`), so only key-based SSH works. Checks the config with `sshd -t` before restarting the service so I don't accidentally lock myself out.
- **Firewall (UFW):** blocks incoming traffic by default, allows outgoing, opens `22/tcp`, and enables the firewall.
- **Fail2ban:** sets up an `sshd` jail (`maxretry = 5`, `bantime = 1h`) and makes sure the service is running.
- **Unattended upgrades:** keeps security updates enabled and active.

## How to run it
```bash
# Check SSH/Ansible connectivity
ansible all -m ping

# Run the playbook (prompts for the target's sudo password)
ansible-playbook playbook.yml -K

## Proof of execution

### Idempotency check
Running the playbook a second time changes nothing (`ok=12`, `changed=0`, `failed=0`), confirming the server is already in the desired state.

![Ansible Idempotency Check](assets/idempotency-check.png)

### Live verification
Quick check on `target-srv-01` confirming UFW is active (only port 22 open), Fail2ban's `sshd` jail is running, and SSH hardening is applied.

![Hardening Verification](assets/hardening-verification.png)
