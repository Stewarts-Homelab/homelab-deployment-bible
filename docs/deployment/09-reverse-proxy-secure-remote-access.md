# Chapter 10: Reverse Proxy and Secure Remote Access

**Goal:** Choose an access architecture, understand its trust boundaries, and validate a local application before allowing remote access.

**Prerequisites:** Chapters 3, 5 and 7; a working local application; an authorized test client; a recovery path to the server.

## 1. Decide who needs access

Remote access is not a requirement for every homelab. Start with the smallest audience and the fewest exposed services.

| Requirement | Recommended starting point |
| --- | --- |
| Applications used only at home | LAN-only access |
| Administrator away from home | Private VPN with restricted access |
| Family or trusted users | Private access with individual identities |
| Browser application for external users | Authenticated application gateway, if necessary |
| Public website | Dedicated reverse proxy and hardened public application |

Keep SSH, Docker APIs, Portainer and monitoring administration private. A public hostname is not an access control.

Record the application, intended users, required client types, data sensitivity and acceptable downtime before choosing a product.

## 2. Understand the components

- **DNS:** translates a hostname into an address or another name.
- **Reverse proxy:** receives client requests and forwards them to an application (the origin).
- **TLS:** protects a connection and verifies the identity of its endpoint.
- **Tunnel:** transports traffic between endpoints; it does not necessarily authenticate application users.
- **Private VPN:** connects authorized devices to a private network according to routing and access policies.
- **Authentication:** establishes identity. Authorization determines what that identity can access.

A reverse proxy is not automatically a VPN, firewall or identity provider.

```text
Private access:
Authorized client -> private VPN -> permitted application

Public application access:
Client -> HTTPS frontend -> access policy -> origin application
```

These are conceptual paths, not complete configurations. TLS may terminate at the frontend; protection and trust on the origin connection must be evaluated separately.

An outbound commercial VPN from Chapter 9 solves a different problem from inbound remote access. Do not assume that purchasing one provides the other.

## 3. Compare the available solutions

