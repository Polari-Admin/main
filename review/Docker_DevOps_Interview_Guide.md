# Docker & Containerization — DevOps / System Administration Interview Guide

> Comprehensive interview preparation from Junior to Senior/Expert level. Focus: Linux operations, production administration, security, networking, storage, troubleshooting, CI/CD, and real-world enterprise scenarios.

## Table of Contents

1. Docker and Container Fundamentals
2. Docker Architecture and Components
3. Installation and Host Preparation
4. Images, Layers, and Registries
5. Containers and Lifecycle Management
6. Dockerfile and Image Build Optimization
7. Docker Networking
8. Volumes, Bind Mounts, and Persistent Data
9. Docker Compose
10. Resource Management and Performance
11. Logging and Monitoring
12. Security and Hardening
13. Docker Engine Configuration and Operations
14. Container Troubleshooting
15. CI/CD and Image Delivery
16. Production Operations, Backup, and Disaster Recovery
17. Docker Swarm and Orchestration Concepts
18. Container Runtime and Kubernetes Relationship
19. Advanced Topics
20. Production Scenarios and Troubleshooting Runbooks
21. Best Practices and Operational Checklists
22. Essential Command Reference

---

## 1. Docker and Container Fundamentals

### Q1. What is Docker?
Docker is a platform for building, distributing, and running applications in containers. A container packages an application with its runtime dependencies and configuration while sharing the host operating-system kernel.

### Q2. What is a container?
A container is an isolated process (or process group) running on a host. Linux namespaces provide isolation and cgroups provide resource accounting and limits. A container is not a lightweight virtual machine: it normally shares the host kernel.

### Q3. What problem do containers solve?
They reduce environment drift, package dependencies consistently, improve deployment repeatability, and make application delivery portable across compatible environments. They do not automatically guarantee portability across CPU architectures, kernel features, or external dependencies.

### Q4. Container vs virtual machine?
| Area | Container | Virtual machine |
|---|---|---|
| Kernel | Shares host kernel | Runs a guest kernel |
| Isolation boundary | OS process isolation | Hypervisor/VM boundary |
| Startup | Usually fast | Usually slower |
| Image | Application filesystem layers | Full virtual disk image |
| Density | Usually higher | Usually lower |
| Kernel choice | Host-compatible kernel | Guest OS can use its own kernel |

Containers and VMs are complementary. Many enterprise platforms run containers inside VMs for stronger infrastructure separation.

### Q5. What are namespaces?
Namespaces isolate views of system resources. Common Linux namespaces include:
- `pid`: process IDs and process tree view.
- `net`: network interfaces, routes, sockets, and firewall context.
- `mnt`: mount points.
- `uts`: hostname and domain name.
- `ipc`: System V IPC and POSIX message queues.
- `user`: user and group ID mappings.
- `cgroup`: cgroup namespace view.

Inspect namespaces:
```bash
lsns
readlink /proc/<PID>/ns/*
```

### Q6. What are cgroups?
Control groups organize processes and account for or limit resources such as CPU, memory, and I/O. Docker uses cgroups to apply container resource constraints. On modern Linux, cgroup v2 is common.

```bash
stat -fc %T /sys/fs/cgroup
cat /proc/<PID>/cgroup
```

### Q7. What is a container image?
An image is an immutable template containing filesystem layers and metadata used to create containers. A running container adds a writable layer on top of its image layers.

### Q8. What is the difference between an image and a container?
An image is the packaged template; a container is an instance created from that template. Multiple containers can be created from one image.

### Q9. Is a container stateful?
A container process can maintain in-memory state, but its writable layer is ephemeral by design. Data that must survive container replacement should be stored in a volume or external service.

### Q10. What is OCI?
The Open Container Initiative defines open specifications for container image formats and runtimes. OCI compatibility helps different tools exchange images and run containers consistently.

### Q11. What is the difference between Docker and containerd?
Docker Engine provides user-facing workflows and management APIs. `containerd` is a container runtime daemon responsible for image transfer/storage and container lifecycle management; it is also used by Kubernetes environments.

### Q12. What is `runc`?
`runc` is a low-level OCI runtime that creates and runs containers according to OCI specifications. It is commonly invoked by containerd.

### Q13. What is the difference between Docker Engine and Docker Desktop?
Docker Engine is the daemon and APIs used to build and run containers, commonly on Linux servers. Docker Desktop is a developer product that bundles a VM-based Linux environment and additional desktop integrations on macOS and Windows.

### Q14. Does Docker require a Linux host?
Linux containers require a Linux kernel. On Windows and macOS, Docker Desktop typically runs a Linux VM. Windows containers use Windows-specific container technology and require compatible Windows hosts.

### Q15. What is the difference between a container and a sandbox?
A container uses kernel features for isolation but shares the host kernel. A sandbox is a broader term and may use stronger isolation, such as a separate kernel, user-space kernel, or VM boundary.

## 2. Docker Architecture and Components

### Q16. Explain Docker architecture.
Typical Docker Engine architecture includes:
- Docker CLI: sends requests to the Docker API.
- Docker daemon (`dockerd`): manages images, containers, networks, and volumes.
- containerd: manages container lifecycle and image operations.
- OCI runtime (often `runc`): creates the isolated process environment.
- Registry: stores and distributes images.

### Q17. What happens when `docker run nginx` executes?
1. CLI sends a request to the daemon.
2. Docker checks whether the image exists locally.
3. If missing, Docker pulls it from the configured registry.
4. Docker creates a container writable layer and configuration.
5. It prepares networking and mounts.
6. Runtime creates the container process.
7. The process starts; attached mode streams output to the client.

### Q18. What is the Docker daemon?
`dockerd` is the long-running service that exposes the Docker Engine API and manages Docker resources.

```bash
systemctl status docker
journalctl -u docker -n 100 --no-pager
```

### Q19. What is the Docker socket?
On many Linux installations, the local API socket is `/var/run/docker.sock`. Access to it is effectively highly privileged because a user able to control the daemon can usually start privileged containers or mount host filesystems.

```bash
ls -l /var/run/docker.sock
```

### Q20. Why is membership in the `docker` group sensitive?
The group commonly grants access to the Docker socket. This can effectively provide root-equivalent control of the host. Do not treat Docker group membership as a harmless convenience permission.

### Q21. What is the Docker API?
It is the HTTP API used by Docker clients and integrations to manage Engine resources. It can be exposed over a Unix socket or secured TCP endpoint. Never expose an unauthenticated, unencrypted remote API to an untrusted network.

### Q22. What is a registry?
A registry stores and serves container images. Examples include Docker Hub, Harbor, GitLab Container Registry, and private enterprise registries.

### Q23. What is the difference between a registry and a repository?
A registry is the service endpoint; a repository is a named collection of related images/tags within that registry. Example: `registry.example.com/platform/nginx`.

### Q24. What is a Docker context?
A context stores connection settings for a Docker endpoint, allowing the CLI to target different daemons.

```bash
docker context ls
docker context show
docker context use default
```

### Q25. How do you inspect the Docker Engine environment?
```bash
docker version
docker info
docker system df
docker context ls
```

## 3. Installation and Host Preparation

### Q26. What should be checked before installing Docker on a Linux server?
- Supported distribution and kernel.
- CPU architecture and virtualization/security requirements.
- Disk capacity and filesystem for `/var/lib/docker`.
- DNS, proxy, firewall, and registry reachability.
- Time synchronization and certificate trust.
- cgroup mode and storage driver compatibility.
- Operational requirements for logging, backup, monitoring, and upgrades.

### Q27. How do you check the Linux kernel and distribution?
```bash
uname -r
cat /etc/os-release
uname -m
```

### Q28. How do you check cgroup version?
```bash
stat -fc %T /sys/fs/cgroup
mount | grep cgroup
```
`cgroup2fs` indicates a unified cgroup v2 mount.

### Q29. How do you check Docker service status?
```bash
systemctl status docker
systemctl is-enabled docker
systemctl is-active docker
```

### Q30. How do you inspect Docker daemon logs?
```bash
journalctl -u docker --since "30 minutes ago" --no-pager
journalctl -u containerd --since "30 minutes ago" --no-pager
```

### Q31. How do you configure Docker daemon options?
On Linux, common configuration is `/etc/docker/daemon.json`. Validate JSON before restarting Docker and understand the impact of each option.

Example:
```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "20m",
    "max-file": "5"
  },
  "live-restore": true
}
```

Validate JSON:
```bash
python3 -m json.tool /etc/docker/daemon.json
```
Apply during a controlled maintenance window:
```bash
systemctl restart docker
systemctl status docker
```
Some settings can be changed only by restarting the daemon. Do not blindly overwrite an existing daemon configuration; merge required settings.

