# Animated GIFs in the grid and the viewer, and bvid playing video inside Bond

Status: done (2026-12-30). Branch `0.0.26`, based on the unmerged Blood 0.0.26 upgrade.
Toolchain 0.0.26. Commits: `c5595f7` (first frame and the package), `90b26b8` (animation),
the video commit that follows this plan update. Not merged into `main` and not pushed: `main`
publishes the 0.0.25 build, and the 0.0.26 branch is Kevin's call.

## Context

Kevin's screenshot shows a grid of GIF tiles where most show a still sheet or the word `GIF`
and one shows `Failed`: Bond never decoded a GIF at all. He asked for three things:

1. GIFs play as tiles in the image grid.
2. A GIF opened in the viewer plays at full window size.
3. bvid's player is embedded in Bond, playing videos inline in the viewer.

## Decisions (Kevin, 2026-12-30)

| Question | Answer |
|---|---|
| Where GIFs animate | Grid tiles and the full-window viewer |
| Base | `.worktrees/0.0.26`, the Blood 0.0.26 upgrade branch |
| Video entry | Selecting a video on the viewer screen opens the embedded player in place; Space pauses; Escape stops it and leaves the viewer; if the embed cannot start, bvid's own window opens instead |
| GIF decoder | Blood's own `pkg/image` GIF reader, vendored like `pkg/ui`, not a new C library |
| Frame upload | One plain RGBA texture per animated GIF, replaced per frame (`Window.replace_image`); BC7 copies stay for still pictures |

## Design

### Why the existing copy pipeline is not extended

A `.bm`/`.bl` copy holds one BC7 level chain per picture and the pool keys one GPU image to one
copy key. An animation needs a sequence of images per key. Loading frames into that page model
would mean a new page class and a new slot identity for every frame. Instead:

- Every GIF still gets a first-frame BC7 copy through `bondnative.build_copies`, so tiles,
  list rows and folder mosaics show a real picture before (or without) animation.
- Animation uploads plain RGBA frames straight to one texture per GIF through
  `ui.Window.upload_image` / `replace_image`, outside the pool.

### Decode

`pkg/image` is vendored into `pkg/image` by `scripts/vendor`, listed in `workspace.blood`, and a
dep of both `bondnative` (first frame) and `app` (animation).

- `bondnative.build_copies` gains a GIF branch after JPEG and PNG: `image.gif_open`, one
  `image.gif_next`, then the canvas `Image`'s pixels feed the same halve/BC7 chain. Header,
  date and size come from the source as every copy does.
- `bond::Loader` gains an animation job. A worker reads one file, walks every frame with
  `image.gif_next`, scales each composed canvas down to the requested long edge with
  `image.resize`, and returns `bondcore.AnimReady`. Caps keep one GIF from eating the machine:
  at most `ANIM_MAX_FRAMES` frames and `ANIM_MAX_BYTES` bytes per sequence. A GIF past the cap
  keeps what fits and stays a still first frame when nothing fits.

### Timing and runtime

`core/anim.blood` holds the pure part, so it is testable without a window or a GPU:

- `frame_at(delays, start_ms, now_ms)` gives the frame showing at a moment, looping.
- `next_at(delays, start_ms, now_ms)` gives when the runtime must look again.
- `edge_for(preferred, canvas_w, canvas_h)` gives the long edge: the canvas itself when smaller,
  otherwise the preferred edge.
- Delay policy: a delay below `ANIM_MIN_DELAY_MS` becomes `ANIM_DEFAULT_DELAY_MS` (browsers do the
  same); a zero delay is only legal under the floor.

`app/anim.blood` holds the runtime: a list of `Run`s keyed by copy key, each with its frames,
delays, current texture, and due time. One `advance` per frame uploads at most
`ANIM_UPLOAD_PER_TICK` due frames across all runs (`upload_image` on the first frame,
`replace_image` after) and reports whether anything changed. Runs that stop being wanted are
released after `ANIM_KEEP_MS` so a scrolled-away grid does not hold textures.

