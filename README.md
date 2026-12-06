# DelusionFix

Community bug-fix patches, 8 GB low-VRAM optimizations, and a standalone GPU launch fixer for **larp** (GPL-3.0-or-later).

> [!IMPORTANT]
> **No game files, executables, saves, or proprietary DLLs are included.** You must supply your own legal game files (`game_scarlett_master.exe`). Optional NVIDIA DLSS, Streamline, and AMD FSR libraries are downloaded directly from their official GitHub repositories by `configure.cmd`.

---

## Which Download Should I Use?

Download from the **[Releases page](https://github.com/DelusionalWizard/DelusionFix/releases)**:

| File | Best For | What It Includes |
| :--- | :--- | :--- |
| **`DelusionFix8GB.zip`** | **8 GB GPUs** (RTX 3060 Ti / 3070 / 4060, RX 6600 / 7600, etc.) | All stability/crash fixes **plus** tighter low-VRAM budgets and faster memory cleanup (auto-activates under `10 GiB` GPU budget). Bundles `LarpGpuFixer.exe`. |
| **`DelusionFix.zip`** | **10 GB+ GPUs** | All crash, 1440p, pipeline stall, descriptor memory, audio, DLSS-FG pacing, and controller input fixes. Bundles `LarpGpuFixer.exe`. |
| **`LarpGpuFixer.exe`** | Quick standalone GPU / launch repair | Same tool bundled inside both zips. Diagnoses `-1073740791` / `0x887A0004`, forces Windows High-Performance GPU (fixes Intel iGPU crashes on laptops), verifies `bin\` files, and applies NVIDIA shader heap settings. |

---

## Requirements

- **OS:** Windows 10 (`22H2+`) or Windows 11 (64-bit)
- **GPU:** DirectX 12 GPU supporting **Enhanced Barriers** (`D3D12_OPTIONS12`) with up-to-date drivers (WDDM `3.1+`)
- **Game files:** Your own folder containing `game_scarlett_master.exe`

---

## Step-by-Step Installation

### 1. Extract the Archive
1. Download **`DelusionFix8GB.zip`** (for 8 GB cards) or **`DelusionFix.zip`** (for 10 GB+ cards) from **[Releases](https://github.com/DelusionalWizard/DelusionFix/releases)**.
2. Extract **all** files into a clean folder on your PC (for example, `C:\Games\DelusionFix`).
   - Do **not** run `.cmd` files directly from inside the `.zip` preview window.
   - Make sure your antivirus does not delete or quarantine files inside `bin\` (`larp.exe`, `SDL3.dll`, `D3D12\D3D12Core.dll`).

### 2. Run `configure.cmd` (First-Time Setup)
Double-click **`configure.cmd`** and follow the prompts:
1. **Game Folder:** Enter or paste the full path to the folder containing `game_scarlett_master.exe`.
2. **Resolution:** Choose the render resolution (or leave `default`). On 8 GB GPUs, `1920x1080` is strongly recommended.
3. **Add-ons / Licenses:** Choose `none`, `all`, `ultimate`, or `vcp` (comma-separated).
4. **Optional Upscalers / Frame Gen:** Confirm downloading from official GitHub repos if you want them:
   - **DLSS** (`bin\dlss`, ~59 MB) — Upscaling on NVIDIA RTX cards
   - **Streamline** (`bin\streamline`, downloads ~276 MB archive, keeps ~10 MB) — DLSS Frame Generation on RTX 40/50 cards
   - **FSR** (`bin\fsr`, ~84 MB) — Upscaling and Frame Generation on any GPU
5. **NVIDIA Shader Heap Prompt:** On NVIDIA GPUs, `configure.cmd` prompts for administrator rights (UAC) once to run `bin\larp.exe nvprofile` and enable the larger shader heap (`0x001ABC0F` / `0x40000000`) in the NVIDIA driver profile.

You can re-run `configure.cmd` anytime to change resolution/licenses or download any upscaler you skipped. Use `configure.cmd -GameDir D:\Path\To\Game` to switch game folders.

### 3. Run `LarpGpuFixer.exe` (Recommended Before First Launch)
Double-click **`LarpGpuFixer.exe`** inside your extracted `DelusionFix` folder (or drag-and-drop your `DelusionFix` folder onto `LarpGpuFixer.exe` if run from elsewhere). It automatically:
1. Unblocks Windows `Zone.Identifier` flags on downloaded files and checks that `bin\larp.exe`, `bin\SDL3.dll`, and `bin\D3D12\D3D12Core.dll` exist.
2. Forces Windows **High-Performance GPU** (`GpuPreference=2`) for `larp.exe`, `larp-switch.exe` (if present), and `game_scarlett_master.exe` so hybrid laptops do not launch on Intel integrated graphics.
3. Probes every GPU adapter for `D3D12` Enhanced Barriers support and reports any driver/OS blockers.
4. Checks/applies the NVIDIA shader heap profile setting (`nv-profile` / `nvprofile`).

*(Tip: Pass `--no-pause` when scripting `LarpGpuFixer.exe "C:\Games\DelusionFix" --no-pause`.)*

### 4. Launch the Game
- **Recommended for 8 GB GPUs:** Double-click **`series-s.cmd`** (lower console memory targets).
- **For higher-VRAM GPUs:** Double-click **`series-x.cmd`**.
- **Keep intro video:** Launch via `series-x.cmd -Intro` or `series-s.cmd -Intro`.

> [!NOTE]
> Translated shaders are saved into `cache\` on the first few runs, so initial loading screens will take longer until your shader cache builds up.

---

## Controls & In-Game Menus

- **Controllers:** Xbox controllers, DualShock 4, and DualSense work over USB or Bluetooth.
- **Mouse & Keyboard:** Enabled automatically whenever `bindings.ini` is next to `options.ini` (rename or delete `bindings.ini` to use controller-only).
  - **Gameplay:** `WASD` move, mouse aims `1:1`, Left Click shoot, Right Click aim, `Shift` sprint, mouse acts as stick on the weapon wheel.
  - **Menus & Map:** Hover selects, Left Click = `A`, Right Click = Back, Scroll Wheel scrolls/zooms, drag to pan map, click to set waypoint.
  - Keybindings and mouse sensitivity can be customized inside `bindings.ini`.
- **In-Game Overlays:**
  - **`F9`** — Performance panel (FPS, frametime, VRAM usage)
  - **`F10`** — Graphics settings menu (DLSS / FSR upscaler, quality mode, sharpening, Frame Generation, NVIDIA Reflex). Saved automatically in `data\`. *(Render resolution is controlled only at launch via `options.ini`.)*

---

## Configuration (`options.ini` & Environment Variables)

`options.ini` is read on every launch and can be edited in Notepad:

```ini
game_dir = D:\Path\To\Game
frame_rate = 30        ; 30, 40, or 60 (overrides F10 cap)
resolution = default   ; default, 3840x2160, 2560x1440, 1920x1080, 1664x936, 1280x720
stream_budget = default; default, or lower MB (e.g. 2000-3000) to reduce VRAM pressure
licenses = none        ; none, all, ultimate, vcp
```

### Optional Environment Variables (Advanced)
- `LARP_PIPELINE_WORKERS` — Set `1`–`24` before launching if you want to manually override shader/PSO compiler worker threads.
- `LARP_LOW_VRAM` *(in `DelusionFix8GB`)* — Set `1` to force low-VRAM mode on larger GPUs or `0` to disable automatic `< 10 GiB` detection.
- `LARP_LOG` — Custom `tracing` filter (default logs to `logs\play.log`).

---

## Troubleshooting

### Exits immediately after `series-s.cmd` / `series-x.cmd` (`-1073740791` / `0x887A0004`)
- Run **`LarpGpuFixer.exe`** — on laptops/desktops with an Intel iGPU + dedicated GPU, Windows often picks the iGPU by default, causing a fatal D3D12 swapchain/Enhanced Barriers crash (`-1073740791` / `0x887A0004`).
- Make sure `bin\D3D12\D3D12Core.dll` and `bin\SDL3.dll` were not quarantined by antivirus software.
- Update your GPU driver and ensure Windows 10 is on `22H2+` (or Windows 11).

### Stuttering or Out-of-VRAM Crashes on 8 GB GPUs
- Use **`DelusionFix8GB.zip`** and launch with **`series-s.cmd`**.
- Set `resolution = 1920x1080` (or `1664x936`) in `options.ini`.
- Lower `stream_budget` in `options.ini` (for example `2500` or `2000`).
- Enable **DLSS** or **FSR** in the `F10` menu and keep Frame Generation off if VRAM is near 100% in `F9`.

### Updating to a New Version
1. Extract the new release zip into a **new** folder.
2. Copy over your existing `data\` (saves & `F10` settings), `cache\` (compiled shaders), and optional upscalers (`bin\dlss\`, `bin\streamline\`, `bin\fsr\`).
3. Re-run `configure.cmd` or copy your settings into the new `options.ini`.

### Reporting Issues
Include **`logs\play.log`** and the output of **`LarpGpuFixer.exe`** when reporting crashes.

---

## Antivirus / VirusTotal Note

Unsigned, freshly compiled Windows binaries (`LarpGpuFixer.exe`, `larp.exe`) bundled inside `.zip` archives alongside `.cmd` launcher scripts (`configure.cmd`, `series-s.cmd`, `series-x.cmd`) can trigger generic heuristic false positives on several VirusTotal engines that share the same heuristic signature:

- **BitDefender / Arcabit / Emsisoft / eScan / GData / VIPRE:** `CMD:Heur.BZC.PZQ.Boxter.1174.60028F06` *(shared BitDefender archive/script heuristic)*
- **Bkav Pro:** `W32.Malware.94DD328`
- **CTX:** `Zip.unknown.boxter`

The complete Rust source code for both `larp-src/` and `larp-gpu-fixer/` is included in this repository so you can inspect everything or compile from source yourself.

---

## Summary of Fixes Included

- **1440p Crash & Settings:** Sized `backbuffer_budget_for` using exact 64 KiB tile footprints (`2560x1440` -> `0x05E0_0000`, keeping leftover block capacity under the `2 MiB` breakpoint check), allowed `at_launch` `settings.ini` values like `resolution` to apply on startup, ensured save parent directories exist, and deferred `RUN_OUTPUT` latching in `ui_layout` until non-zero dimensions arrive.
- **Pipeline Stalls & Panic Hangs:** Switched `quad_pipeline()` to non-blocking `make::ready_async()`, caught `p.make()` panics in `run_make` so `WAITING`/`DONE` states settle cleanly, added `LARP_PIPELINE_WORKERS`, and capped AMD (`0x1002`) concurrent PSO workers (`2`–`6`).
- **Memory & GPU Window Stability:** Freed cold descriptor `Built` buffers after 16 idle resets (`draw.rs`) and clamped `shadow::loose` windows against adjacent taken/owned GPU ranges (`regions.rs` / `shadow.rs`).
- **Audio, Frame Gen & Input:** Added `512`-frame convolution + dry gain pass-through (`dsp.rs`), paced `dlssfg::present()` when `catch_up()` presents a late kept frame, and fixed `F10` menu controller lockout caused by analog stick drift (`gameinput.rs` / `menu.rs`).
- **Low-VRAM Mode (`DelusionFix8GB`):** On `< 10 GiB` budgets (`LARP_LOW_VRAM=1`/`0`), tightened `cardmem::may_place` cap from 80% to 50%, capped carded copies (`384 MiB`) and mapped windows (`768 MiB`), used `1 MiB` loose windows, gated `Pool::Bind` scratch allocations, lowered `texheap` block size to `32 MiB`, shortened `let_go_idle` to `500 ms` over target, and shortened `sparse` idle tile unmap to `250 ms`.

---

## Building from Source

Requirements: Windows 10/11 x64, Rust (`1.98.1`, see `larp-src/rust-toolchain.toml`), a C++17 compiler (MSVC), and `dxc` (via `DXC`, Windows SDK, or `PATH`).

```powershell
# Build patched larp
cd larp-src
cargo build --release -p larp

# Build LarpGpuFixer.exe
cd ..\larp-gpu-fixer
cargo build --release
```

---

## Credits & License

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (GPL-3.0-or-later)
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (GPL-2.0-only)
- **[Darner](https://git.gtahub.st/TrustNo1/Darner)** by TrustNo1 and contributors (GPL-3.0)

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
