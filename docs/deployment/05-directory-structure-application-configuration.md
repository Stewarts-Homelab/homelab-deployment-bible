# Stage 6: Directory Structure and Application Configuration

**Goal:** Establish a predictable location for Compose files, application settings and persistent data before deploying services.

**Prerequisites:** Complete the storage and Docker stages in the [deployment roadmap](README.md). This guide targets Ubuntu Server 24.04 LTS and 26.04 LTS on a dedicated host or disposable VM.

> **Existing installations:** Do not move running applications, change ownership recursively, or replace existing configuration to match this example. Migration requires a separate backup and application-specific plan.

## 1. Decide where applications belong

A container can be replaced. Its configuration and important data should survive that replacement.

Keep deployment definitions separate from application-generated files and large personal collections. This makes it easier to understand what must be backed up and what can be recreated.

| Location | Typical use |
| --- | --- |
| `/srv/docker` | Service deployment files and application data; our convention |
| `/opt` | Optional software and administrator-managed installations |
| `~/docker` | A convenient user-managed lab directory |
| `/mnt/media` | Additional storage mounted in Stage 4, if used |
| `/var/lib/docker` | Common Docker-managed data location; verify the actual data root |

These are conventions, not mandatory Docker paths. Docker does not require Compose files to live in any particular directory. Do not manually rearrange Docker's internal storage.

## 2. Plan a consistent directory layout

Our example separates each Compose project from its application data:

```text
/srv/docker/
├── projects/
│   └── example-app/
│       ├── compose.yaml
│       ├── .env.example
│       └── .gitignore
└── appdata/
    └── example-app/
        └── config/

/mnt/media/                 # Optional verified data mount
└── library/
```

The example files will be created below. The media directory belongs to the storage stage, not to Docker's internal data root.

| Item | Purpose |
| --- | --- |
| `compose.yaml` | Describes services, networks, mounts and other settings |
| `.env.example` | Documents example variables without real secrets |
| `.env` | Optional local values for Compose interpolation |
| `appdata` | Persistent application files, where supported by the application |
| Media library | Personal files shared with authorized applications as needed |

One directory per Compose project is a useful starting convention. Related services can share a project when they need to be managed together.

## 3. Create the directories

Use your regular administrator account, not a root login. First inspect the proposed location:

```bash
whoami
id
findmnt --target /srv
ls -ld /srv /srv/docker
```

A missing `/srv/docker` is normal on a new host. If it already exists, inspect its contents and ownership before continuing. If `/srv` depends on a separate disk, verify that the intended filesystem is mounted first.

On a fresh host where `/srv/docker` does not exist, create the layout:

```bash
sudo mkdir -p /srv/docker/projects /srv/docker/appdata
sudo chown "$(id -un):$(id -gn)" /srv/docker/projects /srv/docker/appdata
sudo chmod 750 /srv/docker/projects /srv/docker/appdata
mkdir -p /srv/docker/projects/example-app
mkdir -p /srv/docker/appdata/example-app/config
chmod 750 /srv/docker/projects/example-app /srv/docker/appdata/example-app /srv/docker/appdata/example-app/config
```

This gives the administrator ownership of the two working directories without recursively changing unrelated files. The parent `/srv/docker` remains administrator-managed.

Verify:

```bash
ls -ld /srv/docker/{projects,appdata}
ls -ld /srv/docker/appdata/example-app/config
```

Expected: the working directories belong to your regular account and its primary group, with owner read, write and execute access.

These permissions are a starting point for administrator access, not a universal container permission policy. Application-specific access will be configured during deployment.

## 4. Understand persistent container storage

Containers have their own writable layer, but files stored only in that layer are lost when the container is removed. Persistent mounts allow data to survive container replacement.

| Storage type | How it works | Useful for |
| --- | --- | --- |
| Bind mount | Maps a specific host path into a container | Explicit configuration and media locations |
| Named volume | Docker manages a named storage resource | Application data managed through Docker |
| Container writable layer | Data belongs to the individual container | Temporary or disposable files |

Neither bind mounts nor named volumes are automatically backed up. Removing a volume can destroy its data.

### Example bind mount

The following is a Compose fragment, not a complete application deployment:

```yaml
volumes:
  - type: bind
    source: /srv/docker/appdata/example-app/config
    target: /config
    bind:
      create_host_path: false
```

`source` is the host directory. `target` is the path seen inside the container. The actual target must match the application's documentation; `/config` is not universal.

Setting `create_host_path: false` helps catch missing source directories. It does not prove that an underlying disk is mounted. Verify required mounts separately.

For files that an application only needs to read, consider `read_only: true` on the mount. Do not use read-only access for directories that the application must write to.

### Example named volume

```yaml
services:
  example:
    image: hello-world
    volumes:
      - example-data:/data
volumes:
  example-data:
```

This illustrates the syntax only. The hello-world image does not need persistent data. Docker normally scopes the volume name to the Compose project.

## 5. Create a Compose project without starting it

Move into the example project directory:

```bash
cd /srv/docker/projects/example-app
nano compose.yaml
```

