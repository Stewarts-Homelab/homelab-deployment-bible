# Stage 5: Install Docker Engine and Compose

**Goal:** Install Docker Engine and the Docker Compose plugin, understand their roles, and verify that the container runtime works.

**Prerequisites:** Complete the Ubuntu, networking, and storage stages in the [deployment roadmap](README.md). This guide targets Ubuntu Server 24.04 LTS and 26.04 LTS on a dedicated homelab host or disposable VM.

> **Existing Docker installation?** Do not remove packages, replace repositories, or change daemon settings on a working container host without a separate migration plan and verified backups.

## 1. Understand Docker

Docker packages applications and their dependencies into portable images. A container is a running or stopped instance created from an image.

| Term | Purpose |
| --- | --- |
| Image | Packaged application and its dependencies |
| Container | Instance of an image with its own runtime configuration |
| Docker Engine | Service that manages images, containers, networks and volumes |
| Registry | Location where container images are distributed |
| Volume | Docker-managed persistent storage |
| Bind mount | Maps a host file or directory into a container |
| Docker Compose | Defines and manages applications using YAML configuration |

Containers share the host's kernel rather than booting a separate operating system like a typical virtual machine. Isolation is useful, but it is not a guarantee of security.

Removing a container can remove data stored only in its writable layer. Important application data belongs in deliberately configured persistent storage.

## 2. Engine versus Compose

Docker Engine does the work. Compose describes how that work should be organized.

For a single container, the Docker CLI can specify an image, ports, environment variables and storage. As applications grow, keeping those options in a Compose file makes deployments easier to reproduce and review.

The modern Compose plugin uses `docker compose` (with a space). Older tutorials may use the standalone `docker-compose` command.

We'll write our first application configuration in later stages. For now, we only need a working runtime.

## 3. Check the host before installation

Run these inspection commands:

```bash
cat /etc/os-release
dpkg --print-architecture
free -h
df -h /
```

Confirm Ubuntu 24.04 LTS or 26.04 LTS, a supported architecture, and adequate available memory and disk space for the intended workload.

Check for existing container packages:

```bash
dpkg -l | grep -E 'docker|containerd|runc|podman'
```

No matching output is normal on a fresh installation. If packages are listed, inspect their status and purpose before continuing. Docker's official packages can conflict with distribution-provided packages such as `docker.io`, `containerd`, or `podman-docker`.