| Solution | Strengths | Tradeoffs |
| --- | --- | --- |
| LAN only | Minimal exposure, no external dependency | No remote access |
| [Tailscale](https://tailscale.com/kb/) | Private device connectivity, managed identity and coordination | Client enrollment, policy configuration, external service dependency |
| [WireGuard](https://www.wireguard.com/) | Self-managed encrypted network, direct control | Key management, routing, reachable endpoint and maintenance |
| [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/) | Outbound connector, avoids inbound router forwarding for tunnel traffic | Provider dependency, access policy and client compatibility considerations |
| [Nginx Proxy Manager](https://nginxproxymanager.com/) | Graphical reverse proxy management | Administrative UI requires protection; another application to maintain |
| [Caddy](https://caddyserver.com/docs/) | Concise configuration, automated HTTPS in supported environments | Certificate issuance prerequisites and configuration learning |
| [Traefik](https://doc.traefik.io/traefik/) | Dynamic service discovery and container integration | More concepts; Docker API access requires careful protection |
| [NGINX](https://nginx.org/en/docs/) | Explicit configuration and extensive control | Manual configuration, certificate lifecycle and maintenance |

These are alternatives within different categories, not interchangeable products. A private VPN and a reverse proxy can coexist. A tunnel can forward to a reverse proxy or an application directly.

### Selection worksheet

| Question | Your answer |
| --- | --- |
| Who requires access? | |
| Is client software acceptable? | |
| Is a public hostname necessary? | |
| Is the internet connection behind CGNAT? | |
| Who manages identities and revocation? | |
| What are the provider costs and usage restrictions? | |
| How will access be disabled during an incident? | |

Check current licensing, subscription limits, supported protocols and provider terms before deployment. In particular, do not assume a hosted tunnel permits every media streaming workload or supports every native application client.

## 4. Prepare the local origin

Use the disposable NGINX service from Chapter 7 or another authorized local test application. Do not begin with a production media library or administrative interface.

From the existing Compose project directory:

```bash
docker compose ps
ss -lnt
curl --fail --show-error --max-time 10 http://127.0.0.1:18080/
```

Expected: the test container is running, its intended listener exists, and the local test page is returned. The example port assumes Chapter 7's loopback publication is still configured.

If the test service was removed, recreate it using Chapter 7 before proceeding. A running container alone does not prove application readiness.

### Understand the origin address

| Frontend location | Origin addressing consideration |
| --- | --- |
| Same host, outside Docker | A host loopback listener can be appropriate |
| Separate container | Loopback refers to that container, not the host |
| Shared Docker network | Use the backend service name and internal port |
| Different host | Use an authorized reachable address and appropriate transport protection |

Do not change an application to listen on every interface simply to resolve a namespace mistake. Verify the intended connection path first.

## 5. Plan access controls and transport security

Before enrolling a remote client or publishing an application, document:

- Individual user identities and least-privilege access.
- Multifactor authentication where supported.
- Device enrollment and revocation procedures.
- Application authentication and authorization.
- TLS certificate ownership, renewal and origin trust.
- Secret storage, updates, logging and recovery.

For private access, restrict network policy to the required application and authorized devices. Avoid granting access to an entire LAN by default.

For externally accessible applications, verify both frontend policy and application permissions. An authenticated frontend does not automatically replace application-level authorization.

### Docker and firewall boundaries

Published Docker ports can interact with host firewall rules differently from ordinary host listeners. Do not rely on UFW status alone as proof of isolation.

Prefer an internal Docker network or loopback publication where the architecture permits. Review actual published ports and verify access from an authorized test client.

```bash
docker compose ps
sudo ufw status verbose
ss -lnt
```

These observations are complementary, not a complete security audit. Do not expose a Docker socket or management interface to the internet.

### Provider-specific deployment

Use the selected product's official installation and configuration guide. Keep provider credentials outside version control. The supplemental application guides will contain version-specific deployment procedures.

This chapter deliberately stops short of enabling a public listener or modifying router rules. Establish the private test path first and approve any expansion of exposure separately.

## 6. Validate the intended access path

Use only your own test service and enrolled clients. Record the expected access policy before testing.

| Test | Expected result |
| --- | --- |
| Local origin | Test page responds |
| Authorized remote client | Intended application works |
| Unenrolled or unauthorized test client | Access denied |
| Revoked test identity | Access no longer permitted |
| Certificate validation | Trusted certificate matches intended hostname |
| Administrative services | Not reachable through the application access path |
| Application workflow | Required client features work, not just the login page |

For an already configured HTTPS test endpoint, substitute its authorized hostname:

```bash
read -r -p 'Authorized test hostname: ' TEST_HOST
getent ahosts "$TEST_HOST"
curl --show-error --max-time 10 --output /dev/null \
  --write-out 'HTTP status: %{http_code}\n' "https://${TEST_HOST}/"
```

Do not use `curl -k` to make a certificate error disappear. An HTTP response may be a login redirect or access denial; it does not establish successful authentication or application functionality.

Repeat the intended workflow from the enrolled remote client. Record the result without publishing addresses, session cookies, tokens or private logs.

## 7. Troubleshoot from the client toward the origin

Use one observation at a time. Avoid changing DNS, firewall rules and application settings simultaneously.

| Symptom | First checks |
| --- | --- |
| Name does not resolve | Intended DNS record and client resolver |
| Connection timeout | Client route, access policy and expected listener |
| Certificate error | Hostname, certificate trust, expiry and clock |
| HTTP 401 or 403 | Identity, access policy and application permissions |
| HTTP 502 | Frontend logs, origin address, protocol and readiness |
| Login works but playback fails | Client compatibility, application logs and provider restrictions |

From the relevant local Compose project:

```bash
docker compose ps
docker compose logs --tail=50
```

Logs may contain sensitive information. Review and redact before sharing. Match timestamps between frontend and origin where available.

### Historical homelab lesson

Prior research recorded Jellyfin listener changes and reported Cloudflare Tunnel usage. The original diagnostic review did not establish a matched tunnel origin configuration or end-to-end playback test. A listener on the server is evidence of a listener, not proof of a successful remote application path.

The diagnostic sequence developed in that research is useful here: DNS, route, listener, TLS, HTTP, origin and application workflow. An HTTP gateway error narrows the investigation but does not establish its root cause.

## 8. Recovery and maintenance

Before changing remote access, retain a working local administration path and save the previous configuration securely.

If a new access path fails:

1. Disable the newly introduced access path using the selected product's documented controls.
2. Revoke temporary test identities or credentials if appropriate.
3. Restore the previous known-good configuration.
4. Verify local administration and application availability.
5. Record the failure and the evidence before attempting another change.

Do not remove existing working access until its replacement has been validated. Avoid broad firewall resets and blanket access policies as troubleshooting shortcuts.

Schedule certificate renewal checks, software updates, access reviews and configuration backups. Test restoration in an isolated environment before relying on the backup.

## 9. Completion and handoff

- [ ] Access requirements and chosen architecture documented.
- [ ] Alternatives and tradeoffs considered.
- [ ] Local origin verified.
- [ ] Authorized and unauthorized access tested.
- [ ] TLS and application workflow verified.
- [ ] Administrative interfaces remain private.
- [ ] Recovery and revocation procedures documented.
- [ ] Secrets excluded from public documentation.

**Validation status:** Draft architecture and diagnostic guide. Historical research informed the design; product-specific features, current documentation and runtime tests remain pending. No public access configuration has been deployed or tested for this chapter.

**Next:** Chapter 11, Monitoring, Backups and Recovery.
