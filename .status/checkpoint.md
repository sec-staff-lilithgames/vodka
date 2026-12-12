# Current priorities

- **p0 — Full-memory crash snapshot run is active.** PID `19948` hit `0x887A0005`; `MiniDumpWriteDump` is not deadlocked. The `larp-relay` writer alternates `ReadVirtualMemory`, `WriteFile`, and dump setup inside `dbgcore!MiniDumpWriteDump`. Dump: `F:\GTA6-cache\vodka-v0.5.5\crash-snapshots\vodka-19948-1797051529.dmp`.
- **p1 — Full dump cost.** The process had ~20 GB private memory; the dump reached 23.64 GB and the process remains unresponsive while DbgHelp scans memory. Later optimization: helper-process dump or a smaller but still actionable memory set.
- **p1 — Source change.** `df48184 loader: write full process dumps on crashes` writes a full minidump plus `.txt` sidecar for native exceptions, GPU failures and panics; pushed to `fork/codex/vodka-crash-diag`.
- **p1 — Cleanup complete.** Removed old telemetry, stale save/backup trees, obsolete binary backups, old active-temp crash files, stale warm-manifest tmp, and `target\debug`. Current dump, active save/profile, pipeline cache, release binary and PDB were preserved.
