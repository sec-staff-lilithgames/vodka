# Current priorities

- **p0 — Fixed launch entry is committed.** Running `vodka.exe` with no arguments is the supported entry; it reads the tracked `launch-default.ini` beside the executable. Release packaging now copies that file into the package.
- **p0 — Fixed profile.** Series S, 1920x1080 borderless, 60 FPS cap, DLSS Ultra Performance `0.333`, frame generation off, texture detail 2, Reflex boost, keyboard/mouse with key prompts, Simple overlay, session watch, DRED and title-assert skip. TAA 2 and `manual_mip_bias=-0.5` remain in the active title `settings.ini`.
- **p0 — Runtime state.** NVIDIA shader heap profile is persisted (`0x001abc0f = 0x40000000`); PID `27368` remains running normally without a debugger.
- **p1 — Verified.** Source and deployed `launch-default.ini` hashes match (`65D3734E...9CE5EE`), and `build-release.ps1` parses successfully.
- **p1 — Crash diagnostics remain.** Full minidump support and matching PDB are deployed; current telemetry remains under `C:\Users\forgo\AppData\Local\vodka\telemetry\post-nvprofile-20261212-205536`.
