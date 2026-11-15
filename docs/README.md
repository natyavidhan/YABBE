<img src="images/logo.svg" width="56" alt="YABBE logo">

# YABBE documentation

Everything about [YABBE](../README.md) that doesn't fit on the front page. What it can do is
in [`FEATURES.md`](FEATURES.md), the architecture in [`PLAN.md`](PLAN.md).

* **Frontend** — React + TypeScript + Vite (`frontend/`)
* **Backend** — Python + FastAPI + FFmpeg (`backend/`)

**Contents:** [Features](FEATURES.md) · [Docker](#docker) · [Edit with AI](#edit-with-ai-mcp) ·
[Without Docker](#requirements-without-docker) · [Development](#development) ·
[Configuration](#configuration) · [Third-party models](#third-party-models) ·
[Screenshot credits](#screenshot-credits)

## Docker

One command, nothing else to install — the image contains the UI, the API
server, FFmpeg and fonts:

```bash
docker run -d --name yabbe --restart unless-stopped \
  -p 8000:8000 -v yabbe-data:/data \
  ghcr.io/natyavidhan/yabbe:latest
```

Open **http://localhost:8000** (or `http://<server-ip>:8000` from other devices
on your network). Images are published for `linux/amd64` and `linux/arm64`
(Raspberry Pi 4/5, Apple Silicon, ARM servers).

Or with Compose, using the [`docker-compose.yml`](../docker-compose.yml) in this repo:

```bash
docker compose up -d            # pulls the published image
docker compose up -d --build    # or build from this checkout
YABBE_PORT=9000 docker compose up -d   # use another host port
```

**Data** — everything (projects, uploads, caches, exports) lives in the `/data`
volume. To keep it in a host folder instead, mount it and pass your user and
group ids so the files stay yours:

```bash
docker run -d -p 8000:8000 -v "$PWD/yabbe-data:/data" \
  -e PUID=$(id -u) -e PGID=$(id -g) ghcr.io/natyavidhan/yabbe:latest
```

**Updating** — `docker pull ghcr.io/natyavidhan/yabbe:latest`, then recreate the
container (`docker compose pull && docker compose up -d`). Your data volume is
kept.

The container runs as an unprivileged user, has a health check
(`/api/health`), and shuts down cleanly. Put it behind a reverse proxy
(Caddy, nginx, Traefik) for HTTPS; raise the proxy's upload size limit so large
videos can be uploaded.

## Edit with AI (MCP)

[**YABBE MCP**](https://github.com/natyavidhan/yabbe-mcp) exposes every feature of the editor to AI
agents (Claude, Codex, OpenCode, Cursor, Gemini CLI, ...): give an agent your footage and a brief, and it
uploads, looks at the shots, listens to the music, builds the edit (cuts, text, transitions, effects,
lyrics), checks previews and exports it. Keep the project open in the editor to watch it happen: changes
made elsewhere (an AI agent, another tab) appear live, and edits made at the same moment are merged
rather than overwritten (Ctrl+Z undoes the AI's last change). E.g. for Claude Code:

```sh
claude mcp add yabbe -e YABBE_URL=http://localhost:8000 -- uvx --from git+https://github.com/natyavidhan/yabbe-mcp yabbe-mcp
```

## Requirements (without Docker)

* Python ≥ 3.10 with [uv](https://docs.astral.sh/uv/)
* Node ≥ 20
* `ffmpeg` and `ffprobe` on `PATH` (or set `YABBE_FFMPEG` / `YABBE_FFPROBE`)
* For music search: [Deno](https://deno.com) (or Node) on `PATH` — yt-dlp needs
  a JavaScript runtime for YouTube

## Development

```bash
# backend (http://localhost:8000)
cd backend && uv sync && uv run uvicorn app.main:app --reload --port 8000

# frontend (http://localhost:5173, proxies /api to :8000)
cd frontend && npm install && npm run dev
```

Tests: `cd backend && uv run pytest` and `cd frontend && npm test`

### Using it from other devices on your network

* Docker already listens on all interfaces: open `http://<server-ip>:8000`.
* Without Docker, bind uvicorn to all interfaces and use the built UI:

  ```bash
  cd frontend && npm run build
  cd ../backend && uv run uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```

* The Vite dev server (`npm run dev`) also listens on the LAN (port 5173).
* If a firewall is enabled, allow the port, e.g. `sudo ufw allow 8000/tcp`.

There is no authentication, so only expose YABBE on networks you trust.

Production without Docker: `cd frontend && npm run build`, then run uvicorn
from `backend/` — it serves the built UI from `frontend/dist` on the same port.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `YABBE_DATA_DIR` | `./data` | Projects, media, caches and exports |
| `YABBE_FFMPEG` / `YABBE_FFPROBE` | from `PATH` | FFmpeg binaries |
| `YABBE_PREVIEW_HEIGHT` | `480` | Default preview resolution |
| `YABBE_PROXY_HEIGHT` | `540` | Proxy (editing copy) resolution |
| `YABBE_JOB_WORKERS` | `2` | Parallel background jobs (proxies, exports) |
| `YABBE_AUTO_PRERENDER` | `1` | `0` turns off automatic draft pre-renders of nested sequences everywhere |
| `YABBE_MODELS_DIR` | `models/` (`/app/models` in Docker) | Where the AI models live (roto brush, lyrics timing); the Docker image includes them. Locally: `backend/tools/export_edgetam.py`, `backend/tools/get_lyrics_models.py` |
| `YABBE_ROTO_THREADS` | all cores | CPU threads for the roto brush |
| `YABBE_STORAGE_LIMIT_MB` | `0` | Cap on the data folder (e.g. `1024` for a 1 GB test server); the dashboard shows usage against it |
| `YABBE_STORAGE_RESERVE_MB` | `100` | Free space kept for previews/renders; uploads and exports that would use it are refused with a clear message |
| `YABBE_MUSIC_SEARCH` | `1` | `0` turns off music search (YouTube via yt-dlp) |
| `YABBE_MUSIC_MAX_MINUTES` | `30` | Longest video whose audio can be added from music search |
| `YABBE_NESTED_CACHE_MB` | `4096` | Disk budget for live renders of nested sequence ranges |
| `YABBE_PREVIEW_WORKERS` | `2` | Parallel preview segment renders |
| `YABBE_STATIC_DIR` | `frontend/dist` | Built UI served by the backend |
| `PUID` / `PGID` | `1000` | (Docker) user/group that owns `/data` |

Run a single server process: background jobs (proxies, exports) are tracked in
memory, so don't start uvicorn with multiple workers.

## Third-party models

The roto brush uses [EdgeTAM](https://github.com/facebookresearch/EdgeTAM) by Meta (Apache License 2.0),
exported to ONNX at build time; its licence is included next to the model files.

Lyrics timing uses Meta's [MMS-300m forced aligner](https://huggingface.co/MahmoudAshraf/mms-300m-1130-forced-aligner)
([ONNX build](https://huggingface.co/onnx-community/mms-300m-1130-forced-aligner-ONNX)), licensed
**CC-BY-NC-4.0: non-commercial use only**, and the Kim_Vocal_2 vocal separation model from
[Ultimate Vocal Remover](https://github.com/TRvlvr/model_repo). Text is romanised with
[uroman](https://github.com/isi-nlp/uroman). Lyrics come from [LRCLIB](https://lrclib.net).

## Screenshot credits

The screenshots use stock footage from [Mixkit](https://mixkit.co) (Mixkit Stock Video Free License)
and the song "Crazy Glue" by [Josh Woodward](https://www.joshwoodward.com/song/CrazyGlue) (music and
lyrics, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
