# Bond opened black once, then rebuilt and installed paint cleared it

Kevin launched `bond` and saw a black window. He asked whether it stayed black; he answered that
it works now, after the current build was reinstalled and its window was exercised from the shell.

## Symptom and impact

- Plain `bond` (no arguments) appeared as an all-black window.
- Nothing in the app wrote to stderr, and no copy of Bond had crashed.
- Impact: a passing look at the app after a reinstall looked broken; no files or caches changed.

## Evidence gathered

- The installed binary at 13:44 was an intermediate build of the 0.0.26 branch: the video child
  window was created with parent id 0, which is an X `BadWindow` that ends the process. That was
  fixed and reinstalled before this report, but plain `bond` never takes the video path, so it is
  not the cause of a grid screen.
- Repeated a black full-window capture with `import -window` on `:1` for plain `bond` and for a
  GIF viewer at 14:19. Later `import -window root` crops of the same window geometry showed
  content (mean 0.096-0.12), so the window-capture route itself reads black for this X server and
  was not evidence of a black window.
- A frame-timing run on `:1` captured the screen area every 200 ms from the moment the window was
  mapped: the first sample was black (mean 0.000), the second and every later sample had content
  (mean 0.15-0.17). The host maps the window before Bond's first `present`, so a short black
  flash at open is expected, not a stuck window.
- Current builds on `:1` render for plain `bond`, for a GIF folder, for a GIF file and for a
  video file: root crops of all four read mean > 0; `xwininfo -tree` shows mpv's own window inside
  Bond's child when a clip plays; `BOND_ANIM_TRACE` shows `upload`/`replace` lines for a GIF
  viewer.
- Running two `bond` instances at once also painted both windows (mean 0.13 and 0.18), so a
  second instance does not black out the first.

## Lookup record

- Query: "bond window black screen" against the postmortem memory helper (installed fallback).
- Result: no applicable precedent; the indexed Blood/bond entries cover the bvid fullscreen
  Vulkan crash, not a window that opens black.
- Applicability: fresh incident; the bvid crash is a different path (fullscreen, real clip) and
  none of those runs were fullscreen.

## Root cause and status

Root cause not proven for the single black window Kevin saw; the reproducible facts are:

1. The intermediate install at 13:44 differed from the current one by the video parent-id fix and
   the trace switches, and the current build is what now works.
2. The only measured black period is the first frame after map, about 0.2 s, which every launch
   shows.

Status: closed without a code change. Follow-up worth doing next time the window is touched: ask
the host to keep the window unmapped until the first frame, or present a bare background frame
before the listing work, so the first paint cannot be black.

## Verification

- `scripts/build` installed the current commit (`f5dbef8d…` before the trace build, then the trace
  build) and plain `bond`, `bond FOLDER`, `bond GIF` and `bond MP4` each painted on `:1`.
- `PASS app/anim.blood 8 tests`, `PASS app/video.blood 6 tests`, `blood check core native app`
  clean after the trace change.
