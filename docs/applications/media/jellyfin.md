# Jellyfin: Deploy and Validate a Media Server

**Status:** Draft; runtime validation pending. Intended for the Ubuntu and Docker foundations in this book.

**Goal:** Deploy a local Jellyfin instance, configure a library of authorized media, verify playback and preserve application state.

## 1. Understand the application

Jellyfin organizes media files, retrieves metadata and streams content to compatible clients. It does not require a download client or an automated media acquisition stack.

| Option | Advantages | Trade-offs |
| --- | --- | --- |
| Jellyfin | Open source, self-hosted, no paid feature tier | You manage the server and clients |
| Plex | Broad client ecosystem | Some features require payment or account services |
| Emby | Mature library management | Some features require payment |
| Local media player | Minimal infrastructure | No centralized streaming library |

Use media you own or are authorized to access and distribute. A media server does not grant distribution rights.

### Playback modes

- **Direct Play:** The client accepts the original container, codecs and stream characteristics.
- **Direct Stream:** The server repackages compatible streams; audio may require conversion.
- **Transcoding:** The server converts incompatible streams or adjusts quality. Video conversion can consume substantial CPU or GPU resources.

Start with a compatible sample and software playback. Add acceleration only when the workload requires it.

## 2. Prepare the host

Complete the applicable [deployment gates](../../deployment/README.md), especially storage, Docker and configuration management.

| Requirement | Check |
| --- | --- |
| Supported Linux host | `cat /etc/os-release` |
| Docker Engine | `docker version` |
| Compose v2 | `docker compose version` |
| Available storage | `df -hT` |
| Available memory | `free -h` |
| Existing listeners | `ss -lnt` |

These are inventory checks, not proof of application readiness. Use an authorized Docker account. Docker daemon access can confer host-level privileges.

Choose a dedicated test project, an unused host port and separate configuration directories. Do not reuse a running server's configuration for a test instance.

## 3. Choose the image and storage layout

The existing [Jellyfin Compose template](../../../docker/jellyfin.compose.yaml) is the baseline for this guide. Select an explicit compatible release of `jellyfin/jellyfin` or a verified digest.

The LinuxServer image is another option, but its user identity and configuration conventions differ. Do not substitute it without reviewing its documentation and adapting the template.

| Host example | Container path | Access |
| --- | --- | --- |
| `/srv/docker/appdata/jellyfin-lab/config` | `/config` | Read/write |
| `/srv/docker/appdata/jellyfin-lab/cache` | `/cache` | Read/write |
| `/mnt/media/jellyfin-lab` | `/media` | Read-only |

The existing template maps a single media root. For this lab, keep only authorized test media under that root. For a larger deployment, consider separate read-only movie and television mappings rather than exposing the entire downloads tree.

Verify the exact intended mount before creating media directories. For a local filesystem with a known UUID, use the [storage checker](../../../examples/storage-check.md). Network storage requires source-specific verification.

