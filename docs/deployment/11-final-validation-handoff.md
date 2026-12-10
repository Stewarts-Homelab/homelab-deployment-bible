# Chapter 12: Final Validation and Handoff

**Goal:** Deliver a reproducible, maintainable deployment with evidence of the intended workflows.

**Prerequisites:** Complete the applicable earlier chapters. Obtain approval for disruptive tests and retain console access and recovery copies.

## 1. Define acceptance before testing

An installed service is not necessarily operational. An operational service is not necessarily ready for handoff.

| State | Meaning |
| --- | --- |
| Installed | Required software is present. |
| Operational | A defined workflow currently works. |
| Validated | A specific test passed with recorded evidence. |
| Accepted | The owner agrees that requirements and documented limitations are satisfied. |

Agree on the required services, users, storage capacity, access paths, recovery objectives and maintenance responsibilities. Optional VPNs, remote access and media services may be marked not applicable.

Use the following evidence labels throughout the deployment:

- PASS: observed result matches the acceptance criterion.
- FAIL: observed result does not match the criterion.
- BLOCKED: a prerequisite or authorization is missing.
- NOT TESTED: no execution evidence exists.
- N/A: excluded by the agreed scope.

Never turn an untested item into a pass because its configuration appears correct.

## 2. Record the host baseline

Run these read-only checks on the intended host:

```bash
hostnamectl
cat /etc/os-release
uname -r
free -h
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
systemctl --failed
```

Expected results:

- Host identity and OS release match the deployment record.
- Storage devices match the approved inventory.
- Available memory and disk capacity meet workload requirements.
- Failed units are investigated; an unrelated failed unit is not automatically a deployment failure.

Record the date, host role, software versions and any deviations. Keep raw inventory private when it contains identifiers.

## 3. Verify network and storage dependencies

```bash
ip -br address
ip route
timedatectl
findmnt --mountpoint /mnt/media
df -h /mnt/media
```

Replace `/mnt/media` with the actual required mount. A successful `df` alone can report the root filesystem when the intended disk is absent.

| Check | Acceptance criterion |
| --- | --- |
| Address and route | Match the approved network plan. |
| DNS | Required service names resolve from the intended client. |
| Time | Clock synchronization meets the deployment requirement. |
| Remote administration | Authorized login works; recovery console remains available. |
| Storage | Exact mount target and source identity match inventory. |
| Permissions | Service identity can perform only its required operations. |
| Persistence | Required mounts return after an approved reboot. |

For network storage, verify the expected server and export as well as the mount target. For local disks, compare stable device identity or filesystem UUID.

Do not create missing media directories to conceal a failed mount. Stop dependent workloads using their documented procedure until storage is restored.

## 4. Verify container and application workflows

From each applicable Compose project directory:

```bash
docker version
docker compose version
docker compose config --quiet
docker compose ps
docker compose logs --tail=50
```

The quiet configuration check validates the Compose model without printing interpolated configuration. Logs may still contain sensitive data; review before sharing.

Check image versions, restart policies, mount paths, service identities and published ports against the deployment record. A running container or healthy status does not prove the application workflow works.

| Workflow | Example acceptance criterion |
| --- | --- |
| Media library | Authorized sample appears and plays on the intended client. |
| Import | Authorized test file imports into the intended library. |
| Hardlinks | Disposable test files share device and inode where required. |
| Transcoding | Intended hardware or software path is observed during a test. |
| VPN | Selected services use the approved network path; failure behavior is validated in isolation. |
| Remote access | Intended client reaches the service with trusted TLS and required authentication. |
| Monitoring | Expected targets report data and a controlled alert reaches its recipient. |

Test only workflows in scope. Use lawful sample media and disposable data. Record the actual client and outcome, not just a screenshot of a dashboard.

## 5. Verify security and access boundaries

Review the intended access matrix before testing:

| Role | Intended access | Prohibited access |
| --- | --- | --- |
| Administrator | Approved management path | Unnecessary public management endpoints |
| Application user | Assigned application functions | Administrative settings and unrelated data |
| Unauthenticated client | Only explicitly public resources | Private services and protected functions |

From authorized test clients, verify permitted access and confirm that restricted functions are denied. Do not test unrelated third-party systems.

On the host, inspect listening sockets:

```bash
sudo ss -lntup
```

Compare listeners and Docker port publications to the intended exposure. A local socket listing cannot prove external reachability or firewall enforcement. Review the router, host and container access policies separately.

Confirm that:

