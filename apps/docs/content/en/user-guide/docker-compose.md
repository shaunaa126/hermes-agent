---
title: "Hermes with Docker Compose (Windows and Linux)"
description: "Run Hermes, its Webapp and a sandboxed terminal backend entirely in containers with the repo's docker-compose.yml, on Windows with Docker Desktop or Linux with Podman Compose"
sidebar_label: "Docker Compose"
sidebar_position: 8
---

# Hermes with Docker Compose (Windows and Linux)

The repo's `docker-compose.yml` runs everything in containers: Hermes itself, the [Webapp](./docker.md#running-the-webapp) in your browser, and a sandbox container where the agent's terminal, file and code-execution tools run. Nothing is installed on the host except a container engine.

The file's active values are for **Windows with Docker Desktop**. The same values work on macOS Docker Desktop and on Linux with rootful Docker Engine. For **Linux with Podman Compose**, three commented lines tagged `PODMAN:` replace three active ones ([Switching to Podman](#switching-to-podman)).

This page covers only this Compose setup. [Hermes Docker Setup](./docker.md) is the reference for the image itself (volumes, logs, upgrades, multiple agents).

## What you get

| Piece | Where it runs | How you reach it |
|---|---|---|
| Hermes gateway | container `hermes` | `docker compose exec gateway hermes ...` |
| Webapp | same container, port `9120` | `http://localhost:9120` on the host |
| Terminal backend | a second container Hermes creates on first use (`nousresearch/hermes-sandbox:desktop`) | the agent's `terminal`, file and `execute_code` tools |
| State | named volume `hermes-data` | survives `docker compose down` and image upgrades |

## Prerequisites

**Windows**

- Docker Desktop with the WSL 2 backend (the default), running.
- A checkout of this repo. `.gitattributes` keeps the files that go into Linux images on LF line endings, so `core.autocrlf=true` is fine.
- Run the commands from PowerShell, in the repo folder.

**Linux with Podman**

- Podman 4.4 or newer and `podman-compose` 1.1 or newer.
- The rootful Podman API socket: `sudo systemctl enable --now podman.socket`. On a Podman machine (macOS, Windows) the machine must be rootful: `podman machine set --rootful`.

Both need about 4 GB of free memory and 10 GB of disk for the two images.

## First run