```bash
findmnt --mountpoint /mnt/media -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Expected: the intended storage source and exact target. Substitute your actual mount point. Stop if the source is wrong or missing.

For a new dedicated lab, create the application directories after confirming their parent filesystem:

```bash
sudo mkdir -p /srv/docker/appdata/jellyfin-lab/{config,cache}
```

Create the test media directory only after confirming its backing mount. Place a small authorized video sample in it.

### Permissions

Determine the intended container identity using the selected image documentation. The official image supports explicit Compose `user` assignment; the existing template does not specify one. Review the image default before startup, or add an explicit numeric UID:GID and prepare the dedicated directories for that identity.

Inspect existing ownership with `stat -c '%U:%G %a %n' PATH`, substituting the actual path. Configuration and cache must be writable by the chosen identity; media must be readable and parent directories traversable. Do not recursively change ownership of a shared library or use `chmod 777` to resolve an access problem.

## 4. Configure and deploy

From the repository root, review [Docker templates](../../../docker/README.md). Create a private environment file without overwriting existing settings:

```bash
(umask 077; set -o noclobber; cat .env.example > .env.jellyfin-lab)
```

If the file exists, inspect it locally instead of overwriting it. Edit with your preferred editor. Fill the Jellyfin variables:

```dotenv
JELLYFIN_IMAGE=jellyfin/jellyfin:REPLACE_WITH_VERIFIED_RELEASE
JELLYFIN_CONFIG_DIR=/srv/docker/appdata/jellyfin-lab/config
JELLYFIN_CACHE_DIR=/srv/docker/appdata/jellyfin-lab/cache
MEDIA_ROOT=/mnt/media/jellyfin-lab
JELLYFIN_HOST_PORT=8096
```

Replace the image placeholder with a real release. Confirm the host port is unused. Other template variables may remain empty for this project.

Validate the Compose model:

```bash
docker compose -p homelab-jellyfin-lab \
  --env-file .env.jellyfin-lab \
  -f docker/jellyfin.compose.yaml config --quiet
```

Expected: exit status zero with no validation errors. This does not prove mount identity, permissions or runtime compatibility.

After verifying storage, identity and port availability, start the dedicated project:

```bash
docker compose -p homelab-jellyfin-lab \
  --env-file .env.jellyfin-lab \
  -f docker/jellyfin.compose.yaml up -d
```

Check its state and recent logs:

```bash
docker compose -p homelab-jellyfin-lab \
  --env-file .env.jellyfin-lab \
  -f docker/jellyfin.compose.yaml ps

docker compose -p homelab-jellyfin-lab \
  --env-file .env.jellyfin-lab \
  -f docker/jellyfin.compose.yaml logs --tail 100 jellyfin
```

Expected: a running container without repeated startup or permission failures. Inspect logs locally; redact identifiers before sharing.

## 5. Complete initial configuration

The template publishes the web interface on host loopback only. On the server, open `http://127.0.0.1:8096` (adjust the port if changed).

For a headless server, an authorized SSH client can forward a local port without exposing Jellyfin to the LAN:

```bash
ssh -N -L 127.0.0.1:18096:127.0.0.1:8096 USER@SERVER
```

Replace USER and SERVER with your authorized account and host. Keep the session open and visit `http://127.0.0.1:18096` on the client. Close the SSH session when finished.

In the setup wizard (labels may vary by version):

1. Choose the preferred language.
2. Create a unique administrator account and strong password.
3. Add a library with the appropriate content type and a path under `/media`.
4. Choose metadata language and providers appropriate to the library.
5. Leave unnecessary remote access and automatic router mapping disabled.
6. Finish setup and create a separate non-administrator playback account.

The library path is a container path, not the host's `/mnt/media` path. Check that the sample appears after the scan completes.

For LAN or external access, use the separate [secure remote access chapter](../../deployment/09-reverse-proxy-secure-remote-access.md). Do not expose the administration interface as a shortcut to testing.

## 6. Optional hardware acceleration

Software transcoding is the baseline. Hardware acceleration is a separate change with its own validation and rollback.

| Method | Host requirements | Container considerations |
| --- | --- | --- |
| CPU | Sufficient processor capacity | No GPU device mapping |
| Intel QSV / VA-API | Compatible Intel GPU and Linux driver | Appropriate render device and group access |
| AMD VA-API | Compatible AMD GPU and Linux driver | Appropriate render device and group access |
| NVIDIA NVENC/NVDEC | Compatible GPU and driver | NVIDIA Container Toolkit and supported GPU assignment |

Inspect the host before choosing a method:

```bash
ls -l /dev/dri
```

For NVIDIA hosts with the driver tools installed:

```bash
nvidia-smi
```

Missing devices or tools require investigation, not arbitrary permission changes. Device availability alone does not establish codec support.