- Default credentials have been replaced where applicable.
- Administrative access is limited to approved users and paths.
- TLS certificate verification succeeds where HTTPS is required.
- Secrets are excluded from public documentation and Git history.
- Credentials and recovery codes are transferred through an approved secure channel, not embedded in the handoff document.

## 6. Validate recovery and persistence

Agree on a maintenance window, affected users and rollback plan before any disruptive test.

### Backup acceptance

- Identify the backup source, destination, schedule and retention.
- Confirm application-consistent database backups where required.
- Restore representative data and configuration to an isolated target.
- Verify restored contents and application functionality.
- Record elapsed recovery time and compare with recovery objectives.

A successful copy or backup job is not evidence of a successful restore. Do not overwrite production data during a practice restoration.

### Reboot acceptance

Before an approved reboot, record required mounts, service states and client workflows. Confirm console access and notify affected users.

After reboot, repeat the host, storage and application checks. Verify that storage is ready before dependent workloads start, and confirm the actual client workflow again.

If the test fails, stop affected workloads safely, preserve logs and follow the recovery procedure. Do not repeatedly reboot in place of diagnosis.

## 7. Maintain an acceptance record

Use a separate private record for each deployment. The following blank matrix is a starting template, not a completed test report.

| ID | Requirement | Expected evidence | Result |
| --- | --- | --- | --- |
| A01 | Correct host and OS | Inventory and version output | NOT TESTED |
| A02 | Intended network access | Client login and DNS result | NOT TESTED |
| A03 | Correct persistent storage | Mount identity before/after reboot | NOT TESTED |
| A04 | Container configuration | Compose validation and status | NOT TESTED |
| A05 | Application workflow | Authorized client test | NOT TESTED |
| A06 | Access restrictions | Allowed and denied test results | NOT TESTED |
| A07 | Monitoring | Target and alert delivery evidence | NOT TESTED |
| A08 | Backup and recovery | Isolated restore and functional check | NOT TESTED |
| A09 | Startup persistence | Post-reboot workflow evidence | NOT TESTED |

For every executed test, add the date, tester, environment, actual result and evidence location. Record failed tests and retests separately rather than erasing the failure.

A critical failed or blocked requirement prevents acceptance of that scope. Noncritical exceptions require documented owner agreement and a follow-up plan.

## 8. Prepare the handoff package

| Record | Information to capture |
| --- | --- |
| Deployment scope | Required and excluded services |
| Hardware inventory | Host roles, storage and capacity |
| Network plan | Private addressing, DNS and approved access paths |
| Application inventory | Versions, project paths and dependencies |
| Storage map | Mount identities, ownership and backup coverage |
| Recovery plan | Backup locations, restore steps and recovery objectives |
| Acceptance evidence | Test results, exceptions and retest requirements |
| Maintenance plan | Owners, schedules, update and rollback procedures |
| Support contacts | Responsible person and escalation route |

Keep operational details in a private location. Publish only sanitized examples.

Agree on maintenance responsibilities. Example starting cadence:

- Daily: review backup failures and critical alerts.
- Weekly: review capacity, service health and unresolved incidents.
- Monthly: review updates, access permissions and storage health trends.
- Periodically: perform an isolated restore and review recovery objectives.

Adjust the cadence to workload criticality and owner requirements. Before upgrades, review release notes, capture a recoverable backup and define rollback criteria. Some database migrations require restoration rather than simply reverting an image tag.

For incidents, record symptoms, affected users, timestamps, recent changes and relevant logs. Identify the failing layer before changing configuration. Escalate when the issue exceeds the agreed support scope or recovery capability.

## 9. Completion and handoff

- [ ] All applicable requirements have recorded acceptance results.
- [ ] Critical failures and blockers are resolved.
- [ ] Remaining exceptions have owners and follow-up dates.
- [ ] Recovery procedures and responsibilities are documented.
- [ ] The owner has demonstrated the intended everyday workflow.
- [ ] Credentials have been transferred securely.
- [ ] The owner has approved the agreed deployment scope.

Record owner approval, date and accepted exceptions in the private deployment record. Acceptance applies only to the tested scope and environment; future changes may require retesting.

**Research basis:** The original Homelab Build Sequence and Validation Roadmap defines a validation gate for each stage and requires isolated restoration and a reproducible handoff. The historical project ledger distinguishes observed evidence, isolated fixtures and unresolved runtime tests. This chapter extends those principles into a proposed reusable acceptance template.

**Validation status:** Documentation draft. The commands and acceptance criteria require review and execution in the intended environment. No full deployment, reboot, restore or client acceptance test was performed for this chapter.
