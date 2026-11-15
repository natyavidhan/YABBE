<p align="center">
  <img src="docs/images/banner.png" alt="YABBE, Yet Another Browser Based Editor: a self-hosted video editor in your browser, rendered on your server by FFmpeg">
</p>

YABBE is a self-hosted, no-login video editor that runs in your browser. The browser is only the UI:
**all** decoding, compositing, previewing and exporting happens on your server with FFmpeg, so any
device on your network can edit, phones included, and your footage never leaves the server.

![The YABBE editor: media bin, preview with a title and synced lyrics, text properties, and a timeline with lyrics, text, a shape, video clips with transitions and markers, and the song](docs/images/editor.jpg)

## Features

- **Timeline**: video and audio tracks, trimming, splitting, snapping, markers pinned to the footage, undo
- **Sequences**: several timelines per project, nested like After Effects precomps and pre-rendered when needed
- **Animation**: keyframes for transform, opacity, volume and text; a graph editor with easing presets; motion paths
- **74 transitions** in CapCut's categories, with animated previews and audio crossfades
- **Text and shapes**, 20 blend modes, crop, speed from 0.25× to 4×, freeze frames
- **Roto brush**: cut a person or object out of a video with Meta's EdgeTAM, no GPU needed
- **Motion tracking**: follow a point, track rotation and scale, corner-pin onto a surface, stabilize shaky footage
- **Chroma key** with spill removal, a matte view and edge controls
- **Music and lyrics**: add songs from a YouTube search; lyrics timed word by word (1130 languages) in 12 styles
- **Export** to MP4, and move projects between servers as `.yabbe` files
- **Works on phones**, and **AI agents** can build edits through [YABBE MCP](https://github.com/natyavidhan/yabbe-mcp) while you watch

Every feature in detail: **[docs/FEATURES.md](docs/FEATURES.md)**

<p align="center">
  <img src="docs/images/roto-brush.jpg" width="49%" alt="Roto brush: the dancer is cut out, so the word MOVE sits behind her">
  <img src="docs/images/phone.jpg" width="49%" alt="YABBE on a phone: the timeline, clip properties and the graph editor">
</p>

## How it works

- Uploads get a fast-seeking proxy, a filmstrip and a waveform.
- Paused frames are rendered exactly by FFmpeg; playback streams an HLS preview that is rendered as you
  watch, so you only wait for the parts you look at.
- Heavy work (proxies, tracking, roto brush, lyrics timing, exports) runs as background jobs on the server.
- Built with React + TypeScript (`frontend/`) and Python, FastAPI and FFmpeg (`backend/`).

## Quick start

```bash
docker run -d --name yabbe --restart unless-stopped \
  -p 8000:8000 -v yabbe-data:/data \
  ghcr.io/natyavidhan/yabbe:latest
```

Open **http://localhost:8000**, or build from this checkout with `docker compose up -d --build`.
Projects, media and exports are kept in the `yabbe-data` volume. There is no login, so only expose
YABBE on networks you trust.

Without Docker you need Python 3.10+ with [uv](https://docs.astral.sh/uv/), Node 20+ and FFmpeg:
see [running without Docker](docs/README.md#requirements-without-docker).

## Edit with AI

[YABBE MCP](https://github.com/natyavidhan/yabbe-mcp) gives AI agents (Claude, Codex, Cursor, Gemini CLI, ...)
every feature of the editor: give one your footage and a brief and it builds the edit. Keep the project
open to watch it happen live. For Claude Code:

```sh
claude mcp add yabbe -e YABBE_URL=http://localhost:8000 -- uvx --from git+https://github.com/natyavidhan/yabbe-mcp yabbe-mcp
```

## Documentation

- **[Features](docs/FEATURES.md)**: everything the editor can do, in detail
- **[Documentation](docs/README.md)**: Docker options, running without Docker, development, configuration
  and the third-party models (the lyrics timing model is non-commercial only)

<sub>Screenshots: footage from [Mixkit](https://mixkit.co); music and lyrics: "Crazy Glue" by
[Josh Woodward](https://www.joshwoodward.com/song/CrazyGlue), CC BY 4.0.</sub>