Check the [official Ubuntu installation instructions](https://docs.docker.com/engine/install/ubuntu/) for the current list of conflicts. Do not blindly remove an existing runtime or its dependencies.

## 4. Install Docker from its official APT repository

Using the official repository allows Docker packages to be managed through APT. We will use the repository signing key rather than an unreviewed installation script.

### 4.1 Install prerequisites

```bash
sudo apt update
sudo apt install ca-certificates curl
```

These packages provide certificate trust and the ability to retrieve the repository signing key over HTTPS.

### 4.2 Configure the repository signing key

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

The key allows APT to authenticate packages from the configured repository. If the download fails, stop and investigate rather than disabling signature verification.

### 4.3 Add the Docker repository

On a fresh host, create the repository configuration:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF_REPO
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF_REPO
```

This creates a deb822-format APT source using the host's release codename and architecture. For Ubuntu 24.04, the suite should be `noble`; for Ubuntu 26.04, it should be `resolute`.

Inspect the configuration and refresh package information:

```bash
cat /etc/apt/sources.list.d/docker.sources
sudo apt update
apt-cache policy docker-ce
```

**Expected:** A Docker CE candidate version from `download.docker.com`. Resolve repository or signature errors before continuing.

### 4.4 Install the runtime and plugins

```bash
sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

| Package | Role |
| --- | --- |
| docker-ce | Docker Engine |
| docker-ce-cli | Docker command-line client |
| containerd.io | Container runtime components |
| docker-buildx-plugin | Image-building functionality |
| docker-compose-plugin | Compose application management |

Review the proposed package changes before approving installation.

## 5. Verify Docker and Compose

Check the service and installed versions:

```bash
sudo systemctl status docker --no-pager
sudo docker version
sudo docker compose version
```

**Expected:** Docker is active, the version output includes both client and server information, and Compose reports an installed version.

If Docker is installed but inactive on this fresh host, inspect its logs before starting it:

```bash
sudo journalctl -u docker -b --no-pager -n 50
```

Once any errors are resolved, enable and start the service if needed:

```bash
sudo systemctl enable --now docker
```

### Run a disposable verification container

```bash
sudo docker run --rm hello-world
```

Docker downloads the image if it is not already available, creates a container, runs it and removes the container after it exits.

**Expected:** A message containing `Hello from Docker!`.

This verifies a basic image pull and container execution. It does not verify application networking, persistent storage, or production readiness.

## 6. Docker permissions and security

For this guide, use `sudo docker` and `sudo docker compose` when administrative access is required.

The Docker daemon normally runs with elevated privileges. Membership in the `docker` group grants effectively root-level control over the host. Adding a user to that group is a security decision, not simply a convenience setting.

Do not make the Docker socket world-writable or expose an unauthenticated Docker API over the network.

Other important practices:

- Use trusted images and review their documentation.
- Avoid privileged containers unless a specific, reviewed requirement exists.
- Grant only the host directories and devices an application needs.
- Keep credentials out of public Compose files and Git repositories.
- Plan updates and backups instead of assuming every new image is safe to deploy immediately.

**Optional advanced topic:** Rootless Docker provides a different privilege model with its own networking, storage and compatibility considerations. It is not required for this baseline.

### Docker and the host firewall

Publishing a container port can make it reachable from other devices. Docker manages networking and firewall rules, and published ports may bypass the UFW rules a beginner expects to protect them.

Do not assume that an active UFW firewall makes every published container port private. Review bind addresses, Docker's firewall behavior and actual reachability from an authorized client before exposing an application.

See [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

## 7. Storage and startup dependencies

Docker typically stores runtime data under `/var/lib/docker`; some installations also use `/var/lib/containerd` for image and snapshot storage. Actual locations depend on the installation and configuration.

Inspect the Docker data root and filesystem capacity:

```bash
sudo docker info --format '{{.DockerRootDir}}'
df -h /
```

Do not move runtime directories or change the storage driver as part of this beginner installation.

If you configured a separate media drive in Stage 4, verify it before deploying applications that depend on it:

```bash
findmnt --mountpoint /mnt/media
df -h /mnt/media
```

Replace `/mnt/media` with your actual mount point. If you use only the OS drive, check its available capacity instead.

A directory existing does not prove the intended drive is mounted there. A container may fail to start or write into the underlying OS filesystem when its expected storage is missing.

**Lesson from the homelab:** A media service failed to start after a reboot when its required external drive was unavailable. Checking the storage before starting dependent services became an important operational requirement.

Docker restart policies alone do not verify that the correct storage is mounted. We will address application startup dependencies when configuring the application stack.

## 8. Troubleshooting

| Symptom | Safe first check |
| --- | --- |
| APT signature or repository error | Check the signing key, repository file, system time and official instructions |
| No installation candidate | Check Ubuntu release, architecture and APT update results |
| Cannot connect to Docker daemon | Check `systemctl status docker` and Docker service logs |
| Permission denied on Docker socket | Use authorized `sudo` access; do not weaken socket permissions |
| Compose command not found | Check whether `docker-compose-plugin` is installed |
| Image pull fails | Check DNS, internet connectivity, registry access and available disk space |
| No space left on device | Check `df -h` and `df -i`; inspect usage before removing anything |

Useful read-only inspection commands:

```bash
sudo docker ps -a
sudo docker image ls
sudo docker system df
sudo journalctl -u docker -b --no-pager -n 50
```

Avoid running cleanup commands such as `docker system prune --volumes` simply because storage is low. Inspect what would be affected and protect application data first.

## 9. Completion and handoff

- [ ] Ubuntu and its package repository configuration are verified.
- [ ] Docker Engine is installed and active.
- [ ] The Docker client can communicate with the daemon.
- [ ] Docker Compose reports a version.
- [ ] The hello-world verification container runs successfully.
- [ ] I understand the privileges associated with Docker access.
- [ ] I understand why published ports require separate security review.
- [ ] Required storage is mounted and has adequate capacity.

Record the Ubuntu version, Docker Engine version, Compose version, data-root location and any unresolved issues in private deployment notes.

**Next:** Return to the [deployment roadmap](README.md) for Stage 6: directory structure and application configuration.

---

### Maintainer validation status

Documentation-reviewed; runtime validation pending. The installation sequence was cross-checked against Docker's official Ubuntu installation instructions on December 9, 2026. Clean Ubuntu 24.04 LTS and 26.04 LTS test hosts are still required for runtime validation. The verification container is not a substitute for an application deployment test.

References: [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Linux post-installation](https://docs.docker.com/engine/install/linux-postinstall/) · [Docker Compose](https://docs.docker.com/compose/) · [Docker storage](https://docs.docker.com/engine/storage/).