Which GIFs animate:
- Grid: GIF tiles in `State.visible` only, at `ANIM_GRID_EDGE` (256 px), at most
  `ANIM_GRID_MAX` runs at once, most recently visible first.
- Viewer: the selected GIF, at the viewer's own pixel edge (`viewer_px`), capped by
  `ANIM_VIEW_EDGE` (2048 px).

The worker asks are deduplicated by `(key, edge)` and remembered by the app, as folder mosaics
are: `Loader.anim(src, key, edge)`, `Loader.anims()`.

### Draw

`app_view`, `grid_view`, `list_view` and `viewer_view` take `anims: Anims` beside the pool. A
tile or viewer picture draws the animated texture when the run has one, else the pool copy, else
the label. The size comes from the run (canvas aspect), so fitting never waits.

### Video

`app/video.blood` wraps bvid's vendored player, using `bondnative`'s X11 calls and the
`x11-id` patch already in `patches/ui`:

- On the viewer screen, when the selected entry is `Kind.Video`, `Video.open` makes
  `bvnative.Screen.child` under Bond's own X11 id, covering the window above the 44 pt controls
  bar, and starts `bvnative.Player.open` paused=false. The midpoint picture stays drawn until
  mpv reports a real frame (`Loaded` + `vo-configured`), as `spike_video` already proves.
- Each frame pumps mpv events and moves the child window when the window size changed.
- Space toggles pause, Escape stops the player and applies Bond's own Back action, so the user
  does not press Escape twice.
- The first failure of `Screen.open`, `Player.open` or the child window falls back to
  `bvid PATH` (else `xdg-open PATH`), and the viewer keeps the midpoint picture.
- One player at a time. Leaving the viewer, selecting another entry, or closing the window
  stops it and closes the child.
- Full screen, volume, seeking and the rest of bvid's terminal controls stay out of this card:
  the bar shows position, length, pause state and the filename only.

## Cards

Each card edits only its named files and their `_tests.blood` siblings, writes tests first (RED),
then the least code that passes, and reports the `scripts/check` PASS line.

| Card | Files | Done-check |
|---|---|---|
| **`gif-vendor`** | `scripts/vendor`, `workspace.blood`, `native/package.blood`, `app/package.blood`, `native/build.blood`, `native/build_tests.blood` | `PASS native/build.blood 16` |
| **`anim-core`** | `core/anim.blood`, `core/anim_tests.blood` | `PASS core/anim.blood 8` |
| **`anim-loader`** | `app/loader.blood`, `app/loader_tests.blood` | `PASS app/loader.blood 20` |
| **`anim-runtime`** | `app/anim.blood`, `app/anim_tests.blood` | `PASS app/anim.blood 8` |
| **`video-inline`** | `app/video.blood`, `app/video_tests.blood` | `PASS app/video.blood 6` |
| **`anim-draw`** (orchestrator) | `app/app.blood`, `app/grid.blood`, `app/list.blood`, `app/viewer.blood` and their tests | `blood check` + the full suite |
| **`docs`** (orchestrator) | `README.md`, `CHANGELOG.md`, `plans/gif-and-video.md` | the landing copy names the two features |

### Signatures

`core/anim.blood`:

```blood
pub const ANIM_GRID_EDGE: u32 = 256u32
pub const ANIM_VIEW_EDGE: u32 = 2048u32
pub const ANIM_MIN_DELAY_MS: u32 = 20u32
pub const ANIM_DEFAULT_DELAY_MS: u32 = 100u32
pub const ANIM_MAX_FRAMES: u64 = 512u64
pub const ANIM_MAX_BYTES: u64 = 256u64 * 1024u64 * 1024u64

pub struct AnimReady { pub key: str, pub edge: u32, pub w: u32, pub h: u32, pub delays: Vec<u32>, pub frames: Vec<Vec<u8>> }
pub fn delay_ms(raw: u32) -> u32
pub fn frame_at(delays: [u32], start_ms: u64, now_ms: u64) -> u64
pub fn next_at(delays: [u32], start_ms: u64, now_ms: u64) -> u64
pub fn edge_for(preferred: u32, canvas_w: u32, canvas_h: u32) -> u32
```