### Q32. What is `live-restore`?
It allows containers to continue running when the Docker daemon is unavailable or restarted, subject to feature and configuration limitations. It does not mean containers survive host reboot.

### Q33. How do you move Docker's data directory?
The daemon option is `data-root`. A safe migration requires stopping Docker, ensuring containers are stopped or appropriately handled, copying data while preserving ownership/permissions/attributes, updating configuration, and validating startup. Plan rollback and verify storage-driver compatibility.

Example outline:
```bash
systemctl stop docker
rsync -aHAX --numeric-ids /var/lib/docker/ /data/docker/
```
Set `"data-root": "/data/docker"` in `/etc/docker/daemon.json`, then:
```bash
systemctl start docker
docker info | grep -i "Docker Root Dir"
docker ps -a
```
Do not delete the old directory until the new location is validated and backups are confirmed.

### Q34. How do you check disk usage under Docker?
```bash
docker system df
docker system df -v
du -sh /var/lib/docker
df -hT
df -ih
```

### Q35. What causes Docker installation or startup failures?
Common causes include incompatible packages, conflicting daemon options, invalid JSON, unavailable storage driver, full filesystem/inodes, cgroup issues, missing kernel features, incorrect permissions, and conflicting firewall/network configuration.

## 4. Images, Layers, and Registries

### Q36. Explain image layers.
Image layers are read-only filesystem changes stacked to form the final image. Docker can reuse cached layers between images and builds. A change to an earlier Dockerfile instruction may invalidate the cache for subsequent instructions.

### Q37. What is a tag?
A tag is a human-readable reference to an image manifest, such as `nginx:1.27`. Tags are mutable unless the registry enforces immutability. A tag is not a cryptographic identity.

### Q38. What is an image digest?
A digest is a content-addressed identifier, commonly SHA-256, for a manifest or index. Pinning deployment references by digest makes the exact image content explicit.

```bash
docker image inspect nginx:latest --format '{{json .RepoDigests}}'
```

### Q39. Why should production avoid `latest`?
`latest` is a mutable tag and does not guarantee a repeatable deployment. Prefer versioned tags and, for strict reproducibility, deploy by digest.

### Q40. How do you list images?
```bash
docker image ls
docker images --digests
docker image ls --filter dangling=true
```

### Q41. How do you inspect an image?
```bash
docker image inspect nginx:1.27
docker image history --no-trunc nginx:1.27
```

### Q42. How do you pull, tag, and push an image?
```bash
docker pull nginx:1.27
docker tag nginx:1.27 registry.example.com/platform/nginx:1.27
docker login registry.example.com
docker push registry.example.com/platform/nginx:1.27
```

### Q43. How do you authenticate to a private registry?
```bash
docker login registry.example.com
```
Use a scoped robot/service account or access token, not a personal administrator account. Avoid placing passwords in shell history or scripts. In CI, use the platform's protected secret mechanism.

### Q44. What is a dangling image?
An image with no tag reference, often left after rebuilds. It may still be referenced by containers or other image metadata; inspect before cleanup.

```bash
docker image ls -f dangling=true
```

### Q45. How do you remove an image?
```bash
docker image rm IMAGE
```
Removal can fail if containers still reference the image. Avoid force removal without understanding the impact.

### Q46. What is multi-platform image support?
A manifest list/image index can reference platform-specific images, such as `linux/amd64` and `linux/arm64`. The client selects a compatible variant.

```bash
docker buildx imagetools inspect nginx:latest
```

### Q47. How do you copy an image between isolated environments?
Possible methods include using an approved registry replication path or exporting/importing an image archive:
```bash
docker save -o app-image.tar registry.example.com/app:1.0
docker load -i app-image.tar
```
`docker save/load` preserves image metadata and tags. `docker export/import` works on container filesystems and is not an equivalent image-transfer workflow.

### Q48. What is image scanning?
Image scanning checks packages and image contents for known vulnerabilities, malware indicators, secrets, and policy violations. Scanning is one control; it does not prove an image is safe.

### Q49. How do you reduce image size?
Use minimal trusted base images, multi-stage builds, package-manager cleanup in the same layer, `.dockerignore`, fewer unnecessary files, and avoid copying build tools into runtime images.

### Q50. What is image signing and provenance?
Signing verifies that an image was produced by an expected identity or process. Provenance records how an artifact was built. These controls help enforce trusted artifact promotion.

## 5. Containers and Lifecycle Management

### Q51. Explain container lifecycle states.
Common states include created, running, paused, restarting, exited, and dead. Exact state transitions depend on daemon/runtime behavior.

```bash
docker ps
docker ps -a
docker inspect -f '{{.State.Status}}' CONTAINER
```

### Q52. Difference between `docker run` and `docker start`?
`docker run` creates a new container from an image and starts it. `docker start` starts an existing stopped container.

### Q53. Difference between `docker exec` and `docker attach`?
`docker exec` starts a new process inside a running container. `docker attach` connects to the main process's standard streams.

```bash
docker exec -it app sh
docker attach app
```

### Q54. How do you view container logs?
```bash
docker logs app
docker logs --tail 200 app
docker logs --since 15m -f app
docker logs --timestamps app
```

### Q55. How do you inspect a container?
```bash
docker inspect app
docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' app
docker inspect -f '{{json .NetworkSettings.Networks}}' app
```

### Q56. How do you stop and remove a container?
```bash
docker stop --time 30 app
docker rm app
```
`docker rm -f` forcibly stops and removes a container; use it only when the operational impact is understood.

### Q57. What is the difference between `stop`, `kill`, and `pause`?
- `stop`: sends the configured stop signal, waits for a grace period, then kills if necessary.
- `kill`: sends a signal immediately (default SIGKILL).
- `pause`: freezes processes using cgroup freezer support; it does not gracefully shut down the application.

### Q58. What is restart policy?
Restart policies define behavior after container exit or daemon restart:
- `no`
- `on-failure[:max-retries]`
- `always`
- `unless-stopped`

Example:
```bash
docker run -d --restart unless-stopped --name web nginx:1.27
```
Restart policies do not replace application health checks or orchestration.

### Q59. What is the container exit code?
It is the exit status of the container's main process. `0` generally indicates success; nonzero indicates an application-defined or runtime failure. Inspect logs, state, OOM status, and entrypoint behavior rather than assuming every nonzero code has the same meaning.

### Q60. Why does a container exit immediately?
The main process may finish, crash, fail configuration, lack required dependencies, or be incorrectly launched in the background. Containers remain running only while their foreground main process remains active.

### Q61. How do you check whether a container was OOM-killed?
```bash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' app
docker events --since 1h
journalctl -k --since "1 hour ago" | grep -i -E 'oom|killed process'
```

### Q62. How do you run a one-off troubleshooting container?
Use an approved image and mount only the resources required:
```bash
docker run --rm -it --network container:app nicolaka/netshoot
```
This shares the target container's network namespace. In restricted environments, use an internally approved diagnostic image.

### Q63. How do you copy files to/from a container?
```bash
docker cp ./config.yml app:/tmp/config.yml
docker cp app:/var/log/app.log ./app.log
```
For persistent configuration, prefer a bind mount, volume, or image build rather than ad hoc copying.

### Q64. What is PID 1 behavior in containers?
The main process becomes PID 1 in the container namespace. PID 1 has special signal and child-reaping behavior. Applications should handle termination signals correctly; a small init such as `tini` can help reap orphaned child processes.

### Q65. Why use exec-form ENTRYPOINT/CMD?
Exec form starts the process directly and handles signals more predictably:
```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```
Shell form starts a shell and can interfere with signal delivery unless handled carefully.

## 6. Dockerfile and Image Build Optimization

### Q66. What is a Dockerfile?
A Dockerfile is a declarative set of instructions used by the builder to create an image.

### Q67. Explain common Dockerfile instructions.
- `FROM`: base image.
- `WORKDIR`: working directory.
- `COPY`: copy files from build context.
- `ADD`: copy files and has additional archive/URL behavior; use carefully.
- `RUN`: execute build-time commands.
- `ENV`: set environment variables.
- `ARG`: build-time argument.
- `USER`: runtime/build instruction user.
- `EXPOSE`: image metadata documenting intended port.
- `VOLUME`: declare mount point.
- `ENTRYPOINT`: executable.
- `CMD`: default command or arguments.
- `HEALTHCHECK`: define container health test.
- `LABEL`: metadata.

