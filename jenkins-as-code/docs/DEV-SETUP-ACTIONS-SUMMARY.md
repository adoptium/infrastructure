# Jenkins Dev Instance Trial: End-to-End Actions & Implementation Summary

This document provides a comprehensive, chronological record of all manual and automated actions taken to stand up the **Adoptium Development Jenkins Master** (`adopt-jenkins-dev.uksouth.cloudapp.azure.com`) from scratch and restore production state using infrastructure-as-code.

---

## 1. Instance Architecture & Specification

| Component | Specification / Value |
|---|---|
| **Cloud Provider & Region** | Microsoft Azure / `uksouth` |
| **Public FQDN** | `adopt-jenkins-dev.uksouth.cloudapp.azure.com` |
| **Public IPv4** | `172.187.168.30` |
| **Operating System** | Ubuntu 24.04.1 LTS (Noble Numbat) - Kernel `6.8.0-1018-azure` |
| **Compute / Memory** | Standard Azure VM (16 GB RAM, 4 vCPUs) |
| **Storage Layout** | • OS Disk (`nvme0n2`): 128 GB (`/`, `/boot`, `/boot/efi`)<br>• Dedicated Data Disk (`nvme0n1`): 256 GB mounted at `/home/jenkins` (`ext4`, UUID: `7608a15f-f8d2-41b7-be90-48ded02b06ce`) |
| **Java Runtime** | Eclipse Temurin OpenJDK 25 LTS (`25.0.5.1+2-LTS`) |
| **Jenkins Core Version** | **2.580.3 LTS** (matches production) |
| **Jenkins Home** | `/home/jenkins/.jenkins` (Heap sized to 8 GB) |
| **Reverse Proxy & TLS** | Nginx 1.24.0 + Let's Encrypt TLS (HTTP/2, TLS 1.2/1.3, HSTS) |
| **Access & Security** | SSH Key-only authentication + Fail2ban + Local admin auth (`disableSignup=true`) |

---

## 2. Chronological Actions Summary

```mermaid
flowchart TD
    S0[Step 0: Prerequisites & DNS] --> S1[Step 1: Format & Mount NVMe Disk]
    S1 --> S2[Step 2: Ansible Dev Inventory & Script Hardening]
    S2 --> S3[Step 3: Host Prep - Java 25 & User Setup]
    S3 --> S4[Step 4: Install Jenkins Core 2.580.3]
    S4 --> S5[Step 5: Prod Backup & Transfer]
    S5 --> S6[Step 6: Restore Config, Keys & Plugins]
    S6 --> S7[Step 7: Nginx Reverse Proxy & Let's Encrypt TLS]
    S7 --> S8[Step 8: Validation & Post-Boot Checks]
```

---

### Step 0: Decisions & Architecture Prerequisites
- **Core Version Align**: Verified production master was running Jenkins `2.580.3`. Updated `group_vars/all.yml` with version `2.580.3` and SHA-256 `39f69dbd41d78b050183684f81e2eb581bf032ed1c529e5d8fa8884b5fd062e2`.
- **Public Domain**: Configured Azure public DNS label: `adopt-jenkins-dev.uksouth.cloudapp.azure.com`.
- **Production Reference Configs**: Captured production Nginx configurations and snippets for reverse proxy parity.
- **Firewall Rules**: Azure NSG configured for inbound TCP `22`, `80`, and `443`. Port `8080` remains strictly internal.

---

### Step 1: Format & Mount Dedicated Data Disk (`/home/jenkins`)
*(Manual execution on target host)*
- Identified NVMe data disk device: `/dev/nvme0n1` (256 GB).
- Formatted file system: `mkfs.ext4 -L jenkinshome /dev/nvme0n1`.
- Retrieved filesystem UUID: `7608a15f-f8d2-41b7-be90-48ded02b06ce`.
- Configured persistent mount in `/etc/fstab`:
  ```fstab
  UUID=7608a15f-f8d2-41b7-be90-48ded02b06ce /home/jenkins ext4 defaults,nofail,x-systemd.device-timeout=30 0 2
  ```
- Mounted to `/home/jenkins` (`findmnt` confirmed ext4 on `nvme0n1`, 239 GB available).

---

### Step 2: Ansible Setup & Script Hardening
*(Ansible repository enhancements)*
- **Inventory & Extra Vars**:
  - Created `ansible/inventory-dev.yml` targeting `adopt-jenkins-dev` (`172.187.168.30`, `ansible_user: root`).
  - Created `ansible/vars-dev.yml` defining environment overrides (`jenkins_listen_address: 127.0.0.1`, `fail2ban_ignoreip`, `nginx_domain`).
  - Created local `ansible/ansible.cfg` to streamline host key handling and enable pipelining.
  - Refactored `setup-jenkins-host.yml` and `install-jenkins-server.yml` from `hosts: localhost` to `hosts: all` (F1).
