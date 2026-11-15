<img src="images/logo.svg" width="56" alt="YABBE logo">

# YABBE features

[← README](../README.md) · [Documentation](README.md)

## At a glance

- **Timeline**: video and audio tracks, trimming, snapping, markers, undo, nested sequences
- **Animation**: keyframes, a graph editor with easing presets, motion paths
- **74 transitions**, text, shapes, blend modes, speed changes, freeze frames
- **Roto brush, motion tracking, stabilizing and chroma key**, no GPU needed
- **Synced lyrics**: found online, every word timed to the song, 12 styles
- **Music search, MP4 export** and portable `.yabbe` projects
- **Works on phones**, and AI agents can edit for you with [YABBE MCP](https://github.com/natyavidhan/yabbe-mcp)

## Everything in detail

* **Dashboard** — create / rename / duplicate / delete projects; export a
  project as a portable `.yabbe` file (project + original media) and import it
  on any YABBE server.
* **Media** — drag-and-drop upload of video, audio and photos. The server
  probes each file and builds a fast-seeking proxy, a filmstrip and a waveform.
  **Music search:** in the media panel's *Audio* tab, search YouTube and add a
  result's audio to the project as an MP3 (the best audio stream, converted to
  LAME V0) — the server searches and downloads with
  [yt-dlp](https://github.com/yt-dlp/yt-dlp). Downloads show progress and can
  be cancelled. Only use music you have the rights to.
  **Lyrics:** turn on *Lyrics* in a song clip's Audio settings (off by default;
  nothing is downloaded or computed until you do). The lyrics are found on
  [LRCLIB](https://lrclib.net) from the song's title / artist (YouTube
  metadata, file tags or the file name) — or pick another match, or paste your
  own (plain or LRC) — then every word is timed to the recording: a
  multilingual forced aligner (Meta's MMS, 1130 languages, any script via
  uroman) listens to the song once and places each line's words inside that
  line's window, after measuring how far the LRC is shifted against this
  recording. Optionally the vocals are isolated first (slower; better on busy
  mixes). The words appear on a *lyrics clip* linked to the song, styled any
  way you like: 12 presets (Karaoke, Highlight, Typewriter, Pop, Bounce, One
  word, Scroll, Next line, Verse, Neon, Boxed, Subtitle) as starting points,
  then layout (one line, line + next ones, scrolling list, a few words, whole
  verse), how the sung word changes (fill, highlight, appear, fade, pop,
  bounce, glow), how lines come and go (fade, slides, drop, zoom, blur),
  font, case, spacing, colours with opacity (sung / not yet / already sung /
  current word), outline, shadow, softness, boxes (per line, per word, or
  just the sung word), placement and width, plus a timing shift, early show
  and hold. Edit any line and its words are re-timed in seconds; nudge lines
  earlier / later. Rendered by libass, so the transform, blend modes and
  everything else apply to the lyrics like any clip.
* **Sequences** — a project can hold several timelines, each with its own
  resolution, frame rate and background. One is the *main* sequence (shown on
  the dashboard, exported by default). Manage them in the **Sequences** tab of
  the left panel (new, rename, duplicate, settings, set as main, delete),
  switch with the tabs above the timeline, and pick any sequence in the export
  dialog. Undo covers every sequence. Projects from before sequences open with
  their timeline as the main sequence.
  **Nesting:** drag a sequence from the panel onto a timeline (or use *Add to
  timeline*) to use it like a clip — trim, speed, transform, crop, keyframes,
  transitions and volume all work. Double-click it to open and edit it; a
  breadcrumb leads back. Like After Effects precomps, a nested sequence's
  background is transparent, so only its content covers what's underneath.
  A sequence can never end up inside itself.
  **Pre-rendering:** a nested sequence is normally rendered live for the part
  the parent needs. Pre-render it (sequence menu → *Pre-render* draft 480p /
  720p / full quality) and parents play from that file while nothing inside
  it has changed. Drafts of nested sequences are made automatically a few
  seconds after you stop editing (toggle in the **Renders** panel, top bar),
  and exports make full-quality pre-renders of nested sequences first, deepest
  first. Badges on sequences and nested clips show fresh / out of date /
  rendering; the Renders panel shows progress, cancels, and frees disk space.
  **Pre-compose:** select clips → right-click → *Nest into a sequence* (or the
  toolbar button) moves them into a new sequence, keeping their layering and
  timing, and puts it in their place. *Un-nest* does the reverse for a nested
  clip whose own transform, speed, volume and keyframes are untouched (trims
  are fine — only the part shown comes back). Sequences show a thumbnail in
  the panel and on nested clips.
