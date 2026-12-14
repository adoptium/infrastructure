# Dev Jenkins Instance Trial Log

Trial of building a **development** Jenkins instance on an Azure Ubuntu 24.04 VM using
`jenkins-as-code`, restoring only plugins, configuration, credentials and cloud-agent
config from production. Jobs, workflows, static agents, build queue and cron are
deliberately **not** transferred. Jenkins sits behind an nginx reverse proxy, as in production.

Each step records: the command(s) run, the expected result, the actual result, and any
fix or improvement identified. Findings are collected in the backlog at the bottom.

## Environment

| Item | Value |
|---|---|
| VM | Azure, Ubuntu 24.04, hostname `adopt-jenkins-dev` (NVMe-attached disks) |
| OS disk | `nvme0n2` (128G) |
| Data disk | `nvme0n1` (256G, empty), mounted at `/home/jenkins` (holds `JENKINS_HOME=/home/jenkins/.jenkins`) |
| Jenkins listen | `127.0.0.1:8080` (not exposed) |
| Public entry point | nginx reverse proxy, 80 -> 443 redirect, TLS 1.2+ |
| Auth after restore | `--blank-oauth` (local `admin` user) |
| Excluded from restore | `jobs/`, `workspace/` (never backed up), `nodes` and `crontab` (`--skip`) |

## Step status

| Step | Description | Status |
|---|---|---|
| 0 | Decisions and prerequisites | Done |
| 1 | Format and mount data disk at `/home/jenkins` | Done |
| 2 | Clone repo, create `vars-dev.yml` | Done |
| 3 | Host prep playbook (staged: non-security, chown, security) | Done |
| 4 | Install Jenkins server | Done |
| 5 | Backup from production, audit, transfer | Done |
| 6 | Restore with overrides | Done |
| 7 | nginx reverse proxy and TLS | Done |
| 8 | Validation | Done |
| 9 | Snapshot and repeatability | Done |

Order note: nginx (step 7) comes after the restore so `JENKINS_URL` can be set to the final
`https://` name in step 6. Until step 7 is done, reach Jenkins via an SSH tunnel.

## Step log

### Step 0: Decisions

- [x] Cloud plugin(s) to bring across: **all** clouds from production; Azure VM Agents and the GitHub Actions agent plugin are the priority, Orka also present. Unwanted clouds are removed after transfer (see F13 for how to do this safely).
- [x] Production Jenkins core version: **2.580.3**. Tooling default was 2.555.3 (older than prod), so `jenkins_version` and `jenkins_war_sha256` in `group_vars/all.yml` were updated to 2.580.3 (checksum fetched from `https://get.jenkins.io/war-stable/2.580.3/jenkins.war.sha256`). See F14.
- [x] Public DNS name for the dev instance: **adopt-jenkins-dev.uksouth.cloudapp.azure.com** (Azure DNS label, uksouth). `JENKINS_URL` will be `https://adopt-jenkins-dev.uksouth.cloudapp.azure.com/`.
- [x] TLS approach: Let's Encrypt via certbot, HTTP-01 challenge. NSG opens 80/443 to the internet (decision: Jenkins login is the only access control). Risks and mitigations: see F15.
- [x] Production nginx site config(s) obtained for reference (sanitised): Provided in `prod-nginx-config/` (`nginx.conf`, `sites-enabled/default`, `snippets/nginx-usercontent-anonymous.conf`).
- [x] Azure NSG: 80/443 open to the internet; 22 (SSH) also open to the internet (decision: rely on key-only auth + fail2ban); 8080 never opened. See F16.

### Step 1: Data disk

Disk inventory from the VM:

```
sr0           628K rom
nvme0n1       256G disk              <- empty data disk (target)
nvme0n2       128G disk              <- OS disk (/, /boot, /boot/efi)
```

Notes:
- The NVMe controller does not expose `/dev/disk/azure/scsi1/`. Use `/dev/nvme0n1`
  and mount by **UUID** in fstab. NVMe numbering is not guaranteed stable across reboots
  (here the OS disk is `nvme0n2`), so never put a `/dev/nvme*` name in fstab.
