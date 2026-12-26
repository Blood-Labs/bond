# PNG copies and a drag that starts inside Bond

Status: done (2026-12-26). Two defects seen on `/tmp/web-handoff-blood-ranking-VIS-InoAQP`:

1. Every PNG tile showed only its `PNG` label. `bondnative.build_copies` decoded JPEG and HEIC only,
   so a PNG never got a `.bm`/`.bl` copy and the pool had no picture to draw. Fondly showed them.
2. Dragging a selection into a browser did nothing.

## PNG decode

- `native/shim.c`: `bond_png_info` / `bond_png_rgba` through libpng 1.6's simplified API.
  `png_image.format` is set **after** `png_image_begin_read`: that call fills in the source's own
  format, and a 16-bit source then writes 2 bytes per channel into the caller's 4-byte buffer.
- `native/shim.blood`: `png_info` / `png_rgba` wrappers on `BondSys`.
- `native/build.blood`: try JPEG, then PNG, then HEIC. Same single decode, halve chain, BC7 path.
- `native/package.blood`: link `png`. `scripts/cc` already finds the system `libpng.so`.
- Tests: `shim_tests.blood` `png_info_reads_the_size`, `png_rgba_is_a_full_picture`,
  `png_rgba_reads_a_16_bit_picture_at_8_bit`; `build_tests.blood` `builds_from_a_png`.

## Drag out

- `patches/ui/dragout.patch` hosts the whole source:
  - `x11_drag_files` keeps the XdndSelection for the gesture, follows the pointer, sends
    `XdndLeave` to the old target and `XdndEnter`/`XdndPosition` to the new one, and drops where
    the button comes up.
  - The target descent uses `xcb_translate_coordinates`, because a pressed button leaves an
    implicit pointer grab and `xcb_query_pointer` then answers the grab window.
  - `XdndEnter` data[1] is `version << 24 | flags`; a bare `5` is version 0 to a target.
  - It offers `text/uri-list` and `text/plain` through `XdndTypeList`, with an `XdndActionList`.
  - Positions and the drop use `CurrentTime`; the selection owner takes a real server timestamp.
- The grid cannot use `View.on_drag` on a tile: beside `View.on_input` it never starts a drag, and a
  drag node swallows plain clicks. `app.blood` therefore reads clicks and drags from the raw host
  pointer stream: `Action.DragOut` at 4 pt of travel, else `Select`/`MarkTo`/`ToggleMark`, with a
  second nearby press opening the tile. `app/grid.blood` adds `tile_at` to map a window point to its
  tile, and the tile's input handler only takes the press so the drag box does not start under it.
- `scripts/host/drag.sh`: a second scenario presses inside the app window, moves onto the target
  with the button held, releases, and expects the same URI list.

## Text and HTML previews

- `native/shim.c` `bond_text_rgba` renders a text file's first lines into a 512x512 RGBA picture
  with FreeType (`DejaVuSansMono.ttf`), refusing binary-looking bytes. `html` 1 drops markup
  between `<` and `>`.
- `native/build.blood` `build_text` feeds that picture through the same chain and BC7 writer; the
  copy header stamps the source's own date and size, and no sharp copy is made.
- `core/fsmodel.blood` `is_text_name` gates the extensions; `app.blood` builds `Kind.Other` entries
  with a text extension, and `app/loader.blood` routes them to `build_text`.
- `scripts/cc` adds `/usr/include/freetype2`; `native/package.blood` links `freetype`.

## Verification

- `PASS native/shim.blood 11 tests`, `PASS native/build.blood 15 tests`, `PASS app/grid.blood 15 tests`
  (including `tile_at_maps_a_window_point_to_its_tile`); full suite 423 passed.
- `scripts/check-host drag` passes the cooperative target and the held real gesture.
- A real window on a private Xvfb over the `/tmp` folder showed every PNG as its picture.
- A real Chrome page received `DROP:06-bssh-captures.png`, then `DROP:09-bond-captures.png` from two
  grid drags.

## Risks

- libpng is a new link dependency; its headers and `libpng.so` ship with the system dev package here.
- WebP/GIF/BMP still have no decoder (Fondly's `rune` handled them). Recorded as a known gap.
- A target may still refuse a drop with `XdndFinished` 0; the source then reports `took=false`.
