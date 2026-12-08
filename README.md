# LarpCity AMD Refined (`larpcity-AMD-refined`)

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**`larpcity-AMD-refined`** is a focused performance, frame-pacing, and FSR frame-generation fork built on top of **LarpCity `v1.2.4-amd`** (`15c6efc`), tuned for **Windows AMD Radeon (RDNA 2 / 3 / 4)** systems.

**This repository contains no game files, code, or assets.** You must supply your own legally obtained copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

> **Upstream Foundations:** Built on [LarpCity (`gamingwithhomie/larp`)](https://github.com/gamingwithhomie/larp) `v1.2.4-amd` with finalized AMD FSR frame-generation fixes ported from [`iceboerg00/larp-amd` (`amd-4.6`)](https://github.com/iceboerg00/larp-amd/releases/tag/amd-4.6).
>
> **Shader cache:** `larp-refined-v1.3` changes the shader translator (`#2675`, `#3027`), so the first launch after updating compiles shaders again. Releases up to v1.2 kept the `v1.2.4-amd` shaders unchanged.
>
> **Known issue:** FSR frame generation can leave a grey patch on the road and ghost images behind vehicles (upstream [`#3106`](https://github.com/larpcity/larp/issues/3106)). Turning frame generation off avoids it.

---

## Documentation Hub

| Guide | What It Covers |
|---|---|
| **[AMD Refined Changes & Benchmarks](docs/amd-refined-changes.md)** | Full technical breakdown of Stage 1–1b + Phases 1–3, PR provenance, safety filters, and measured 1440p pacing gains |
| **[CLI & Environment Variables Reference](docs/environment-variables.md)** | Every `larp.exe` command and `LARP_*` toggle, including FSR FG proxy, RT fast-build, and copy/submit tuning |
| **[Releases — Channels & Updating](docs/releases.md)** | Channels, updating `bin\larp.exe` without resetting shader caches |
| **[Setup, Quick Start & Save Migration](docs/setup-and-quickstart.md)** | Folder layout, `series-s` vs `series-x` VRAM presets, save transfers |
| **[Troubleshooting, Exit Codes & Crash Offsets](docs/troubleshooting-and-crashes.md)** | Fixes for `0x887A0005`, `0x887A0006`, `amdxc64` compilation crashes, VRAM issues |
| **[Controls, Mouse & Keyboard, DualSense & Mods](docs/controls-and-input.md)** | Raw Input mouse look, direct 1:1 camera, custom `controls.ini`, native DualSense |
| **[Community FAQ](docs/faq.md)** | Hardware expectations, ray tracing defaults, building from source |

---

## What Is Refined Over Stock `v1.2.4-amd`

1. **Compiler & Memory Foundation (`Stage 1`):**
   - Release binary tuned with `x86-64-v3`, fat LTO, `codegen-units=1`, AVX2 `D3D12MA`, and `mimalloc` (`#644` / `#2100`).
   - DirectStorage & XMA decoder isolation onto secondary CCD / E-cores (`#2256`), Pro Audio MMCSS thread scheduling (`#654`), and deno/buffer reuse (`#1143`).
2. **Stutter & Frame-Pacing Tail Elimination (`Stage 1b` + `Phase 1` + `Phase 2` + `Phase 3`):**
   - Non-lasting gameplay pipelines compile asynchronously (`#2673`) with opt-in `LARP_PIPELINE_WAIT_MS` budget and repeated async skip (`LARP_ASYNC_PIPELINES=1`).
   - Empty command list skip (`#1230`), `execute_own` fast path (`#1448`), pre-submission `GRAPHICS` command-list coalescing (`LARP_COALESCE_SENDS=1`), covered fed-heap copy pruning (`LARP_HEAPFEED_PRUNE=1`), `1 MiB` `Picks::by_bucket` watch indexing (`#2252`), and `Lasts` / `BuiltPool` bounds (`#1712`).
   - Descriptor scratch packing (`#2776`), descriptor rebuild pending tracking (`#2891`), batched reaper COM drops (`256 MiB` admission), incremental 1/4-page stage sweep (`#2886` safe subset, excluding the risky `watch.rs` rewrite), and `LOOSE_LEN` lock-free shadow idle checks.
   - AMD `COPY`-queue `GLOBAL` enhanced barrier bypass by default (`#2593`, `LARP_COPY_ENHANCED_BARRIER`), `32 MiB` `ReadBack` / `Shared` placed heaps (`#2999`), precomputed rectangle input ranges (`#2165`), combined clustered copy span planning (`#2214`), and opt-in DXR `PREFER_FAST_BUILD` for TLAS and dynamic BLAS (`#2814`).
3. **Finalized FSR Frame Generation Fixes (`amd-4.6` + `#2438`):**
   - **Pacer-only `Present` + 3 swap-chain buffers** ([`dlssfg.rs`](crates/larp-gpu/src/dlssfg.rs), [`host.rs`](crates/larp-gpu/src/host.rs), from `amd-4.6` / PR `#384`): removes the title-vs-pacer `Present` lock contention that caused alternating `28/48 ms` cadence swings (`LARP_SWAP_BUFFERS`, default `3`).
   - **Opt-in AMD FidelityFX FG Swap Chain (`LARP_FSR_FG_PROXY=1`):** lets AMD's own swap chain (`ffxReplaceSwapchainForFrameinterpolationDX12`) pace and generate frames natively, with Windows swap-chain ownership handoff, `3.1` safe default under proxy for RX 9000 cards, and HDR-preserving UI plane callback.
   - **Fence timeout & signal safety (`#2438`):** prevents premature `Presenting` or swap-chain destruction if GPU lists overrun on resize or TDR.

---

## Measured Active-Play Results (`2560x1440`, FSR Ultra Quality, `30 fps` Cap)

Measured across consecutive 5-second windows (`draws > 1000`, `frame_generation=off`, `LARP_ANTILAG2=1`) in [docs/amd-refined-changes.md](docs/amd-refined-changes.md):

| Milestone | Windows | Avg / Med FPS | Min FPS | `>= 29.5 fps` | `med p99` / `max p99` | `med longest` / `max longest` |
|---|---:|---:|---:|---:|---:|---:|
| Stage 1 (`cbcf4c9`) | — | 28.56 / — | — | 41.2% | — | 1 × 814.7 ms stall |
| Stage 1b (`e9c7045`) | — | 29.47 / 30.00 | — | 71.2% | — | 0 pipeline stalls |
| Phase 1 (`bc720c0`) | 51 | 29.68 / 30.00 | 28.2 | 84.3% (43/51) | 34.8 / 89.3 ms | 36.8 / 116.1 ms |
| Phase 2 (`5badef0`) | 51 | 29.75 / 30.00 | 24.6 *(entry)* / 28.6 | 88.2% (45/51) | 34.5 / 68.8 ms | 35.0 / 691.8 ms *(entry)* |
| **Phase 3 (`806da58`)** | **56** | **29.88 / 30.00** | **28.7** | **89.3% (50/56)** | **34.5 / 55.3 ms** | **35.0 / 75.0 ms** |

---

## Quick Start & Recommended AMD Settings

1. Start from an existing **LarpCity `v1.2.4-amd`** package folder (`configure.cmd`, `series-s.cmd`, `series-x.cmd`, `bin\fsr\`, `bin\D3D12\`, `bin\shader-replace\`).
2. Build `target\release\larp.exe` (instructions below) and replace `Larp\bin\larp.exe`.
3. Recommended AMD additions in `Larp\bin\launch.ps1`:

```powershell
$env:LARP_DESCRIPTOR_STRIPES = '2'
$env:LARP_TEXTURE_AT_CACHE = '1'
$env:LARP_COPY_MEMO = '1'
$env:LARP_PIPELINE_WAIT_MS = '8'
$env:LARP_ASYNC_PIPELINES = '1'
$env:LARP_ANTILAG2 = '1'
$env:LARP_COALESCE_SENDS = '1'
$env:LARP_HEAPFEED_PRUNE = '1'
$env:LARP_MIP_BIAS = 'auto-soft'
$env:LARP_WAIT_SPIN_US = '50'
$env:LARP_RT_FAST_BUILD_TLAS = '1'
$env:LARP_RT_FAST_BUILD_DYNAMIC_BLAS = '1'
# Optional when testing FSR Frame Generation 2x:
# $env:LARP_FSR_FG_PROXY = '1'
```

*(Note: When testing FSR Frame Generation 2x, disable AMD Adrenalin's global Anti-Lag toggle for `larp.exe` if you observe alternating frame pacing.)*

4. Launch with `series-x.cmd` (16 GB+ VRAM) or `series-s.cmd` (6–12 GB VRAM). Use **`F9`** for the performance overlay and **`F10`** for live settings.

---

## Building & Testing from Source

Requirements: Windows 10/11 x64, Rust (`stable`), Visual Studio 2022 C++ Build Tools, and Windows 10/11 SDK (`dxc.exe`).

```powershell
$env:RUSTUP_TOOLCHAIN = 'stable'
cargo test --workspace --lib --locked
cargo test --package larp --locked
cargo build --release --package larp --locked
```

Copy `target\release\larp.exe` into `<Larp>\bin\larp.exe`.

---

## Reporting Bugs (`larp zip-logs`)

```powershell
& "<Larp>\bin\larp.exe" zip-logs
```

Attaches `*.log`, `options.ini`, `controls.ini`, `crashes.log`, and `settings.ini` from `logs\` into a sanitized archive (Windows usernames are stripped automatically).

---

## Credits & License

- **Original `larp` (`1c2a608`, `GPL-3.0-or-later`)** by CNF.
- **[LarpCity (`gamingwithhomie/larp`)](https://github.com/gamingwithhomie/larp)** maintainers and contributors (`v1.2.4-amd` base).
- **[`iceboerg00/larp-amd`](https://github.com/iceboerg00/larp-amd)** (`amd-4.6` FSR frame generation pacer/3-buffer `#384` and FidelityFX FG swap-chain proxy fixes).
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (`GPL-3.0-or-later`).
- **[Darner](https://github.com/tyr0nsur/Darner)** and contributors (`GPL-3.0-or-later`).
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (`GPL-2.0-only`, behavioral reference).

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
