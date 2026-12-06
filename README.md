# Linux DevOps Field Guide

A practical, security-conscious Linux command reference for system administrators, infrastructure engineers, DevOps practitioners and incident responders. Covers all 50 topics from the supplied Cybercoastal command carousel, with corrected syntax, modern alternatives, operational examples and cautions.

## Start here

- [50 commands and practical examples](#50-command-reference)
- [Troubleshooting runbooks](docs/runbooks.md)
- [Source corrections and compatibility notes](docs/source-notes.md)

**Target:** GNU/Linux, primarily Ubuntu/Debian with systemd and Bash. RHEL-family differences are noted where relevant. Commands are examples, not an unattended script. Replace `alice`, `server.example.com`, `nginx`, paths, device names and other placeholders with approved values. Commands prefixed with `sudo` require appropriate privileges. Inspect before changing production state; record changes and verify outcomes. Do not paste entire sections into a shell.

## Quick diagnostic map

| Symptom | Start with | Follow with |
|---|---|---|
| Service down | `systemctl --failed` | `journalctl -u nginx -b -n 100` |
| Port conflict | `sudo ss -lntup` | `sudo lsof -iTCP:443 -sTCP:LISTEN -nP` |
| Disk full | `df -hT; df -ih` | `sudo du -xhd1 /var` |
| Slow server | `uptime; free -h` | `vmstat 1 5`, `iostat -xz 2 5` |
| Network failure | `ip -br addr; ip route` | `getent hosts example.com`, `curl -I https://example.com` |
| Suspected intrusion | `sudo journalctl -u ssh --since today` | `sudo ss -lntup`, preserve logs |
| Container failure | `docker ps -a` | `docker logs --tail 100 CONTAINER` |

## 50-command reference

### 01. SSH key authentication
Create a dedicated Ed25519 key and register its public key with a server you administer.

```bash
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/id_ed25519_ops
ssh-copy-id -i ~/.ssh/id_ed25519_ops.pub alice@server.example.com
ssh -i ~/.ssh/id_ed25519_ops alice@server.example.com
```
Use a strong passphrase. `-a` increases private-key KDF rounds; `-i` chooses the key. Verify the server host-key fingerprint through a trusted channel. RSA (`ssh-keygen -t rsa -b 3072`) may be required by older or policy-constrained systems. Never copy the private key to the remote host.

### 02. File transfer
```bash
scp ./report.txt alice@server.example.com:/home/alice/
scp alice@server.example.com:/home/alice/report.txt ./
rsync -av --dry-run ./data/ alice@server.example.com:/home/alice/data/
```
`scp` copies files over SSH; reverse the source and destination to download. `rsync` previews incremental directory transfers with `--dry-run`; remove that flag only after reviewing the planned changes. A trailing slash on the source directory copies its contents. Check destination permissions and avoid overwriting existing data.

### 03. Recursive text search
```bash
grep -RIn --include='*.conf' -- 'listen' /etc/nginx/
```
`-R` recurses and follows symlinks, `-I` skips binary files, `-n` shows line numbers. Use `-r` rather than `-R` if symlink traversal is unwanted. Useful for locating configuration directives. Add `-F` for literal rather than regular-expression matching. Restrict the path to avoid expensive searches or exposing secrets.

### 04. Process management
```bash
pgrep -a -x nginx
ps -eo pid,ppid,user,%cpu,%mem,comm --sort=-%cpu | head -n 15
kill -TERM 1234
```
`pgrep` finds matching processes; `ps` displays resource consumers. Replace `1234` with a verified PID. SIGTERM requests orderly shutdown. Use `systemctl stop` for managed services. SIGKILL (`kill -KILL PID`, equivalent to `kill -9`) is a last resort: it prevents cleanup and may corrupt application state. Verify process identity before signaling.

### 05. System information
```bash
uname -a
cat /etc/os-release
hostnamectl
```
Identify the kernel, operating-system distribution and host details before choosing packages or troubleshooting procedures. `hostnamectl` requires systemd support.

### 06. Disk usage
```bash
df -hT
df -ih
sudo du -xhd1 /var | sort -h
```
`df` reports allocated filesystem usage and type; `-i` reports inodes. `du` estimates directory consumption, `-x` stays on one filesystem, `-d1` limits depth. A full inode table can prevent new files even when free bytes remain. Check deleted-but-open files with `sudo lsof +L1` if `df` and `du` disagree. Large scans can cause I/O load.

### 07. Package management
```bash
sudo apt-get update
apt-cache policy nginx
sudo apt-get install nginx
```
Refresh package metadata, inspect candidate versions, then install an approved package. `apt-get update` does not upgrade installed software. On RHEL-family systems use `dnf` and approved repositories. Installation can start services or change dependencies.

### 08. Network information
```bash
ip -br addr
ip route
sudo ss -lntup
```
`ip` displays interface addresses and routing. `ss` shows listening TCP/UDP sockets and owning processes (`-p`, with suitable privileges); `-n` disables name resolution. These are modern alternatives to `ifconfig` and `netstat -tulpn`, which may be absent.

### 09. User management
```bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
id alice
```
Create a local account with a home directory and Bash shell, set a password interactively, then verify identity and group membership. Debian's `adduser` is another option. Follow organizational identity and PAM policy; do not grant sudo automatically or place passwords on the command line.

### 10. File permissions and ownership
```bash
stat ./deploy.sh
chmod u+x ./deploy.sh
sudo chown alice:ops ./deploy.sh
```
`chmod u+x` grants execute permission to the owner only. `chown` changes user/group ownership; ensure both exist. Common private-key mode: `chmod 600 ~/.ssh/id_ed25519_ops`. Avoid `chmod -R 777`; inspect ACLs with `getfacl` if Unix mode bits do not explain access.

### 11. Cron jobs
```bash
crontab -l
crontab -e
```
Example crontab entry (not a shell command):

```cron
15 2 * * * /usr/local/bin/backup.sh >> /home/alice/backup.log 2>&1
```
Runs at 02:15 daily in the scheduler's configured timezone. Use absolute paths and a known environment; verify script ownership and log rotation. Avoid overlapping jobs using a suitable lock (e.g. `flock`) or a systemd timer. Cron must be installed and running.

### 12. System logs
```bash
sudo journalctl -b -p warning
sudo journalctl -u nginx --since '1 hour ago'
sudo journalctl -u nginx -f
sudo tail -F /var/log/syslog
```
Inspect boot warnings, unit-specific events, or live logs. `tail -F` follows the filename across log rotation. `/var/log/syslog` exists only where configured; some systems use the journal or `/var/log/messages`. Preserve relevant evidence before restart or rotation during incidents.

### 13. SSH tunneling
```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:15432:127.0.0.1:5432 alice@server.example.com
```
Forward local loopback port 15432 through SSH to port 5432 on the remote host. Connect a local database client to `127.0.0.1:15432`. `-N` avoids launching a shell. Keep the bind address on loopback, verify host identity, and use only approved tunnels; do not bypass segmentation or access policy.

### 14. Firewall configuration
```bash
sudo ufw status verbose
sudo ufw allow from 192.0.2.10 to any port 443 proto tcp
sudo ufw status numbered
```
UFW is a common Ubuntu firewall frontend. The example limits HTTPS to a documentation-only source IP; replace it with an approved source. `sudo ufw allow 80/tcp` permits HTTP from any source. Check existing SSH access and have console recovery before changing remote firewall policy. On other systems inspect `firewalld` or nftables; avoid conflicting managers.

### 15. Check service status
```bash
systemctl status nginx --no-pager
systemctl is-active nginx
systemctl is-enabled nginx
systemctl --failed
```
Distinguish active runtime state from enabled-at-boot state. A failed unit requires log inspection (`journalctl -u nginx -b`). `is-active` returns a nonzero exit status for inactive services, useful in scripts. Do not restart blindly before identifying dependencies and capturing errors.

### 16. Create a RAM-backed filesystem
```bash
sudo mkdir -p /mnt/ramdisk
sudo mount -t tmpfs -o size=512M,mode=0700,nosuid,nodev,noexec tmpfs /mnt/ramdisk
findmnt /mnt/ramdisk
sudo umount /mnt/ramdisk
```
`tmpfs` provides volatile storage backed by memory and potentially swap. The size is a limit, not preallocated RAM. This example is root-accessible only; adjust UID/GID and mode only if necessary. Data disappears on unmount or reboot. Do not place the only copy of important data here.

### 17. Environment variables
```bash
export APP_ENV=staging
printenv APP_ENV
unset APP_ENV
```
`export` makes a variable available to child processes of the current shell; `unset` removes it. For persistent service configuration use approved configuration or systemd environment mechanisms. Avoid typing secrets into history or exposing them in process environments; use secret managers or protected credential files.

### 18. Disk encryption (LUKS)
```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
sudo cryptsetup luksDump /dev/DEVICE
```
Inspect disks and an existing LUKS header first. **Destructive operation:** `sudo cryptsetup luksFormat /dev/DEVICE` initializes a LUKS container and makes existing data on that device inaccessible. Never run it on a mounted, production, or unverified disk. Only use a designated empty test device after verified backups and approval. `cryptsetup open` unlocks an existing LUKS container; `cryptsetup close` closes the mapping after unmounting. Protect recovery credentials and header backups.

### 19. Docker commands
```bash
docker ps -a
docker logs --tail 100 my-container
docker inspect my-container
docker exec -it my-container /bin/sh
```
List containers, inspect logs and state, and open a shell in an existing running container if it includes one. Use `/bin/bash` only when installed. Docker socket access is often root-equivalent; restrict it. Avoid printing inspect output publicly because environment variables can contain secrets.

### 20. Check system load
```bash
uptime
top
vmstat 1 5
```
`top` displays live process/CPU/memory metrics (press `q` to quit). `uptime` gives 1-, 5-, and 15-minute load averages; compare them with `nproc`. Load includes runnable and certain uninterruptible tasks, so high load is not always CPU saturation. Use `vmstat` for run queue, swap and I/O wait.

### 21. System upgrades
```bash
sudo apt-get update
apt list --upgradable
sudo apt-get -s upgrade
sudo apt-get upgrade
```
Review available updates and simulate before applying. `-s` makes the upgrade a dry run. Apply only in an approved maintenance window, with backups and rollback arrangements. Verify applications and reboot requirements afterward. For other distributions use their native update tooling and policy.

### 22. Run a command in the background
```bash
sleep 120 &
jobs -l
wait %1
```
`&` launches an asynchronous shell job; `jobs` displays it and `wait` collects its status (use the actual job number). Shell backgrounding alone is not a durable service; logout may terminate the job. For interactive long-running work use `tmux`; for production tasks prefer a managed service or scheduler.

### 23. List open ports and sockets
```bash
sudo ss -lntup
sudo lsof -nP -iTCP:443 -sTCP:LISTEN
```
Identify listening ports and the process occupying a particular TCP port. `lsof -i` lists network-associated open files, including established connections, not just listeners. A listening socket does not prove it is reachable through firewalls or NAT.

### 24. Find and replace in files
```bash
grep -nF -- 'old_text' ./config.txt
sed 's/old_text/new_text/g' ./config.txt
sed -i.bak 's/old_text/new_text/g' ./config.txt
diff -u ./config.txt.bak ./config.txt
```
Preview the replacement first; GNU `sed -i.bak` edits in place and creates a backup. `g` replaces all matches on each line. Patterns are regular expressions and replacement strings have special characters; escape them when necessary. Validate application configuration before reloading. `diff` returns 1 for differences, not necessarily failure.

### 25. Check available memory
```bash
free -h
vmstat 1 5
```
Focus on `available`, not merely `free`, because Linux reclaims cache as needed. Review sustained swap-in/swap-out, process RSS and OOM events before diagnosing memory pressure. `free -m` shows values in MiB.

### 26. Monitor network traffic
```bash
ip -br link
sudo tcpdump -i any -nn -c 100 'tcp port 443'
```
Capture at most 100 packets matching the filter. `-nn` avoids address and port-name lookups. Select an actual interface when link-layer detail matters. Packet captures may contain credentials or personal data; capture only authorized traffic and protect retained evidence. The `any` interface is Linux-specific.

### 27. Install Nginx
```bash
sudo apt-get update
sudo apt-get install nginx
sudo nginx -t
systemctl status nginx --no-pager
curl -I http://127.0.0.1/
```
Install using the approved Debian/Ubuntu repository, validate configuration syntax, verify service health and test locally. Package installation can start the service immediately; check bind addresses, firewall and default-site exposure. Configure TLS before serving sensitive traffic.

### 28. SSH client configuration
```bash
install -d -m 700 ~/.ssh
nano ~/.ssh/config
```
Example `~/.ssh/config`:

```sshconfig
Host ops-server
    HostName server.example.com
    User alice
    IdentityFile ~/.ssh/id_ed25519_ops
    IdentitiesOnly yes
    StrictHostKeyChecking yes
```
Then run `chmod 600 ~/.ssh/config` and `ssh -G ops-server` to inspect effective settings. Verify and enroll the trusted host key before connecting with `ssh ops-server`. This is client configuration; server policy lives in `/etc/ssh/sshd_config` and drop-ins.

### 29. Generate a random password
```bash
openssl rand -base64 24
```
Generate 24 cryptographically random bytes encoded as Base64 (32 characters). The original used 12 bytes; this example increases entropy. Password-policy compatibility varies. Store the result in a password manager, not terminal transcripts, logs or Git history.

### 30. Archive and compress
```bash
tar -czf archive.tar.gz -C /path/to directory
tar -tzf archive.tar.gz
sha256sum archive.tar.gz
```
Create a gzip-compressed archive, list its contents, and calculate a checksum. `-C` keeps paths relative to the chosen directory. Inspect untrusted archives before extraction into a dedicated directory; beware symlinks, traversal, overwrites and unexpected ownership. A checksum alone does not prove authenticity.

### 31. Check system uptime
```bash
uptime
uptime -s
who -b
```
Inspect uptime, load and the boot timestamp. `who -b` depends on login accounting data. Useful for correlating outages with restarts; verify journal boot records using `journalctl --list-boots`.

### 32. Run a command on multiple servers
```bash
parallel-ssh -h hosts.txt -l alice -i -t 30 'hostname; uptime'
```
Run read-only diagnostics against approved hosts listed one per line in `hosts.txt`. `-i` prints output and `-t` sets timeout. Package/binary names can vary (`pssh` or `parallel-ssh`). For repeatable fleet administration prefer Ansible with inventory and staged execution. Limit concurrency, verify host keys and avoid running mutating commands fleet-wide without change control.

### 33. Monitor disk I/O
```bash
iostat -xz 2 5
```
From the `sysstat` package: extended disk metrics every two seconds, five reports. First report usually covers time since boot. Review `await`, throughput, queue depth and `%util`; utilization alone is not a reliable saturation indicator for parallel SSDs or RAID. Correlate with application latency and `vmstat`.

### 34. Check kernel version
```bash
uname -r
```
Reports the running kernel release. Compare with installed kernel packages when checking patch compliance; a newly installed kernel may not be running until reboot. Distribution backports mean kernel version alone is not sufficient to determine vulnerability status.

### 35. Find large files
```bash
sudo find /var -xdev -type f -size +100M -printf '%s\t%p\n' | sort -nr | head -n 20
```
Find files larger than 100 MiB on the same filesystem and sort by apparent size. GNU `find` supports `-printf`. Restrict the search to the affected mount and consider I/O impact. Do not delete database files, logs or backups without ownership and retention checks; sparse files may use less space than their apparent size.

### 36. Install Node.js
```bash
apt-cache policy nodejs
sudo apt-get install nodejs npm
node --version
npm --version
```
Inspect the distro candidate before installing. Select a currently supported Node.js LTS release that meets application requirements; distro packages may be older. If needed use the official installation instructions and approved package sources. Do not use the original Node 14 bootstrap command or pipe unreviewed remote scripts to Bash. See <https://nodejs.org/en/download>.

### 37. Check filesystem type
```bash
df -Th
lsblk -f
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```
Identify mounted filesystem types, device mappings and mount options. `lsblk -f` can also display unmounted block devices; `df` focuses on mounted filesystems. Verify filesystem type before choosing any repair utility. Never run a repair command against a mounted filesystem unless explicitly supported.

### 38. Run a command at regular intervals
```bash
watch -n 2 -- df -h
watch -d -n 2 -- free -h
```
Refresh a command every two seconds; `-d` highlights differences. Stop with Ctrl+C. Use read-only commands; repeated mutating operations may cause damage. Use a scheduler or monitoring service for persistent tasks.

### 39. Limit CPU usage
```bash
cpulimit -p 1234 -l 50
```
With `cpulimit` installed, cap a verified PID to roughly 50% of one CPU using process signals. This may interfere with latency-sensitive or supervised applications. For a systemd-managed service prefer an approved cgroup CPUQuota configuration; `50%` means half of one CPU's capacity, not half the host's total CPU capacity. Verify workload performance.

### 40. Install Git
```bash
sudo apt-get update
sudo apt-get install git
git --version
```
Install Git from the approved package source and verify its version. Configure author identity per repository or user as needed. Use SSH or a credential helper; never store access tokens in repository URLs or commit credentials.

### 41. Check system architecture
```bash
arch
uname -m
getconf LONG_BIT
```
Identify machine architecture (e.g. `x86_64`, `aarch64`) and userspace word size. Architecture is relevant when selecting binaries, packages and container images. Linux command names are case-sensitive.

### 42. List installed packages
```bash
dpkg --list
dpkg-query -W -f='${Package}\t${Version}\n'
rpm -qa
```
Use `dpkg`/`dpkg-query` on Debian-based systems and `rpm -qa` on RPM-based systems. `dpkg --list` may include packages with residual configuration, not just installed ones; check status columns. Package inventories may expose internal software versions.

### 43. Create a symbolic link
```bash
ln -s /path/to/source /path/to/link
ls -l /path/to/link
readlink -f /path/to/link
```
A symbolic link references another path and can cross filesystems. Avoid `-f` unless replacing a link is intentional and verified. Relative targets resolve relative to the link's directory. Links can become dangling, and privileged scripts must avoid unsafe symlink traversal.

### 44. List USB devices
```bash
lsusb
lsusb -t
sudo journalctl -k -b --since '10 minutes ago'
```
`lsusb` lists USB devices; `-t` shows topology and drivers. Kernel logs help diagnose enumeration or disconnect failures. The `usbutils` package may need installation. Treat unknown USB devices as untrusted.

### 45. List open files by user
```bash
sudo lsof -u alice
sudo lsof -nP -a -u alice -i
```
Inspect file descriptors held by a user's processes. `-a` combines selectors with AND, here restricting to network files for that user. Open files can include regular files, sockets and memory mappings. Root visibility may still be restricted by namespaces or security policy.

### 46. Check SELinux status
```bash
sestatus
getenforce
sudo ausearch -m AVC -ts recent
```
Identify enforcing, permissive or disabled state and review recent access-vector denials on SELinux-enabled systems. `ausearch` requires audit tooling and available audit records. On Ubuntu, also consider `sudo aa-status` for AppArmor. Do not disable mandatory access controls to fix an application; diagnose labels and policy instead.

### 47. Install Python pip
```bash
sudo apt-get install python3-pip python3-venv
python3 -m venv .venv
. .venv/bin/activate
python -m pip --version
```
Use a virtual environment to isolate project dependencies; do not use `sudo pip install` or override externally managed system Python protections. Install approved, pinned dependencies from a trusted index. Run `deactivate` to leave the environment.

### 48. Check RAID status
```bash
cat /proc/mdstat
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo mdadm --detail /dev/md0
```
Inspect Linux MD software RAID and a verified array device (replace `/dev/md0`). Check degraded state, member counts and rebuild progress. Hardware RAID requires its controller-specific management tooling; `/proc/mdstat` alone cannot establish hardware RAID health. Do not remove or rebuild members without backups and a confirmed failure diagnosis.

### 49. Check OpenVPN status
```bash
systemctl list-units --all 'openvpn*'
systemctl status openvpn-client@office.service --no-pager
sudo journalctl -u openvpn-client@office.service -b -n 100
ip -br addr
```
Discover actual service unit names before checking them; names vary by distribution and configuration (`openvpn@...`, `openvpn-client@...`, `openvpn-server@...`). Confirm routes and authorized connectivity as well as service status. Do not expose VPN credentials or private keys in tickets.

### 50. Check failed login attempts
```bash
sudo journalctl -u ssh -u sshd --since '24 hours ago' | grep -F 'Failed password'
sudo grep -F 'Failed password' /var/log/auth.log
sudo lastb -a | head -n 20
```
Review failed SSH authentication and recorded unsuccessful logins, where available. Debian/Ubuntu may use `/var/log/auth.log`; RHEL-family systems may use `/var/log/secure`; journald unit names vary. `lastb` needs failed-login accounting data. Search additional PAM and public-key failure messages; absence of this string does not prove no attack. Preserve evidence and correlate with approved authentication logs before blocking addresses.

## Documentation and further reading

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [OpenSSH manuals](https://www.openssh.com/manual.html)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Docker documentation](https://docs.docker.com/)
- [Ansible documentation](https://docs.ansible.com/)

Source inspiration: Cybercoastal's supplied eight-slide “Top 50 Linux commands and tricks” carousel. Explanations, corrected examples and operational guidance are independently authored. No source screenshots are included.

This reference is educational and intended for authorized systems. Examples are not a substitute for environment-specific validation, change control or backups.
