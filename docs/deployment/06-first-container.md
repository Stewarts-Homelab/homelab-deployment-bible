# Chapter 7: Deploying Your First Container

**Goal:** Deploy, inspect, recreate and remove an isolated web service using Docker Compose.

**Prerequisites:** Complete stages 5 and 6 of the [deployment roadmap](README.md). Use Ubuntu Server 24.04 or 26.04 LTS with working Docker Engine and Compose v2. Use a disposable lab host or an approved isolated project.

## 1. Understand what we are deploying

NGINX is a web server. In this exercise it serves a static HTML file without a database or external application dependencies.

| Component | Purpose |
| --- | --- |
| Image | Packaged NGINX software |
| Container | Running instance of the image |
| Compose project | Groups the service and its network |
| Bind mount | Makes a host file available inside the container |
| Published port | Connects a host address and port to the container port |

The service will listen on host loopback only. Do not configure router forwarding, a public tunnel or firewall exceptions for this exercise.

## 2. Check the host and prepare the project

Confirm that the Docker context points to the intended local lab host.

```bash
docker context show
docker context ls
docker compose version
docker info --format '{{.ServerVersion}}'
docker compose ls --all
sudo ss -ltn 'sport = :18080'
```

The Engine should respond, and port 18080 should have no listening socket. Also check existing container port mappings with `docker ps`. Stop if the context is unfamiliar or the port is already allocated. Choose another unused port and update the remaining examples consistently if necessary.

Use the directory convention introduced in [Chapter 6](05-directory-structure-application-configuration.md). The following paths are reserved for this disposable exercise. Check that neither exists before creating them:

```bash
ls -ld /srv/docker/projects/first-container /srv/docker/appdata/first-container
```

Missing-path messages are expected on the first run. If either exists, inspect it and choose a different unused project rather than overwriting existing files.

```bash
sudo install -d -o "$(id -u)" -g "$(id -g)" -m 0755 \
  /srv/docker/projects/first-container \
  /srv/docker/appdata/first-container/html
cd /srv/docker/projects/first-container
```

Run these commands as your normal authorized administrator, not from a root login. Only the new lab directories need this ownership. Do not recursively change permissions on existing applications.

Create a test page:

```bash
printf '%s\n' '<h1>My first container works</h1>' \
  > /srv/docker/appdata/first-container/html/index.html
chmod 0644 /srv/docker/appdata/first-container/html/index.html
```

## 3. Describe the service with Compose

Create `compose.yaml` in the project directory using your preferred text editor.

```yaml
name: first-container
services:
  web:
    image: nginx:stable-alpine
    ports:
      - "127.0.0.1:18080:80"
    volumes:
      - type: bind
        source: /srv/docker/appdata/first-container/html
        target: /usr/share/nginx/html
        read_only: true
        bind:
          create_host_path: false
```

| Setting | Meaning |
| --- | --- |
| `name` | Explicit project identity |
| `web` | Compose service name |
| `image` | NGINX image and tag |
| `127.0.0.1:18080:80` | Host loopback, host port, container port |
| `source` | Existing directory on the Docker host |
| `target` | Directory inside the container |
| `read_only` | Prevents writes through this mount |
| `create_host_path: false` | Fails instead of silently creating a missing source directory |

YAML indentation matters. Use spaces rather than tabs. The image tag is mutable; record the resolved image digest for repeatable testing. No automatic restart policy is needed for this disposable service.

Validate the model before starting anything:

```bash
docker compose config --quiet
```

Expected: no output and a successful exit status. This checks configuration, not whether the image runs or the application responds.

## 4. Pull and start the container

```bash
docker compose pull
docker image inspect nginx:stable-alpine --format '{{json .RepoDigests}}'
docker compose up -d
docker compose ps --all
```

`pull` downloads the image. `up -d` creates and starts the service in the background. Compose normally creates a project bridge network automatically.

Expected example (abbreviated; actual image and status may differ):

```text
NAME                    SERVICE   STATUS   PORTS
first-container-web-1   web       Up       127.0.0.1:18080->80/tcp
```

If startup fails, read the error before retrying. Do not remove other containers or prune Docker resources to fix this project.

## 5. Verify the application and its access path

Run the following on the Docker host:

```bash
curl -fsS http://127.0.0.1:18080/
docker compose port web 80
docker compose logs --tail 30 web
```

Expected page:

```html
<h1>My first container works</h1>
```

The published address should be `127.0.0.1:18080`. Logs should show normal startup and a successful HTTP request. If curl is missing, install it through the host's approved package manager or use an existing local HTTP client.

