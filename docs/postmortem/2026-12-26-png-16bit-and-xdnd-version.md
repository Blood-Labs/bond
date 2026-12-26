# A 16-bit PNG crash and a version-0 XDND drag

**Date:** 2026-12-26
**Area:** `native/shim.c` PNG decode, `patches/ui/dragout.patch`, `app/app.blood` + `app/grid.blood`

## What the user saw

1. The `/tmp/web-handoff-blood-ranking-VIS-InoAQP` folder showed `PNG` labels instead of pictures in
   Bond, while Fondly showed the images.
2. Dragging a selection into a browser did nothing.

## PNG: no decoder, then a crash

`bondnative.build_copies` decoded JPEG and HEIC only, so a PNG never got a `.bm`/`.bl` copy. Adding
libpng 1.6's simplified reader introduced a crash on the folder's 16-bit RGBA screenshots:
`png_image_begin_read` sets `image.format` to the source's own format (16-bit linear for these
files), so `png_image_finish_read` wrote 8 bytes per pixel into the 4-byte-per-pixel buffer and
overran it inside `png_read_row`. The format must be set **after** `begin_read`. The regression test
now decodes a generated `rgba64be` PNG into an exactly `w*h*4` buffer.

Evidence: `PASS native/shim.blood 11 tests`, `PASS native/build.blood 15 tests`.

## Drag: three separate faults

1. `x11_drag_files` looked for a target only at the instant the gesture crossed 4 pt — still inside
   Bond's own window, where nothing accepts a drop — and returned false. It now follows the pointer
   and drops where the button comes up.
2. A pressed button leaves an implicit pointer grab, so `xcb_query_pointer`'s descent answers the
   grab window. The target descent now uses `xcb_translate_coordinates`.
3. `XdndEnter`'s data[1] must be `version << 24 | flags`. The source sent a bare `5`, which every
   target reads as version 0; Chrome answered accept 0 and finished 0.
4. The app's tile could not use `View.on_drag`: beside `View.on_input` it never starts, and a drag
   node swallows plain clicks. The grid now reads clicks and drags from the raw host pointer stream;
   `tile_at` maps a window point to its tile, and the tile's input handler only takes the event so
   the drag box does not start under it.

Evidence, all on a private Xvfb: `PASS host drag` (both a cooperative target and a real held drag),
and a real Chrome page showed `DROP:06-bssh-captures.png` and then `DROP:09-bond-captures.png` after
two drags from the grid.

## Text and HTML previews

`Kind.Other` files with a text extension (`is_text_name`) now get a 512x512 text preview: FreeType
draws the first lines of the file into RGBA with `DejaVuSansMono.ttf`, HTML drops its markup, and
`build_text` writes the medium BC7 chain stamped with the source's date and size. Binary-looking
bytes are refused. Evidence: `PASS native/shim.blood 13 tests`, `PASS native/build.blood 17`,
`PASS app/loader.blood 22`, `PASS core/fsmodel.blood 22`; a real window showed the `.md` and
`.html` tiles as text previews.

## Follow-ups

- WebP, GIF and BMP still have no decoder. Fondly's `rune` handled them; Bond shows their labels.
- The text preview hardcodes two monospace font paths; a machine without either shows no text
  preview and keeps the type label.
- The `scripts/vendor` bvid default pointed at `~/coding/bvid`; this machine keeps it in
  `~/coding/blood/bvid`.