* **Timeline** — multiple video (layer) and audio tracks; move clips between
  tracks, trim either edge, split, duplicate, snapping, zoom, mute / hide /
  lock tracks, undo / redo.
* **Graph editor** — press <kbd>G</kbd> (or the curve button in the timeline
  toolbar) to open a curve editor beside the timeline; on phones it takes over
  the timeline area. Drag keys and Bézier handles (Alt breaks a handle pair),
  box-select, double-click a curve to add a key, snap to frames / playhead /
  markers, copy-paste keys, stretch timing, and pick handle modes (auto,
  auto-clamped, aligned, free). Presets: Easy Ease (<kbd>F9</kbd>, In
  <kbd>Shift+F9</kbd>, Out <kbd>Ctrl+Shift+F9</kbd>), Sine / Quad / Cubic /
  Quart / Quint / Expo / Circ, Back, Elastic and Bounce (with parameters), and
  your own saved curves. Each animated property has a toggle in the inspector
  to show or hide it in the graph.
* **Motion path** — when a selected clip's position is animated, the preview
  draws its path with a dot per frame (spacing shows speed). Drag a key's dot
  to move that position key (Shift locks the direction), click the path to
  jump to that moment, double-click it to add a position key. Toggle it with
  the route button next to the play controls.
* **Transitions** — 74 transitions in CapCut's categories: Basic (mix,
  dissolve, black/white/monochrome fades), Camera (pull in/out, zoom in, spin,
  swing, shake, swipes), Slide (slide/cover/reveal ×4, squeeze), Wipe (wipes,
  soft wipes, corner and diagonal wipes, clock), Mask (circle, rectangle,
  split open/close, blinds), Blur (blur, motion blur, zoom blur), Glitch
  (glitch, RGB split, mosaic), Light (flash, flash zoom) and Distortion (morph,
  wind). Hover a cut between two touching clips and press **+**; pick from
  animated previews, set the duration, apply to all cuts. Transitions are
  centred on the cut and use footage beyond the clip edges when it exists
  (otherwise the edge frame is held), so the timeline doesn't shift. The two
  clips' sound crossfades over the transition (equal power; can be switched
  off per transition). Previews use two sample scenes, are pre-rendered in the
  background when the server starts, and play when you hover a transition in
  the panel or on the timeline.
* **Speed** — 0.25×–4× with a hold-to-repeat stepper and presets; the clip
  resizes on the timeline as you change it, or type a length in **Fit to**
  and the speed is chosen so the same footage plays in exactly that time.
