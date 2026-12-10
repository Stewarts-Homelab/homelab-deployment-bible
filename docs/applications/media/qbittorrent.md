# qBittorrent Deployment and Operations

**Status:** Draft; runtime validation pending. Complete the Docker and storage foundations before deploying this application. Use only content you are authorized to download and distribute.

## 1. Understand the application

qBittorrent is a BitTorrent client with a browser-based management interface. It manages transfers, verifies file pieces and tracks download progress. It does not organize a media library or replace a backup system.

| Client | Advantages | Trade-offs |
| --- | --- | --- |
| qBittorrent | WebUI, categories, extensive controls | More settings to maintain |
| Transmission | Simple interface, lightweight | Fewer advanced management controls |
| Deluge | Extensible plugin architecture | Additional plugin maintenance |
| aria2 | Multiple download protocols | More command-line-oriented workflow |

Choose a client based on the workload and supported integrations rather than popularity alone.

## 2. Prepare the host

Complete these chapters first:

- [Docker Engine and Compose](../../deployment/04-docker-engine-compose.md)
- [Application directories](../../deployment/05-directory-structure-application-configuration.md)
- [Media storage](../../deployment/07-media-storage-application-deployment.md)
- [Optional VPN networking](../../deployment/08-optional-vpn-networking.md), if applicable.

Use an isolated lab or an authorized host. Verify the intended storage before creating directories or starting containers.

```bash
findmnt --mountpoint /mnt/media
findmnt --target /mnt/media -o TARGET,SOURCE,FSTYPE,OPTIONS
df -hT /mnt/media
id
```

Compare the mount source with your recorded storage inventory. A directory existing on the root filesystem is not evidence that the intended disk is mounted. Stop if the storage identity is wrong.

## 3. Choose the deployment architecture

| Approach | Appropriate use | Trade-off |
| --- | --- | --- |
| Standalone bridge network | Basic authorized transfers | Uses the host's ordinary network path |
| Shared Gluetun network | An environment requiring an approved VPN | Additional dependencies and failure modes |

A VPN is not a requirement for BitTorrent and does not grant permission to distribute copyrighted material. Follow the [Gluetun guide](../networking/gluetun.md) for the optional network architecture. The existing [combined Compose template](../../../docker/gluetun-qbittorrent.compose.yaml) is a separate reconstructed lab example; do not deploy both examples against the same configuration directory.

## 4. Prepare directories and configuration

The following standalone example uses disposable configuration and an authorized media storage mount. Adjust paths to match your verified environment.

```bash
mkdir -p "$HOME/qbit-lab/config"
mkdir -p "$HOME/qbit-lab/project"
mkdir -p /mnt/media/downloads/lab
cd "$HOME/qbit-lab/project"
```

If directory creation fails, investigate ownership and permissions. Do not recursively change permissions on an existing media library.

| Host path | Container path | Purpose |
| --- | --- | --- |
| `$HOME/qbit-lab/config` | `/config` | Application state and settings |
| `/mnt/media/downloads/lab` | `/downloads` | Disposable authorized test downloads |

For integrated media deployments, use the common `/data` layout described in the media storage chapter instead of mixing incompatible container paths.

Create a local `.env` file with your editor. Replace the image placeholder with a reviewed LinuxServer release tag or digest and the numeric IDs with your own values from `id`.

```dotenv
QBITTORRENT_IMAGE=lscr.io/linuxserver/qbittorrent:REPLACE_WITH_REVIEWED_TAG
PUID=1000
PGID=1000
```

The IDs shown are examples, not universal defaults. These settings are specific to the LinuxServer image. Protect the local configuration directory and exclude local environment files from version control.

## 5. Deploy the standalone lab

Create `compose.yaml` in the project directory:

```yaml
services:
  qbittorrent:
    image: ${QBITTORRENT_IMAGE:?Select a reviewed image}
    environment:
      PUID: ${PUID:?Set the user ID}
      PGID: ${PGID:?Set the group ID}
      WEBUI_PORT: '8080'
    ports:
      - '127.0.0.1:8080:8080'
    volumes:
      - type: bind
        source: ../config
        target: /config
        bind:
          create_host_path: false
      - type: bind
        source: /mnt/media/downloads/lab
        target: /downloads
        bind:
          create_host_path: false
```

The WebUI is published on host loopback only. No inbound peer port is published in this minimal example. This can limit peer connectivity but is sufficient for an initial authorized transfer test when suitable peers are available.

Check the mount again immediately before starting. The bind option prevents automatic directory creation but does not prove the correct disk is mounted.

```bash
docker compose -p qbit-lab config --quiet
docker compose -p qbit-lab up -d
docker compose -p qbit-lab ps
docker compose -p qbit-lab logs --tail 100 qbittorrent
```

Expected: the service starts without repeated exits or permission errors. A running service is only the first checkpoint. Keep logs private because initial credentials may appear in them.

## 6. Complete initial configuration