### Q68. Explain CMD vs ENTRYPOINT.
`ENTRYPOINT` defines the main executable; `CMD` provides default arguments or a default command. Runtime arguments can override CMD; overriding ENTRYPOINT requires an explicit option.

Example:
```dockerfile
ENTRYPOINT ["python3", "/app/server.py"]
CMD ["--port", "8080"]
```

### Q69. Explain ARG vs ENV.
`ARG` is available during build and is not automatically a runtime environment variable. `ENV` persists in image configuration and is available when the container runs. Neither should be used to store secrets in image layers or build metadata.

### Q70. COPY vs ADD?
`COPY` is straightforward file copying and is preferred for normal use. `ADD` can automatically extract local tar archives and supports remote URL sources in some builders; remote downloads are usually better handled with explicit, verified commands.

### Q71. What is a multi-stage build?
It uses multiple `FROM` stages so build dependencies and intermediate artifacts can be excluded from the final runtime image.

Example:
```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/service ./cmd/service

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/service /service
USER 65532:65532
ENTRYPOINT ["/service"]
```

### Q72. What is `.dockerignore`?
It excludes files from the build context, reducing transfer time and preventing accidental inclusion of secrets or irrelevant files.

Example:
```text
.git
.env
*.log
node_modules
tmp/
coverage/
```

### Q73. How does Docker build cache work?
The builder reuses a previous layer when the instruction and its dependencies match. Arrange Dockerfile steps so infrequently changing dependencies are installed before frequently changing source files.

### Q74. How do you optimize a Node.js Dockerfile?
Copy package manifests first, install dependencies, then copy source. Use a multi-stage build and production-only dependencies where appropriate. Ensure lockfiles are used and secrets are not copied.

### Q75. How do you optimize a Java image?
Build the JAR in a build stage, copy only the runtime artifact and required certificates/configuration into a minimal supported JRE image, run as non-root, and configure JVM memory with awareness of container limits.

### Q76. Why should Docker builds be reproducible?
Reproducible builds improve traceability, rollback, incident analysis, and supply-chain security. Pin base image digests, lock dependencies, control build inputs, and record build provenance.

### Q77. What is BuildKit?
BuildKit is Docker's modern build backend with improved caching, parallel execution, build secrets, SSH forwarding, and advanced build features.

```bash
DOCKER_BUILDKIT=1 docker build -t app:1.0 .
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/app:1.0 --push .
```

### Q78. How do you pass a build secret safely?
Use BuildKit secret mounts rather than `ARG` or `ENV`:
```dockerfile
# syntax=docker/dockerfile:1
FROM alpine
RUN --mount=type=secret,id=repo_token \
    TOKEN="$(cat /run/secrets/repo_token)" && \
    echo "Use token for authenticated download"
```
Build:
```bash
docker build --secret id=repo_token,src=./repo_token.txt -t app:build .
```
Do not print the secret or persist it into a layer.

### Q79. Why is running `apt-get update` and `apt-get install` in separate layers discouraged?
It can create stale cache behavior and larger images. Combine them in one RUN instruction and remove package lists in the same layer:
```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

### Q80. What is a distroless image?
A distroless image contains an application and runtime dependencies without a general-purpose shell or package manager. It reduces attack surface but requires different debugging methods.

## 7. Docker Networking

### Q81. What are Docker network drivers?
Common drivers:
- `bridge`: common single-host container network.
- `host`: shares host network namespace.
- `none`: no external network configuration.
- `overlay`: multi-host network, commonly used with Swarm.
- `macvlan`: assigns containers MAC addresses on a physical network.
- `ipvlan`: provides L2/L3 connectivity with different MAC handling.

### Q82. What is the default bridge network?
It is the default single-host bridge network. User-defined bridge networks are generally preferred because they provide automatic DNS-based name resolution between attached containers.

### Q83. How do you create and inspect a bridge network?
```bash
docker network create --driver bridge app-net
docker network ls
docker network inspect app-net
```

### Q84. How do containers communicate by name?
On a user-defined bridge network, Docker provides embedded DNS resolution for container names and network aliases.

```bash
docker run -d --name backend --network app-net nginx:1.27
docker run --rm --network app-net busybox nslookup backend
```

### Q85. What does `-p 8080:80` mean?
It publishes host TCP port 8080 to container TCP port 80:
```bash
docker run -d --name web -p 8080:80 nginx:1.27
```
The host firewall and network exposure still need to be considered.

### Q86. What is the difference between EXPOSE and `-p`?
`EXPOSE` documents a port in image metadata; it does not publish it. `-p` or `--publish` configures host-to-container port forwarding.

### Q87. What is host networking?
A container using `--network host` shares the host network namespace on supported Linux configurations. Port publishing is unnecessary and ignored. It reduces network isolation and can cause port conflicts.

### Q88. What is the `none` network?
It disables normal external container networking. Loopback remains available inside the container.

### Q89. How do you troubleshoot container DNS?
```bash
docker exec app cat /etc/resolv.conf
docker exec app getent hosts database
docker network inspect app-net
```
Check daemon DNS configuration, host resolver, network membership, aliases, and whether the application uses the expected hostname.

### Q90. How do you troubleshoot port publishing?
```bash
docker port app
ss -lntp
iptables -t nat -S
nft list ruleset
docker inspect -f '{{json .NetworkSettings.Ports}}' app
```
Check host firewall, listening address, port conflicts, published protocol, and whether the application listens on `0.0.0.0` inside the container rather than only `127.0.0.1`.

### Q91. Why can a container reach the internet but not another container?
They may be attached to different networks, use the wrong DNS name, have a firewall/policy issue, or the target application may not be listening on the expected interface/port.

### Q92. What is MTU and why does it matter?
MTU is the maximum packet size for a network interface. Incorrect MTU, especially with overlays or VPNs, can cause intermittent connectivity and large-packet failures. Verify end-to-end path MTU and avoid changing Docker MTU without network-team validation.

### Q93. What are macvlan limitations?
Macvlan places containers directly on a Layer 2 network with their own MAC addresses, but host-to-container communication may require additional host-side configuration. Switch port-security and IPAM must be considered.

### Q94. How do you disconnect and connect a network?
```bash
docker network disconnect app-net app
docker network connect app-net app
```
Plan the effect on active connections and service availability.

## 8. Volumes, Bind Mounts, and Persistent Data

### Q95. What are Docker volumes?
Volumes are Docker-managed persistent storage objects. They exist outside the container writable layer and can survive container removal.

### Q96. Volume vs bind mount?
| Feature | Named volume | Bind mount |
|---|---|---|
| Source | Docker-managed path | Explicit host path |
| Portability | Better managed by Docker | Host-path dependent |
| Host file access | Indirect | Direct |
| Typical use | Persistent app data | Configs, source code, host integration |

### Q97. How do you create and inspect a volume?
```bash
docker volume create db-data
docker volume ls
docker volume inspect db-data
```

### Q98. How do you mount a named volume?
```bash
docker run -d --name db \
  -v db-data:/var/lib/postgresql/data \
  postgres:16
```
For production databases, also plan database-consistent backup, restore testing, and storage performance.

### Q99. How do you mount a bind mount read-only?
```bash
docker run -d --name web \
  --mount type=bind,src=/srv/web-config,dst=/etc/nginx/conf.d,readonly \
  nginx:1.27
```

### Q100. What is the `:ro` option?
It mounts a volume or bind mount read-only inside the container:
```bash
docker run -v /srv/config:/etc/app:ro app:1.0
```

### Q101. Why does a container show permission denied on a mounted directory?
Common causes include UID/GID mismatch, host directory permissions, SELinux labels, read-only mount flags, ACLs, or user-namespace remapping. Check the process identity and host path permissions.

```bash
docker exec app id
stat -c '%u:%g %a %n' /srv/app-data
getenforce
```

### Q102. What do `:z` and `:Z` mean on SELinux systems?
They request SELinux relabeling for container access. `z` is shared labeling; `Z` is private labeling. Use only after understanding which containers need access and the impact on host labels.

### Q103. How do you back up a named volume?
A simple filesystem-level copy can be made with a helper container, but it may not be application-consistent if the application is actively writing.

```bash
docker run --rm \
  -v db-data:/source:ro \
  -v "$PWD":/backup \
  alpine sh -c 'tar czf /backup/db-data.tgz -C /source .'
```
For databases, prefer native logical/physical backup procedures and coordinate snapshots with the database.

### Q104. How do you restore a volume backup?
Create the volume and extract the archive with correct ownership and permissions. Validate application-specific recovery before production use.

```bash
docker volume create db-data-restore
docker run --rm \
  -v db-data-restore:/target \
  -v "$PWD":/backup \
  alpine sh -c 'tar xzf /backup/db-data.tgz -C /target'
