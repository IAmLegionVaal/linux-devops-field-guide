# Operational troubleshooting runbooks

Commands assume a GNU/Linux host with systemd. Adapt package and service names. Capture timestamps and original state before remediation. All examples are diagnostic unless explicitly described otherwise.

## 1. Service unavailable / port already in use

```bash
date -Is
systemctl --failed
systemctl status nginx --no-pager
sudo journalctl -u nginx -b -n 100 --no-pager
sudo ss -lntup
sudo lsof -nP -iTCP:443 -sTCP:LISTEN
sudo nginx -t
curl -I http://127.0.0.1/
```

Interpretation: `Address already in use` points to a conflicting listener; identify the owning PID and unit before acting. Configuration-test failures should be resolved before reload. A successful local HTTP response but failed remote response points toward bind address, firewall, DNS, routing, reverse proxy or TLS. After an approved change, use `systemctl reload nginx` if appropriate, or restart during an approved window. Verify both service health and end-to-end client access.

## 2. Disk filling up

```bash
df -hT
df -ih
sudo du -xhd1 /var | sort -h
sudo lsof +L1
sudo journalctl --disk-usage
```

Investigate inode exhaustion, runaway logs, retention policies, snapshots and deleted-but-open files. Do not truncate or remove active database/log files. If a deleted file is retained by an open descriptor, coordinate a controlled service reopen/restart. Resolve the underlying cause and recheck filesystem and application health.

## 3. High CPU, memory pressure or I/O latency

```bash
uptime
nproc
free -h
vmstat 1 5
ps -eo pid,ppid,user,%cpu,%mem,comm --sort=-%cpu | head -n 15
iostat -xz 2 5
sudo journalctl -k -b --grep='oom|Out of memory|Killed process'
```

Compare load with available CPUs, `vmstat` run queue and I/O wait, available memory, swapping and device latency. `ps` CPU percentage is a lifetime average; use `top` or `pidstat` for interval measurements. Avoid terminating a process just because it is large. Confirm workload requirements, investigate changes and verify resource usage after mitigation.

## 4. Network and DNS diagnosis

```bash
ip -br addr
ip route
ip route get 192.0.2.10
getent ahosts example.com
sudo ss -lntup
curl --connect-timeout 5 --max-time 15 -I https://example.com
```

Replace the example IP and domain with the authorized destination. Separate link/address issues, routing, resolution, TCP connectivity and TLS/application response. Inspect firewall policy (`sudo ufw status verbose` where installed) and use bounded, authorized packet captures when required. Do not disable certificate validation as a fix.

## 5. SSH authentication incident

```bash
date -Is
sudo journalctl -u ssh -u sshd --since '24 hours ago' --no-pager
sudo lastb -a | head -n 30
who
sudo ss -ntp
```

Preserve original logs and timestamps securely. Correlate failures with successes, approved source ranges, account changes and endpoint telemetry. Investigate unexpected successful access separately from brute-force attempts. Follow the incident response process for containment, credential rotation and evidence handling. Do not assume that failed attempts alone establish compromise, or delete evidence while investigating.

## 6. Docker container failing

```bash
docker ps -a
docker logs --tail 100 my-container
docker inspect --format '{{json .State}}' my-container
docker stats --no-stream my-container
```

Check exit code, OOM state, health check results and logs. Inspect dependencies, volume permissions, network configuration and resource limits. Avoid blanket pruning or removing volumes. Redeploy via the approved Compose/orchestration workflow after identifying the cause. Validate readiness and application behavior.

## 7. Maintenance checklist

1. Confirm ownership, change approval, affected services, backups and rollback plan.
2. Capture baseline: versions, service health, resource usage and connectivity.
3. Review the package upgrade simulation or configuration diff.
4. Apply the minimum necessary change during the approved window.
5. Verify service status, logs, monitoring, application connectivity and reboot requirements.
6. Document the outcome, residual risks, and any rollback or follow-up work.