- Re-run `lsblk -f` immediately before `mkfs` and confirm `nvme0n1` has no FSTYPE and no children.

Result: **Done.** Ran as root. `nvme0n1` was blank (no FSTYPE, no children), so the safety check passed.
- `mkfs.ext4 -L jenkinshome`, UUID `7608a15f-f8d2-41b7-be90-48ded02b06ce`
- fstab: `UUID=7608a15f-... /home/jenkins ext4 defaults,nofail,x-systemd.device-timeout=30 0 2`
- `findmnt`: `/home/jenkins` on `/dev/nvme0n1` ext4; `df`: 251G size, 239G available
- Confirmed `/dev/disk/azure/scsi1/` does not exist (F12)
- Still to do: umount/mount -a test of fstab entry, and chown after step 3 creates the jenkins user

### Step 9: Snapshot and repeatability

- Completed Azure disk snapshot / point-in-time backup of the server (OS disk and NVMe data disk).
- Serves as the gold baseline image for this verified dev state.

### Step 8: Validation and post-restore verification

- Admin password rotated to permanent strong credential; confirmed user self-registration is disabled (`disableSignup=true`).
- System log and installed plugins health validated.
- Cloud configurations audited (Azure VM Cloud, GitHub Actions, Orka).
- Persistent data disk `/etc/fstab` mount verified via umount/mount testing.
- Public HTTPS access verified (`https://adopt-jenkins-dev.uksouth.cloudapp.azure.com`).

### Step 7: Nginx reverse proxy, TLS, and auto-renewal (`setup-nginx-jenkins.yml`)

- Configured `setup-nginx-jenkins.yml` and template `templates/nginx-jenkins.conf.j2`.
- Installed `nginx`, `certbot`, and `python3-certbot-nginx`.
- Created ACME webroot challenge directory `/var/www/letsencrypt`.
- Azure NSG updated with inbound allow rule for TCP 80 and 443 (`Allow-HTTP-HTTPS-Inbound`).
- Obtained trusted Let's Encrypt TLS certificate for `adopt-jenkins-dev.uksouth.cloudapp.azure.com` (`admin@adoptium.net`).
- Deployed full HTTPS reverse proxy with:
  - TLS 1.2 / TLS 1.3 only with modern cipher suite.
  - HTTP -> HTTPS (301 redirect).
  - HSTS (`max-age=31536000; includeSubDomains`), `X-Content-Type-Options: nosniff`, `X-XSS-Protection`.
  - WebSocket forwarding (`Upgrade`/`Connection`), disabled buffering for live build logs, `client_max_body_size 300M`.
  - Configured daily Certbot certificate auto-renewal cronjob (`/etc/cron.d/certbot-renew`) and verified `certbot.timer`.
- Verified live HTTPS endpoint: `https://adopt-jenkins-dev.uksouth.cloudapp.azure.com/login` (HTTP/2 200).

### Step 6: Restore with overrides (`restore-jenkins-app-config.sh`)

- Executed `./restore-jenkins-app-config.sh /tmp/jenkins-app-backup-20261209-123818.tar.gz --blank-oauth --skip nodes crontab --no-start`.
- `JENKINS_URL` overridden to `https://adopt-jenkins-dev.uksouth.cloudapp.azure.com/`.
- `JENKINS_ADMIN_EMAIL` overridden to `admin@adoptium.net`.
- OAuth blanked, switched to `HudsonPrivateSecurityRealm` with `<disableSignup>true</disableSignup>`.
- Admin permissions granted (`USER:hudson.model.Hudson.Administer:admin`).
- Users, secrets, and plugins (2.18 GB) restored; static nodes and crontab skipped.
- Local `admin` created in `users/admin/` with random generated bcrypt password.
- Service left stopped (`--no-start`) for pre-boot cloud inspection (F13).

### Step 5: Backup from production, audit, transfer

- Backup produced on production master: `jenkins-app-backup-20261209-123818.tar.gz` (`config`, `users`, `secrets`, `plugins`, `nodes`, `crontab`).
- Verified core version `2.580.3` matches dev VM.
- Transferred to dev VM at `/tmp/jenkins-app-backup-20261209-123818.tar.gz`.

