# Current priorities

- **p0 — Upstream v0.7.0 merge is complete.** Merge commit `2e75f0f` integrates `ad61e45`; the branch retains the crash snapshot, manifest scale runtime-only, descriptor fixes, default launch entry, and machine profile.
- **p0 — Build and tests passed.** `cargo check -p larp`, manifest identity test, crash reporter tests, and release build all passed.
- **p0 — New binary deployed and running.** Deployed SHA-256 `7C2E39537627BBDE00C46BA9B37E8A9254E2C744222B651C73F7494F174E0459`; no-argument entry launched PID `33788` with `DLSS 0.58`, TAA 2, texture detail 2, HDMI `SGD SX8`, and the NVIDIA shader-heap profile.
- **p1 — Runtime soak pending.** Validate v0.7.0 GPU/audio behavior and the merged crash reporter during normal play before calling the merge production-ready.
