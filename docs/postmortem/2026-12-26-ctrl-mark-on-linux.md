# A Ctrl that never marked, so a drag carried one file

**Date:** 2026-12-26
**Area:** `app/app.blood` raw tile press, `app/grid.blood` press and drag box
**Reported by:** Kevin: "u cant drag selected files from bond to chrome"

## What the user saw

Marking several photos and dragging one of them out dropped only the pressed file. A drag of a
single selected photo into Chrome already worked, so the report was about the *selection*: Ctrl+click
did not add a file to the marked set, and the next drag carried one path.

## Symptom and impact

- Click a photo, then Ctrl+click a second: the second click selected it and dropped the first, or did
  nothing, rather than marking both.
- Dragging either tile afterwards offered one `text/uri-list` entry instead of two, so Chrome
  received one file.
- Shift+click did mark a range, so the failure looked like "Ctrl does nothing" rather than "drag out
  is broken".

## Root cause

The X11 host reports a pointer Ctrl as `MOD_PRIMARY`, the bit `ui.engine.mac_mods` decodes as
`Mods.cmd` (`x11_pointer_mods` in `pkg/ui/linux/x11_linux.c`, `mac_mods` in
`pkg/ui/window/core.blood`). `app/app.blood`'s raw tile press and `app/grid.blood`'s press helpers
read `mods.ctrl` or `e.mods.ctrl` directly, so on Linux the Ctrl bit never reached them and every
Ctrl+click became a plain `Select`.

`key_press` in the same file already folds this correctly (`ctrl: mods.cmd`), which is why Ctrl+A
marked every file and Ctrl+wheel zoomed while Ctrl+click did not.

## Evidence

A private Xvfb with the real app and a cooperative XDND target:

| Binary | Steps | URIs offered |
|---|---|---|
| before (`/tmp/opencode/bond-current`) | Ctrl+click tile 1, Ctrl+click tile 2, drag tile 1 | `b.jpg` only |
| after | same steps | `b.jpg`, `a.jpg` |

The host layer itself was green throughout: `PASS host drag` (`scripts/check-host drag`) and a real
Chrome page accepted a 312-file `Ctrl+A` drag with `window.__drops.length` growing by 312.
`spike-host --mode buttons` logged `mods=0` for a plain press and `mods=1` for a Ctrl press, so the
raw event carried the right bit; the app was the side dropping it.

## Fix

- `app/grid.blood`: new `ctrl_held(mods)` (`mods.cmd || mods.ctrl`) used by `press_action` and
  `grid_press`'s drag-box `add` flag, matching the fold `key_press` already makes.
- `app/app.blood`: `press_ctrl = ctrl_held(mods)` in the raw tile press.
- Tests first: `presses_mark_by_modifier` gained a `Mods { cmd: true }` case (RED before the fix);
  new `a_ctrl_drag_box_adds_to_the_marks` covers the drag box.

## Verification

- `PASS app/grid.blood 17 tests` (16 before, one added), `PASS app/app.blood 12 tests`,
  `blood check core native app` 0.
- Cooperative target: two URIs from the Ctrl+mark drag (table above).
- Real Chrome on a private Xvfb: a plain click plus a Ctrl+click on a second tile, then a drag from
  the second tile, delivered both files.

## Not a bug

The first plain click still selects, and `mark_picked` then adds that selected file when the next
Ctrl+click marks another, so a plain click followed by Ctrl+click marks both. That is Fondly's
`pick_state` behaviour, not the missing Ctrl.

## Follow-ups

- `press_action` and `grid_press` fold the same bit; a later card could move `ctrl_held` into
  `bondcore` if the list view grows its own Ctrl paths.
- Ctrl+drag box extending marks was fixed with the same helper but has no real-window test.
