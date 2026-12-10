# Chapter 8: Media Storage and Application Deployment

**Goal:** Plan a media stack, establish consistent storage paths, and validate each service before integrating the next.

**Prerequisites:** Complete stages 1–7 in the [deployment roadmap](README.md). Use Ubuntu Server 24.04 or 26.04 LTS, a verified Docker host, and media you own or are authorized to use. This chapter is the architecture and validation guide; individual application installation guides are separate planned modules.

## 1. Understand the application roles

A media stack is a collection of cooperating services, not one application. Start with playback and add only the automation you need.

| Application | Role | Required? |
| --- | --- | --- |
| Jellyfin | Organizes and plays media | For this playback example |
| Sonarr | Manages television libraries | Optional |
| Radarr | Manages movie libraries | Optional |
| Prowlarr | Centralizes authorized indexer configuration | Optional |
| qBittorrent | Transfers authorized torrent content | Optional |
| Seerr | Provides a request interface | Optional |
| Portainer | Provides a Docker management interface | Optional |

Jellyfin can work independently of all the other services. A simple library of personal recordings is sufficient for the first deployment. Do not configure unauthorized content sources.

Keep the initial stack on a private network. Remote access and optional VPN networking belong to later stages.

## 2. Plan the media filesystem

The following example uses a single verified filesystem mounted at `/mnt/media`. Substitute your actual mount target consistently. Application configuration remains separate under `/srv/docker/appdata` as described in Chapter 6.

```text
/mnt/media/
├── downloads/
│   ├── movies/
│   └── tv/
├── movies/
└── tv/

/srv/docker/
├── projects/
│   └── media/
│       └── compose.yaml
└── appdata/
    ├── jellyfin/
    ├── sonarr/
    ├── radarr/
    ├── prowlarr/
    ├── qbittorrent/
    └── seerr/
```

Before creating directories, verify the intended mount:

```bash
findmnt --mountpoint /mnt/media
lsblk -f
df -hT /mnt/media
```

**Expected:** The exact mountpoint and source match the storage inventory from Chapter 4. Stop if the intended filesystem is missing. `df` alone may report the root filesystem when a media disk is not mounted.

Only after confirming the mount and authorized write access, create the required directories:

```bash
mkdir -p /mnt/media/{downloads/{movies,tv},movies,tv}
```

If permission is denied, review the ownership plan from Chapter 6. Do not recursively change ownership of an existing library or use `chmod 777` as a shortcut.

## 3. Keep container paths consistent

A bind mount maps a host directory into a container. The container path is not automatically the same as the host path.

| Service | Host source | Container destination | Access intent |
| --- | --- | --- | --- |
| qBittorrent | `/mnt/media` | `/data` | Read/write in download directories |
| Sonarr | `/mnt/media` | `/data` | Read/write for imports and TV library |
| Radarr | `/mnt/media` | `/data` | Read/write for imports and movie library |
| Jellyfin | `/mnt/media/movies` | `/movies` | Read-only for playback |
| Jellyfin | `/mnt/media/tv` | `/tv` | Read-only for playback |

The common parent bind is a deliberate convenience for services that import files. It exposes the whole parent tree to those containers; use service identities and filesystem permissions to limit unnecessary access. A stricter deployment may use different mounts, accepting the resulting import constraints.

Example Compose service fragment (not a complete deployable service):

```yaml
volumes:
  - type: bind
    source: /mnt/media
    target: /data
    bind:
      create_host_path: false
```

`create_host_path: false` helps catch missing source directories. It does not prove the correct filesystem is mounted. Keep the storage startup checks from Chapters 4 and 5.

Use `/data/tv` as the Sonarr library path and `/data/movies` as the Radarr library path in this design. A path reported by a download client must be accessible to the importing application. Remote path mapping translates path names; it does not mount storage or make different filesystems identical.

## 4. Understand hardlinks and atomic moves

A hardlink is another directory entry referencing the same file inode. Two names can refer to one set of file contents. Removing one name does not remove the data while another link remains.

Hardlinks require compatible filesystem support, permissions, and the same filesystem. Separate container mount boundaries can also prevent linking or atomic renaming. A common parent bind helps avoid unnecessary mount boundaries but does not guarantee success across nested filesystems.

An atomic rename within a compatible filesystem changes a file's name or location without copying its contents. Across filesystems, an application may need to copy and then remove the original instead.

For separate movie and TV disks, keep each download category on the same filesystem as its intended library if hardlink imports are required. A network share requires its own compatibility test.

### Practice with disposable files

After verifying both paths and write access, create unique test files rather than modifying real media:

```bash
source_file=$(mktemp /mnt/media/downloads/movies/.link-test.XXXXXX)
printf 'Homelab link test\n' > "$source_file"
target_file="/mnt/media/movies/$(basename "$source_file")"
ln -- "$source_file" "$target_file"
stat -c 'device=%d inode=%i links=%h name=%n' -- "$source_file" "$target_file"
```

