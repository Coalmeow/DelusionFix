# DelusionFix

Community bug-fix patches, 8 GB low-VRAM optimizations, and a standalone GPU launch fixer for **larp** (GPL-3.0-or-later).

> [!IMPORTANT]
> **No game files, executables, saves, or proprietary DLLs are included.** You must supply your own legal game files (`game_scarlett_master.exe`). Optional NVIDIA DLSS, Streamline, and AMD FSR libraries are downloaded directly from their official GitHub repositories by `configure.cmd`.

---

> [!TIP]
> **Latest Release — [`v1.3.1`](https://github.com/DelusionalWizard/DelusionFix/releases/tag/v1.3.1):** Fixes `0xBAD00005` (`NVSDK_NGX_Result_FAIL_InvalidParameter`) on direct-NGX DLSS Frame Generation (`LARP_FG_BACKEND=ngx`) by populating required backbuffer/output/HUDLess subrects, `BackbufferFrameID`, depth separation defaults, and `hudless` format/size checks (plus `bin\streamline` NGX search fallback), on top of all `v1.3.0` DILIH 1.1 ports and `v1.2.0` fixes.

## Which Download Should I Use?

Download prebuilt zips from **[Releases (`v1.3.1`)](https://github.com/DelusionalWizard/DelusionFix/releases/latest)** — **or** clone the repo and run `.\build.cmd` to build straight into `dist\` using [`template/`](template/) without downloading a release zip:

| File | Best For | What It Includes |
| :--- | :--- | :--- |
| **`DelusionFix8GB.zip`** | **8 GB GPUs** (RTX 3060 Ti / 3070 / 4060, RX 6600 / 7600, etc.) | All `v1.3.1` fixes **plus** tighter low-VRAM budgets and faster memory cleanup (auto-activates under `10 GiB` GPU budget). Bundles `LarpGpuFixer.exe`. |
| **`DelusionFix.zip`** | **10 GB+ GPUs** | All `v1.3.1` crash, shader/shadow/descriptor, audio, DLSS-FG/DLSS-RR/CAS/post-FX, pipeline/AMD/driver, custom FPS, DualSense, and controller fixes. Bundles `LarpGpuFixer.exe`. |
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
frame_rate = 60        ; 30, 40, 60, custom integer (1-1000), or uncapped (overrides F10 cap)
resolution = default   ; default, 3840x2160, 2560x1440, 1920x1080, 1664x936, 1280x720
stream_budget = default; default, or lower MB (e.g. 2000-3000) to reduce VRAM pressure
licenses = none        ; none, all, ultimate, vcp
```

### Optional Environment Variables (Advanced)
- `LARP_PIPELINE_WORKERS` *(or `LARP_PRELOAD_THREADS`)* — Set `1`–`32` (or `low` / `medium` / `high` / `max`) before launching to override shader/PSO compiler worker threads (defaults to capped `2`–`6` on AMD GPUs).
- `LARP_PIPELINE_WAIT_MS` — Per-frame wait budget in milliseconds for graphics pipeline compilation (e.g., `8`) to reduce mid-drive hitches.
- `LARP_LOW_VRAM` — Set `1` to force low-VRAM mode on larger GPUs or `0` to disable automatic `< 10 GiB` detection.
- `LARP_CONTROLS` / `LARP_PROMPTS` / `LARP_DS_TRIGGERS` / `LARP_HDR` / `LARP_EXPOSURE` — See [`larp-src/docs/environment-variables.md`](larp-src/docs/environment-variables.md) for the full list.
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
Include **`logs\play.log`** (rename to **`play.txt`** or zip it—or run `bin\larp.exe zip-logs` to create a username-stripped archive) and the output of **`LarpGpuFixer.exe`** when reporting crashes.

---

## Antivirus / VirusTotal Note

Unsigned, freshly compiled Windows binaries (`LarpGpuFixer.exe`, `larp.exe`) bundled inside `.zip` archives alongside `.cmd` launcher scripts (`configure.cmd`, `series-s.cmd`, `series-x.cmd`) can trigger generic heuristic false positives on several VirusTotal engines that share the same heuristic signature:

- **BitDefender / Arcabit / Emsisoft / eScan / GData / VIPRE:** `CMD:Heur.BZC.PZQ.Boxter.1174.60028F06` *(shared BitDefender archive/script heuristic)*
- **Bkav Pro:** `W32.Malware.94DD328`
- **CTX:** `Zip.unknown.boxter`

The complete Rust source code for both `larp-src/` and `larp-gpu-fixer/` is included in this repository so you can inspect everything or compile from source yourself.

---

## Summary of Fixes Included (v1.3.1)

### New in v1.3.1 (Direct-NGX DLSS Frame Generation Fix)
- **Fix `LARP_FG_BACKEND=ngx` `0xBAD00005` (`InvalidParameter`) Evaluation Failure ([dlssfg.rs](larp-src/crates/larp-gpu/src/dlssfg.rs), [dlss.rs](larp-src/crates/larp-gpu/src/dlss.rs)):** Added required `DLSSG.InputBackbufferSubrect*`, `DLSSG.OutputInterpolatedSubrect*`, `DLSSG.HUDLessSubrect*`, `DLSSG.UISubrect*`, `DLSSG.UIAlphaSubrect*`, `DLSSG.BidirectionalDistortionField*`, `DLSSG.OutputRealSubrect*`, `DLSSG.BackbufferFrameID` (`u64`), `DLSSG.AutomodeOverrideReset`, `DLSSG.MvecInvalidValue`, `DLSSG.MinRelativeLinearDepthObjectSeparation` (`40.0`), and `DLSSG.Width` / `DLSSG.Height` in `make_ngx` / `evaluate`, validated `HUDLess` size/format against the kept picture before tagging, and added `bin\streamline` as a secondary NGX model search path so `nvngx_dlssg.dll` downloaded by `configure.cmd` is found automatically.

### Included from v1.3.0 (Ported from DILIH 1.1)
- **DLSS Ray Reconstruction & Visual Post-FX:** Added `dlss-rr` upscaler option (`F10` / `LARP_UPSCALER=dlss-rr`, `LARP_DLSS_RR_PRESET`, G-buffer guide decode & camera matrices with seamless fallback to Super Resolution), AMD **FidelityFX CAS** sharpener (`LARP_SHARPEN_MODE=cas`) alongside NIS, **LumaSharpen** (`LARP_LUMASHARPEN`) & **Vibrance** (`LARP_VIBRANCE`), **`LARP_NO_VIGNETTE=1`**, and opt-in **`LARP_RT_FAST_TRACE`**.
- **Low-FPS Audio Continuity & XMA2 Polish:** Preserved DelusionFix's `PR #722` `VXO2` overlap carry while adding MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL` (`LARP_AUDIO_PRIORITY`), configurable `60 ms` lookahead buffer (`LARP_AUDIO_BUFFER_MS`), `50 ms` starvation holdover (`LARP_XMA_HOLD_MS`), and immediate starvation refills (`LARP_XMA_REFILL`).
- **Pipeline Warmup, Culling & Driver/AMD Stability:** Added `cullfirst` (`LARP_CULL_FIRST`), `LARP_WARM=used|all|off` (`used` shaders index + SDK-versioned blob scope), `LARP_COMPILE_ASYNC`, `LARP_FILLED_LEVELS` placed-texture mip readiness, conservative `retry_conservative` shader retries & AMD Windows lowering (`LARP_BVH_FENCES`, `LARP_JOIN_EDGES`, `LARP_LOOP_EXIT`, `LARP_MAD64_CARRY_DWORDS`, `unpinned_on` wave pins), `indirect` draw guard/bounds (keeping 4-way split), and `past_by_element` 4 GiB view guard.
- **Adapter Selection, Memory & Diagnostics:** Added `vendor::at_device` + `hostcaps` feature-tier/Pascal checks (`LARP_PRETEND_GPU=pascal`), discrete-over-integrated adapter auto-selection (`LARP_D3D12_ADAPTER`), NVIDIA `DXCache` `VirtualUnlock` working-set trim (`LARP_DRIVER_CACHE_TRIM`), `dred-next-start` automatic crash diagnostics marker, and topology-aware CPU thread pool sizing (`LARP_THREADS_AUTO`).

### Included from v1.2.0 (DelusionFix + Upstream Community Fixes)
- **Custom / Uncapped FPS (#5):** Added `90`, `120`, `144`, `240`, and `uncapped` presets to `F10` (`larp-game/src/settings.rs`) and enabled any custom integer cap `1..=1000` or `uncapped`/`unlimited`/`0` in `options.ini` & `LARP_FRAME_RATE`.
- **In-Repo Launcher Templates & Build Stager (#4):** Added non-binary runtime wrappers in `template/` (`configure.cmd`, `series-s.cmd`, `series-x.cmd`, `options.ini`, `bindings.ini`, `bin/*.ps1`) and root `build.ps1` so anyone can build from source straight into a runnable `dist\` folder without downloading a separate `release.zip`.
- **Audio & Range Allocator Stability:** Fixed host-side XMA2 overlap carry so small overlap buffers no longer drop voice/TV/phone audio seams ([PR #722](https://github.com/gamingwithhomie/larp/pull/722)), and serialized the title's 16-bit range-allocator `slot_ensure` with `-1` link guard to prevent long-session freezes and wild writes ([PR #709](https://github.com/gamingwithhomie/larp/pull/709)).
- **Shader & Descriptor Fixes (#597 / #704 / NVIDIA Shadows / Water / Indirect Tiles):** Fixed `v_interp_p2_f16` `omod`/`clamp`/`opsel` high-half writes (`lower.rs`) for blocky smoke/fire/blood, matched null SRV/UAV descriptor types & component classes (`descriptor/host.rs`) to fix GBV `RawBuffer`/`TypedBuffer`/`FLOAT`-vs-`UINT` mismatches on AMD, coalesced concurrent shader cache misses ([PR #687](https://github.com/gamingwithhomie/larp/pull/687)), split >1440p indirect dispatches into 4 parts ([PR #716](https://github.com/gamingwithhomie/larp/pull/716)), applied exact wave32 tiled shadows & tile-flag sync ([PR #432](https://github.com/gamingwithhomie/larp/pull/432), [PR #710](https://github.com/gamingwithhomie/larp/pull/710)), wave32 water tile-list allocation ([PR #714](https://github.com/gamingwithhomie/larp/pull/714)), and FG MVFG/cinematic-bar fixes ([PR #719](https://github.com/gamingwithhomie/larp/pull/719)).
- **AMD Compiler Guard, Low-Room Protection & DualSense PS5 Effects:** Added worker compiler-crash catch & `warm-bad.txt` quarantine ([PR #669](https://github.com/gamingwithhomie/larp/pull/669)), <4 GiB low-address room reservation for large AMD `DxcCache` ([PR #713](https://github.com/gamingwithhomie/larp/pull/713)), full PS5 DualSense adaptive trigger/R2 notch/rumble/lightbar/haptics support ([PR #708](https://github.com/gamingwithhomie/larp/pull/708), [PR #698](https://github.com/gamingwithhomie/larp/pull/698)), `LARP_D3D12_DEBUG=0` fix ([PR #701](https://github.com/gamingwithhomie/larp/pull/701)), and admin elevation hint for `nv-profile` `-137` ([PR #695](https://github.com/gamingwithhomie/larp/pull/695)).

### Upstream Community Enhanced Fork (`larp-main`) Merged (v1.1.0 Base)
- **Audio & Voice:** Phone-call/voice fix (`xapu.dll` / `acphal.dll` `DECODE_CONVERT_OPUS`, `CONVERT_PCM`, XMA2 overlap carry) and `chad.dll` partitioned FFT convolution reverb.
- **Display, Resolutions & HDR:** Ultrawide/custom output UI pool scaling (`1440p` = `0x05E0_0000`, `3440x1440`, etc.), native `HDR10`, `LARP_DISPLAY_MODE` / `LARP_DISPLAY_REFRESH`, and live `F10` Exposure slider.
- **Shaders, Drivers & Diagnostics:** `nv-profile --mb 1024|2048` + `advisor.rs` startup checks, `ziplogs` sanitized bundler, AMD `amdxc64` / `size_view_handle` / `cad3ecfdcdcf2a7d` fixes, `heap-2097152` shader variants, `DirectStorage`/`preload` tuning, and wave64 stall-guard retry.
- **Input, Mods & Localization:** Raw Input mouse look, native DualSense/DS4 adaptive triggers & lightbar, PlayStation/PC key prompts, built-in `mods\` DLL/ASI loader, `MVFG` / `DLSS` / `FSR` / `DittoSR` frame gen backends, and 9-language UI localization.

### DelusionFix & DelusionFix8GB Custom Patches Merged On Top
- **Settings & Startup:** Create missing `settings.ini` parent directories cleanly on save (`settings.rs`) and add `nvprofile` CLI alias compatibility in `main.rs` alongside `LarpGpuFixer.exe` (`nv-profile --mb 2048` / legacy fallback + UAC detection).
- **Pipeline Stalls & Panic Hangs:** Switched `quad_pipeline()` to non-blocking `make::ready_async()`, caught `p.make()` panics in `run_make` with RAII cleanup (`WAITING`/`DONE` always settle), supported `LARP_PIPELINE_WORKERS` alongside `LARP_PRELOAD_THREADS`, and capped AMD (`0x1002`) default PSO workers (`2`–`6`).
- **Memory & GPU Window Stability:** Freed cold descriptor `Built` buffers after 16 idle resets (`draw.rs`) and clamped `shadow::loose` windows against adjacent taken/owned GPU ranges (`regions.rs` / `shadow.rs`).
- **DSP & Frame Gen Pacing:** Generalized `chad.dll` FFT `ConvolutionState` for both `512`- and `1024`-sample mono convolution (`dsp.rs`) and paced `dlssfg::present()` when `catch_up()` presents a late kept frame.
- **F10 Menu Stick-Drift Fix:** Added `PadState::buttons_pressed()` (`gameinput.rs`) and bounded `swallow_until` (`400 ms` in `settings/menu.rs`) so analog stick drift cannot trap inputs after closing `F10`.
- **Low-VRAM Mode (`DelusionFix8GB`):** On `< 10 GiB` budgets (`LARP_LOW_VRAM=1`/`0`), tightened `cardmem::may_place` cap from 80% to 50%, capped carded copies (`384 MiB`) and mapped windows (`768 MiB`), used `1 MiB` loose windows, gated `Pool::Bind` scratch allocations, lowered `texheap` block size to `32 MiB`, shortened `let_go_idle` to `500 ms` over target (`1500 ms` > 75% budget), and shortened `sparse` idle tile unmap to `250 ms`.

---

## Building from Source

Requirements: Windows 10/11 x64, Rust (`1.98.1`, see `larp-src/rust-toolchain.toml`), a C++17 compiler (MSVC), and `dxc` (via `DXC`, Windows SDK, or `PATH`).

```powershell
# One-step build & stage into .\dist (includes wrappers + compiled replacement shaders, no release.zip needed):
.\build.cmd

# Then configure and launch from .\dist:
.\dist\configure.cmd
.\dist\series-x.cmd   # or .\dist\series-s.cmd
```

Or build the Rust binaries manually:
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

- **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)** Community Enhanced Fork (merged as the `v1.1.0` base, GPL-3.0-or-later)
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (GPL-3.0-or-later)
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (GPL-2.0-only)
- **[Darner](https://git.gtahub.st/TrustNo1/Darner)** by TrustNo1 and contributors (GPL-3.0)

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
