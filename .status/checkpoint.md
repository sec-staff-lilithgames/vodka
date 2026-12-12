# Current priorities

- **p0 — Full crash snapshot captured successfully.** PID `19948` hit `0x887A0005`; `MiniDumpWriteDump` completed without deadlock. Valid `MDMP` dump: `F:\GTA6-cache\vodka-v0.5.5\crash-snapshots\vodka-19948-1797051529.dmp` (`25,385,857,590` bytes), sidecar text beside it, path also appended to `data\7952987A\crashes.log`.
- **p1 — Analyze the dump next.** Use the matching `vodka.pdb` with WinDbg/cdb to extract all-thread stacks, heap/resource state, and correlate the captured GPU submission/breadcrumb text.
- **p1 — Full dump cost.** The run spent about 56 minutes unresponsive while DbgHelp scanned ~20 GB of process memory. Later optimization: external helper-process dumper or a smaller high-value memory set.
- **p1 — Source change.** `df48184 loader: write full process dumps on crashes` writes a full minidump plus sidecar for native exceptions, GPU failures and panics; pushed to `fork/codex/vodka-crash-diag`.
- **p1 — Cleanup complete.** Old telemetry, stale save/backup trees, obsolete binary backups, old temporary crash files, stale warm-manifest tmp and `target\debug` were removed. Current dump, active profile, pipeline cache, release binary and PDB were preserved.
