# Changelog

## 0.1.1 (2026-12-30)

- GIFs play: the loader walks every frame of a GIF on a worker, the grid tiles and the full-window viewer replace one texture per GIF as its delays come due, and the still first-frame copy covers the time before the sequence arrives.
- Video plays inside Bond: selecting a video opens bvid's player in a child X11 window over the viewer, Space pauses, Escape stops it, and bvid's own window opens only when the embed cannot start.
- `pkg/image` is vendored with one patch that exposes a GIF frame's delay; `scripts/vendor` applies both patch folders.

## Blood 0.0.26

Updated the toolchain, package graph and UI integration. Use scripts/cc for native dependencies. The remaining UI patches now require exact context.
