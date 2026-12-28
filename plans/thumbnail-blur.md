# Restore grid detail

- [x] Reproduce the reported streaks with synthetic pixels and isolate the failing stage.
- [x] Correct sampling or display and handle stale copies without deleting user data.
- [x] Run affected gates, rebuild and verify the installed executable.

Keep existing zoom thresholds and cache budgets. Review image quality and cache compatibility before delivery.

Both reproductions failed before the change. Afterward `scripts/check app/loader.blood 22` passed 22 tests, the Xvfb BC7 probe passed portrait readback and 600 frames, and `scripts/build` installed the verified shader. The copy format stays unchanged. Sharp levels larger than their page still require block subsampling. Delivery includes the loader, BC7 patch, vendor refresh, tests and incident together.