Enter the following:

```yaml
services:
  example:
    image: "${EXAMPLE_IMAGE:-hello-world:latest}"
```

Save the file. This is a small configuration exercise, not our first application deployment. No ports or storage are exposed by this definition.

Create an example environment file:

```bash
nano .env.example
```

Enter:

```dotenv
EXAMPLE_IMAGE=hello-world:latest
```

The `${EXAMPLE_IMAGE:-hello-world:latest}` expression uses the variable when it is set and nonempty, otherwise it uses the default. The `.env.example` file is documentation; Compose does not automatically load it.

Validate the configuration from the project directory:

```bash
sudo docker compose config --quiet
```

Expected: no output and a successful exit status. This checks the Compose model without starting a container. It does not verify that an image can be downloaded or that an application will work.

Use a reviewed image version or digest for real deployments when reproducibility matters. The `latest` tag here is only a disposable example.

## 6. Environment variables and secrets

Environment variables can provide configuration such as time zones, application settings and image tags. A Compose `.env` file supplies values for interpolation; variables are not automatically passed into containers unless the service configuration requests them.

If a local environment file is needed, create it with restricted permissions. On a new project where `.env` does not already exist:

```bash
(umask 077; cp -n .env.example .env)
chmod 600 .env
```

Do not put real passwords or tokens in the example file. Environment variables are not a secure vault: privileged Docker users can inspect container settings, and resolved Compose output can expose sensitive values.

Compose secrets can provide files to selected services when the application supports file-based credentials. Local Compose secret source files still require appropriate host permissions and backup protection. They are not automatically encrypted at rest.

### Keep private data out of Git

Create a `.gitignore` in the project directory:

```gitignore
.env
.env.*
!.env.example
secrets/
```

Keep application databases, private keys, credentials and raw configuration exports outside public repositories. A `.gitignore` only affects untracked files; it does not remove previously committed secrets.

If a credential is accidentally published, revoke or rotate it promptly. Removing the file in a later commit is not sufficient.

## 7. Match permissions to the application

Linux checks numeric user and group IDs when accessing files. A container process may run under a different UID or GID from the host administrator.

Before deploying an application:

- Read its documented container user and storage requirements.
- Verify the ownership and permissions of the intended host directory.
- Grant only the access the application needs.
- Use documented UID/GID settings only when the image supports them.

`PUID` and `PGID` are conventions used by some images, not universal Docker settings. Likewise, setting Compose `user:` arbitrarily can prevent an application from initializing correctly.

Useful host checks:

```bash
id
ls -ld /srv/docker/appdata/example-app/config
namei -l /srv/docker/appdata/example-app/config
```

Do not solve permission errors with `chmod -R 777`. Identify which process needs access and which directory is blocking it.

### Lessons from the homelab

A media service on our lab server failed after a reboot when its required external storage was unavailable. The host directory layout alone did not guarantee that the drive was ready.

Before deploying an application that uses a separate disk, verify the exact mount and filesystem identity as described in Stage 4. Plan startup dependencies for services that require that storage. A container restart policy alone is not a storage readiness check.

## 8. Troubleshooting

| Symptom | Safe first check |
| --- | --- |
| Compose cannot find a configuration file | Check `pwd`, `ls -la` and the Compose filename |
| YAML validation fails | Check indentation, variable syntax and `docker compose config --quiet` |
| Permission denied | Check host directory ownership, parent permissions and application UID/GID |
| Bind mount source missing | Check the exact path and required filesystem mount |
| Data disappears after container replacement | Inspect mount definitions and confirm the application writes to the persistent target |
| Unexpected variable value | Check shell variables, `.env` and Compose interpolation precedence without exposing secrets |

Do not delete volumes or overwrite configuration while investigating. Back up important application data before making changes.

## 9. Completion and handoff

**Knowledge check:** If you remove a container, will a bind-mounted configuration directory disappear with it? Normally no. The host directory persists, but it still needs independent backups and correct mount configuration.

- [ ] I selected and documented a deployment directory convention.
- [ ] I created the project and application-data directories safely.
- [ ] I understand bind mounts and named volumes.
- [ ] I created and validated an example Compose definition without starting it.
- [ ] I understand environment interpolation and secret handling.
- [ ] I know how to inspect host permissions before deploying an application.
- [ ] I verified any required additional storage and understand startup dependencies.

Record the directory convention and any exceptions privately. Back up deployment definitions, required local settings and application data using application-appropriate methods. Database backups may require a supported export or a consistent stopped-state backup.

**Next:** Return to the [deployment roadmap](README.md) for Stage 7: deploying your first container.

---

### Maintainer validation status

**Documentation draft; runtime validation pending.** The layout is a recommended convention, not a requirement imposed by Docker. Directory creation, Compose validation and application-specific permissions require an isolated rehearsal on the target Ubuntu releases.

References: [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) · [Docker volumes](https://docs.docker.com/engine/storage/volumes/) · [Compose interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/) · [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/) · [Compose services reference](https://docs.docker.com/reference/compose-file/services/).
