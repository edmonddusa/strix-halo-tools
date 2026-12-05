# strix-halo-tools

Helper scripts for running local LLMs (and the occasional game) on **AMD Strix Halo**
machines: Ryzen AI Max / Max+ 300 series, e.g. the Ryzen AI Max+ 395 with Radeon 8060S iGPU.

| Script      | What it does                                                                 |
| ----------- | ---------------------------------------------------------------------------- |
| `llama`     | Runs [`llama-server`](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) on the iGPU (ROCm) in podman, behind an nginx reverse proxy with HTTPS |
| `retune`    | Shows and switches `tuned` power profiles                                     |
| `game-mode` | Stops the LLM containers and puts the GPU and CPU into performance mode for gaming, then reverses it |

The LLM container uses the prebuilt Strix Halo images from
[`kyuz0/amd-strix-halo-toolboxes`](https://github.com/kyuz0/amd-strix-halo-toolboxes).

## Requirements

- **Hardware:** an AMD Strix Halo system (Ryzen AI Max / Max+ 300 series).
- **OS:** built and tested on **[Fedora Kinoite](https://fedoraproject.org/atomic-desktops/kinoite/)**
  (Fedora's atomic/immutable KDE desktop). It should also work on other Fedora
  Atomic desktops (Silverblue, Bazzite, …) and on regular Fedora. Other distros
  should work if they have a recent kernel with `amdgpu`, but are untested.
- **Packages:** Kinoite ships with all of them:
  - `podman` (rootless)
  - `tuned` / `tuned-adm`, used by `retune` and `game-mode`, and optionally by `llama`
    (which skips the profile switch if tuned isn't installed)

  Everything else runs in containers, so nothing has to be layered with
  `rpm-ostree install`. On a non-atomic distro, install the packages with its usual
  package manager.
- **GPU access:** your user must be in the `video` and `render` groups:
  ```bash
  sudo usermod -aG video,render $USER   # then log out and back in
  ```
- **Ports 80/443 for rootless podman:** by default, unprivileged users can't bind to
  ports below 1024. Allow it:
  ```bash
  echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-unprivileged-ports.conf
  sudo sysctl --system
  ```
- **sudo:** `llama` calls `sudo tuned-adm ...`, so expect a password prompt unless you
  allow that command in sudoers.
- **Memory:** to load large models you will probably want to raise the amount of
  RAM the iGPU can use (GTT / unified memory). See the kernel parameter guidance in the
  [amd-strix-halo-toolboxes README](https://github.com/kyuz0/amd-strix-halo-toolboxes).

## Installation

```bash
git clone https://github.com/<your-user>/strix-halo-tools.git
cd strix-halo-tools
chmod +x llama retune game-mode

mkdir -p ~/.local/bin
for s in llama retune game-mode; do ln -s "$PWD/$s" ~/.local/bin/$s; done
```

> `retune set` and `game-mode on|off` must run as root. `sudo` usually doesn't search
> `~/.local/bin`, so call them as `sudo "$(which game-mode)" on`, or link them into
> `/usr/local/bin` instead.

---

## `llama`: LLM server

### What gets created

`llama create` sets up:

| Container     | Image                                               | Ports      | Role |
| ------------- | --------------------------------------------------- | ---------- | ---- |
| `llama`       | `docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-7.2` | `127.0.0.1:8080` | `llama-server` in router mode, with `/dev/kfd` and `/dev/dri` passed through |
| `llama-nginx` | `docker.io/library/nginx:stable`                    | `80`, `443`| Reverse proxy / TLS termination |

Both containers join a podman network called `llama-net`, so nginx can reach the
model server at `http://llama:8080`. Port 8080 is published on **localhost only**, so
traffic from other machines has to go through nginx. Set `LLAMA_API_BIND=0.0.0.0`
before `llama create` if you want to expose it directly.

Commands that start the stack also set the tuned profile to
`accelerator-performance`. `llama stop` switches it back to `balanced`.

### Data directory layout

Everything lives under `/var/data` on the host (change it with `LLAMA_DATA_DIR`):

```
/var/data/
├── models/
│   ├── models.ini                 # model presets (required)
│   └── *.gguf                     # your model files
├── nginx/
│   ├── conf.d/                    # nginx site config (*.conf)
│   └── logs/                      # nginx access/error logs
└── letsencrypt/                   # TLS certificates (live/<domain>/...)
```

```bash
sudo mkdir -p /var/data/{models,nginx/conf.d,nginx/logs,letsencrypt}
sudo chown -R $USER:$USER /var/data
```

### Models: `models.ini`

`llama-server` runs in **router mode**. It reads model presets from
`/var/data/models/models.ini` and loads each model on demand. Each section is
one model, and its keys are `llama-server` options without the leading `--`:

```ini
[qwen3-30b]
model = /var/data/models/Qwen3-30B-A3B-Q8_0.gguf
ctx-size = 32768
n-gpu-layers = 999
flash-attn = on

[gpt-oss-120b]
model = /var/data/models/gpt-oss-120b-mxfp4-00001-of-00003.gguf
ctx-size = 65536
n-gpu-layers = 999
flash-attn = on
jinja = true
```

The server runs with `--models-max 1 --parallel 1`. Only one model sits in memory
at a time, so asking for a different model unloads the current one first.

> The preset format belongs to llama.cpp and may change between versions. If a model
> fails to load, run `llama logs` and check the
> [llama-server docs](https://github.com/ggml-org/llama.cpp/tree/master/tools/server).

### nginx: HTTP/HTTPS

The repo doesn't include an nginx config. Put your own in
`/var/data/nginx/conf.d/`. Here is a minimal example that redirects HTTP to HTTPS and
proxies everything to `llama-server`. Replace `llm.example.com` with your hostname:

```nginx
# /var/data/nginx/conf.d/llama.conf
server {
    listen 80;
    server_name llm.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name llm.example.com;

    ssl_certificate     /etc/letsencrypt/live/llm.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/llm.example.com/privkey.pem;

    client_max_body_size 100m;

    location / {
        proxy_pass http://llama:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # needed for streamed (SSE) responses
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
}
```

The certificates are mounted from `/var/data/letsencrypt`. Kinoite doesn't ship
certbot, so run it from its container image:

```bash
podman run --rm -it -p 80:80 \
  -v /var/data/letsencrypt:/etc/letsencrypt:Z \
  docker.io/certbot/certbot certonly --standalone -d llm.example.com
```

Run this while `llama-nginx` is stopped, because `--standalone` needs port 80. Run the
same command with `renew` instead of `certonly ...` before the certificates expire
(every 90 days). If you
only want plain HTTP on your LAN, drop the 443 server block and proxy from the
port 80 block instead.

### Usage

```
llama <command> [name]
```

`[name]` is the name of the model-server container. It defaults to `llama`. The nginx
container is always called `llama-nginx`.

| Command          | Description |
| ---------------- | ----------- |
| `status`         | List all containers and show the active tuned profile |
| `create [name]`  | Create the network, the model server and nginx; set tuned to `accelerator-performance` |
| `start [name]`   | Start both containers; set tuned to `accelerator-performance` |
| `stop [name]`    | Stop both containers; set tuned to `balanced` |
| `restart [name]` | Restart both containers (e.g. after editing `models.ini` or the nginx config); set tuned to `accelerator-performance` |
| `enter [name]`   | Open a shell in the model server container (starts it if needed) |
| `delete [name]`  | Force-remove both containers |
| `logs [name]`    | Follow logs of both containers (Ctrl-C to quit) |
| `help`           | Show help |

Running `llama` with no arguments shows the status and then the help.

Both containers are created with `--restart unless-stopped`. For a rootless setup to
come back after a reboot, enable lingering and podman's restart unit:

```bash
loginctl enable-linger $USER
systemctl --user enable podman-restart.service
```

### Talking to the server

- **Web UI:** `https://llm.example.com` (through nginx), or `http://localhost:8080`
  directly on the machine itself
- **OpenAI-compatible API:** `https://llm.example.com/v1` or `http://localhost:8080/v1`

```bash
# list models from models.ini
curl http://localhost:8080/v1/models

# chat ("model" picks a section name from models.ini)
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen3-30b", "messages": [{"role": "user", "content": "Hello!"}]}'
```

Any OpenAI-compatible client (Open WebUI, Continue, aider, etc.) can use the `/v1`
URL as its base URL.

> **Security:** `llama-server` has no authentication by default, and nginx forwards
> everything to it. If ports 80/443 are reachable from an untrusted network, add
> `--api-key <key>` to the `llama-server` arguments in `llama`, or put auth in nginx.

---

## `retune`: power profiles

A small wrapper around `tuned-adm`.

```
retune status          # show active profile (alias: active)
retune list            # list available profiles
sudo retune set <profile>
```

Useful profiles:

| Profile                   | When |
| ------------------------- | ---- |
| `balanced`                | Idle / everyday use |
| `accelerator-performance` | LLM inference (what `llama` switches to) |
| `throughput-performance`  | Gaming / heavy CPU work (what `game-mode on` uses) |
| `powersave`               | Quiet / low power |

`set` refuses to run unless you are root, so run it with `sudo`.

---

## `game-mode`: switch the box to gaming

Strix Halo shares memory between the CPU and GPU, so a loaded LLM takes up memory
and GPU time a game needs. `game-mode` frees the machine for a game and puts it back
afterwards.

```
sudo game-mode on       # gaming mode
sudo game-mode off      # back to LLM mode
game-mode status        # default when no argument is given
```

| Setting          | `on`                     | `off`                    |
| ---------------- | ------------------------ | ------------------------ |
| GPU perf level   | `high`                   | `auto`                   |
| CPU governor     | `performance`            | `schedutil`              |
| tuned profile    | `throughput-performance` | `balanced`               |
| Containers       | stops `llama`, `llama-nginx` | starts `llama`, `llama-nginx` |

`status` shows the GPU perf level, DPM state, GPU busy %, CPU governor, tuned profile
and container state.

Notes:

- **CPU governor:** `off` uses `schedutil` if the CPU driver offers it, and
  `powersave` otherwise. With `amd-pstate` in active mode (the default on Strix
  Halo) only `performance` and `powersave` exist. `powersave` there still scales
  the clock dynamically.
- **Containers:** the llama containers are rootless, i.e. they belong to your user,
  not root. When you run `sudo game-mode ...`, the script runs podman as the user who
  called sudo (`$SUDO_USER`), so it finds them. Set `CONTAINER_USER=<user>` to
  override.

### Configuration

The GPU is set by `GPU_CARD="card1"` at the top of the script. On your system it may
be `card0`. Check with:

```bash
ls /sys/class/drm/card*/device/power_dpm_force_performance_level
```

The list of containers to stop and start is in `CONTAINERS=(llama llama-nginx)`.

---

## Configuration summary

`llama` reads these environment variables when the containers are created
(`llama create`):

| Variable            | Default                                             | Purpose |
| ------------------- | --------------------------------------------------- | ------- |
| `LLAMA_IMAGE`       | `docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-7.2` | Model server image |
| `LLAMA_NGINX_IMAGE` | `docker.io/library/nginx:stable`                    | nginx image |
| `LLAMA_DATA_DIR`    | `/var/data`                                         | Host data directory (models, nginx, certificates) |
| `LLAMA_API_BIND`    | `127.0.0.1`                                         | Address port 8080 is published on |

```bash
LLAMA_DATA_DIR=/srv/llm LLAMA_API_BIND=0.0.0.0 llama create
```

The settings in `game-mode` are at the top of the script:

| Setting          | Default             | Purpose |
| ---------------- | ------------------- | ------- |
| `GPU_CARD`       | `card1`             | Which `/sys/class/drm` card to tune |
| `CONTAINERS`     | `llama llama-nginx` | Containers to stop/start |
| `CONTAINER_USER` | `$SUDO_USER`        | User that owns the containers (env var) |

To change ports, slots or other `llama-server` flags, edit the `podman run`
commands in `create()` in `llama`. Then recreate the stack with
`llama delete && llama create`.

The upstream image also comes in other backend tags (for example Vulkan builds).
Their performance varies by model, so it's worth trying more than one. See the
[toolboxes repo](https://github.com/kyuz0/amd-strix-halo-toolboxes) for the tags.

## Troubleshooting

- **`llama create` fails binding port 80/443:** set
  `net.ipv4.ip_unprivileged_port_start=80` (see Requirements).
- **`llama create` says `Container already exists`:** run `llama delete` first, or
  `llama start` if you only want to start it.
- **nginx keeps restarting / exits:** check `llama logs` or
  `/var/data/nginx/logs/error.log`. Common causes are a missing certificate path or
  a syntax error in `conf.d`.
- **Model runs on the CPU / no GPU found:** check that `/dev/kfd` exists and that your
  user is in the `render` and `video` groups (`id`).
- **Out of memory while loading a model:** raise the GTT limit, lower `ctx-size`, or
  use a smaller quant.
- **`game-mode` says `GPU control file not found`:** set `GPU_CARD` to the right card.

## License

[MIT](LICENSE)

## Credits

- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes)
  for the prebuilt Strix Halo container images