For Intel or AMD, identify the correct render node and its group, then follow the matching official Jellyfin procedure for device mapping and supplemental groups. For NVIDIA, verify the driver and toolkit before adding GPU access. Do not grant privileged mode just to make transcoding work.

In Jellyfin's playback/transcoding settings, select only the supported acceleration method and codecs. Save the prior configuration first. Test an authorized sample that actually requires video transcoding, inspect the playback session and FFmpeg logs, and confirm hardware use with an appropriate host GPU monitor. Direct Play does not test acceleration.

If the test fails, revert the acceleration setting and container changes, then verify software playback again. Vendor-specific executable configurations are deferred to separate reviewed modules.

## 7. Validate the service

| Test | Acceptance evidence |
| --- | --- |
| Startup | Container remains running; no recurring fatal errors |
| Web access | Authorized client reaches the intended local interface |
| Authentication | Administrator and ordinary user have appropriate access |
| Library | Authorized sample is indexed from the correct container path |
| Direct Play | Compatible sample plays; session reports Direct Play |
| Transcoding | Controlled incompatible sample plays; session reports conversion |
| Hardware acceleration | If enabled, logs and GPU activity confirm actual use |
| Persistence | Settings survive an approved container recreation |
| Exposure | Only intended network paths are reachable |

Record the actual image version, client, sample codec, test date and observed playback mode. A running container or successful HTTP response is not proof of playback.

## 8. Troubleshoot, back up and maintain

| Symptom | First investigation |
| --- | --- |
| Web interface unavailable | Project state, logs, port and SSH forwarding |
| Empty library | Mount identity, container path and read permissions |
| Permission denied | Intended UID/GID and directory access |
| One file fails | Compare an authorized known-good sample and probe the affected file |
| Playback buffers | Playback mode, CPU/GPU load, storage and network throughput |
| Hardware transcoding fails | Device access, driver, codec support and FFmpeg logs |
| Proxy returns 502 | Proxy-to-origin path and backend readiness |

Use the [operations guides](../../operations/README.md) and [historical troubleshooting cases](../../troubleshooting/README.md) for deeper diagnosis. Historical Jellyfin listener activity did not by itself establish successful client playback.

Back up the configuration, Compose file and private settings using the [recovery chapter](../../deployment/10-monitoring-backups-recovery.md). Protect secrets and ensure application database consistency by using a supported backup method or stopping the dedicated instance for a consistent copy. Cache may be rebuildable; review version-specific requirements. Media requires its own backup policy.

Before upgrades, record the old image and configuration, read release notes and verify a restorable backup. Database migrations may prevent a simple image downgrade. Restore the matching pre-upgrade state if required.

For disposable lab cleanup, stop and remove only this project's containers and network:

```bash
docker compose -p homelab-jellyfin-lab \
  --env-file .env.jellyfin-lab \
  -f docker/jellyfin.compose.yaml down
```

Bind-mounted data remains. Do not prune volumes or delete media. The baseline template intentionally lacks an automatic restart policy; add one only after reviewing storage readiness and reboot behavior for a persistent deployment.

## 9. Completion and handoff

- [ ] Image and container identity recorded.
- [ ] Exact media mount and permissions verified.
- [ ] Administrator and playback accounts configured.
- [ ] Authorized sample playback verified.
- [ ] Optional acceleration tested or marked not applicable.
- [ ] Access boundaries verified.
- [ ] Backup and isolated restoration verified.
- [ ] Startup and maintenance policy documented.

Record results using the [final acceptance chapter](../../deployment/11-final-validation-handoff.md). All checks remain NOT TESTED until observed in the intended environment.

### References

- [Jellyfin container installation](https://jellyfin.org/docs/general/installation/container/)
- [Jellyfin hardware acceleration](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/)
- [Jellyfin documentation](https://jellyfin.org/docs/)

**Validation note:** This guide reuses the reconstructed repository template and prior research. Current image-specific requirements, alternative server features, GPU configurations and runtime behavior require further verification. No live deployment or restore was performed while drafting this guide.
