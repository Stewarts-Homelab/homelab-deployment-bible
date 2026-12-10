# Chapter 11 — Monitoring, Backups and Recovery

**Status:** Draft; runtime validation pending.

**Goal:** Establish useful health observations, recoverable backups and a tested maintenance procedure. Complete the applicable deployment chapters first.

## 1. Define what matters

Monitoring answers whether a service is working now. Backups preserve earlier states. Recovery proves that a usable state can be reconstructed. None substitutes for the others.

Record requirements before choosing tools:

| Requirement | Example |
| --- | --- |
| Critical service | Personal photo library |
| Recovery point objective (RPO) | At most one day of lost changes |
| Recovery time objective (RTO) | Restore within four hours |
| Alert recipient | Designated administrator |
| Backup destination | Separate disk plus encrypted offsite copy |
| Restore test frequency | Monthly and after major changes |

These are example targets, not measured guarantees. Adjust them to the workload and available resources.

## 2. Compare monitoring options

| Tool | Purpose | Advantages | Limitations |
| --- | --- | --- | --- |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Availability checks | Simple service checks and notifications | Does not explain most resource bottlenecks |
| [Netdata](https://www.netdata.cloud/) | Host metrics | Rapid interactive visibility | Retention and deployment choices need planning |
| [Prometheus](https://prometheus.io/) | Metrics collection | Flexible queries and alert rules | Requires exporters and retention planning |
| [Grafana](https://grafana.com/) | Visualization | Combines supported data sources | Dashboards alone do not collect metrics |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Linux host metrics | Integrates with Prometheus | Does not test application workflows |
| [cAdvisor](https://github.com/google/cadvisor) | Container resource metrics | Per-container visibility | Host access and runtime compatibility require review |
| [Dozzle](https://dozzle.dev/) | Container log viewing | Convenient live log interface | Not a durable log archive; Docker access is sensitive |
| [Scrutiny](https://github.com/AnalogJ/scrutiny) | Drive health | Central SMART history | USB bridges and controller support vary |
| [Loki](https://grafana.com/oss/loki/) | Central log storage | Searchable aggregated logs | Requires ingestion, retention and access planning |

Start with host commands and availability checks. Add metrics or centralized logs when a specific operational need justifies them. Verify current product requirements before installation.

A typical metrics design is:

```text
Linux host -> Node Exporter --+
                              +-> Prometheus -> Grafana
Containers -> cAdvisor -------+
```

Prometheus collects metrics; Grafana queries and displays them. Alerts require configured rules, notification delivery and testing. Keep administration and exporter endpoints private.

## 3. Establish a baseline

Run these read-only commands on the intended Linux host:

```bash
uptime
free -h
df -hT
df -i
lsblk -f
systemctl --failed
docker compose ls
docker stats --no-stream
```

| Observation | Interpretation |
| --- | --- |
| Load average | Runnable or uninterruptible work; compare with CPU count and I/O |
| Available memory | More useful than free memory alone on Linux |
| Filesystem use | Capacity of mounted filesystems |
| Inode use | Ability to create additional filesystem objects |
| Failed units | Services requiring investigation |
| Container statistics | Resource usage during the sample window |

Record timestamps and repeat during normal workloads. One sample does not establish a trend.

For each required media or backup mount, substitute its documented path:

```bash
findmnt --mountpoint /mnt/media
```

Compare the source, filesystem and target with the storage inventory. An existing directory is not proof that the intended disk is mounted.

### Check drive health

With smartmontools installed, discover supported devices first:

```bash
sudo smartctl --scan-open
```

Use the discovered device and any required device-type option with `smartctl -a`. Do not guess a disk identifier. Some USB adapters do not expose SMART data.

Historical research recorded an overall SMART pass alongside four offline uncorrectable sectors on an 8 TB drive. This illustrates why individual counters and trends matter. It does not establish the cause or current condition of that drive.

## 4. Validate monitoring and alerts

For a deployed Prometheus stack, inspect the Targets page and query:

```promql
up
```

A value of 1 means the target scrape succeeded; 0 means it failed. A missing series may mean the target was never configured or is no longer present. Compare the result with the expected target inventory.

A historical homelab deployment recorded successful scrapes for Prometheus, Node Exporter and cAdvisor. This was a point-in-time observation, not proof of alert delivery or application availability.

Monitor capacity, mount identity, service availability, backup age and relevant hardware health. Choose thresholds from the baseline and recovery requirements, not arbitrary universal values.

Test notification delivery using a supported test feature or a disposable monitored service. Record the alert, receipt time and recovery notification. Do not interrupt a production service merely to demonstrate an alert.

## 5. Investigate logs before restarting

```bash
sudo journalctl -p warning -b --no-pager -n 100
```

From the intended Compose project directory:

```bash
docker compose ps
docker compose logs --since 30m --tail 100
```

Compare timestamps, affected services and the first relevant error. Check the host, mount, container and application layers separately.

| Symptom | First check |
| --- | --- |
| Missing media after reboot | Exact mount source and startup ordering |
| Container running but unavailable | Application readiness and intended listener |
| Slow imports | Storage latency, capacity and workload |
| Missing metrics | Exporter state and scrape configuration |
| Repeated errors | First failure and dependency state |

Logs can contain tokens, private paths and personal data. Redact before sharing. Configure bounded log retention; changing Docker logging defaults may require container recreation to take effect.

## 6. Choose a backup strategy

| Method | Advantages | Limitations |
| --- | --- | --- |
| rsync | Simple file copies and transparent contents | No automatic version history or encryption |
| [Restic](https://restic.net/) | Encrypted, deduplicated snapshots | Repository credentials and retention need management |
| [BorgBackup](https://www.borgbackup.org/) | Deduplicated archives and optional encryption | Repository compatibility and maintenance need planning |
| Filesystem snapshots | Fast local rollback where supported | Same-device snapshots do not protect against disk loss |
| Application-native exports | Application-aware database or settings recovery | May omit external files and require version compatibility |

Use the 3-2-1 principle where practical: three copies, two storage media or independent storage types, one offsite. Protect at least one copy against accidental deletion or ransomware. RAID and synchronization alone are not backups.

Inventory Compose files, private environment settings, bind-mounted configuration, named volumes, databases, media and recovery credentials. Prioritize irreplaceable data. Store credentials securely and separately from public documentation.

Use application-supported database exports or a documented consistent snapshot procedure. Copying live database files with rsync is not automatically a consistent backup.

## 7. Practice backup and restore

This exercise uses disposable files only. It does not back up a real application.

```bash
lab=$(mktemp -d)
mkdir -p "$lab/source" "$lab/backup" "$lab/restore"
printf 'recovery practice\n' > "$lab/source/example.txt"
rsync -av --dry-run "$lab/source/" "$lab/backup/"
rsync -av "$lab/source/" "$lab/backup/"
rsync -av "$lab/backup/" "$lab/restore/"
cmp "$lab/source/example.txt" "$lab/restore/example.txt" && echo 'Content matches'
```

Expected: the restored file matches the original. A trailing slash on the source copies its contents. No deletion option is needed.

All three directories are on the same temporary filesystem: this demonstrates the procedure, not independent backup protection. Retain the exercise directory until reviewed, then remove only the disposable files using their verified paths.

For real backups:

1. Verify source and destination identities and available capacity.
2. Establish application consistency using its documented backup procedure.
3. Run the selected backup and record its result.
4. Restore into an isolated target, never over the only working copy.
5. Verify representative files, permissions, database integrity and actual application workflows.
6. Record elapsed time and compare with RPO and RTO targets.

Historical Immich backup work recorded a file transfer, but a successful isolated application restore has not been established. Do not treat transfer completion as recovery proof.

## 8. Plan maintenance and recovery

Before updating, record versions, read release notes, confirm compatible backups and define a rollback point. Update one dependency group at a time and verify its workflow before proceeding.

| Failure | Recovery priority |
| --- | --- |
| Missing storage | Stop dependent writes; verify and restore the intended mount |
| Failed application update | Follow supported rollback or restore a compatible backup |
| Database failure | Preserve evidence and restore a consistent copy in isolation |
| Host loss | Rebuild host, restore configuration and data, validate dependencies |
| Credential exposure | Revoke and rotate affected credentials; review access logs |

A historical media-server incident involved a missing external-drive mount at application startup. Storage was subsequently restored. The lesson is to verify mount identity before dependent workloads start, not to assume the exact cause of filesystem failure.

Avoid filesystem repair on mounted filesystems. Use the storage chapter and filesystem-specific recovery documentation before any repair.

## 9. Completion and handoff

- [ ] Required services and storage have documented baselines.
- [ ] Monitoring targets and alert delivery have been tested.
- [ ] Logs and metrics have retention limits and private access.
- [ ] Backup scope, schedule, destination and owner are recorded.
- [ ] Database backup consistency is addressed.
- [ ] At least one isolated restore has been verified for each critical workload.
- [ ] Recovery times and remaining risks are documented.
- [ ] Maintenance and rollback procedures are available.

**Validation status:** Historical observations and the existing deployment roadmap informed this draft. Tool comparisons are general recommendations; current official documentation, the disposable exercise and full application restore procedures require validation before publication.

**Next:** Final validation and handoff.
