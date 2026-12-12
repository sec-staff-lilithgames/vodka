# Current priorities

- **p0 — NVIDIA shader-heap profile applied.** Elevated `vodka.exe nvprofile` wrote setting `0x001abc0f = 0x40000000` for the deployed executable; an unelevated recheck returns `Set` and the normal-launch warning is gone.
- **p0 — Post-profile soak is active.** Game PID `27368` is responsive at the title/menu. Telemetry: `C:\Users\forgo\AppData\Local\vodka\telemetry\post-nvprofile-20261212-205536`. Do not call the crash fixed until a 10+ minute gameplay soak passes.
- **p1 — Dump analysis result.** The captured dump shows `Host::relay_land` discovering device removal after landing a completed flight. The fault happened during earlier GPU execution; no DRED breadcrumbs, no D3D12 debug-layer error and no OS TDR event were captured.
- **p1 — Next discriminator if the device removes again.** Run with `LARP_D3D12_DEBUG=1` or integrate NVIDIA Aftermath to obtain a GPU fault address/resource; the current full process dump alone cannot identify the GPU microstate.
- **p1 — Full dump cost.** Full-memory dumps are valid but take tens of minutes on this process (~20 GB private memory). For routine testing, prefer a smaller dump mode or external helper.
- **p1 — Git state.** Crash snapshot support is pushed on `codex/vodka-crash-diag`; matching `vodka.pdb` is deployed beside `vodka.exe`.
