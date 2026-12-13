# Current priorities

- **p0 — Upstream v0.7.0 integrated.** Merge is based on `upstream/main` `ad61e45` while preserving our crash diagnostics, manifest runtime-only fix, zero-element descriptor fixes, default launch entry, and machine profile.
- **p0 — Merge verification passed.** `cargo check -p larp`, the focused manifest identity test, and crash reporter tests pass. Release build completed successfully.
- **p1 — Current machine profile.** No-argument `vodka.exe` remains the fixed entry; DLSS `0.58`, TAA 2, texture detail 2, HDMI `SGD SX8`, and the NVIDIA shader-heap profile remain the current baseline.
- **p1 — Runtime artifacts.** New v0.7.0 binary/PDB are about to be deployed; current game process will be restarted through the fixed entry.
- **p1 — Residual risk.** Upstream added substantial GPU/audio/launcher infrastructure; runtime validation is required before calling the merge production-ready.
