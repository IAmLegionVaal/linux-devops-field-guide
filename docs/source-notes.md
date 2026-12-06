# Source corrections and compatibility

The reference preserves all 50 numbered topics in the supplied screenshots. The source contained mislabeled commands, duplicates and examples that needed safer or modernized replacements. This guide is an expanded interpretation, not a verbatim transcription.

| Entry | Source issue | Guide treatment |
|---|---|---|
| 1 | RSA without a key size or passphrase guidance | Ed25519 default; RSA compatibility example; host-key validation |
| 4 | `kill -9` presented as routine | SIGTERM first; SIGKILL last resort |
| 6 | Disk usage showed `apt-get` commands | `df`, `du`, inode checks |
| 7 | Package management showed `ifconfig` and `netstat` | Correct APT commands |
| 8 | Network information showed account management | `ip`, `ss`; legacy commands explained |
| 9 | User management showed permissions commands | `useradd`, `passwd`, `id` |
| 10 | Duplicate permissions entry in source | Corrected ownership and least-privilege examples |
| 12 | Assumes `/var/log/syslog` exists | Journal-first workflow, optional file logs |
| 14 | Opens HTTP broadly | Source-restricted TCP example and warning |
| 16 | No mounting prerequisites or data-loss warning | Directory creation, restricted mount, unmount |
| 18 | `luksFormat` without warning | Read-only inspection first; destructive command explicitly isolated |
| 20, 31, 41, 44, 46 | Capitalized `Top`, `Uptime`, `Arch`, `Lsusb`, `Sestatus` | Lowercase Linux command names |
| 23 | `lsof -i` includes non-listening sockets | Explicit listening filters |
| 24 | In-place editing without backup | Preview, backup, diff |
| 26 | Assumes interface `eth0` | Discover interfaces; bounded authorized capture |
| 29 | Random password generated from 12 bytes | 24 bytes, handling guidance |
| 35 | Unbounded root filesystem search | Targeted mount-aware search |
| 36 | Node.js 14 and remote script piped into Bash | Supported-release selection and trusted sources |
| 42 | `dpkg -list` | Documented `dpkg --list` |
| 48 | Assumes Linux software RAID | Explicit software vs hardware RAID distinction |
| 49 | Assumes generic OpenVPN unit | Discover instance-specific units |
| 50 | Assumes `/var/log/auth.log` and one failure string | Journal and file alternatives; interpretation limits |

## Optional utilities

On Debian/Ubuntu, utilities such as `lsof`, `tcpdump`, `sysstat`, `usbutils`, `cryptsetup`, `mdadm`, `acl`, `cpulimit`, `pssh`, `ufw`, `openssl`, and `openssh-client` may need installation. Use approved repositories; do not install every utility on production machines indiscriminately. RHEL-family equivalents and names may differ. Docker and OpenVPN require their respective software and configuration. SELinux tooling applies to SELinux-enabled hosts.

## Validation scope

Examples were reviewed for syntax and operational intent, but were not executed against live infrastructure or tested across distributions. Paths, services, PIDs, device names and IPs are placeholders. Verify commands with local `man` pages and distribution documentation. The links in the README are reference starting points, not a claim that every linked page has been independently reviewed today.
