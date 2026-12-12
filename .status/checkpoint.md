# Current priorities

- **p0 — Current profile is frozen and deployed.** The no-argument `vodka.exe` entry reads `launch-default.ini` beside the executable. Final testing profile is Series S, 1920x1080 borderless, 60 FPS, DLSS Performance `0.5`, frame generation off, texture detail 2, Reflex boost, TAA 2, `manual_mip_bias=-0.5`, Simple overlay, session watch, DRED, title-assert skip and HDMI `SGD SX8`.
- **p0 — Runtime.** PID `30372` is running normally and remains untouched after this save. NVIDIA shader-heap profile remains set (`0x001abc0f = 0x40000000`).
- **p1 — Packaging.** `launch-default.ini` is tracked, matches the deployed copy, and `scripts/build-release.ps1` includes it in releases.
- **p1 — Crash diagnostics remain.** Full-minidump support and matching PDB are deployed; no debugger is attached.
