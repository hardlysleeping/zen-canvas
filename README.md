# Zen Canvas

A fork of [Zen Browser](https://github.com/zen-browser/desktop) that adds an opt-in **spatial
tab canvas**: your open tabs are live pages laid out on an infinite plane, and the sidebar
still works exactly as it does in Zen.

## What Canvas mode is

- **Opt in per window** — *View → Canvas mode* enters it; normal browsing or the same command
  leaves it, without reloading a page.
- **Your real tabs, placed in space** — each tab is its own visible frame, a new tab opens to
  the right of the focused one (then cascades), and clicking a frame selects that tab through
  Zen's own tab manager.
- **Pan and zoom on the background** — the wheel zooms, dragging empty space pans, and *Center
  tab* returns to reading scale. A selection recenters the camera only when the page is less
  than 60% visible.
- **Opener branches and folders** — the tab map shows an opener's children in the next column,
  a folder is one entry with its count, and *Enter* / the path navigate in and out without
  touching Zen's sidebar folders.
- **Native selection owns focus** — the sidebar keeps selecting real tabs, Essentials stay
  native, and Canvas only decides where tabs appear and which part of the workspace is visible.

All the behaviour lives in `src/zen/canvas/`, with three small hooks in the preloaded scripts,
the jar and the assets document. Zen's tab, folder, session and split managers are not forked;
the adapter (`zenAdapter.mjs`) takes changed APIs.

## Status

Source only, work in progress. The canvas code is on the local `canvas` branch (not yet built
into a browser and not yet uploaded to this repository) and no browser build has been verified.
The default branch carries Zen's upstream tree. Design and decisions: `docs/zen-canvas.md`,
build environment and guards: `BUILD_NOTES.md`.

## Checks

```sh
npm run test:canvas                       # Node: place/zoom/focus map model
python3 -B -m unittest discover -s tests  # build guards
```

## Upstream

Zen Browser — [zen-browser.app](https://zen-browser.app) ·
[desktop repository](https://github.com/zen-browser/desktop) · `upstream` remote fetches from it.
