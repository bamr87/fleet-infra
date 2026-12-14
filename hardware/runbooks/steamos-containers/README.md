# SteamOS containers: Podman as a rootless Docker

> How a SteamOS fleet node runs Docker-style containers and Compose stacks without root, without a daemon, and without anything that a SteamOS update erases.

First applied to `crosshair-x870e-01` on 28 Nov 2026.

## Decision

Use the Podman that ships in the SteamOS image, not Docker.

| Option | Verdict |
|---|---|
| `pacman -S docker` after `steamos-readonly disable` | Rejected: needs root, and the next OS update replaces the system partition and removes it |
| Rootless Docker in `$HOME` (`get.docker.com/rootless`) | Works, but is a second engine to install, run as a service and patch by hand |
| **Podman (in the OS image) + `docker` alias + Compose binary** | **Chosen**: rootless and daemonless by default, updated with the OS, runs the same images and Dockerfiles |

Distrobox (also in the image) covers the other need: a full Ubuntu, Fedora or Arch userland to install packages into, sharing `$HOME`, display and GPU.

## Prerequisites (check, don't change)

```bash
podman --version                       # 6.x on SteamOS 3.9
getcap /usr/bin/newuidmap              # cap_setuid=ep
grep "$USER" /etc/subuid /etc/subgid   # a 65536-ID range each
podman unshare cat /proc/self/uid_map  # two lines: 0→your UID, 1→the subuid range
```

## Setup (all in `$HOME`, no sudo)

1. **`docker` means `podman`.** In `~/.bashrc`, the export above the interactive-shell guard so scripts get it, the alias with the other aliases:

   ```bash
   export DOCKER_HOST="unix://${XDG_RUNTIME_DIR:-/run/user/$UID}/podman/podman.sock"
   alias docker=podman
   ```

2. **Docker-compatible socket and restart policy.**

   ```bash
   systemctl --user enable --now podman.socket
   systemctl --user enable podman-restart.service   # brings back --restart=always containers at boot
   ```

3. **Short image names resolve to Docker Hub.** SteamOS sets no search registry, so `podman pull nginx` fails without this. `~/.config/containers/registries.conf`:

   ```toml
   unqualified-search-registries = ["docker.io"]
   short-name-mode = "permissive"
   ```

4. **Compose.** The host has no `pip`, so use the official static Docker Compose binary; `podman compose` finds it on `PATH` and drives it through the socket.

   ```bash
   V=$(curl -fsSL https://api.github.com/repos/docker/compose/releases/latest | python3 -c 'import sys,json;print(json.load(sys.stdin)["tag_name"])')
   cd "$(mktemp -d)"
   curl -fsSLO "https://github.com/docker/compose/releases/download/$V/docker-compose-linux-x86_64"
   curl -fsSLO "https://github.com/docker/compose/releases/download/$V/docker-compose-linux-x86_64.sha256"
   sha256sum -c docker-compose-linux-x86_64.sha256
   install -m 755 docker-compose-linux-x86_64 ~/.local/bin/docker-compose
   ```

## Verify

```bash
bash -ic 'docker run --rm hello-world'
bash -ic 'docker compose version'
curl -s --unix-socket "$XDG_RUNTIME_DIR/podman/podman.sock" http://d/version | head -c 120
```

A two-line `compose.yaml` running `nginx:alpine` on `18080:80`, then `curl localhost:18080`, proves Compose, networking and port publishing end to end.

## Limits and follow-ups

| Limit | Fix when needed |
|---|---|
| No host ports below 1024 | Map to high ports, or `sudo sysctl net.ipv4.ip_unprivileged_port_start=80` (persist in `/etc/sysctl.d`) |
| Containers stop when the user logs out | `sudo loginctl enable-linger deck` once, before the node hosts services |
| Compose does not self-update | Re-run step 4 on the patch cadence |
| Docker-daemon-only tools (Swarm, some CI runners, Docker Desktop) | Try the socket first; rootless Docker in `$HOME` is the fallback |
| AMD GPU in containers | `--device /dev/kfd --device /dev/dri` (ROCm) |

## Rollback

Remove the two `~/.bashrc` lines, `systemctl --user disable --now podman.socket podman-restart.service`, delete `~/.config/containers/registries.conf` and `~/.local/bin/docker-compose`. Podman itself stays: it is part of the OS image.