### Step 4: Install Jenkins server (`install-jenkins-server.yml`)

- Run from local controller targeting `172.187.168.30`.
- System memory detected: `15983 MB` -> Jenkins heap automatically sized to `8G`.
- Jenkins core WAR version `2.580.3` downloaded to `/opt/jenkins/jenkins.war` and SHA256 checksum verified (`39f69dbd41d78b050183684f81e2eb581bf032ed1c529e5d8fa8884b5fd062e2`).
- Directory structure configured: `JENKINS_HOME=/home/jenkins/.jenkins`, `/var/cache/jenkins`, `/var/log/jenkins`.
- Created logrotate config, `/etc/default/jenkins`, and systemd unit `/etc/systemd/system/jenkins.service`.
- Suppressed initial setup wizard (`lastExecVersion=2.580.3`, `UpgradeWizard.state=done`).
- Enabled and started `jenkins.service` bound to `127.0.0.1:8080`.
- Polled `http://localhost:8080/login` -> HTTP 200 ready.

### Step 3: Host prep playbook (`setup-jenkins-host.yml`)

- Run from local controller against `172.187.168.30` (`ansible_user: root`).
- Verified Ubuntu 24.04 and updated apt cache.
- Installed all required packages (~60 packages matching production inventory).
- Installed Adoptium Temurin JDK 25 LTS: `openjdk version "25.0.5.1" 2026-11-17 LTS`.
- Created `jenkins` user and group with UID:GID `1001:1001` (UID 1000 was `ubuntu`).
- Assigned `/home/jenkins` recursive ownership to `jenkins:jenkins` (`1001:1001`).
- Configured security limits in `/etc/security/limits.conf` (`nofile: 1048576`, `nproc: unlimited`, `core: unlimited`).
- Installed and configured `unattended-upgrades` (security only, disabled by default in `20auto-upgrades`).
- Installed and configured `fail2ban` with SSH jail (`maxretry=3`, `findtime=10m`, `bantime=1h`, `backend=systemd`).
- Hardened SSH: disabled password auth, enforced key-only auth for root and users, `MaxAuthTries 3`, `X11Forwarding no`.

### Step 2: Clone repo, create `vars-dev.yml`, and apply script hardening

- Created `ansible/vars-dev.yml` and template `ansible/vars-dev.yml.example` supplying dev extra vars (`fail2ban_ignoreip`, `jenkins_listen_address: 127.0.0.1`, `jenkins_heap_size: auto`, `jenkins_environment: development`).
- Created `jenkins-scripts/restore-config-overrides.env.example` (F7).
- Applied script hardening:
  - F4: Added `--no-start` flag to `restore-jenkins-app-config.sh` to allow reviewing `<clouds>` in `config.xml` before starting Jenkins service.
  - F5: Added clean wipe of existing `plugins/` directory in `restore-jenkins-app-config.sh` before extracting backup plugins.
  - F6: Added `umask 077` to `backup-jenkins-app-config.sh` to protect sensitive key material and backups.
  - F15: Updated `restore-jenkins-app-config.sh` `--blank-oauth` security realm transformation to set `<disableSignup>true</disableSignup>`.

## Findings and improvement backlog

