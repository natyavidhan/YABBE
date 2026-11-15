<p align="center">
  <img src="docs/images/banner.png" alt="YABBE, Yet Another Browser Based Editor: a self-hosted video editor in your browser, rendered on your server by FFmpeg">
</p>

A self-hosted, no-login video editor that runs in your browser. The browser is only the UI: **all**
decoding, compositing, previewing and exporting happens on the server with FFmpeg.

![The YABBE editor: media bin, preview with a title and synced lyrics, text properties, and a timeline with lyrics, text, a shape, video clips with transitions and markers, and the song](docs/images/editor.jpg)

**[See everything YABBE can do →](docs/FEATURES.md)**

<p align="center">
  <img src="docs/images/roto-brush.jpg" width="49%" alt="Roto brush: the dancer is cut out, so the word MOVE sits behind her">
  <img src="docs/images/phone.jpg" width="49%" alt="YABBE on a phone: the timeline, clip properties and the graph editor">
</p>

## Quick start

```bash
docker run -d --name yabbe --restart unless-stopped \
  -p 8000:8000 -v yabbe-data:/data \
  ghcr.io/natyavidhan/yabbe:latest
```

Open **http://localhost:8000**, or build from this checkout with `docker compose up -d --build`.
There is no login, so only expose YABBE on networks you trust.

## Edit with AI

[YABBE MCP](https://github.com/natyavidhan/yabbe-mcp) gives AI agents every feature of the editor.
Keep the project open to watch them edit. For Claude Code:

```sh
claude mcp add yabbe -e YABBE_URL=http://localhost:8000 -- uvx --from git+https://github.com/natyavidhan/yabbe-mcp yabbe-mcp
```

## Documentation

- **[Features](docs/FEATURES.md)**: everything the editor can do, in detail
- **[Documentation](docs/README.md)**: Docker options, running without Docker, development, configuration
  and the third-party models (the lyrics timing model is non-commercial only)

<sub>Screenshots: footage from [Mixkit](https://mixkit.co); music and lyrics: "Crazy Glue" by
[Josh Woodward](https://www.joshwoodward.com/song/CrazyGlue), CC BY 4.0.</sub>
