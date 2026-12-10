# Chapter 9: Optional VPN Networking

**Goal:** Understand and validate selective outbound VPN networking without changing the host's management connection.

**Prerequisites:** Complete stages 3–7 in the [deployment roadmap](README.md). Use an isolated lab project on Ubuntu Server 24.04 or 26.04 LTS, with an authorized VPN account if testing a tunnel.

## 1. Decide whether a VPN is necessary

A VPN creates an encrypted connection between a client and a VPN endpoint. An outbound commercial VPN changes the path selected traffic takes to reach the internet. A remote-access VPN instead allows authorized clients to reach private resources. These are different jobs.

| Requirement | Appropriate starting point |
| --- | --- |
| Local media playback | Ordinary LAN networking |
| Private remote administration | Authorized remote-access VPN |
| Selected application outbound privacy | Dedicated outbound VPN gateway |
| Public HTTPS application | Separately designed secure access path |

A VPN does not replace application authentication, HTTPS, access controls or backups. It does not make activity anonymous or authorize access to content. Keep administrative access independent of an experimental outbound tunnel.

WireGuard and OpenVPN are two tunnel protocols. WireGuard uses public/private key pairs and configured peers; OpenVPN uses TLS-based authentication and provider-specific configuration. Choose a protocol supported by the provider and client rather than assuming their settings are interchangeable.

### Compare tunnel protocols

| Protocol | Advantages | Limitations |
| --- | --- | --- |
| WireGuard | Small configuration model, typically efficient, modern cryptography | UDP transport; requires correct peer keys and addresses |
| OpenVPN | Mature ecosystem, TCP or UDP transport, flexible authentication | More configuration complexity; TCP tunneling can reduce performance |

Actual throughput depends on hardware, endpoint load and network conditions. Prefer the protocol supported by your chosen provider and gateway release.

### Compare outbound VPN providers

These are candidate options, not endorsements or a ranking. Provider features, pricing, supported protocols and gateway compatibility can change. Verify current terms and the Gluetun provider documentation before purchasing.

