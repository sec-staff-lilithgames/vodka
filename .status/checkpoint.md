# Current priorities

- **p0 — Post-nvprofile game is running normally.** PID `27368`, no debugger, responsive; shader-heap profile remains set.
- **p0 — Audio software path is healthy but HDMI sink is suspect.** Default endpoint is `SGD SX8` (Intel display audio); endpoint volume is 100%, unmuted; PID 27368 has an active session at 100%, unmuted. Endpoint peak measured 0.0115–0.0530, and `xaudio2_9.dll`, `MMDevAPI`, and `AUDIOSES.dll` are loaded.
- **p1 — HDMI monitor has no DDC volume/mute control.** The external monitor is `DISPLAY\WSX4843`; DDC/CI VCP 0x62 and 0x8D are unsupported, so Windows cannot unmute or raise physical monitor volume.
- **p1 — User choice needed for physical output.** Keep HDMI if the monitor has speakers and its hardware volume is enabled; otherwise switch the default endpoint to Realtek speakers and restart the game.
- **p1 — Crash diagnostics remain available.** Full dump support and matching PDB are deployed; current telemetry: `C:\Users\forgo\AppData\Local\vodka\telemetry\post-nvprofile-20261212-205536`.