Run each line separately and stop on any failure. Expected: matching device and inode numbers, with a link count of two. If `ln` fails, investigate permissions, mount boundaries and filesystem support. Do not force replacement of an existing file.

After recording the result, remove only the two test names you created:

```bash
rm -- "$target_file" "$source_file"
```

If the link failed, remove only the source test file; do not remove an existing target. This host-side exercise is not proof that the application can import through its own container mounts and identity. Repeat the identity check on an authorized application import later.

### Historical lesson

An earlier homelab audit identified 121 download/movie candidate pairs and reported 488 television pairs checked. Filesystem usage fell by approximately 952.78 GiB during a conversion interval. These observations are distinct: candidate counts do not prove completed conversions, and a filesystem usage delta is not an isolated measurement of hardlink savings. Full historical device/inode evidence was not recovered.

Never run a bulk deduplication script solely because two filenames or file sizes match. Verify content identity, filesystem identity, backups and a dry-run plan first.

## 5. Deploy in dependency order

Complete each applicable gate before moving on. The application-specific guides will provide image selection, Compose definitions, configuration screens and version-specific settings.

| Order | Service or component | Gate |
| --- | --- | --- |
| 1 | Storage and permissions | Correct live mounts; intended access |
| 2 | Jellyfin | Authorized test media plays locally |
| 3 | Optional download client | Authorized test transfer reaches expected directory |
| 4 | Sonarr and Radarr | Correct roots; controlled import succeeds |
| 5 | Prowlarr | Approved source and application connections work |
| 6 | Seerr | Authorized user and application connections work |

A download client can be tested using a lawful Linux distribution torrent. A media import test should use an authorized sample appropriate to the application's metadata and import requirements. Do not assume a Linux ISO is a valid movie or television import fixture.

If a service requires the optional VPN design, complete the relevant Chapter 9 checks before enabling that service's transfers. Do not assume a VPN is necessary for playback or local administration.

For each service, record the image publisher, version or digest, configuration location, ports, identity, dependencies and backup procedure. Use the image publisher's documented settings rather than copying environment variables between unrelated images.

## 6. Validate networking and playback

Compose services on a shared user-defined network can normally reach each other by service name. For example, a client on the same network might use `http://jellyfin:8096` if the service is named `jellyfin` and listens on that port.

Inside a container, `localhost` normally refers to that container's own network namespace, not the Docker host or another service. Shared network namespaces are a separate design covered later.

Publish only necessary host ports. Verify the intended bind address, firewall policy and authorized client access. Do not expose administrative interfaces directly to the internet.

From the intended project directory:

```bash
docker context show
docker compose config --quiet
docker compose ps
docker compose logs --tail 50
```

These checks assume a complete application-specific Compose file exists. They are not deployment commands. Review logs locally and redact secrets before sharing them.

For Jellyfin, validate direct playback first. Hardware acceleration is optional and depends on the host GPU, drivers, container device access, image and supported codecs. A visible GPU or enabled checkbox does not prove hardware transcoding works. Verify an actual authorized transcode using playback information and relevant logs. Keep software playback available as a diagnostic baseline.

## 7. Troubleshooting

| Symptom | First check | Next step |
| --- | --- | --- |
| Empty library after reboot | Exact live media mount | Restore the intended mount before scanning |
| Import path not found | Client-reported path and importing container mounts | Correct path consistency |
| Import copies instead of links | Device/inode identity and mount boundaries | Check filesystem support and import settings |
| Permission denied | Service identity and directory permissions | Grant only necessary access |
| Service running but unreachable | Published port, bind address and client path | Check network scope and logs |
| Playback works but transcoding fails | Playback information and transcoder logs | Check codec, driver and device access |
| Request integration fails | Service name, network and credentials | Test the intended internal connection |

In a previous homelab incident, Docker started before external media storage was available. Jellyfin could not access its expected library path. This is why a running container is not proof that its storage dependencies are ready.

Do not initiate a library cleanup or delete missing-media records until the intended storage is confirmed. Back up application configuration before upgrades or migration. A backup is not validated until an isolated restore has been checked.

## 8. Completion and handoff

- [ ] Media source and exact mountpoints documented.
- [ ] Configuration and media storage separated.
- [ ] Container paths and service identities recorded.
- [ ] Required services deployed using their application guides.
- [ ] Authorized playback and applicable import tests passed.
- [ ] Hardlink behavior verified where required.
- [ ] Intended network access and startup dependencies verified.
- [ ] Backup and rollback procedures recorded.

If a required application guide is not yet available, mark its gate pending. Do not treat this architecture chapter as a complete installation procedure.

**Further reading:** [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/), [Compose networking](https://docs.docker.com/compose/how-tos/networking/), [Jellyfin documentation](https://jellyfin.org/docs/), [Servarr wiki](https://wiki.servarr.com/), [TRaSH Guides](https://trash-guides.info/).

**Validation status:** Draft architecture and procedures informed by the original build roadmap and historical research checkpoint. Current application documentation cross-check, complete application modules and runtime validation on Ubuntu 24.04 and 26.04 remain pending. Example outputs are expectations, not executed test results.
