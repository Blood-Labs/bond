# Blurred grid thumbnails

The reported grid shows repeated streaks across portrait and landscape previews at 160 px. Investigating with generated pixels only. The tracked memory search for “blurred thumbnails” found catalog artwork upscaling, which does not explain Bond's cached previews. The installed lookup has a broken input reference. Check sampling, compression and display before choosing a fix.

## Resolution

The loader repeated whole 4×4 BC7 blocks across square pages. The renderer ignored the picture bounds and rounded mip selection toward lower resolution. A 512×288 picture at 160×90 could sample a 64 px square. The loader now pads outside the picture, the host scales UVs and the shader picks the 256 px level for this case. The vendor script detects changed patches before reusing generated sources.

Run `scripts/build` and relaunch Bond. Existing copies are compatible. No media or cache cleanup is needed. Revert the loader and renderer together for rollback.

## Evidence

The generated 320×240 row comparison failed before the fix. All 22 loader tests now pass. The 80×160 portrait readback failed with the old shader and passed under Xvfb with the new one, followed by 600 frames with 600 layers. The installed binary embeds the revised shader and answers `--help`. Real media was excluded.