1. **Fill in `.env`** next to `docker-compose.yml` (copy `.env.example` to `.env` if it does not exist). Compose passes every line into the Hermes container. It holds secrets only:

   - `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`, `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` and `HERMES_DASHBOARD_BASIC_AUTH_SECRET`: the Webapp sign-in. The Webapp stays off until a password is set ([why](#webapp-sign-in)).
   - One model provider key, for example `OPENROUTER_API_KEY` or `ANTHROPIC_API_KEY`. Or skip this and run the setup wizard in step 3.

2. **Start it:**

   ```sh
   docker compose up -d
   ```

   The first start pulls the Hermes image (several GB) and seeds the volume. Follow it with `docker compose logs -f gateway`; it is ready when the log shows `Hermes Gateway Starting`.

3. **Optional, pick a model with the wizard** instead of editing `.env`:

   ```sh
   docker compose exec gateway hermes setup
   docker compose restart gateway
   ```

4. **Open `http://localhost:9120`** and sign in with the username and password from `.env`.

The first message that makes the agent use its terminal pulls the sandbox image, so that one call takes a few minutes.

Day-to-day commands:

```sh
docker compose logs -f gateway              # gateway output
docker compose exec gateway hermes          # CLI chat in the container
docker compose exec gateway hermes doctor   # health check
docker compose down                         # stop; the hermes-data volume is kept
docker compose pull && docker compose up -d # upgrade the image
```

## What the Compose file configures

Hermes reads its behaviour from `config.yaml` on the volume, not from environment variables. So that one `docker compose up` is enough, the service's `command:` writes the keys this setup depends on and then starts the gateway:

| Key | Value | Why |
|---|---|---|
| `terminal.backend` | `docker` | run the agent's commands in the sandbox container |
| `webapp.enabled` | `true` | serve the Webapp from the gateway |
| `webapp.host` | `0.0.0.0` | a published port cannot reach the container's own `127.0.0.1` |
| `webapp.port` | `9120` | matches the published port |
| `webapp.public_url` | `http://localhost:9120` | the address your browser opens |

These five keys are rewritten on every start. Change them in `docker-compose.yml`, not with `hermes config set`. Every other setting is yours: `docker compose exec gateway hermes config set <key> <value>`, then `docker compose restart gateway`.

### Webapp sign-in [#webapp-sign-in]

Inside a container the Webapp must listen on `0.0.0.0`, and Hermes never serves a non-loopback Webapp without a [sign-in provider](./features/webapp-auth.md). The Compose file publishes the port on the host's `127.0.0.1` only, so the username and password provider is a reasonable fit here. Do not publish the port on `0.0.0.0` or forward it to the internet with only a password in front of it; use [Nous Portal OAuth behind a tunnel or TLS proxy](./docker.md#webapp-behind-a-proxy) for remote access.

To keep the password out of `.env`, leave the three `HERMES_DASHBOARD_BASIC_AUTH_*` lines empty and store a hash in `config.yaml` instead:

```sh
docker compose exec gateway hermes webapp password --username admin
docker compose restart gateway
```

## How the terminal backend works [#how-the-terminal-backend-works]

Hermes does not run a container engine inside its own container. It is given the host engine's socket (`/var/run/docker.sock`) and asks that engine to start the sandbox as a **sibling** container. The image's boot script adds the `hermes` user to the socket's group, and the `docker` CLI is already in the image.

One detail makes this work: Hermes hands the sandbox its `/workspace`, `/root`, skills and attachment directories as bind mounts, and the engine resolves those paths **on its own host**, not inside the Hermes container. The Compose file therefore mounts the `hermes-data` volume at the path the engine itself knows it by and sets `HERMES_HOME` to that path:

| Engine | Engine-side path of the volume (`x-hermes-home` in the file) |
|---|---|
| Docker Desktop, rootful Docker Engine | `/var/lib/docker/volumes/hermes-data/_data` |
| Rootful Podman | `/var/lib/containers/storage/volumes/hermes-data/_data` |

The volume is also mounted at `/opt/data`, the image's default, so every `/opt/data/...` path in the Hermes docs is the same file.

On Windows these are paths inside Docker Desktop's Linux VM. Keep `/var/run/docker.sock` and `/var/lib/docker/...` exactly as written; they are not Windows paths and must not become `C:\...`.

The sandbox is one long-lived container shared by all sessions ([Container lifecycle](./configuration.mdx#container-lifecycle)). `docker compose down` does not remove it, because Compose did not create it:

```sh
docker ps --filter label=hermes-agent=1          # list it
docker rm -f $(docker ps -aq --filter label=hermes-agent=1)   # remove it; files in /workspace and /root are kept on the volume
```

:::warning[The socket is root on the engine]
Anything that can talk to the engine socket can start a privileged container and read the engine host's filesystem. With Docker Desktop that host is the Linux VM, not Windows, but it includes every other container and volume. Hermes asks for approval before container-destroying commands ([Security](./security.md)), yet the sandbox boundary here protects the Hermes container from the agent's commands, not the engine from Hermes.

To run without the socket, delete the socket line under `volumes:` and change `terminal.backend docker` to `terminal.backend local` in `command:`. The agent's commands then run inside the Hermes container itself, which is still a container.
:::

## Switching to Podman [#switching-to-podman]

In `docker-compose.yml`, comment the active line and uncomment the `PODMAN:` line below it in three places:

1. `x-hermes-home`: the volume's engine-side path becomes `/var/lib/containers/storage/volumes/hermes-data/_data`.
2. The socket mount becomes `/run/podman/podman.sock:/var/run/docker.sock`. The Docker CLI in the image speaks to Podman's Docker-compatible API.
3. `security_opt: [label=disable]` on SELinux-enforcing hosts (Fedora, RHEL, the Podman machine). The socket cannot be relabeled with `:z`, so this one container runs without SELinux confinement.

Then use `podman compose` wherever this page says `docker compose`, and `podman` for `docker`.

Other differences:

- **Rootless Podman** keeps the socket at `/run/user/<uid>/podman/podman.sock` and volumes under `~/.local/share/containers/storage/volumes/`. Use those two paths in places 1 and 2. This variant has not been tested.
- **Reaching a model server on the host** (Ollama, vLLM): the host is `host.containers.internal` under Podman and `host.docker.internal` under Docker Desktop. See [Connecting to local inference servers](./docker.md#connecting-to-local-inference-servers-vllm-ollama-etc).
- **`env_file` with `required: false`** needs `podman-compose` 1.1 or newer.

## Troubleshooting

**`http://localhost:9120` does not answer, or redirects to a page with no sign-in form.** Run `docker compose exec gateway hermes webapp --status`. If it reports that sign-in is not configured, `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` is empty in `.env`; set it and run `docker compose up -d` (a changed `.env` needs the container recreated, which `up -d` does; `restart` does not).

**You are signed out after every restart.** `HERMES_DASHBOARD_BASIC_AUTH_SECRET` is empty, so a new signing key is made at each start. Set it to 32 or more random bytes.

**The agent says the terminal backend is unavailable.** Check the engine from inside the container:

```sh
docker compose exec -u hermes gateway docker version
```

- `permission denied ... docker.sock`: the socket's group was not picked up. `docker compose logs gateway | grep stage2` shows the group line; recreate the container with `docker compose up -d --force-recreate`. On Podman with SELinux, check place 3 above.
- `Cannot connect to the Docker daemon`: the socket path is wrong for your engine (Podman: place 2 above, and `podman.socket` must be running).

**The sandbox starts but `/workspace` is empty, or skills are missing in it.** `x-hermes-home` does not match where your engine keeps volumes. Compare it with:

```sh
docker volume inspect hermes-data --format '{{ .Mountpoint }}'
```

Set `x-hermes-home` to that value and run `docker compose up -d`.

**`exec ...: no such file or directory` when building the image on Windows.** A shell script was checked out with CRLF line endings. The repo's `.gitattributes` prevents this; if the checkout predates it, run `git add --renormalize .` and `git checkout -- .`. Pulling the published image (the default) avoids the build entirely.

**Port 9120 is already in use.** Change the left side of the `ports:` entry (for example `127.0.0.1:9121:9120`) and `webapp.public_url` in `command:` to match.

**Start over.** `docker compose down`, remove the sandbox container (above), then `docker volume rm hermes-data`. This deletes all Hermes state.
