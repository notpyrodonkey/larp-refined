# AMD Refined Technical Notes & Benchmarks (`v1.2.4-amd-custom`)

This document tracks every patch layered onto **LarpCity `v1.2.4-amd` (`15c6efc`)** in **`larpcity-AMD-refined`**, why risky changes were filtered out, and how each phase affected 1440p frame pacing on Windows AMD hardware.

---

## 1. Compatibility & Cache Design Rules

1. **Bit-Identical Shaders:** `crates/larp-shader/` and `shaders/` are kept completely untouched relative to `15c6efc` (`git diff --stat 15c6efc -- crates/larp-shader` is empty). Warm shader caches (`created-shaders.bin`) and compiled pipeline blobs carry straight over from `v1.2.4-amd`.
2. **Manifest Safety (`RUNTIME_ONLY`):** All newly added runtime switches are listed in `RUNTIME_ONLY` inside [`crates/larp-gpu/src/pipeline/manifest.rs`](../crates/larp-gpu/src/pipeline/manifest.rs) (`21` total keys), ensuring toggling them in `launch.ps1` never invalidates `warm-manifest-v1.bin`:
   - `LARP_ASYNC_PIPELINES`
   - `LARP_OPT_SKIP_UNTOUCHED_LISTS`
   - `LARP_RT_FAST_BUILD_TLAS`
   - `LARP_RT_FAST_BUILD_DYNAMIC_BLAS`
   - `LARP_COPY_ENHANCED_BARRIER`
   - `LARP_SWAP_BUFFERS`
   - `LARP_FSR_FG_PROXY`
   - `LARP_FSR_SWAPCHAIN_VERSION`

---

## 2. Included Optimization & Fix Stack (`15c6efc..806da58`)

### Compiler, CPU & Audio Foundation (`Stage 1` + `Stage 1b`)
- **Build Optimization (`#644` + `#2100`):** `x86-64-v3`, fat LTO, `codegen-units=1`, AVX2 `D3D12MA`, keeping `mimalloc` (`b1b38d5`).
- **Thread & Audio Scheduling:** CCD/E-core placement for DirectStorage & XMA decoding (`#2256`), Pro Audio MMCSS thread class (`#654`), APU/XMA buffer reuse + denormal flushing (`#1143`), and `LARP_WAIT_SPIN_US` support (`50 µs` recommended).
- **Pipeline & Submit Path:**
  - Copy-queue uploads (`small_and_heap_send`) kicked before `texture_send` (`#2253`).
  - Untouched empty command list skip (`#1230`).
  - `execute_own` fast path + backbuffer barrier skip (`#1448`).
  - Non-lasting async gameplay pipelines (`#2673`, `LARP_PIPELINE_WAIT_MS=8`, `LARP_ASYNC_PIPELINES=1`) eliminating steady-state shader-compile stalls.
  - Pre-submission `GRAPHICS` helper list coalescing (`#2581`, `LARP_COALESCE_SENDS=1`) and fed-heap duplicate copy pruning (`#2565`, `LARP_HEAPFEED_PRUNE=1`).
  - Mip pre-creation off submit thread (`#2694`), 1 MiB watch bucket indexing (`#2252`), `Lasts`/`BuiltPool` split (`#1712`), and VRAM-local `Ready::counts` (`#2335`).

### Descriptor & Tail-Latency Polish (`Phase 1` + `Phase 2`)
- **Descriptor Scratch & Rebuilds (`#2776`, `#2891`, `c569f56`, `bc720c0`, `d7f9d66`):** packs descriptor list words in command-list scratch, skips redundant slot naming, and records pending descriptor work while rebuilding entries.
- **Safe Subset of `#2886` (`5badef0`):**
  - Batched reaper COM drops (`retire_release_batch` + `256 MiB` partial `REAPER_BYTE_BUDGET` admission) across `host.rs`, `descriptor/host.rs`, `heapfeed.rs`, `resource.rs`, `rt.rs`, `sparse.rs`, and `texevents.rs`.
  - Incremental `sweep_table_incremental` in [`descriptor/stage.rs`](../crates/larp-gpu/src/descriptor/stage.rs) (`1/4` allocated pages per sweep via wrapping cursor, skipping `ranged.lock()` when `range.is_none()`, batched `Order::retire_batch`).
  - `LOOSE_LEN` lock-free idle fast path & `16 MiB` chunked releases in [`shadow.rs`](../crates/larp-gpu/src/shadow.rs).
  - Narrowed `CARD_WORK` / `submitted` locks and unlocked `self.sweep(late)` in [`host.rs`](../crates/larp-gpu/src/host.rs).
  - **Excluded intentionally:** `watch.rs` (`ActiveWriteGuard`/`Condvar` rewrite) from `#2886`, which carried `CHANGES_REQUESTED` concurrency risk upstream.
- **Opt-in Ray-Tracing `PREFER_FAST_BUILD` (`#2814`, `5badef0`):** [`rt.rs`](../crates/larp-gpu/src/rt.rs) adds `LARP_RT_FAST_BUILD_TLAS` and `LARP_RT_FAST_BUILD_DYNAMIC_BLAS` to cut per-frame RT structure build cost without affecting static BLAS quality.