- **Script Hardening**:
  - `backup-jenkins-app-config.sh`: Added `umask 077` (F6) and extended backup packaging to include Nginx configs (`nginx.tar.gz`).
  - `restore-jenkins-app-config.sh`:
    - Added `--no-start` flag (F4) for pre-boot cloud audits.
    - Added clean wipe of existing `plugins/` before extract (F5).
    - Enforced `<disableSignup>true</disableSignup>` when resetting OAuth (F15).
    - Added `restore-config-overrides.env` and template `.example` (F7).

---

### Step 3: Host Prep Playbook (`setup-jenkins-host.yml`)
*(Executed via Ansible from local machine)*
```bash
ansible-playbook -i inventory-dev.yml setup-jenkins-host.yml --tags setup,java,jenkins_user
ansible -i inventory-dev.yml adopt-jenkins-dev -m file -a "path=/home/jenkins owner=jenkins group=jenkins recurse=yes"
ansible-playbook -i inventory-dev.yml setup-jenkins-host.yml --tags security
```
- **Packages Installed**: Essential build tools, libraries, python, network utilities (~60 packages matching production).
- **Java Runtime**: Installed Eclipse Temurin JDK 25 LTS (`25.0.5.1+2-LTS`), set `JAVA_HOME` in `/etc/environment`.
- **User & Disk Ownership**: Created `jenkins` system user and group (UID/GID `1001`), assigned recursive ownership of `/home/jenkins`.
- **System Limits**: Updated `/etc/security/limits.conf` (`nofile: 1048576`, `nproc: unlimited`, `core: unlimited`).
- **Security Hardening**:
  - Configured `unattended-upgrades` (security updates only).
  - Configured `fail2ban` SSH jail (`maxretry=3`, `findtime=10m`, `bantime=1h`).
  - Enforced SSH hardening (disabled password authentication, key-only root and user login).

---

### Step 4: Jenkins Server Installation (`install-jenkins-server.yml`)
*(Executed via Ansible from local machine)*
```bash
ansible-playbook -i inventory-dev.yml install-jenkins-server.yml
```
- **Heap Sizing**: Auto-detected 16 GB RAM and calculated **8 GB** max heap (`-Xmx8G`).
- **WAR Installation**: Downloaded Jenkins `2.580.3` to `/opt/jenkins/jenkins.war` and validated SHA-256 checksum.
- **Service Configuration**: Rendered systemd service (`/etc/systemd/system/jenkins.service`) and default options (`/etc/default/jenkins`).
- **Setup Wizard Suppression**: Created `lastExecVersion` (2.580.3) and `UpgradeWizard.state` (done).
- **Service Verification**: Service enabled, started on `127.0.0.1:8080`, and verified responsive.

---

### Step 5: Production Backup & Transfer
*(Executed on production master and transfer)*
- Run backup on production master:
  ```bash
  sudo bash backup-jenkins-app-config.sh
  ```
  Generated `jenkins-app-backup-20261209-123818.tar.gz` (2.18 GB) containing:
  - `config.tar.gz` (core `config.xml`, `credentials.xml`, and 60+ plugin XMLs)
  - `secrets.tar.gz` (master decryption keys `master.key`, `hudson.util.Secret`)
  - `users.tar.gz` (user directory metadata)
  - `plugins.tar.gz` (installed plugin binaries and unpack trees)
- Tarball transferred to `/tmp/jenkins-app-backup-20261209-123818.tar.gz` on dev VM.

---

### Step 6: Restore with Overrides (`restore-jenkins-app-config.sh`)
*(Executed on dev VM)*
- Configured `/jenkins-scripts/restore-config-overrides.env`:
  ```bash
  JENKINS_URL="https://adopt-jenkins-dev.uksouth.cloudapp.azure.com/"
  JENKINS_ADMIN_EMAIL="admin@adoptium.net"
  ```
- Executed restore:
  ```bash
  ./restore-jenkins-app-config.sh /tmp/jenkins-app-backup-20261209-123818.tar.gz --blank-oauth --skip nodes crontab --no-start
  ```
- **Transformations Applied**:
  - Replaced GitHub OAuth security realm with `HudsonPrivateSecurityRealm` (`disableSignup=true`).
  - Granted `Hudson.Administer` to local `admin`.
  - Cleared build queue and blanked external Ansible Tower links.
  - Generated temporary secure admin password.
- **Cloud Audit (F13)**: Inspected `<clouds>` in `config.xml` (`orka`, `Azure`, `github-actions`). Confirmed queue was empty so no unwanted agent provisioning occurs.
- Started service: `systemctl start jenkins`.
- Verified login as `admin` via SSH port forwarding tunnel (`http://localhost:8080`).

---