```

### Q105. What happens to volumes when a container is removed?
Named volumes are not normally removed by a plain `docker rm`. Anonymous volumes may remain too. `docker rm -v` removes anonymous volumes associated with the container; named volumes should be managed explicitly.

### Q106. What is a storage driver?
The storage driver implements image layers and container writable layers. Common implementations include `overlay2` on Linux. It is distinct from volume drivers, which manage persistent data volumes.

### Q107. Why should databases not rely on the container writable layer?
The writable layer is tied to container lifecycle, is not a database-grade backup strategy, and can have undesirable performance and recovery properties. Use persistent storage and database-aware backup/restore.

## 9. Docker Compose

### Q108. What is Docker Compose?
Compose defines and manages multi-container applications using a YAML configuration, commonly `compose.yaml`.

### Q109. What is the difference between Docker Compose and Docker Swarm?
Compose is primarily a multi-container application definition and lifecycle tool, commonly for a single Docker host. Swarm is Docker's cluster orchestration mode with scheduling and service reconciliation across nodes.

### Q110. How do you start and stop a Compose application?
```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose stop
docker compose down
```

### Q111. What does `docker compose down -v` do?
It removes Compose-managed containers and networks and also removes named volumes declared by the project (subject to external-volume behavior). This can destroy persistent data. Never use it casually on production systems.

### Q112. What is a basic Compose file?
```yaml
services:
  web:
    image: nginx:1.27
    ports:
      - "8080:80"
    networks:
      - frontend
    restart: unless-stopped

  api:
    image: registry.example.com/team/api:1.0
    environment:
      APP_ENV: production
    networks:
      - frontend
      - backend
    restart: unless-stopped

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend
    restart: unless-stopped

networks:
  frontend:
  backend:
    internal: true

volumes:
  db-data:
```
For production, manage secrets securely, pin image versions/digests, define health checks, resource limits where supported, backups, and monitoring. The example is illustrative, not a complete production database deployment.

### Q113. How do you validate Compose configuration?
```bash
docker compose config
docker compose config --quiet
```

### Q114. How do you rebuild one Compose service?
```bash
docker compose build api
docker compose up -d --no-deps api
```
Check compatibility and migration requirements before replacing a production service.

### Q115. How do you scale a Compose service?
```bash
docker compose up -d --scale worker=3
```
Do not assume every service can be scaled; fixed host ports, singleton state, and shared writable storage can prevent safe scaling.

### Q116. How does service discovery work in Compose?
Services on the same Compose network can generally resolve each other by service name through Docker's embedded DNS.

### Q117. How do you use environment files?
```yaml
services:
  api:
    env_file:
      - ./app.env
