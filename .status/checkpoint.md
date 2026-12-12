# Current priorities

- **p0 — Manifest invalidation fix is built and running.** `LARP_UPSCALER_SCALE` is now runtime-only in `pipeline/manifest.rs`; the focused manifest test passes. New binary is deployed and PID `19972` is running with the test profile.
- **p0 — Current visual test profile is still uncommitted.** DLSS `0.58`, TAA 2, texture detail 2. The previous committed default remains DLSS `0.5`; do not commit the new profile until the user confirms the visual/performance result.
- **p1 — Expected behavior.** The first launch after the binary change must rebuild the manifest because the executable hash changed; subsequent changes to `LARP_UPSCALER_SCALE` should reuse the manifest and only rewrite the few necessary blobs.
- **p1 — Runtime prerequisites.** NVIDIA shader-heap profile is set; HDMI `SGD SX8` remains the default audio endpoint; no debugger is attached.
- **p1 — Crash diagnostics remain available.** Full-minidump support and matching PDB are deployed.