| # | Finding | Proposed fix | Priority | Status |
|---|---|---|---|---|
| F1 | Playbooks use `hosts: localhost`, so inventory host vars (e.g. `fail2ban_ignoreip` in `inventory-*.yml`) are not applied. Verified: `fail2ban_ignoreip` is undefined for `localhost` with `inventory-vagrant.yml`. | Switched playbooks to `hosts: all`, allowing inventory targeting for local or remote hosts. Created `inventory-dev.yml`. | High | Fixed |
| F2 | `jenkins_ssh_key` default is an invalid placeholder; `authorized_key` will fail. | Require variable + assert. | High | Open |
| F3 | No data-disk/mount handling; `/home/jenkins` mount root is `root:root`. | Add disk prep playbook, chown task, `RequiresMountsFor` in `jenkins.service.j2`. | High | Open |
| F4 | Restore auto-starts Jenkins; cloud config and credentials go live before review. | Add `--no-start` flag. | High | Fixed |
| F5 | Restore extracts plugins over any existing `plugins/`. | Wipe `plugins/` first. | Medium | Fixed |
| F6 | Backup tarball uses default umask but contains master keys. | `umask 077` in backup script. | High | Fixed |
| F7 | `restore-config-overrides.env` is referenced but missing; docs reference non-existent `Vagrantfile`, `extract-jenkins-master-config.sh`, `restore-jenkins-app-config.yml`. | Add `.env.example`; fix docs. | Medium | Fixed |
| F8 | `QUICK-START.md` describes a fresh install/setup wizard, contradicting the restore flow. | Add "dev instance from prod backup" guide from this trial. | Medium | Open |
| F9 | `apt_key` deprecated on Ubuntu 24.04; package list installs nginx. | Observe during trial. | Low | Open |
| F10 | `userContent/` not backed up (custom header logo will 404). | Cosmetic. | Low | Open |
| F11 | No nginx configuration in the tooling: package is installed with the distro default site only; the only reference is a generic example in `JENKINS-INSTALL.md` and a "review later" note in `CONFIG-ANALYSIS.md`. | Created `setup-nginx-jenkins.yml` and `templates/nginx-jenkins.conf.j2` (TLS 1.2/1.3, Certbot ACME webroot, security headers, proxy & websocket buffering). | High | Fixed |
| F13 | Restoring all clouds with live credentials means the dev instance can act on production cloud resources on first boot (provision Azure VMs or Orka nodes, register GitHub Actions runners, run cleanup of resources it believes it owns). The restore script has no way to review or disable clouds before Jenkins starts. Also `secrets/` copies the production instance identity. | Depends on F4 (`--no-start`). Before first boot: inspect `<clouds>` in `config.xml`, set instance caps to 0 or remove unwanted clouds, and decide per cloud whether dev should use its own resource group, tags, Orka endpoint and GitHub scope. Verify each plugin's cleanup/ownership rules. | High | Open |
| F14 | Tooling's pinned Jenkins version (2.555.3) had drifted behind production (2.580.3). Restoring newer plugins onto an older core can leave plugins failing to load. | Bumped version + SHA-256 in `group_vars/all.yml`. Add a pre-restore check comparing the backup's `config.xml` `<version>` with `jenkins_version`. Confirm Java 25 is supported by 2.580.3 (check Jenkins Java support policy / startup log). | High | Fixed (check pending) |
| F12 | Docs assume SCSI-style disk naming (Azure `/dev/disk/azure/scsi1/`); this VM uses NVMe. | Document NVMe device discovery, mount by UUID. | Low | Open |
| F15 | Internet-exposed instance holding restored production credentials. `restore-jenkins-app-config.sh --blank-oauth` writes `<disableSignup>false</disableSignup>` into the security realm (line 398), so anyone on the internet could self-register an account. Only a login page protects cloud and other credentials. | (1) Change the script to `disableSignup=true` (the admin user is created by the script anyway). (2) Check the restored authorization matrix: anonymous/authenticated users must have no unintended permissions. (3) Strong generated admin password, rotated at first login. (4) nginx: rate-limit `/login`, nginx fail2ban jail, security headers. (5) Keep clouds disabled (F13) until reviewed. (6) Consider locking 443 to known IP ranges after the certificate is issued (renewal needs port 80). | High | Fixed (script updated) |
| F16 | SSH (22) open to the internet. The playbook's fail2ban role defaults `fail2ban_ignoreip` to production IPs, and F1 means inventory overrides are ignored, so the default list is what gets applied. fail2ban's `ignoreip` should include only your own address, not production IPs. Also the `PermitRootLogin prohibit-password` setting keeps root key login open. | Set `fail2ban_ignoreip` via `vars-dev.yml` (loopback + your own IP if static). Consider `PermitRootLogin no` after a sudo user is confirmed working. Add `AllowUsers` for named admin + jenkins. Keep Azure serial console as fallback. Verify key login in a second session before hardening. | High | Open |