```
An `.env` file is convenient configuration, not a secure secrets vault. Protect file permissions and do not commit secrets.

### Q118. What is a Compose healthcheck?
It defines a command and timing parameters to determine container health. A health status does not automatically guarantee that dependent applications recover correctly.

```yaml
healthcheck:
  test: ["CMD", "curl", "-fsS", "http://localhost:8080/health"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 20s
```

### Q119. What is `depends_on`?
It controls startup/shutdown ordering. Basic `depends_on` does not mean the dependency is ready to serve requests. Where supported, health-based conditions can wait for a dependency healthcheck, but applications should still implement retries.

## 10. Resource Management and Performance

### Q120. How do you limit container memory?
```bash
docker run -d --name app --memory 1g --memory-swap 1g app:1.0
```
The exact meaning of memory and swap limits depends on kernel/cgroup support. Validate effective settings.

### Q121. How do you limit CPU?
```bash
docker run -d --name app --cpus 1.5 app:1.0
```
CPU limits constrain CPU time; they do not reserve dedicated cores.

### Q122. What are CPU shares/weights?
They influence relative CPU scheduling under contention rather than creating a hard CPU quota. Modern cgroup v2 uses CPU weight concepts.

### Q123. How do you constrain CPU affinity?
```bash
docker run -d --cpuset-cpus="2,3" app:1.0
```
This restricts eligible CPUs and should be aligned with host topology and workload requirements.

### Q124. How do you inspect resource usage?
```bash
docker stats
docker stats --no-stream
docker inspect app
```

### Q125. What is an OOM kill?
The kernel terminates a process when memory pressure and cgroup/host constraints trigger out-of-memory handling. A container can exit even if the host still has some free memory because its own limit was reached.

### Q126. How do you diagnose high CPU in a container?
Check `docker stats`, process-level usage, application metrics, throttling counters, host load, and cgroup CPU statistics. Determine whether the issue is expected traffic, a hot loop, inefficient query, or too-low CPU quota.

### Q127. How do you diagnose high memory?
Compare container usage with limit, inspect process RSS, heap/GC metrics, cache behavior, and cgroup memory events. Distinguish a memory leak from normal cache growth or a workload increase.

### Q128. What is CPU throttling?
When a container reaches its configured CPU quota, it can be throttled until the next scheduling period. A service may show latency even when host CPU is not fully utilized.

### Q129. How do you inspect cgroup v2 memory data?
The exact path depends on cgroup namespace and systemd hierarchy. Start with:
```bash
cat /proc/<PID>/cgroup
find /sys/fs/cgroup -name memory.current -o -name memory.max
```
Then inspect the relevant cgroup's `memory.current`, `memory.max`, `memory.events`, and CPU files.

### Q130. What is the difference between a limit and a reservation?
A limit caps resource usage; a reservation/guarantee influences allocation or scheduling depending on the platform and runtime. Docker options and behavior vary by resource and version. Do not assume a reservation is a hard cap.

### Q131. How can disk I/O be limited?
Docker supports block I/O weight and device read/write rate controls on supported Linux configurations. Verify cgroup version, device mapping, and runtime support before relying on them.

### Q132. What is PID limit and why use it?
A PID limit restricts the number of processes/threads in a container, reducing fork-bomb impact and resource exhaustion risk.
```bash
docker run --pids-limit 256 app:1.0
```

## 11. Logging and Monitoring

### Q133. What are Docker logging drivers?
They determine how container stdout/stderr is captured and stored or forwarded. Common drivers include `json-file`, `local`, `journald`, `syslog`, `fluentd`, `gelf`, and `splunk`, depending on installation.

### Q134. What is the default `json-file` driver?
It stores container logs as JSON files under Docker's data directory. Without rotation, logs can consume the host filesystem.

### Q135. How do you configure log rotation?
Daemon-wide example:
```json
{
  "log-driver": "local"
}
```
Or for `json-file`:
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "20m",
    "max-file": "5"
  }
}
```
Log options are strings in daemon JSON. Existing containers may need recreation to use changed logging settings.

### Q136. Why might `docker logs` show nothing?
The application may log to files inside the container instead of stdout/stderr, use a different logging driver, or have no output. Prefer applications configured to log to stdout/stderr and route logs through the platform.

### Q137. What should be monitored on a Docker host?
- Host CPU, memory, swap, disk capacity, inodes, I/O latency.
- Docker daemon and containerd health.
- Container restart counts, exit codes, OOM kills, health status.
- Network errors, dropped packets, DNS failures.
- Image pull/build failures and registry latency.
- Log volume and log filesystem capacity.
- Certificate expiry and daemon/API availability.

### Q138. How do you monitor container health?
Use Docker healthchecks plus external monitoring of service-level metrics. A healthy process is not necessarily a healthy application; monitor real dependencies and user-facing behavior.

### Q139. What is Docker events?
Docker events provide a stream of lifecycle events:
```bash
docker events
docker events --since 1h
docker events --filter type=container
```

### Q140. How do you inspect Docker daemon metrics?
Docker can expose Prometheus-compatible daemon metrics when configured. Bind the endpoint to a protected interface and firewall it; do not expose an unauthenticated metrics endpoint publicly.

### Q141. What is the difference between logs and metrics?
Logs are event records, often high-cardinality and detailed. Metrics are numerical time-series designed for aggregation and alerting. Traces represent request paths across services. Production observability usually needs all three.

## 12. Security and Hardening

### Q142. Why should containers run as non-root?
It reduces the impact of application compromise. Combine non-root execution with least privilege, read-only filesystems, dropped capabilities, and restricted mounts.

### Q143. How do you run a container as a specific user?
```bash
docker run --user 10001:10001 app:1.0
```
Ensure required mounted directories are accessible to that UID/GID.

### Q144. What is privileged mode?
`--privileged` grants extensive capabilities and device access and relaxes isolation. It should be avoided for normal workloads. Identify the specific capability/device needed instead.

### Q145. What are Linux capabilities?
Capabilities split traditional root privileges into smaller units. Docker can drop or add capabilities:
```bash
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE app:1.0
```
Add only capabilities required by the workload.

### Q146. What is seccomp?
Seccomp filters system calls available to a process. Docker uses a default seccomp profile on supported configurations. Avoid disabling it without a specific, reviewed need.

### Q147. What are AppArmor and SELinux?
They are Linux mandatory access control systems that restrict process actions beyond traditional Unix permissions. Docker can integrate with their profiles/labels.

### Q148. What is a read-only root filesystem?
It prevents writes to the container root filesystem, reducing persistence opportunities for an attacker:
```bash
docker run --read-only --tmpfs /tmp app:1.0
```
Provide writable paths explicitly where needed.

### Q149. What is `no-new-privileges`?
It prevents processes from gaining additional privileges through mechanisms such as setuid/setgid execution:
```bash
docker run --security-opt no-new-privileges:true app:1.0
```

### Q150. Why is mounting `/var/run/docker.sock` dangerous?
A container with Docker socket access can control the host daemon and may gain host-root-equivalent access. Avoid this mount; if unavoidable, use a tightly controlled architecture and access boundary.

### Q151. How should secrets be handled?
Do not bake secrets into images, Dockerfiles, build args, labels, or source control. Use a secret manager or orchestrator secret mechanism, restrict access, rotate credentials, and prevent secrets from appearing in logs.

### Q152. What is rootless Docker?
Rootless mode runs the daemon and containers without a root-owned daemon, using user namespaces and supporting kernel features. It reduces some host-level risks but has compatibility and networking/storage limitations that must be validated.

### Q153. What is user namespace remapping?
It maps container UIDs/GIDs to unprivileged host IDs, reducing the impact of container root. It affects bind-mount ownership and requires careful filesystem planning.

### Q154. What is image supply-chain security?
It includes trusted base images, dependency pinning, vulnerability scanning, signing, provenance, SBOM generation, access control, and controlled promotion between registries/environments.

### Q155. What is an SBOM?
A Software Bill of Materials lists components and dependencies included in an artifact. It supports vulnerability impact analysis, license review, and supply-chain governance.

### Q156. How do you harden a Docker host?
- Patch the OS, Docker Engine, containerd, and runtime.
- Restrict Docker socket access.
- Do not expose unauthenticated remote API.
- Use least privilege and non-root containers.
- Enforce seccomp/AppArmor/SELinux where appropriate.
- Drop unnecessary capabilities and avoid privileged mode.
- Use trusted, scanned, signed images.
- Apply resource limits and log rotation.
- Segment networks and restrict egress.
- Monitor daemon, host, and containers.
- Back up critical volumes and configuration.

## 13. Docker Engine Configuration and Operations

### Q157. What files and directories matter on Linux?
Common paths:
- `/etc/docker/daemon.json`: daemon configuration.
- `/var/lib/docker`: Docker data root on many installations.
- `/var/run/docker.sock`: local Engine socket.
- systemd unit/drop-in files: service configuration.
- `/etc/containerd/config.toml`: containerd configuration on installations using it.
Actual paths vary by distribution and packaging.

### Q158. How do you safely restart Docker?
1. Check running workloads and maintenance policy.
2. Review daemon configuration and validate JSON.
3. Check whether live-restore is enabled and supported.
4. Notify service owners and drain/stop workloads if required.
5. Restart Docker and inspect daemon logs.
6. Verify containers, networks, mounts, and application health.

```bash
systemctl restart docker
systemctl status docker
docker ps
journalctl -u docker -n 100 --no-pager
```

### Q159. How do you configure a proxy for Docker daemon?
Configure proxy environment variables through the supported systemd service drop-in or daemon configuration mechanism for the installed Docker version. Keep credentials protected, reload systemd, restart Docker in a maintenance window, and verify registry access. CLI proxy settings and daemon proxy settings are not interchangeable.

### Q160. How do you configure an internal CA for a registry?
Install the trusted CA certificate using the operating system's trust-store mechanism and, where required by Docker, the registry-specific certificate directory such as:
```text
/etc/docker/certs.d/registry.example.com/ca.crt
```
The directory name must match the registry host and port. Restart or reload components as required by the platform and test TLS verification. Do not solve certificate errors by disabling TLS verification in production.

### Q161. What is an insecure registry?
It is a registry accessed without normal TLS verification or using HTTP. This weakens image transport security and should be avoided. Prefer a valid certificate chain and trusted CA.

### Q162. How do you inspect Docker storage driver?
```bash
docker info | grep -i -E 'Storage Driver|Backing Filesystem|Docker Root Dir'
```

### Q163. What is the difference between Docker cleanup commands?
- `docker container prune`: removes stopped containers.
- `docker image prune`: removes dangling images by default.
- `docker image prune -a`: removes unused images not referenced by containers.
- `docker volume prune`: removes unused volumes.
- `docker network prune`: removes unused networks.
- `docker system prune`: removes several categories of unused resources.
Review impact and retention policy before using them on production hosts.

### Q164. Why is `docker system prune -a --volumes` dangerous?
It can remove unused images, stopped containers, networks, build cache, and unused volumes. A volume not currently attached may still contain important data. Never run it as a routine blind cleanup command.

### Q165. How do you upgrade Docker Engine?
Use the supported package repository and documented upgrade path for the distribution. Review release notes, compatibility, daemon config changes, backup/rollback, containerd/runtime versions, and maintenance requirements. Test in non-production first.

### Q166. What is Docker live restore's limitation?
It can keep containers running while the daemon is unavailable, but management operations may be unavailable and not every configuration change or failure mode is covered. It does not protect against host/kernel reboot or failure.

## 14. Container Troubleshooting

### Q167. A container is restarting repeatedly. What do you check?
```bash
docker ps -a
docker logs --tail 200 app
docker inspect app
docker inspect -f '{{.State.ExitCode}} {{.State.Error}} {{.State.OOMKilled}}' app
docker events --since 30m
```
Check configuration, dependencies, healthcheck, entrypoint, permissions, resource limits, and restart policy.

### Q168. Container is `Exited (137)`. What does it mean?
Exit code 137 commonly represents termination by SIGKILL (128 + 9). It can be caused by OOM kill, forced stop after grace period, or external kill. Confirm with `.State.OOMKilled`, kernel logs, Docker events, and operational history.

### Q169. Container is `Exited (1)`. What should you do?
Inspect application logs and startup command, environment, mounted config, permissions, dependency connectivity, and application-specific exit handling. Exit code 1 alone does not identify the root cause.

### Q170. Image pull fails with `unauthorized`.
Check registry hostname/port, credentials, token scope/expiry, repository path, image tag, robot account permissions, and whether the daemon is using the expected credential store.

### Q171. Image pull fails with `x509: certificate signed by unknown authority`.
The Docker host does not trust the registry certificate chain. Validate the certificate and hostname, install the correct internal CA in the OS/Docker trust location, verify intermediate certificates, and retry. Do not disable TLS verification as a permanent fix.

### Q172. Image pull fails with DNS error.
Check host DNS first, then daemon proxy/DNS configuration, registry hostname, search domains, and network connectivity:
```bash
getent hosts registry.example.com
resolvectl status
curl -v https://registry.example.com/v2/
```

### Q173. Container cannot resolve another service.
Confirm both containers share a user-defined network, the service name/alias is correct, and embedded DNS is functioning:
```bash
docker network inspect app-net
docker exec app getent hosts database
```

### Q174. Container cannot reach an external endpoint.
Compare host and container DNS/routes, inspect proxy environment, firewall/NAT rules, MTU, network attachment, and destination allowlists. Use a diagnostic container on the same network namespace where possible.

### Q175. Host port is already allocated.
Identify the listener:
```bash
ss -lntp | grep ':8080'
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```
Choose a free port or stop/reconfigure the conflicting service after confirming ownership.

### Q176. Container is healthy but application is unavailable.
A healthcheck may test only a local process or shallow endpoint. Verify published port, reverse proxy, firewall, application bind address, dependency health, TLS, and an external synthetic request.

### Q177. Docker daemon will not start after editing daemon.json.
```bash
python3 -m json.tool /etc/docker/daemon.json
journalctl -u docker -b --no-pager
dockerd --validate --config-file=/etc/docker/daemon.json
```
The exact validation flags depend on Docker version. Restore the last known-good configuration if necessary and restart under change control.

### Q178. Docker host disk is full. What do you do?
```bash
df -hT
df -ih
docker system df -v
du -xhd1 /var/lib/docker 2>/dev/null | sort -h
journalctl --disk-usage
```
Identify whether logs, build cache, image layers, volumes, or unrelated host files consume space. Do not delete files directly under Docker's data root while Docker is running. Use controlled pruning only after verifying ownership and retention.

### Q179. Container has permission denied on a bind mount.
Check the container UID/GID, host ownership/mode/ACL, SELinux labels, mount flags, and user namespace remapping. Do not immediately use `chmod 777`.

### Q180. Container starts but exits because config file is missing.
Inspect mount source and destination, file path/case, Compose project working directory, host file existence, permissions, and whether the mount replaced a directory containing image defaults.

### Q181. Container time is wrong.
Containers normally use the host kernel clock. Check host time synchronization and timezone configuration. Set application timezone deliberately; do not assume changing a container timezone changes the system clock.

### Q182. Container logs are missing or truncated.
Check logging driver, log rotation, application stdout/stderr behavior, daemon configuration, external logging pipeline, and retention. Some logging drivers do not support `docker logs` in the same way.

### Q183. Docker network creation fails with address pool overlap.
Inspect existing Docker networks and host/VPN routes:
```bash
docker network ls
docker network inspect bridge
ip route
```
Configure non-overlapping address pools after coordination with network/IPAM owners. Avoid choosing a CIDR that overlaps corporate networks or VPNs.

### Q184. Docker reports `no space left on device` but `df -h` shows free space.
Check inode exhaustion, filesystem quotas, thin-pool capacity, overlay filesystem limits, and the actual mount used by Docker:
```bash
df -ih
df -hT
docker info
```

## 15. CI/CD and Image Delivery

### Q185. What is a standard container CI/CD flow?
1. Checkout source at an immutable revision.
2. Run tests and static analysis.
3. Build the image with controlled inputs.
4. Scan image and dependencies.
5. Generate SBOM/provenance and sign where required.
6. Tag with commit/build metadata.
7. Push to an approved registry.
8. Deploy the same immutable artifact to environments.
9. Verify health and retain rollback reference.

### Q186. How should images be tagged in CI?
Use a traceable immutable tag such as commit SHA plus a release tag where appropriate:
```bash
IMAGE="registry.example.com/team/service"
docker build -t "$IMAGE:$CI_COMMIT_SHA" .
docker push "$IMAGE:$CI_COMMIT_SHA"
```
Sanitize branch names if used in tags and avoid relying on mutable branch tags for deployment identity.

### Q187. Why build once and promote the same image?
It ensures test, staging, and production use the same artifact rather than rebuilding with potentially different dependencies or environment inputs.

### Q188. How do you authenticate in CI?
Use short-lived credentials or scoped robot/service accounts stored in protected CI secrets. Avoid credentials in command-line arguments where process listings or logs may expose them.

### Q189. How do you handle private CA certificates in CI agents?
Install the approved CA in the agent/daemon trust store, verify the registry hostname and chain, and test TLS before login/push. A successful `curl` from the job container does not necessarily mean the Docker daemon trusts the same CA.

### Q190. What is the difference between Docker build context and source repository?
The build context is the set of files sent to the builder. It may be a repository directory or another path and is filtered by `.dockerignore`. Large or secret-rich contexts should be avoided.

### Q191. How do you deploy with Compose in a pipeline?
Use a controlled deployment host, validated Compose file, protected environment variables/secrets, explicit image tags, and health verification. Serialize deployments or use locking to prevent concurrent changes.

### Q192. How do you roll back a container deployment?
Redeploy the previously approved immutable image digest/tag and compatible configuration. Check database schema compatibility and backward/forward migration strategy; application rollback alone may not reverse data changes.

## 16. Production Operations, Backup, and Disaster Recovery

### Q193. What should be backed up on a Docker host?
Back up application data volumes using application-consistent procedures, Compose/deployment definitions, daemon configuration, certificates/secrets through approved secure processes, registry metadata as required, and host configuration. Images can often be re-pulled if registry retention is reliable.

### Q194. Is copying `/var/lib/docker` a valid backup?
A raw copy while Docker is active is not a reliable general backup method. It can capture inconsistent state and is tied to daemon/storage-driver details. Prefer backing up persistent application data and configuration, and use documented host-level backup procedures with Docker stopped if a full host image is required.

### Q195. How do you design a containerized database backup?
Use database-native backups, retention, encryption, off-host storage, restore validation, and documented RPO/RTO. Filesystem snapshots may be useful only when coordinated with database consistency requirements.

### Q196. What is RPO and RTO?
RPO is the maximum acceptable data-loss window. RTO is the target time to restore service. Backup frequency and restore architecture should be designed against these objectives.

### Q197. What should be included in a Docker host disaster recovery plan?
Host rebuild automation, package/version pinning, daemon configuration, network and storage definitions, registry access, secrets recovery, volume restore procedures, DNS/load-balancer changes, validation tests, and rollback steps.

### Q198. How do you perform a safe container upgrade?
Pull and verify the new image, review release notes, test in staging, back up data, check schema compatibility, deploy with a controlled replacement strategy, validate health/metrics/logs, and keep a rollback artifact.

### Q199. How do you avoid downtime on a single Docker host?
A single host is a single failure domain. You can reduce application restart downtime with reverse proxying and careful replacement, but true host-level HA requires multiple hosts and an orchestration/load-balancing architecture.

### Q200. What is the difference between high availability and restart policy?
Restart policy restarts a container on the same daemon/host. HA requires handling host, network, storage, and application failures, usually with multiple nodes, health-aware traffic routing, replicated state, and orchestration.

## 17. Docker Swarm and Orchestration Concepts

### Q201. What is Docker Swarm?
Swarm mode is Docker Engine's built-in clustering and orchestration capability. It provides manager/worker roles, services, tasks, scheduling, overlay networks, and desired-state reconciliation.

### Q202. What is a Swarm service?
A service defines the desired state for a workload, such as image, replicas, networks, ports, and update policy. Swarm schedules tasks to nodes.

### Q203. Manager vs worker?
Managers maintain cluster state and scheduling; workers execute tasks. Managers can also run workloads unless configured otherwise.

### Q204. What is a task?
A task is a scheduled unit of work for a service, typically a container instance on a node.

### Q205. What is the difference between a standalone container and a Swarm service?
A standalone container is managed directly on one Docker daemon. A Swarm service declares desired state and can be scheduled and reconciled across cluster nodes.

### Q206. How do you initialize Swarm?
```bash
docker swarm init --advertise-addr <MANAGER-IP>
docker node ls
```
Use a stable, reachable address and plan firewall ports, manager quorum, and certificates.

### Q207. How do you deploy a replicated service?
```bash
docker service create --name web --replicas 3 -p 8080:80 nginx:1.27
docker service ls
docker service ps web
```

### Q208. What is manager quorum?
A majority of manager nodes must be available to make cluster state changes. Use an odd number of managers, commonly three or five, and protect them from correlated failures.

### Q209. What is a rolling update?
A service update replaces tasks in controlled batches according to update configuration. Define monitoring, failure action, parallelism, and delay.

### Q210. What is a rollback in Swarm?
Swarm can roll a service back to its previous service specification:
```bash
docker service rollback web
```
This does not reverse database changes or external side effects.

### Q211. What is an overlay network?
It connects containers across Swarm nodes. Overlay networking requires appropriate node-to-node connectivity and firewall configuration.

### Q212. Is Swarm the same as Kubernetes?
No. Both orchestrate containers, but they have different architectures, APIs, ecosystem, networking/storage integrations, and operational models. Kubernetes is a broader extensible platform with a larger ecosystem.

## 18. Container Runtime and Kubernetes Relationship

### Q213. Does Kubernetes use Docker Engine directly?
Modern Kubernetes uses CRI-compatible runtimes. Docker Engine is not itself a CRI runtime; `cri-dockerd` can provide an adapter for Docker Engine. containerd and CRI-O are common Kubernetes runtimes.

### Q214. What is CRI?
The Container Runtime Interface is the Kubernetes interface for communicating with container runtimes.

### Q215. What is the relationship between Docker images and Kubernetes images?
Kubernetes can run OCI-compatible container images from registries. An image built with Docker tooling can be used by Kubernetes if it is compatible with the target platform and accessible to the nodes.

### Q216. What is the difference between `docker ps` and `crictl ps`?
`docker ps` lists containers managed by Docker Engine. `crictl ps` queries a CRI runtime endpoint and is commonly used to inspect Kubernetes-managed containers.

### Q217. Why might a container appear in Kubernetes but not in `docker ps`?
The cluster may use containerd or CRI-O rather than Docker Engine. Use `crictl` and node-level runtime tools.

### Q218. How do you build an image for Kubernetes?
Build and test an OCI-compatible image, tag it immutably, push it to a registry accessible by all nodes, configure image pull credentials/CA trust, and reference the image in the workload specification.

## 19. Advanced Topics

### Q219. What is copy-on-write?
When a container is created, it shares read-only image layers. Writes are stored in the container's writable layer, with copy-up behavior depending on storage driver. Heavy write workloads may perform better on volumes.

### Q220. What is overlay filesystem?
OverlayFS combines lower read-only layers with an upper writable layer and a merged view. It is commonly used by Docker's `overlay2` storage driver on supported Linux systems.

### Q221. What is a PID namespace?
It gives a container its own process ID view. The container's init process appears as PID 1 inside the namespace but has a different host PID.

### Q222. What is a network namespace?
It isolates network interfaces, routing tables, firewall rules, and sockets. Containers on different network namespaces can have separate network stacks.

### Q223. What is a mount namespace?
It isolates mount points and mount propagation behavior. It allows a container to see a filesystem layout different from the host.

### Q224. What is a user namespace?
It maps user/group IDs inside a container to different IDs on the host. This helps reduce privilege but complicates ownership of mounted files.

### Q225. What is Docker checkpoint/restore?
Checkpoint/restore captures and later restores process state using supporting kernel/runtime mechanisms (often CRIU). It has compatibility limitations and is not a universal substitute for application-level recovery.

### Q226. What is an init process in a container?
A small init process can forward signals and reap orphaned child processes. This is useful when the application spawns subprocesses and does not correctly handle process lifecycle.

### Q227. What is a sidecar container?
A sidecar is a supporting container deployed alongside an application, often for proxying, log shipping, or telemetry. In plain Compose, services are separate containers; Kubernetes has a formal Pod-level sidecar pattern.

### Q228. What is the difference between immutable infrastructure and mutable containers?
Immutable infrastructure replaces deployed artifacts rather than modifying them in place. Containers support this model when configuration and persistent data are externalized and images are rebuilt and promoted.

### Q229. What is container escape?
A container escape occurs when an attacker breaks isolation and gains access to the host or other workloads. Risk reduction includes kernel patching, least privilege, runtime hardening, seccomp/MAC, avoiding privileged mode, and reducing exposed interfaces.

### Q230. What are common causes of poor container density?
Oversized resource requests/limits, duplicated runtimes, excessive sidecars, memory overhead, poor bin packing, storage/network bottlenecks, and noisy-neighbor workloads.

## 20. Production Scenarios and Troubleshooting Runbooks

### Scenario 1 — Docker daemon fails after a configuration change

**Symptoms**
- `systemctl restart docker` fails.
- Containers may be unavailable for management.
- `docker info` cannot connect to the daemon.

**Investigation**
```bash
systemctl status docker -l
journalctl -u docker -b --no-pager
python3 -m json.tool /etc/docker/daemon.json
```

**Resolution**
1. Identify the exact invalid or unsupported option.
2. Preserve the current file for evidence.
3. Restore the last known-good configuration or correct the invalid setting.
4. Validate configuration.
5. Start Docker and inspect logs.
6. Verify critical containers and application health.

**Prevention**
- Version-control daemon configuration.
- Validate JSON and options before deployment.
- Apply changes through change control with rollback.

### Scenario 2 — Registry pull fails with an internal CA error

**Symptoms**
`x509: certificate signed by unknown authority`.

**Investigation**
```bash
openssl s_client -connect registry.example.com:443 -servername registry.example.com -showcerts
curl -v https://registry.example.com/v2/
```

**Resolution**
1. Verify hostname, certificate SAN, expiry, and chain.
2. Obtain the approved root/intermediate CA from the PKI team.
3. Install it in the OS trust store and Docker registry-specific trust directory when required.
4. Update trust and restart/reload the relevant service if required.
5. Retry pull and confirm verification succeeds.

**Prevention**
- Automate CA distribution and expiry monitoring.
- Never normalize `insecure-registries` as a workaround.

### Scenario 3 — Container repeatedly restarts

**Investigation**
```bash
docker ps -a
docker logs --tail 300 app
docker inspect -f '{{json .State}}' app
docker inspect -f '{{json .Config.Healthcheck}}' app
```

**Resolution**
- Find the first startup error.
- Validate environment and mounted configuration.
- Check dependency availability and DNS.
- Check permissions and resource limits.
- Correct the root cause, then restart once and monitor.

**Prevention**
- Startup validation, healthchecks, dependency retries, and alerting on restart loops.

### Scenario 4 — Container exits with code 137

**Investigation**
```bash
docker inspect -f 'OOM={{.State.OOMKilled}} Exit={{.State.ExitCode}}' app
docker stats --no-stream
journalctl -k --since "2 hours ago" | grep -i oom
```

**Resolution**
Determine whether the cause was OOM, forced termination, or an external kill. If OOM, inspect memory behavior and set a realistic limit based on measured peak usage. Do not simply remove all limits.

**Prevention**
Memory dashboards, OOM alerts, load tests, and application heap/container-awareness.

### Scenario 5 — Host disk becomes full due to container logs

**Investigation**
```bash
df -hT
docker system df -v
du -sh /var/lib/docker/containers/* 2>/dev/null | sort -h | tail
```

**Resolution**
1. Identify the largest containers and logging behavior.
2. Confirm whether logs are required for incident retention.
3. Apply supported log rotation or central logging.
4. Recreate containers if necessary for new logging settings.
5. Expand filesystem if required and clean only approved data.

**Prevention**
Configure log limits at deployment time, centralize logs, and alert on filesystem usage.

### Scenario 6 — Container cannot connect to database by hostname

**Investigation**
```bash
docker network ls
docker network inspect app-net
docker exec app getent hosts database
docker exec app nc -vz database 5432
```

**Resolution**
Attach both services to the same user-defined network, correct service DNS name and port, and verify the database listens on the container interface.

**Prevention**
Use explicit networks and service names; implement application retries.

### Scenario 7 — Published port is unreachable from clients

**Investigation**
```bash
docker port web
docker inspect -f '{{json .NetworkSettings.Ports}}' web
ss -lntp
curl -v http://127.0.0.1:8080/
```

**Resolution**
Check application bind address, published host port, host firewall, routing, reverse proxy, and external ACLs. Test locally on host before testing remotely.

**Prevention**
Document port mappings and validate firewall rules as part of deployment.

### Scenario 8 — Bind-mounted configuration is not being read

**Investigation**
```bash
docker inspect -f '{{json .Mounts}}' app
ls -l /host/config/
docker exec app ls -l /etc/app/
docker exec app cat /etc/app/config.yml
```

**Resolution**
Confirm the source path exists, destination is correct, mount type is correct, file permissions allow access, and the application actually reads that path. Watch for a directory mount masking image-provided files.

**Prevention**
Validate mounts in deployment checks and use read-only config mounts.

### Scenario 9 — Permission denied on persistent data volume

**Investigation**
```bash
docker exec app id
docker volume inspect app-data
docker run --rm -v app-data:/data alpine ls -ln /data
```

**Resolution**
Identify expected UID/GID and correct ownership using a controlled maintenance process. Account for SELinux and user namespace remapping. Avoid broad world-writable permissions.

**Prevention**
Document container UID/GID and provision storage ownership consistently.

### Scenario 10 — Image pull fails with unauthorized

**Investigation**
```bash
docker login registry.example.com
docker pull registry.example.com/team/app:1.0
docker image inspect registry.example.com/team/app:1.0
```

**Resolution**
Verify registry path, token expiry, account scope, repository permissions, and CI secret injection. Use a dedicated read-only pull identity for runtime nodes.

**Prevention**
Credential rotation, least-privilege robot accounts, and registry access monitoring.

### Scenario 11 — Docker host runs out of inodes

**Symptoms**
`no space left on device` despite free disk capacity.

**Investigation**
```bash
df -ih
du --inodes -x /var/lib/docker 2>/dev/null | sort -n | tail
```

**Resolution**
Find the source of excessive small files (logs, cache, application temp files), apply retention/cleanup, and consider filesystem sizing. Do not manually delete active Docker storage internals.

**Prevention**
Monitor inode utilization and control temporary-file/log growth.

### Scenario 12 — Docker daemon is exposed over TCP

**Risk**
An unauthenticated remote Docker API can allow full host compromise.

**Resolution**
1. Identify listeners and firewall exposure:
```bash
ss -lntp | grep dockerd
systemctl cat docker
```
2. Disable unnecessary TCP listener.
3. If remote administration is required, use mutually authenticated TLS and network restrictions or a secure SSH-based context.
4. Review access logs and host integrity.

**Prevention**
No public unauthenticated daemon API; enforce approved remote-access patterns.

### Scenario 13 — Container uses excessive CPU

**Investigation**
```bash
docker stats --no-stream
docker top app
docker inspect app
```
Correlate with application metrics, host CPU pressure, cgroup throttling, request rate, and recent releases.

**Resolution**
Find whether the load is expected, a loop, inefficient query, or quota issue. Fix application cause or tune CPU limits based on measured capacity.

**Prevention**
Load testing, per-service dashboards, and CPU saturation/throttling alerts.

### Scenario 14 — Container memory grows continuously

**Investigation**
- Compare cgroup usage, process RSS, application heap, and cache metrics.
- Check whether memory falls after traffic drops.
- Review OOM events and recent versions.

**Resolution**
Distinguish leak from cache growth. Tune application memory/GC and container limit together; leave headroom for native memory and runtime overhead.

**Prevention**
Soak tests, memory trend alerts, and realistic production-like load tests.

### Scenario 15 — Compose deployment accidentally removes data

**Cause**
`docker compose down -v` removed a project-managed volume.

**Response**
1. Stop further destructive actions.
2. Determine whether storage snapshots or backups exist.
3. Restore to a separate volume first.
4. Validate database consistency and application data.
5. Reattach only after verification.

**Prevention**
Protect production Compose workflows, separate data lifecycle from app lifecycle, and prohibit casual `down -v`.

### Scenario 16 — New image works in staging but fails in production

**Investigation**
Compare exact image digest, architecture, runtime config, secrets, mounted files, resource limits, DNS, certificates, and external dependencies.

**Resolution**
Promote the exact tested digest, not a rebuilt tag. Identify environment-specific differences and use a controlled rollback if user impact is ongoing.

**Prevention**
Build once/promote many, immutable artifacts, configuration validation, and production-like staging.

### Scenario 17 — Docker daemon restart interrupts workloads

**Investigation**
Check daemon logs, live-restore setting, container restart policies, and whether the workload depends on daemon-managed networking/storage operations.

**Resolution**
Restore daemon health, verify container states, and validate upstream traffic. Do not assume live-restore protects against host or kernel failures.

**Prevention**
Use maintenance windows, test daemon upgrades, configure live-restore where suitable, and use multi-host orchestration for critical services.

### Scenario 18 — Registry storage is growing rapidly

**Investigation**
Review repository retention, tag churn, unreferenced manifests/blobs, build frequency, and registry garbage-collection status.

**Resolution**
Apply registry-native retention and garbage collection according to vendor documentation. Ensure no live tags or manifests are removed and take registry metadata/storage backups first.

**Prevention**
Define retention by project/environment, immutable release policies, and storage-capacity alerts.

### Scenario 19 — Container has correct DNS but TLS connection fails

**Investigation**
```bash
docker exec app date -u
docker exec app getent hosts service.example.com
docker exec app sh -c 'openssl s_client -connect service.example.com:443 -servername service.example.com'
```
Check CA bundle, certificate SAN/expiry, SNI, proxy interception, and system time.

**Resolution**
Install the approved CA in the image/runtime trust store and rebuild or mount managed trust material appropriately. Do not disable certificate validation.

**Prevention**
Central CA lifecycle management and TLS tests in CI.

### Scenario 20 — Need to migrate a workload to another Docker host

**Plan**
1. Build or identify the exact immutable image digest.
2. Push/replicate it to a registry accessible by the destination.
3. Back up application-consistent persistent data.
4. Transfer deployment definitions and approved secrets securely.
5. Prepare network, DNS, firewall, storage, and certificates.
6. Deploy on destination with traffic disabled.
7. Restore/replicate data and validate.
8. Run smoke tests, then switch traffic.
9. Keep source host intact until acceptance and rollback window expire.

**Key point**
Moving a container alone does not migrate its persistent data, external dependencies, DNS, or secrets.

## 21. Best Practices and Operational Checklists

### Image build checklist
- [ ] Use trusted, maintained base images.
- [ ] Pin versions and preferably digests for critical production artifacts.
- [ ] Use multi-stage builds.
- [ ] Add `.dockerignore`.
- [ ] Do not embed secrets.
- [ ] Run as non-root.
- [ ] Minimize packages and writable paths.
- [ ] Scan images and generate SBOM.
- [ ] Sign artifacts and record provenance where supported.
- [ ] Test the exact artifact that will be promoted.

### Container runtime checklist
- [ ] Use explicit restart policy.
- [ ] Define healthchecks.
- [ ] Set measured CPU/memory/PID limits.
- [ ] Drop unnecessary capabilities.
- [ ] Avoid privileged mode.
- [ ] Use read-only root filesystem where practical.
- [ ] Mount persistent data explicitly.
- [ ] Keep secrets outside images and source control.
- [ ] Use user-defined networks and restrict published ports.
- [ ] Send logs to stdout/stderr and configure rotation.

### Docker host checklist
- [ ] Supported and patched OS/kernel.
- [ ] Supported Docker Engine/containerd versions.
- [ ] Correct cgroup and storage configuration.
- [ ] Adequate disk, inode, and I/O capacity.
- [ ] Registry CA and proxy configuration validated.
- [ ] Docker socket access restricted.
- [ ] Remote API secured or disabled.
- [ ] Firewall and network segmentation reviewed.
- [ ] Host and daemon metrics/alerts enabled.
- [ ] Backup and restore tested.
- [ ] Upgrade and rollback procedures documented.

### Production change checklist
1. Define scope, owner, impact, and rollback.
2. Validate image digest and configuration.
3. Confirm capacity and dependency health.
4. Back up data when required.
5. Apply change during approved window.
6. Validate process, healthcheck, logs, metrics, and external traffic.
7. Record deployed digest and change reference.
8. Keep rollback artifact and evidence.

## 22. Essential Command Reference

### Host and daemon
```bash
docker version
docker info
systemctl status docker
systemctl restart docker
journalctl -u docker -f
docker context ls
```

### Containers
```bash
docker ps
docker ps -a
docker run -d --name web -p 8080:80 nginx:1.27
docker start web
docker stop -t 30 web
docker restart web
docker exec -it web sh
docker top web
docker stats
docker logs -f --tail 100 web
docker inspect web
docker rm web
```

### Images
```bash
docker image ls
docker pull nginx:1.27
docker image inspect nginx:1.27
docker image history nginx:1.27
docker build -t app:1.0 .
docker tag app:1.0 registry.example.com/team/app:1.0
docker push registry.example.com/team/app:1.0
docker save -o app.tar app:1.0
docker load -i app.tar
```

### Networks
```bash
docker network ls
docker network create app-net
docker network inspect app-net
docker network connect app-net app
docker network disconnect app-net app
docker port app
```

### Volumes
```bash
docker volume ls
docker volume create app-data
docker volume inspect app-data
docker volume rm app-data
```

### Compose
```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose pull
docker compose build
docker compose restart
docker compose down
```

### Cleanup — review before running
```bash
docker container prune
docker image prune
docker builder prune
docker network prune
docker volume prune
docker system df -v
```

### Troubleshooting quick sequence
```bash
# 1. Host capacity
uptime
free -h
df -hT
df -ih

# 2. Daemon
systemctl status docker
journalctl -u docker -n 200 --no-pager

# 3. Workload state
docker ps -a
docker stats --no-stream

# 4. Logs and state
docker logs --tail 300 CONTAINER
docker inspect CONTAINER

# 5. Network and mounts
docker network ls
docker network inspect NETWORK
docker inspect -f '{{json .Mounts}}' CONTAINER

# 6. Events
docker events --since 1h
```

---

## Final Interview Preparation Advice

For a senior system-administration or DevOps interview, do not stop at memorizing commands. Be ready to explain:
1. What happens inside the host when a container starts.
2. How namespaces, cgroups, storage layers, and network namespaces work together.
3. How you diagnose failures using logs, events, `inspect`, kernel messages, and host-level tools.
4. How you protect the Docker daemon and container workloads.
5. How you manage persistent data, backups, upgrades, and rollback.
6. How images are built, scanned, signed, stored, promoted, and deployed through CI/CD.
7. Why a single Docker host is not high availability and when orchestration is required.

A strong interview answer follows this structure: **symptom → evidence → root cause → safe remediation → validation → prevention**.