Running means the process exists. Healthy means a configured health probe passes. Reachable means a client can successfully use the intended access path. This example has no configured Docker health check, so do not claim a healthy status from `Up` alone.

From an authorized second LAN device, verify that the host's LAN address on port 18080 does not serve this page. Use the actual host address from Chapter 3. Loopback publishing is not authentication; local processes can still connect. Use a supported current Engine; older releases had limitations around localhost publishing.

If administering a headless host over SSH, run curl in that SSH session. Your workstation's localhost is not the server's localhost.

## 6. Verify persistent content

Inspect the actual mount rather than trusting the YAML alone:

```bash
docker inspect --format '{{json .Mounts}}' "$(docker compose ps -q web)"
```

Confirm the source is the intended HTML directory, destination is `/usr/share/nginx/html`, and `RW` is false.

Change the page on the host:

```bash
printf '%s\n' '<h1>Persistent content verified</h1>' \
  > /srv/docker/appdata/first-container/html/index.html
curl -fsS http://127.0.0.1:18080/
```

The new content should appear without rebuilding the image. A read-only container mount does not prevent an authorized host user from editing the source.

Record the container ID, recreate the service, and check again:

```bash
docker compose ps -q web
docker compose up -d --force-recreate
docker compose ps -q web
curl -fsS http://127.0.0.1:18080/
```

The container ID should change while the edited page remains. This demonstrates persistence across container replacement, not backup or disaster recovery.

## 7. Practice the container lifecycle

| Command | Effect |
| --- | --- |
| `docker compose stop` | Stops services without removing containers |
| `docker compose start` | Starts existing stopped containers |
| `docker compose restart` | Restarts existing containers; does not apply changed Compose settings |
| `docker compose up -d` | Reconciles services with the current Compose configuration |
| `docker compose down` | Removes project containers and its managed network by default |

Try stopping and starting this project:

```bash
docker compose stop
docker compose ps --all
docker compose start
curl -fsS http://127.0.0.1:18080/
```

Expected: the stopped container is listed as exited, then the page becomes available again after startup.

## 8. Troubleshooting and cleanup

| Symptom | First check | Next action |
| --- | --- | --- |
| Invalid YAML | `docker compose config --quiet` | Correct indentation or the reported field |
| Image pull fails | Read the pull error | Check DNS, connectivity, registry access and tag |
| Port already allocated | `docker ps` and `ss -ltn` | Select an unused port; do not stop unrelated services |
| Container exits | `docker compose ps --all` | Read `docker compose logs --tail 50 web` |
| Page missing or forbidden | Inspect mount and file permissions | Verify source, target and readable index file |
| Local request fails | `docker compose port web 80` | Check status, address, port and logs |
| LAN request fails | Check published address | Expected for this loopback-only exercise |

See the [operations playbook](../operations/README.md) for deeper diagnostics. Check the context, service state and access path before changing configuration.

When finished, confirm you are in the intended project and remove only its containers and network:

```bash
pwd
docker compose ps --all
docker compose down
docker compose ps --all
docker network ls --filter label=com.docker.compose.project=first-container
curl --max-time 5 -fsS http://127.0.0.1:18080/
```

Expected: no project containers or project network remain, and the HTTP request fails if no other service has claimed the port. The image, Compose file and host HTML file remain available for future practice.

Do not use `docker system prune` or `down -v` for routine cleanup. Those commands have different deletion scopes. If a deployment fails, preserve its configuration and relevant logs before removing it.

## 9. Completion and handoff

- [ ] Correct Docker context and isolated project confirmed.
- [ ] Compose model validated and image digest recorded.
- [ ] Container starts and serves the expected page locally.
- [ ] Published port and intended access scope verified.
- [ ] Logs and actual bind mount inspected.
- [ ] Content survives container recreation.
- [ ] Stop/start and project cleanup verified.
- [ ] Sanitized results and any failures recorded.

Do not mark this gate passed until the checks have actually been performed. The next stage introduces media services and their additional storage dependencies.

**Research basis:** Original Build Sequence and Validation Roadmap (Stage 7), Docker Container and Network Diagnostics research, and Deployment & Operations Playbook. The NGINX exercise is a new implementation of that validation gate.

**Further reading:** [Compose services](https://docs.docker.com/reference/compose-file/services/), [Port publishing](https://docs.docker.com/engine/network/port-publishing/), [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/), [NGINX image](https://hub.docker.com/_/nginx).

**Validation status:** Draft; source alignment reviewed against retrieved research excerpts and repository roadmap. Official reference cross-check and runtime testing on Ubuntu 24.04 and 26.04 remain pending. Expected outputs are illustrative, not captured test results.