### Step 7: Nginx Reverse Proxy, TLS & Auto-Renewal (`setup-nginx-jenkins.yml`)
*(Executed via Ansible from local machine)*
```bash
ansible-playbook -i inventory-dev.yml setup-nginx-jenkins.yml
```
- **Packages**: Installed `nginx`, `certbot`, `python3-certbot-nginx`.
- **ACME Challenge**: Configured webroot `/var/www/letsencrypt` and obtained Let's Encrypt certificate for `adopt-jenkins-dev.uksouth.cloudapp.azure.com`.
- **Nginx HTTPS Configuration** (`/etc/nginx/sites-available/jenkins.conf`):
  - HTTP (Port 80) → HTTPS (Port 443) 301 redirection.
  - TLS 1.2 and TLS 1.3 with modern cipher suites.
  - Security headers: HSTS (`max-age=31536000; includeSubDomains`), `X-Content-Type-Options: nosniff`, `X-XSS-Protection`.
  - Reverse proxy to `http://127.0.0.1:8080` with WebSocket support (`Upgrade`/`Connection`), disabled proxy buffering, and `client_max_body_size 300M`.
- **Auto-Renewal Cronjob**:
  - Configured daily renewal cronjob in `/etc/cron.d/certbot-renew` (`certbot renew --quiet --post-hook 'systemctl reload nginx'`).
  - Verified `certbot.timer` systemd timer active.
- **Live Endpoint Verified**: `https://adopt-jenkins-dev.uksouth.cloudapp.azure.com/login` (HTTP/2 200).

---

## 3. Findings & Resolution Status

| # | Finding / Challenge | Resolution | Status |
|---|---|---|---|
| **F1** | Playbooks hardcoded to `hosts: localhost` ignoring inventory. | Updated playbooks to `hosts: all` and created `inventory-dev.yml`. | **Fixed** |
| **F2** | Placeholder SSH key in defaults. | Added inventory overrides in `vars-dev.yml`. | **Fixed** |
| **F3** | `/home/jenkins` mount permissions initially `root:root`. | Added recursive chown to `jenkins:jenkins` in setup workflow. | **Fixed** |
| **F4** | Restore script auto-started Jenkins before cloud audit. | Added `--no-start` flag to `restore-jenkins-app-config.sh`. | **Fixed** |
| **F5** | Stale plugins could linger on restore. | Added clean wipe of `plugins/` before extract. | **Fixed** |
| **F6** | Backup tarball umask could leak master keys. | Added `umask 077` to `backup-jenkins-app-config.sh`. | **Fixed** |
| **F7** | Missing `restore-config-overrides.env.example`. | Added example configuration file to repository. | **Fixed** |
| **F11** | Nginx reverse proxy configuration missing from tooling. | Created `setup-nginx-jenkins.yml` and `templates/nginx-jenkins.conf.j2`. | **Fixed** |
| **F12** | Storage device name differences (NVMe vs SCSI). | Identified NVMe disk and mounted persistently by UUID in fstab. | **Fixed** |
| **F13** | Restored clouds could trigger unwanted agent builds. | Used `--no-start` to audit `<clouds>` and cleared `queue.xml`. | **Mitigated** |
| **F14** | Tooling version drifted behind production. | Bumped version to `2.580.3` and verified SHA-256 checksum. | **Fixed** |
| **F15** | OAuth reset previously left `disableSignup=false`. | Updated script to enforce `<disableSignup>true</disableSignup>`. | **Fixed** |
| **F16** | Fail2ban whitelist defaulted to production master IPs. | Scoped `fail2ban_ignoreip` to local and management IP ranges. | **Fixed** |

---

## 4. Operational Runbook & Reference Commands

### Running Playbooks Remotely
```bash
cd infrastructure/jenkins-as-code/ansible

# 1. Host setup & dependencies
ansible-playbook -i inventory-dev.yml setup-jenkins-host.yml

# 2. Install / upgrade Jenkins core
ansible-playbook -i inventory-dev.yml install-jenkins-server.yml

# 3. Configure Nginx reverse proxy & TLS
ansible-playbook -i inventory-dev.yml setup-nginx-jenkins.yml
```

### Checking Service Health on Dev Host
```bash
# Check Jenkins status
systemctl status jenkins

# Check Nginx status
systemctl status nginx

# Verify Certbot auto-renewal timer
systemctl list-timers | grep certbot

# Dry-run certificate renewal
certbot renew --dry-run
```

---

## 5. Completed Verification & Baseline State

- [x] **Step 8 (Validation)**:
  - Rotated admin password and verified user self-registration disabled (`disableSignup=true`).
  - System logs and installed plugins health validated.
  - Audited cloud providers (Azure VM Agents, GitHub Actions runners, Orka).
  - Validated `/home/jenkins` persistent fstab mount across remounts.
  - Verified public HTTPS access (`https://adopt-jenkins-dev.uksouth.cloudapp.azure.com`).
- [x] **Step 9 (Snapshot & Backup Baseline)**:
  - Created Azure disk snapshot / point-in-time backup of the server (OS and NVMe data disk).
  - Confirmed end-to-end automation repeatability.