* **Properties & Effects** — the right panel has two tabs. **Properties** shows what every clip has built in (like Premiere's fixed effects): timing, markers, transform (position, scale, rotation, opacity, flip) with blend mode for anything visual, audio (volume, fades, mute) for anything with sound, plus a text or shape's own settings. Everything else is an **effect** in the **Effects** tab — Crop, Speed, Chroma key, Roto brush, Motion tracking, Stabilize — that you drag onto a clip on the timeline (or add to the selected clips). Each effect says which clips it works on (e.g. chroma key: video / photo / nested; speed: video / audio / nested). An added effect appears in that clip's Properties with an **fx** on / off switch (settings are kept while off) and a remove button; clips show an *fx* badge. Projects from before keep their settings — the effects they use are detected.
* **Roto brush** — cut a person or any object out of a video clip, like After Effects' Roto Brush: drag a box around it (or click it; Alt-click to exclude parts) on one frame, press Done, and it's followed through the clip in the background. Fix any frame where it slips and it re-tracks with that frame as an anchor. Keep or remove the object, refine edges (hair, fur), shrink / grow, feather, matte view. Runs Meta's EdgeTAM on the CPU with ONNX Runtime (~1.3 s per frame on a dual-core i3), chosen after benchmarking the SAM 2 family on CPU-only hardware.
* **Motion tracking** — on video clips, like After Effects' Tracker panel: *Position* (one point), *Position, rotation & scale*, *Corner pin* (a flat surface in perspective — screen / sign replacement) and *Stabilize* (smooth the camera move or lock it, optional rotation / scale, auto zoom to hide edges). Place the region on the preview and press Track; then make any clip follow it or pin a clip onto the surface. Tracking runs in the background on the server (fast: preview size; precise: the original up to 1080p), is sub-pixel on ground-truth tests, and results are cached per tracker settings — changing what follows, smoothness etc. never re-tracks, editing a region re-tracks automatically.
* **Chroma key** — per clip, toggleable: pick the screen colour with the eyedropper, check the matte, adjust clip black / white, spill removal, shrink and feather. A colour-difference keyer with unmixing (the approach of Keylight / Nuke's IBK), chosen after comparing options on a CPU-only machine: about half the edge error of FFmpeg's `chromakey` on a ground-truth test, and faster. AI keyers (CorridorKey) need a large GPU.
* **Freeze frame** — press `F` (or the snowflake in the timeline toolbar / clip menu): the video clip under the playhead is split there and a 2 s still of that frame is put between the halves; the rest of the clip and later clips on that track move right (linked audio is split and moved too). The still is saved as an ordinary photo (full quality, not listed in the media bin), so it behaves exactly like an image added from the media tab.
* **Shapes** — Shape menu next to Text: rectangle (rounded corners), ellipse, triangle, polygon, star, line, arrow, with fill (or none), outline colour / width, size; width, height, fill, outline colour / width and corner rounding are keyframable (◆), and transform, opacity, blend modes and transitions work as on any clip. Drawn at the size they're shown, so they stay sharp when scaled up.
* **Separate audio** — right-click a video clip → *Separate audio* (or the button in its Audio section) puts its sound on an audio track as its own clip, linked to the video so they move together (Alt+click selects one). *Restore audio* puts it back.
* **Clip properties** — position, scale, rotation, opacity, blend mode (multiply, screen, overlay, soft light, difference and 15 more, matching Photoshop), flip, crop, volume (0–400 %) with fade in / out, text clips with font,
  size, colour, outline and background box.
* **Keyframes** — animate position, scale, rotation, opacity and volume —
  and for text clips also font size, colour, outline colour/width, box colour
  and opacity, padding and line spacing — with linear, ease in/out, ease
  in-out or hold curves. Click ◆ next to a property
  to key it; once animated, any edit at the playhead (inspector or on-canvas
  handles) adds or updates a keyframe. Diamonds on the selected clip jump to
  keys; the bar above the transform fields navigates keys and sets easing.
* **Markers** — press <kbd>M</kbd> to mark a moment on the selected clip. A
  marker is pinned to that frame of footage: moving, trimming, splitting or
  changing the clip's speed carries it along. Name/colour them in the
  inspector, drag their flags, jump with <kbd>[</kbd> / <kbd>]</kbd>; clips and
  the playhead snap to them.
* **Preview** — paused frames are rendered exactly by FFmpeg; playback streams
  a lazily rendered HLS preview, so you only wait for the parts you watch.
  The master volume next to the play controls only changes how loud the
  preview plays in your browser — never the project or exports.
* **Export** — H.264 / AAC MP4 at project or lower resolution with quality
  presets, progress, cancel and download.

The keyboard icon in the editor header lists all shortcuts.
