# Gluetun: Optional Container VPN Networking

**Status:** Draft; isolated runtime validation pending.

**Goal:** Understand, configure and assess a VPN gateway for authorized container workloads without changing the host's default network path.

## 1. Understand the application

Gluetun provides a VPN connection within a Docker container. Applications can share its network namespace rather than each maintaining a separate VPN client. A network namespace contains interfaces, routes and sockets; it is not a separate virtual machine.

A VPN is optional. It does not replace application authentication, backups, TLS or host security. It does not grant permission to access or distribute copyrighted material.

| Approach | Advantages | Limitations |
| --- | --- | --- |
| Gluetun | Centralized container VPN configuration and health monitoring | Shared gateway becomes a dependency |
| Host VPN | Covers selected host traffic according to routing policy | Can disrupt management and other services |
| Dedicated VPN router | Central network policy | Additional equipment and routing complexity |
| No VPN | Simpler deployment and diagnosis | No additional VPN transport |

See [optional VPN networking](../../deployment/08-optional-vpn-networking.md) for architecture and provider comparisons.

## 2. Prepare the host

Complete the Docker and configuration chapters before proceeding. Use an isolated project rather than modifying a working media stack.

- Select an authorized workload and a supported VPN account.
- Confirm that the selected provider permits the intended use.
- Obtain configuration through the provider's official account interface.
- Record the selected image release and its documented configuration requirements.
- Confirm persistent storage and recovery access.

Read-only host checks:

```bash
docker version
docker compose version
ls -l /dev/net/tun
```

Expected: Docker client and server information, Compose version, and an available TUN device. A missing device or denied Docker access is a prerequisite failure, not a reason to grant unrestricted privileges.

## 3. Choose the configuration approach

| Approach | When to use it | Trade-off |
| --- | --- | --- |
| Native provider integration | Provider and protocol are supported by the selected release | Simpler settings, but provider-specific requirements |
| Custom WireGuard | Provider supplies compatible WireGuard configuration | More manual configuration and verification |
| OpenVPN | Provider or network requires it | Different credentials, configuration and performance characteristics |

Provider support changes. Consult the selected Gluetun release documentation rather than assuming that every provider supports every protocol or feature.

WireGuard configurations can contain an interface address, private key, peer public key, endpoint and optional preshared key. These fields serve different purposes. The interface address is not the public endpoint address.

Keep private keys, preshared keys and account credentials out of Git, screenshots and shared logs. Public keys are not private keys, but complete configuration files can still reveal sensitive network information.

## 4. Review the existing Compose template

The repository includes a reconstructed [Gluetun and qBittorrent template](../../../docker/gluetun-qbittorrent.compose.yaml). It is a draft reference, not a validated production deployment.

Review the [Docker template instructions](../../../docker/README.md) before using it. The combined example includes a dependent application; this chapter concentrates on the gateway configuration and does not require starting that application.

| Template setting | Purpose |
| --- | --- |
| `NET_ADMIN` | Allows network administration within the container's permitted context |
| `/dev/net/tun` | Exposes the host TUN device to the container |
| `VPN_SERVICE_PROVIDER` | Selects provider configuration mode |
| `VPN_TYPE` | Selects the VPN protocol |
| `/gluetun` | Persistent configuration location in the example |
| `network_mode: service:gluetun` | Dependent service shares the gateway network namespace |

Do not add privileged mode simply to resolve a startup error. Investigate the missing permission or device first.

The template uses custom WireGuard fields. Confirm the provider's requirements, including any optional preshared key, before treating the example as compatible. A mounted configuration file can affect configuration precedence; consult the release documentation before combining configuration methods.

The repository's example environment file contains placeholders, not usable credentials. Keep actual credentials in a protected local configuration and never commit rendered Compose output containing secrets.

## 5. Understand ports and dependencies

Three distinct mechanisms are often confused:

| Mechanism | Meaning |
| --- | --- |
| Docker port publication | Makes a container socket reachable through a host address and port |
| VPN provider port forwarding | Provider-controlled inbound connectivity through its VPN infrastructure |
| Router port forwarding | Inbound mapping at the local network router |

One does not automatically configure the others. This guide does not require inbound VPN or router forwarding.

When services share a network namespace, they also share its socket and interface space. Conflicting listening ports can prevent applications from starting. A gateway restart or recreation may affect dependent services; record the dependency and verify application recovery separately.

Keep administrative interfaces restricted to the intended management path. A VPN connection is not an access-control mechanism for an application interface.

## 6. Review health and service behavior

On an already authorized deployment, inspect the service state from its Compose project directory:

```bash
docker compose ps
docker compose logs --since 15m --tail 100 gluetun
```

Use the actual service name if it differs. Review logs locally because they may contain identifying network information.

| Observation | Interpretation |
| --- | --- |
| Running | Container process is active |
| Healthy | Configured health probe reports success |
| Restarting | Process repeatedly exits or is restarted |
| Authentication error | Account or configuration may be rejected |
| DNS error | Name resolution failed at the observed stage |

A healthy status is not proof of application availability, privacy, or correct routing. Record the exact scope of each check.

Use the [Docker diagnostics](../../operations/docker-diagnostics.md) and [reachability diagnostics](../../operations/reachability-diagnostics.md) for read-only investigation of an existing authorized service.

## 7. Troubleshoot common failures

| Symptom | First investigation |
| --- | --- |
| Missing TUN device | Host device availability and platform support |
| Permission denied | Required capability and device access |
| Invalid WireGuard address | Compare interface address with the provider-issued configuration |
| Authentication failure | Verify account status and configuration locally |
| Repeated health failures | Compare timestamps, DNS and connection errors |
| Application unavailable | Separate gateway health from application state and listener behavior |
| Configuration unexpectedly ignored | Review configuration precedence and selected release documentation |

Historical lesson: an earlier homelab WireGuard configuration was missing its interface address. Provider-issued configuration helped resolve the configuration problem. This is a historical lesson, not evidence that every similar failure has the same cause.

Do not repeatedly regenerate credentials, change DNS and modify firewall settings simultaneously. Preserve the first error and change one variable at a time.

## 8. Maintain and recover

Record the selected image version, provider configuration method, dependent services and intended management path. Keep secret-bearing configuration in protected backups separate from the public repository.

Before upgrades:

1. Read release notes for configuration changes.
2. Preserve the previous image reference and protected configuration.
3. Plan an isolated maintenance window for dependent applications.
4. Define acceptance and rollback criteria before making changes.
5. Verify the intended authorized application workflow after maintenance.

If credentials are exposed, revoke or rotate them through the provider. Removing a file from the latest Git commit does not remove its history.

Avoid broad Docker cleanup commands during recovery. See [monitoring, backups and recovery](../../deployment/10-monitoring-backups-recovery.md).

## 9. Completion and handoff

- [ ] VPN requirement and authorized workload documented.
- [ ] Provider and protocol selected using current documentation.
- [ ] Host prerequisites checked.
- [ ] Configuration reviewed without exposing credentials.
- [ ] Management access boundaries documented.
- [ ] Gateway health and application acceptance recorded separately.
- [ ] Maintenance and recovery procedure recorded.

**Validation record:** This guide is a configuration review and operational reference. It does not establish a tested deployment, verified provider compatibility, or successful failure containment. Record isolated runtime results before promoting the draft to an accepted procedure.

### Upstream references

- [Gluetun project and documentation](https://github.com/qdm12/gluetun)
- [Gluetun wiki](https://github.com/qdm12/gluetun-wiki)
- [Docker Compose service reference](https://docs.docker.com/reference/compose-file/services/)