### Remaining Micro-Lows & AMD FSR Frame Generation (`Phase 3`, `806da58`)
- **`#2593` (AMD `COPY`-queue barrier safety):** skips single-list `D3D12_BARRIER_TYPE_GLOBAL` enhanced barriers on `COPY` queues on AMD (`0x1002`) by default (`LARP_COPY_ENHANCED_BARRIER` opt-in).
- **`#2999` (Placed heap sizing):** sizes `ReadBack` and `Shared` placed heaps at `32 MiB` instead of `128 MiB`, reducing idle memory backing pressure late in long sessions (`heaps.rs`, `copystat.rs`).
- **`#2165` & `#2214`:** precomputed per-slot `input_ranges` for rectangle draws (`pipeline/host.rs`, `draw.rs`, `primitive.rs`) and single-pass coverage check + insertion in clustered copy planning (`host.rs`).
- **Finalized `amd-4.6` FSR Frame Generation (`b4cab91` + `LARP_FSR_FG_PROXY` + `#2438`):**
  - `b4cab91` (`#384`): pacer-only `Present` (`SHOWING` lock separated from `PRESENTING`), 3 swap-chain buffers (`LARP_SWAP_BUFFERS`), and release-mode FG wait logging (`dlssfg::line`).
  - `72e34e0` + `2d8dbef` + `7c64f48` + `7fdb03c`: opt-in AMD FidelityFX FG swap-chain proxy (`LARP_FSR_FG_PROXY=1`), Windows swap-chain ownership handoff, `3.1` safe default under proxy for RX 9000, HDR-preserving UI callback (`planes::record_to`), and overlay multiplier.
  - `#2438`: safe fence timeout deferral and post-submit failed signal retention in `dlssfg.rs` and `host.rs`.

*(Upstream PRs deliberately **excluded** due to unresolved `CHANGES_REQUESTED` reviews at snapshot time: `#2951`, `#2952`, `#2885`, `#2883`, `#2505`, `#2791`, `#2712`.)*

---

## 3. Benchmark Progression (`2560x1440`, FSR Ultra Quality, `30 fps` Cap)

All measurements from live gameplay sessions (`play.log`, `LARP_ANTILAG2=1`, `frame_generation=off`, active-play windows with `draws > 1000`):

| Build | Commit | Active Windows | Avg / Med FPS | Min FPS | `>= 29.5 fps` | `med p99` / `max p99` | `med longest` / `max longest` | Avg CPU Prep |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 | `cbcf4c9` | — | 28.56 / — | — | 41.2% | — | 1 × 814.7 ms stall | — |
| Stage 1b | `e9c7045` | — | 29.47 / 30.00 | — | 71.2% | — | 0 pipeline stalls | — |
| Phase 1 | `bc720c0` | 51 | 29.68 / 30.00 | 28.2 | 43/51 (84.3%) | 34.8 / 89.3 ms | 36.8 / 116.1 ms | 2.79 ms |
| Phase 2 | `5badef0` | 51 | 29.75 / 30.00 | 24.6 *(entry)* / 28.6 | 45/51 (88.2%) | 34.5 / 68.8 ms | 35.0 / 691.8 ms *(entry)* | 2.74 ms |
| **Phase 3** | **`806da58`** | **56** | **29.88 / 30.00** | **28.7** | **50/56 (89.3%)** | **34.5 / 55.3 ms** | **35.0 / 75.0 ms** *(55.6 ms steady)* | **2.79 ms** |

Key Phase 3 (`806da58`) session metrics:
- **0 / 56** active-play windows below `28 fps` (`1 / 56` below `29 fps`).
- **Frame-to-frame delta:** `0.60 ms` median (`1.70 ms` median p95).
- **Cache state:** `88,663` listed / `6,190` loaded with blob / `82,888` skipped / `0` created without blob / `0` shader misses.
- **VRAM / RAM (end of run):** `10,709–10,728 MB` of `12,753–12,766 MB` budget; `10,893 MB` process private resident.

---

## 4. Testing FSR Frame Generation (`2x`)

With the 30 fps base locked down, two clean paths are available when enabling `frame_generation = 2x` (`frame_generator = fsr` in `settings.ini` or `F10`):
1. **Default Pacer + 3 Buffers (`b4cab91`):** Leave `LARP_FSR_FG_PROXY` unset. All presents go through the pacer thread on 3 swap-chain back buffers.
2. **AMD Native FidelityFX Swap Chain:** Set `$env:LARP_FSR_FG_PROXY = '1'` in `launch.ps1`. Hands the swap chain directly to AMD's FidelityFX frame interpolation swap chain (`3.1` default unless `LARP_FSR_SWAPCHAIN_VERSION` / `LARP_FSR_FG_VERSION` overrides it).

In both modes, if you experience alternating short/long frames under FSR FG, disable **AMD Adrenalin global Anti-Lag** for `larp.exe` (`amd-4.6` release note) and rely on `LARP_ANTILAG2=1` cleanly.