Open `http://127.0.0.1:8080` on the Docker host. For an authorized headless server, use an existing SSH management connection with local forwarding from your workstation:

```bash
ssh -N -L 18080:127.0.0.1:8080 user@lab-host
```

Then open `http://127.0.0.1:18080` on your workstation. Replace the SSH account and host with your own approved values. Close the SSH session when finished.

Use the initial credentials documented for the selected image release. Recent LinuxServer releases generate a temporary administrator password in the startup log when no password is configured. Set a unique password immediately and verify that signing out and signing back in works. Do not disable authentication or CSRF protection to resolve access problems.

In the application settings:

- Set the default save path to `/downloads` for this standalone example.
- Keep automatic start and queue limits appropriate for the lab workload.
- Review upload and download limits against your network and storage capacity.
- Keep the management interface private.

Use an official Linux distribution torrent, for example from [Ubuntu alternative downloads](https://ubuntu.com/download/alternative-downloads). Confirm that distribution permits redistribution. Stop the transfer if it uses unexpected storage or exceeds your resource budget.

## 7. Validate transfers and storage behavior

| Check | Expected evidence |
| --- | --- |
| Authentication | Correct credentials work; invalid credentials are rejected |
| Transfer | Authorized sample completes without persistent errors |
| Storage | Sample appears on the intended mounted filesystem |
| Integrity | Published checksum matches the completed ISO |
| Persistence | Configuration survives an intentional container restart |
| Access boundary | WebUI is reachable only through the intended management path |

Use the distribution's published checksum for the exact downloaded release. For example:

```bash
sha256sum /mnt/media/downloads/lab/REPLACE_WITH_ISO_FILENAME
```

Compare the complete digest with the official published value. A matching checksum establishes file integrity relative to that reference; use the distribution's signature verification instructions when authenticity verification is required.

### Understand performance bottlenecks

Downloading, uploading, piece verification and application imports can compete for the same disk. A mechanical drive may become latency-bound even when the network is not saturated.

```bash
docker stats --no-stream
df -hT /mnt/media
free -h
iostat -xz 2 5
```

The last command requires the `sysstat` package. Examine device throughput, request latency and queue depth together. Compare idle and busy samples. For network storage, host disk statistics alone may not describe the remote filesystem; consult the storage diagnostics chapter.

If the system becomes slow, pause authorized test transfers and compare the measurements again. Change one workload limit at a time. Do not assume a faster network or larger cache will solve a storage bottleneck.

Historical lab experience motivating this section included competing transfer and storage workloads. The example above is a proposed diagnostic procedure, not a reproduced benchmark.

## 8. Troubleshoot, back up and maintain

| Symptom | First safe check |
| --- | --- |
| WebUI unavailable | Compose status, published port and SSH forwarding |
| Login fails | Selected image's initial authentication documentation |
| Permission denied | Effective service identity and bind mount ownership |
| Unexpected disk usage | Exact mount identity and configured save path |
| Slow transfers | Peer availability, resource limits and disk latency |
| Import fails | Common container paths and service permissions |
| VPN-dependent service unavailable | Review Gluetun health and dependency status separately |

For application integrations, use the common storage layout from the media storage chapter. Categories are application labels; they do not automatically guarantee correct filesystem paths or successful imports. Test with authorized samples and verify the resulting files before enabling automation.

### Backup and recovery

Stop the isolated project before copying its configuration to a separate verified backup destination. Preserve the Compose file, selected image reference and application state. Treat configuration backups as sensitive because they may contain credentials or transfer history.

Test restoration into a separate project with a different host port and separate configuration directory. Do not allow two instances to write to the same state directory. Keep transfer activity disabled during restoration checks.

For upgrades, review release notes, record the old image reference and make a recoverable configuration backup before changing the selected image. An older image may not understand upgraded configuration; rollback may require restoring the matching backup.

To stop and remove the disposable project's containers and network:

```bash
docker compose -p qbit-lab down
```

Bind-mounted configuration and downloads remain on the host. Review them before any manual cleanup. Do not use global prune commands as an application recovery procedure.

## 9. Completion and handoff

- [ ] Selected image and version recorded.
- [ ] Storage identity and permissions verified.
- [ ] Private WebUI and authentication tested.
- [ ] Authorized sample transfer and checksum verified.
- [ ] Configuration persistence verified.
- [ ] Resource behavior reviewed.
- [ ] Backup and isolated restoration tested.
- [ ] Remaining limitations documented.

**Validation status:** Draft instructions; no runtime test or successful transfer is claimed. The standalone Compose example is newly proposed and requires isolated validation. The existing VPN-connected template remains unchanged.

### References

- [LinuxServer qBittorrent image documentation](https://docs.linuxserver.io/images/docker-qbittorrent/)
- [qBittorrent upstream wiki](https://github.com/qbittorrent/qBittorrent/wiki)
- [Docker diagnostics](../../operations/docker-diagnostics.md)
- [Storage diagnostics](../../operations/storage-diagnostics.md)

Check the documentation for the selected release before deployment.