`app/loader.blood` adds:

```blood
pub fn Loader.anim(mut l: Loader, key: str, src: str, edge: u32)
pub fn Loader.anims(mut l: Loader) -> Vec<bondcore.AnimReady>
```

`app/anim.blood`:

```blood
pub struct Anims { ... }
pub fn Anims.new() -> Anims
pub fn Anims.offer(mut a: Anims, ready: bondcore.AnimReady) -> bool
pub fn Anims.advance(mut a: Anims, mut sh: ui.Window, now_ms: u64) -> bool
pub fn Anims.keep(mut a: Anims, keys: [str], now_ms: u64)
pub fn Anims.image(a: Anims, key: str) -> Option<ui.ImageId>
pub fn Anims.size(a: Anims, key: str) -> Option<(u32, u32)>
```

`app/video.blood`:

```blood
pub struct VideoInfo { pub active: bool, pub paused: bool, pub pos_ms: u64, pub dur_ms: u64, pub name: str }
pub fn video_rect(win: (f32, f32), scale: f32) -> (i32, i32, u32, u32)
pub fn bar_h() -> f32
pub struct Video { ... }
pub fn Video.new() -> Video
pub fn Video.sync(mut v: Video, state: bondcore.State, mut sh: ui.Window) -> bool
pub fn Video.pump(mut v: Video) -> bool
pub fn Video.key(mut v: Video, key: bondcore.KeyPress) -> bool
pub fn Video.close(mut v: Video)
pub fn Video.info(v: Video) -> VideoInfo
```

## Risks

- GPU memory is this machine's tightest resource (bvid's postmortem names Vulkan out-of-memory).
  The animation cap keeps at most `ANIM_GRID_MAX` extra RGBA textures, and the embed adds bvid's
  measured 1.45-1.98 GiB while a video plays. A failed allocation must fall back, never crash.
- bvid's exit bug (DC3) is still open. The embed never enters full screen, which is where the
  recorded quits happened, and every path has a `Player.close` in `defer`.
- GIF frames are decoded on loader workers only, so a slow 4K GIF never stalls the window.

## Verification (measured 2026-12-30)

- `PASS native/build.blood 18 tests`, `PASS core/anim.blood 9`, `PASS app/loader.blood 25`,
  `PASS app/anim.blood 8`, `PASS app/video.blood 6`, `PASS app/app.blood 13`, `PASS app/grid.blood 17`,
  `PASS core/fsmodel.blood 23`; `blood check core native app` clean; combined run of the touched
  suites: 120 passed, 0 failed.
- `scripts/check-host` passes buttons, scale and drag with the new image patch folder.
- Xvfb with i3 over a folder of two generated GIFs: two root screenshots 0.5 s apart differ by
  9,952 pixels in the grid, Enter changes 960,000 pixels (the viewer opened), and the viewer's
  own pair differs by 13,301 pixels (the animation runs at full size).
- Xvfb with i3 on a generated 12 s clip: `BOND_VIDEO_TRACE` shows `open`, `pause=yes`, `pause=no`
  and `stop` from Space, Space and Escape; `xwininfo -tree` shows Bond's child window with mpv's
  own `("mpvk" "mpv")` inside it, then none after Escape.
- Screenshot pixel motion *inside* mpv's window could not be captured here: ImageMagick cannot
  read the Vulkan window's image on this X server ("Resource temporarily unavailable"). The
  manual check left for Kevin: open a real clip on the real screen and watch it move.

## Remaining work

- Install and screenshot: the README landing image and the Discord capture are not made yet.
- bvid's exit bug (DC3) still applies to playback outside the tested path; the embed does not
  request full screen.
