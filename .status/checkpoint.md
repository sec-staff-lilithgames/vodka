# Current priorities

- **p0 — Fixed no-argument entry is verified.** `vodka.exe` launched without arguments from `D:\GTA6.Xbox.v1.0.2.1-CYBERLEEK\vodka-v0.5.5`; command line contains no `run` arguments. PID `26184` is responsive.
- **p0 — Fixed profile is committed and deployed.** `launch-default.ini` is tracked at repository root and beside the deployed executable; release packaging includes it. Settings verified from stdout: Series S, 1920x1080 borderless, 60 FPS, DLSS `0.333`, frame generation off, texture detail 2, Reflex boost, TAA 2, `manual_mip_bias=-0.5`.
- **p0 — Runtime prerequisites.** NVIDIA shader-heap profile is set (`0x001abc0f = 0x40000000`), and the default audio endpoint remains HDMI `SGD SX8`.
- **p1 — Git state.** Branch `codex/vodka-crash-diag` pushed at `49b7c38` to `origin`.
- **p1 — Crash diagnostics remain.** Full minidump support and matching PDB are deployed; no debugger is attached.
