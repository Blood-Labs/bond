# bond

**A native photo viewer for Linux, written in [Blood](https://github.com/anomalyco/blood): every
picture is a BC7 copy the GPU reads directly, so a zoom swaps a mip instead of decoding a file.**

[Design and cards](plans/bond.md) · [Checked claims](.harness/bond/checks.md) · [Safety](#safety) ·
[MIT license](LICENSE)

![The bond BC7 spike window: 600 tiles, each a BC7 copy with its whole mip chain](assets/spike-bc7.png)

*The BC7 spike on a private Xvfb display, software Vulkan, showing 600 tiles of a generated
colour-stripe fixture — one BC7 copy and mip chain per tile. No real photo is involved.*

Every photo you keep is a piece of a life parked on a disk you will open twice at most: once to save
it, once to look. bond is the version that stops making you wait for the look: no blank tile while
the machine thinks, because the copy on disk is already what the GPU wants.

It is the Blood port of Fondly's Rust viewer, keeps Fondly's tests as the behaviour spec, and keeps
Fondly's rule that a photo folder is read, never rewritten. The name is the relation: Blood is the
language, the bond is what you have with the files.

> **Status: the window opens; the join is nearly done.** All 22 worker cards are merged and each
> passes its `scripts/check` (410 tests at the last recorded full run on `main`). The three spikes are
> decided: `bc7-spike` go, `glide-spike` fallback (tiles snap; fades and scaling stay), `video-spike`
> pass (mpv inside bond's window for 30 s, no blank sample). Left for the join: window size and input,
> the full-size viewer, in-window video, the scenes, the bench, then packaging.

## What already works

Each capability below is a merged card with its ported Rust tests, not a mock-up, and the app now
wires them into a window.

| Capability | Behaviour |
|---|---|
| The window | Opens, lists a folder, runs the key and action loop, and draws the grid top bar (crumbs, count, Folders/New/Layout, the four sorts, a zoom slider), its tiles and its drag box. |
| Listing and sorting | `fs-list` lists real folders, bookmarks and mounted drives; `sorting` orders them by name, date, size or kind. |
| Navigation and marks | `state-nav` and `keys` handle movement, history, typing and full screen; `marquee` and `state-marks` select and mark ranges. |
| Zoom without decoding | `tiers` picks the smallest copy that covers the pixels on screen and `pool` keeps those pages on the GPU, so a zoom swaps a mip. |
| On-disk pages | `copy-format` fixes a 64-byte header, levels smallest first, each `ceil(w/4) * ceil(h/4) * 16` bytes; `sharp-cap` keeps sharp copies under `sharp_cap_gb`, evicting oldest first. |
| Trash flow | `pick-state` and `view-pickbar` give the confirmation and bar; the full-size viewer is still a join card. |
| Folder and video tiles | `folder-mosaic` fills each folder tile with a live mosaic of its own photos and clips, and `video-thumbs` builds a video tile from the clip's midpoint frame through the same decode-halve-BC7 chain. |

## Tech stack

| Layer | Evidence in this repo | Why |
|---|---|---|
| [Blood](https://github.com/anomalyco/blood) 0.0.25 | `workspace.blood` pins the toolchain; `scripts/vendor` copies the packages into the ignored `pkg/` | A native compiled language whose functions declare file and process effects, so the compiler shows which code can touch your disk. |
| Fondly's Rust source | `core/types.blood` ports `src/types.rs`; every card ports the named Rust tests first | The tested behaviour spec this port inherits, so the rewrite keeps the edge cases instead of inventing a new viewer. |
| Blood `ui` package | Vendored by `scripts/vendor`; `patches/ui/` holds one patch per host change | Retained window toolkit over wgpu/Vulkan, with no second runtime to install; pre-alpha, so the pin and the patches stay small and separate. |
| BC7 copies on disk | `native/shim.c` encodes with vendored [bc7enc16](native/third_party/bc7enc16); BC7 page layers live in `patches/ui/bc7.patch` | The GPU reads BC7 directly: one upload serves every zoom step, at a quarter of the memory of plain pixels. |
| C image runs | `native/package.blood` and `scripts/cc` link `libturbojpeg`, `libheif`, `libmpv` and `X11` | libturbojpeg and libheif beat a video decoder on pictures, mpv owns video, X11 owns the child window. |
| Test-first worker cards | `scripts/card`, `scripts/check`, `scripts/merge-card`, [prompts/bond-card.md](prompts/bond-card.md) | Each card ports named Rust tests, sees them fail, then writes the least code that passes. |

## The BC7 spike, in numbers

`scripts/spike-bc7` builds one binary, runs it headless for timing and live for the screenshot, and
prints one gate line. Nine runs on 2026-12-25 (GTX 1070, 60 Hz, Vulkan), the last five through
`scripts/spike-bc7-runs`:

| What | Measured | Budget |
|---|---|---|
| BC7 encode, bc7enc16, one thread, 2.8 MP pictures | 25.8–37.5 MP/s | ≥ 8 MP/s |
| 600 tiles, 600 distinct copies, tile size sweeping 96 → 1024 pt | p99 3.50–7.83 ms, max 4.92–25.2 ms | p99 ≤ 16.7 ms, max ≤ 33 ms |
| Edge bleeding between neighbouring tiles | 6 px of pure background, no blended pixel | none |

One three-run batch on a box with the desktop GPU in use reached p99 10.30 ms and max 21.25 ms, still
inside the gate: the tail moves with what else is drawing, not with the tile work. Quote a sample
range from `scripts/spike-bc7-runs`, never a single run. Also recorded in
[.harness/bond/checks.md](.harness/bond/checks.md): mpv in a child window for 30 s with no blank
sample, 4 keys reaching the app, the controls bar hiding 2 s into full screen, GPU 6.3 → 6.8 → 6.3 GiB,
right and middle buttons reaching the app, `Xft.dpi` 135 reading as 1.40625, and an XDND target
accepting bond's drag out. Screenshots come from `scripts/readme-capture`, which opens the spike window
on a private Xvfb with software Vulkan, so no desktop window or private data can appear in the shot.

## Build, check and run

Blood 0.0.25 lives in `~/.blood/bin` and is not on `PATH`. Clone the pinned packages once, then copy
them and type-check the workspace:

```sh
git clone --depth 1 -b v0.0.22 https://github.com/anomalyco/blood.git .ref/blood
scripts/vendor
PATH="$HOME/.blood/bin:$PATH" BLOOD_CC="$PWD/scripts/cc" blood check core native app
```

`scripts/vendor` takes no options and is safe to rerun: it copies the pinned Blood packages, bvid's
player at its pinned commit, and applies every `patches/ui/*.patch`. `scripts/check FILE MIN` runs
`blood check`, lints the file, runs its sibling `_tests.blood`, prints exactly `PASS FILE N tests`,
and exits 0 only when N ≥ MIN:

```sh
scripts/check core/types.blood 1
scripts/build
bond /path/to/photos
```

`scripts/build` runs `scripts/vendor` and `blood build bond.main`, then installs the binary as
`~/.local/bin/bond` (`BOND_DEST` changes the path; `--dry-run` prints the two commands and changes
nothing). `bond --help` prints the argument list, and
`bond --pick open|save|dir --out FILE [--multiple] [--dir DIR] [--name NAME]` runs the file-picker mode.

`scripts/fixtures [DIR] [--plain]` writes deterministic synthetic media — 312 JPEG, 40 HEIC and 10
short videos — into `DIR` (default `.local/fixtures`), and refuses any path outside the repo's
`.local/` or `build/`. The HEIC files carry AV1 in a HEIF container because libheif has no HEVC
encoder on this machine; a machine with the plugin writes real HEVC.

## Run the proofs

```sh
scripts/spike-bc7
scripts/spike-bc7-runs
scripts/spike-video
scripts/check-host
```

- `scripts/spike-bc7` takes no options, prints `frames=600 p99_ms=X max_ms=Y mp_per_s=Z`, writes
  `build/spike-bc7/frames.txt`, and opens the spike window on `DISPLAY`, falling back to Xvfb when
  `:1` cannot open one.
- `scripts/spike-bc7-runs` repeats it (`-n N`, default 3, max 20) and prints min/mean/max per metric,
  or one object with `--json`; about 20 s per run, and it exits 3 when a run fails its gate or prints
  no summary line, so one lucky run is never quoted as the number.
- `scripts/spike-video` needs a real X server with a window manager on `:1`, runs 30 s of embedded
  mpv, sends four keys and toggles full screen, printing
  `seconds=30 shots=N blank=0 keys=K bars=ok gpu_mb=A/B/C`; it can use about 2 GiB of GPU memory.
- `scripts/check-host` runs all three host checks on their own `xvfb-run` servers (`buttons`, `scale`,
  `drag` to run one).

## Worker cards

One card runs in its own worktree and branch, `.worktrees/bond-CARD` on `bond-CARD`:

```sh
scripts/card CARD
scripts/merge-card CARD FILE.blood MIN_TESTS
```

`--retry-note TEXT` appends a failure note to the card prompt, `--tree-only` makes the worktree and
prints its path without starting a worker, and `--check-only` stops before the merge. The worker is
one fresh `opencode run` process with `prompts/bond-card.md`, logging under
`~/.local/state/handoff-sa/`. Merging reruns the scope, done-check and full suite; extra positional
files are the only other paths a card may change. Neither script pushes: the orchestrator reviews
every card and pushes.

## Safety

- Never write in photo folders. The only change to a photo is `gio trash` after a confirmation in the app.
- Real names, paths and frames never enter Git, logs or worker prompts. `.local/` is ignored.
- Tests write only in `std.r#test.TempDir` and never open the user's real photos.
- Sharp copies live in the folder named by `sharp_dir`; only names of 32 hex digits plus `.bl` inside
  two-hex-digit folders may be deleted.
- Fondly stays installed and default. `scripts/build` installs `bond` to `~/.local/bin`; an uninstaller
  and a desktop entry are still planned.

## Honest limits

Two gaps today: the grid lays out for a 1200 pt window rather than the real width, and app input has
not been driven end to end. The full-size viewer, in-window video, the scenes, the bench and packaging
are still join work, tracked in [plans/bond.md](plans/bond.md). The decode gap the plan never assigned
is recorded in
[the postmortem](docs/postmortem/2026-12-25-join-build-shim-stub.md).

## License

MIT. See [LICENSE](LICENSE). bc7enc16 is vendored under
[native/third_party/bc7enc16](native/third_party/bc7enc16/LICENSE).
