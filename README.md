# DelusionFix

Community bug-fix patches, 8 GB low-VRAM optimizations, and GPU launch fixer for **larp** (GPL-3.0-or-later).

**Contains no game files, executables, assets, saves, or third-party proprietary DLLs.** Users must supply their own legal game files and run `configure.cmd` to fetch optional NVIDIA DLSS / Streamline / AMD FSR libraries from their official GitHub repositories.

## Contents

- `larp-src/` — Patched source code for `DelusionFix` and `DelusionFix8GB`.
- `larp-gpu-fixer/` — Source code for `LarpGpuFixer.exe` (diagnoses `0x887A0004` / `-1073740791`, sets Windows High-Performance GPU preference instead of Intel iGPU, checks `bin\` DLLs, and applies NVIDIA shader heap settings).

Prebuilt binaries (`DelusionFix.zip`, `DelusionFix8GB.zip`, and `LarpGpuFixer.exe`) are available on the **Releases** page.

## Summary of Fixes

- **1440p Crash & Settings:** Added DCC metadata headroom to `backbuffer_budget_for` (`2560x1440` -> `0x0600_0000`), allowed `at_launch` `settings.ini` values like `resolution` to apply at launch, created parent folders on save, and deferred `RUN_OUTPUT` latching in `ui_layout` until non-zero dimensions arrive.
- **Pipeline Stalls & Panic Hangs:** Switched `quad_pipeline()` to non-blocking `make::ready_async()`, caught `p.make()` panics in `run_make` so `WAITING`/`DONE` always settle cleanly, added `LARP_PIPELINE_WORKERS`, and capped AMD (`0x1002`) concurrent PSO workers (`2..6`).
- **Memory & GPU Window Stability:** Freed cold descriptor `Built` buffers after 16 idle resets (`draw.rs`) and clamped `shadow::loose` windows against adjacent taken/owned GPU ranges (`regions.rs` / `shadow.rs`).
- **Audio, Input & Frame Generation:** Added `512`-frame convolution + dry gain pass-through in `dsp.rs`, paced `dlssfg::present()` when `catch_up()` presents a late kept frame, and fixed F10 controller lockout on analog stick drift (`gameinput.rs` / `menu.rs`).
- **Low-VRAM (`DelusionFix8GB`):** On `< 10 GiB` budgets (`LARP_LOW_VRAM=1`/`0`), tightened `cardmem::may_place` cap from 80% to 50%, capped carded copies (`384 MiB`) and mapped windows (`768 MiB`), used `1 MiB` loose windows, gated `Pool::Bind` scratch allocations, lowered `texheap` block size to `32 MiB`, shortened `let_go_idle` to `500 ms` over target, and shortened `sparse` idle tile unmap to `250 ms`.

## Antivirus / VirusTotal Note

Unsigned, freshly compiled binaries (such as `LarpGpuFixer.exe` and `larp.exe`) can trigger generic heuristic false positives on some scanners (for example, Webroot `W32.Malware.94DD328`). The full Rust source for both `larp-src/` and `larp-gpu-fixer/` is included here so you can inspect or build them directly with `cargo build --release`.