| Option | Advantages | Limitations and checks |
| --- | --- | --- |
| [Proton VPN](https://protonvpn.com/) | WireGuard and OpenVPN options; open-source client applications | Check subscription, server eligibility and gateway authentication requirements |
| [Mullvad](https://mullvad.net/) | Privacy-oriented account model and straightforward service offering | Port forwarding discontinued; verify current protocol support |
| [AirVPN](https://airvpn.org/) | Advanced configuration and port forwarding options | More complex setup; check current endpoint and forwarding requirements |
| [Private Internet Access](https://www.privateinternetaccess.com/) | Configurable connections and broad server selection | Features vary by endpoint; check gateway integration and plan terms |
| [IVPN](https://www.ivpn.net/) | Privacy-oriented service and transparent policies | Smaller server selection; port forwarding discontinued |
| Self-hosted WireGuard | Control of endpoint, routing and access policies | Requires endpoint maintenance and security; traffic exits through your own endpoint |
| No outbound VPN | Fewer dependencies, simpler troubleshooting and lower overhead | No additional encrypted tunnel to an outbound VPN endpoint |

Commercial VPNs shift some trust from the local network and ISP to the VPN operator. Compare privacy policies, independent audits, supported authentication, cost, endpoint location and performance. No provider guarantees anonymity.

Port forwarding is not necessary for ordinary outbound connections. Only consider inbound access where an authorized application explicitly requires it. Do not expose administrative interfaces through a VPN forwarding feature.

### Remote-access alternatives

Self-hosted WireGuard and mesh VPN services such as Tailscale can provide private access to authorized homelab resources. A mesh service simplifies peer coordination but introduces service dependencies and access-policy considerations. Neither is automatically equivalent to a commercial outbound VPN. Remote administration is covered separately in the secure remote access stage.

### Provider selection worksheet

- Required purpose and applications:
- Supported protocol and gateway release:
- Subscription cost and account requirements:
- Required endpoint region and measured performance:
- Inbound connectivity required (yes/no):
- Privacy, credential storage and recovery requirements:

Record the reason for the selection. Keep provider-specific settings in the supplemental guide so changing providers does not require redesigning the entire media stack.

## 2. Understand the container network model

Gluetun is a containerized VPN client that can provide a shared network namespace for selected applications. A namespace defines a process's view of interfaces, routes, sockets and loopback.

```text
Host
  Ordinary Docker bridge
    Local application (independent network namespace)
    Gluetun (VPN gateway namespace)
      Selected application (shares gateway namespace)
```

The selected application retains its own filesystem and process lifecycle. Sharing networking does not share application configuration or storage.

| Compose setting | Meaning |
| --- | --- |
| Default project network | Independent container namespace on a project bridge |
| `network_mode: service:gluetun` | Share the namespace of a service in the same Compose project |
| `network_mode: container:NAME` | Share the namespace of an existing named container |

The service form expresses an intra-project dependency. The container form requires an existing target and additional lifecycle coordination. Neither is a substitute for testing readiness after a gateway restart or replacement.

Inside a shared namespace, `localhost` refers to that shared network view. Two applications cannot independently bind the same address and port there. Published host ports belong to the namespace-owning service, not the dependent service. Applications on another bridge need a deliberately configured communication path.

## 3. Prepare a safe test plan

Use a dedicated project rather than editing a working media stack. Begin with no published ports and no production applications attached. Choose a supported Gluetun image release and follow the provider-specific configuration instructions for that release.

Record the following without recording credentials:

- Provider and protocol.
- Image version or digest.
- Intended services and their network requirements.
- Expected tunnel endpoint region and approved connectivity checks.
- Required local access and any explicitly authorized exceptions.
- Recovery plan if the gateway is unavailable.

A typical gateway needs access to `/dev/net/tun` and the `NET_ADMIN` capability. These are additional privileges; do not grant them to unrelated applications. Avoid privileged mode as a blanket troubleshooting fix.

Check the host before starting a test:

```bash
docker context show
docker compose version
ip route
ls -l /dev/net/tun
```

Confirm the intended local Docker context, working host network and tunnel device. If the device is missing, investigate host or VM support before proceeding.

## 4. Protect provider configuration

Obtain credentials directly from the provider. Keep WireGuard private keys, OpenVPN credentials and downloaded configuration files out of Git and screenshots.

A local environment file can keep values out of a tracked Compose file, but it is not a security boundary. Docker administrators may be able to inspect environment variables. Prefer supported file-based secret inputs where available, and restrict access to credential files.

For an existing local secret file, verify its permissions:

```bash
stat -c '%a %U:%G %n' .env
```

If the file belongs to the deployment account and contains private values, `chmod 600 .env` restricts ordinary filesystem access to its owner. Check application-specific requirements before changing other files.

Keep sanitized examples in Git, not working provider files. Verify exclusions with `git check-ignore -v .env` when working in a Git repository. An ignore rule does not remove secrets already tracked or committed. Rotate exposed credentials.

Do not copy provider settings from old tutorials without checking current support. An interface address is not the same as the endpoint address, and a private key must correspond to the provider's registered configuration.

## 5. Review the gateway before attaching applications

Use the planned supplemental Gluetun guide to create an isolated gateway configuration. This chapter deliberately does not prescribe a universal provider environment file: required variables and supported authentication differ.

From the dedicated project directory, inspect the configuration without printing interpolated secrets:

```bash
docker compose config --quiet
docker compose config --services
```

Expected: successful validation and only the intended test services. Syntax validation does not establish correct credentials or a working tunnel.

After deploying the gateway using its reviewed application guide, inspect its state:

```bash
docker compose ps --all
docker compose logs --tail 50 gluetun
```

Review logs locally and redact sensitive details before sharing them. Check whether the gateway is running, whether its configured health check passes, and whether provider authentication succeeds. These are separate observations.

Do not attach production applications until the isolated gateway passes its validation gate.

## 6. Validate the network design

A running container does not prove a functioning tunnel. A successful tunnel handshake does not prove that every intended application uses it. A public address check alone does not establish DNS behavior or failure protection.

Use a controlled test client and an approved test endpoint. Record the intended path, observed result and time of each test. Do not include real public IP addresses in a public report.

| Test | Expected evidence |
| --- | --- |
| Host baseline | Host management connection remains available |
| Gateway health | Expected health state and successful tunnel establishment |
| Namespace membership | Intended test client shares the gateway network view |
| Outbound path | Approved test traffic uses the intended endpoint |
| DNS | Resolver behavior matches the documented design |
| Failure behavior | Test traffic is blocked when the tunnel is unavailable, if required by design |
| Recovery | Gateway and test client return to the expected state |
| Local access | Only deliberately authorized services are reachable |

Use a disposable client and controlled failure simulation in an isolated lab. Do not interrupt a production gateway to demonstrate failure behavior. Do not assume an application's restart policy or Compose startup dependency provides ongoing tunnel protection.

Read-only state checks for the isolated project:

```bash
docker compose ps --all
docker compose logs --tail 50 gluetun
```

Record the gateway container ID and its dependent container IDs from the project listing. Inspect only the necessary fields rather than dumping the complete configuration, which can contain credentials.

## 7. Troubleshoot from the host outward

| Symptom | First check | Next action |
| --- | --- | --- |
| Gateway repeatedly exits | Recent gateway logs | Check provider configuration and required device access |
| Missing interface address | Provider configuration fields | Compare with the current authorized provider profile |
| DNS timeouts | Host baseline and gateway logs | Separate host resolver problems from tunnel resolver problems |
| Application unreachable | Namespace and listener design | Check the intended address and port ownership |
| Port already in use | Host and shared namespace listeners | Resolve the conflict without exposing additional ports |
| Failure after gateway replacement | Dependent service state | Review lifecycle coordination in the isolated project |

Do not regenerate keys repeatedly, disable firewalls indiscriminately or restart every container at once. Change one variable at a time and record the result.

### Historical lesson: provider configuration mismatch

The April 2026 homelab notes record a Gluetun restart loop, DNS timeouts and a missing WireGuard interface address error. The reported recovery followed comparison with a provider-generated WireGuard configuration and correction of the supplied settings.

This is a historical observation, not a reproduced test. The notes also report a successful UDP probe, but a UDP probe alone does not establish that a remote VPN endpoint is reachable or that a firewall is uninvolved. The precise original root cause remains unverified.

The reusable lesson is to verify configuration identity before changing unrelated network settings. Never publish the original keys or configuration file.

### Historical lesson: namespace lifecycle

Later research records a transition between external-container and same-project service namespace references during provider changes. A matching namespace observation was recorded for one service pair at one point in time. That does not establish continued membership after recreation or prove every application's network path.

## 8. Cleanup and recovery

If the test fails, keep production services on their existing approved network configuration. Collect sanitized logs and record the failure before changing settings.

From the isolated test project only, confirm its identity and services:

```bash
docker compose ls
docker compose ps --all
```

After confirming that the project contains only disposable test services, stop and remove its containers and project network:

```bash
docker compose down
```

Do not add `--volumes` unless you deliberately intend to delete the project's named volumes. Bind-mounted host files remain on disk. Retain protected configuration only if needed for a future test.

Verify the project no longer has running containers and confirm host management access still works. Do not use global prune commands as part of this exercise.

## 9. Completion and handoff

- [ ] VPN requirement and scope documented.
- [ ] Provider-specific settings reviewed against current instructions.
- [ ] Credentials protected and excluded from public records.
- [ ] Gateway privileges limited to its documented requirements.
- [ ] Intended namespace and port ownership documented.
- [ ] Isolated connectivity, DNS, failure and recovery checks recorded.
- [ ] Cleanup verified without affecting unrelated services.

If VPN networking is unnecessary, record this stage as not applicable and continue to secure remote access.

### References and validation status

- [Gluetun documentation](https://github.com/qdm12/gluetun-wiki)
- [Docker Compose services reference](https://docs.docker.com/reference/compose-file/services/)
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- Historical research: April 2026 Homelab Bible troubleshooting notes and November 2026 configuration-change checkpoint (private research records).

**Status:** Draft informed by historical research. Current official documentation cross-check, provider-specific deployment guide and isolated runtime validation remain pending. No production deployment is required by this chapter.
