# inFAMOUS Second Son on the bbport core (branch `issn`)

Goal: run inFAMOUS Second Son (CUSA00223 / CUSA00004, update 01.07) on bbport's translation core
(in-place guest memory, GPU-written fences, translated command processor, two-stage draw pipe)
instead of issn_pc's shadPS4 video core (page-fault write tracking, VRAM mirrors, CPU readbacks).

Base: bbport 0.7 (`0fc2921`). Source of the game-specific parts: issn_pc `4c73f69` (branch `issn`).

## Why bbport's runtime, not issn_pc's

bbport's in-place memory needs guest memory the GPU driver can import. issn_pc maps the guest
range as views of one pagefile section (`CreateFileMapping2` + `MapViewOfFile3`); drivers import
private `VirtualAlloc` memory, not section views (`src/runtime_memory.c` here, "private memory
placed where the game maps it"). So `src/runtime_memory*` stays bbport's; issn_pc's runtime code
moves on top of it.

## Milestones

| # | Milestone | Done when |
|---|---|---|
| M0 | bbport builds natively in MSYS2 CLANG64 | `bash build.sh` gives `out/bb-probe.exe`; Bloodborne still boots |
| M1 | Second Son's OS calls | every import of the 01.07 eboot resolves (no `missing import` lines at load) |
| M2 | Boots, no profile | `BB_GAME_PROFILE=none`, reaches the title screen; image may be wrong |
| M3 | Async compute as Vulkan queues | 0 `DrainDrawPipe(ReasonCompute)` per frame in a particle fight; same image |
| M4 | Second Son profile | `gpu/games/infamous.cpp`: allocator hooks, dynamic writers, host-only allocations; `0 write faults/s` on buffers in the city |
| M5 | Readbacks in place | exposure, particles, probe walk correct with no readback copies; issn_pc's late-read / ToD rescue removed where no longer needed |
| M6 | Parity with issn_pc's features | menu, hooks (FOV, mouse aim, view distance), upscalers, shader seed as recipe pack |
| M7 | Measured faster | city route vs issn_pc 0.3.7.4 on the same PC: FPS, p99 frame time, worst frame |

### Status (2026-12-03)

- **M0 done.** `bash build.sh` in MSYS2 CLANG64 builds `out/bb-probe.exe` (LTO off while porting).
  Three fixes were needed: the `-include` of `bbport_win32.h` broke on a path with a space; xbyak
  added as a submodule (no MSYS2 package); FSR-Vulkan patch 0003 (`ffxVkShaderOverride`,
  `ffxVkJobMark`), which bbport 0.7 uses but never committed. Bloodborne 1.09 boots from it
  (RTX 4050 Laptop, NVIDIA 621.40): title screen at vblank 60 FPS, p99 17.2 ms, 0 write faults/s.
- **M1 measured.** bbport's own `scripts/prepare.py`, `link_libc.py`, `link_modules.py` convert
  Second Son's eboot unchanged (`BB_SKIP_GAME_CHECK=1`): 466 imports, libc and Fios2 linked,
  402 left to the runtime. A run with the GPU on and `BB_LIST_UNRESOLVED=1` leaves **53**
  unresolved, all implemented in issn_pc's runtime; every Gnm and VideoOut import resolves in
  bbport's GPU library. (`--cpu-only` lists 98 more: Gnm/VideoOut register only in `bbgpu_init`.)
  First stop: `sceLibcHeapGetTraceInfo` (libSceLibcInternalExt), called during libc init.
- **M1 done.** The 53 are ported from issn_pc (`runtime_eventflag.c`, `runtime_videodec.c`,
  `runtime_issn107.c` as they are; PlayGo, NpTrophy, SafeArea, SaveDataDialog result, NetCtl,
  Http timeouts, module info, unwind stops, pad light bar merged into bbport's files); their NIDs
  went into `import_names_extra.inc` (bbport looks imports up by name). **0 unresolved.**
- **ISA rewrite ported** (issn_pc's `cpu_check`, `isa_rewrite`, `isa_emulate`,
  `scripts/isa_rewrite.py`, which now also reads bbport's `BBPROBE5` image). `run.py` builds
  `out/isa-rewrite.bin` when the image changes (needs `pip install iced-x86`) and passes
  `--isa-rewrite`; bb-probe uses it only when the CPU lacks a set. Second Son 01.07: 1915 sites,
  96 SSE4A; on the Intel target all 96 rewritten (23 jmp, 73 relocated), 0 skipped. bbport's
  own CPU check still stops on missing MOVBE/BMI1/LZCNT (issn_pc rewrites those too).
- **M2 done: title screen** (`BB_GAME_PROFILE=none`, no hooks): "inFAMOUS SECOND SON / Continue"
  drawn correctly, 42–48 frames presented a second, stable over minutes. What it took:
  - **"The disc or Hard Disk Drive is corrupt"** (the stall seen first: the game shows that
    MsgDialog and spins forever). A `pread` into a guest page the GPU layer protects fails on
    Windows with `ERROR_NOACCESS`, which bbport's `SetErrnoFromWin32` turned into EIO; the read
    path retries only on EFAULT (touching the pages first). Mapped to EFAULT
    (`gpu/platform/win32/posix_files.cpp`): a bbport bug on Windows, any game.
  - **Red-zone guard** from issn_pc (`src/redzone_guard.h`): the text/sprite quad builder at
    0x1cf4e0 keeps a pointer below rsp, which a write-trap exception frame overwrites on
    Windows (null write at 0x1cfaaf, nondeterministic). Stubs in a page after the image.
  - Diagnostics kept: MsgDialog text in the log; `BB_FILE_TRACE=1` names failed file calls;
    `tools/win-sampler` samples up to 512 threads (the game has ~100).
  - "GPU stall report" during the first minute is NVIDIA compiling pipelines on the command
    thread (no shader cache yet), not a hang.
  - Still open: 1D BC1/BC4/BC5 images unsupported (`image.cpp:378`); stencil test_val warning
    spam; Bloodborne's menu/frame-pacer hooks do not match (expected with no profile).
- In-place guest memory initialises on NVIDIA here: `VK_EXT_external_memory_host`, alignment
  4096, chunk buffers, no sparse arena.

### Baseline on the target PC (RTX 4050 Laptop 6 GB, Intel 12 threads, 2026-12-03)

- **issn_pc 0.3.7.4** (`issn-windows/user/last_run.log`): performance mode *office* (LOD 0.5,
  quarter-resolution particles, half the pedestrians), render 1120x632 → 1688x950 window. City:
  **22–27 FPS, worst frames 50–250 ms** (one 625 ms); ~90 FPS only at the start. Low resolution
  and office mode do not lift it: CPU-bound. Intel CPU lacks SSE4A: 96 EXTRQ sites rewritten,
  277 M executions in the session — **`isa_rewrite` is required for M2 on this PC**, bbport has none.
- **bbport 0.7, Bloodborne** (`logs/20261203_171007.*`, BB_FPS=60): native 1080p (FSR 3 as AA,
  1920x1080 → 1920x1080). Yharnam: **30–40 FPS**, frame time median 33.3 ms (vsync: two vblanks),
  p90 50 ms. Port's GPU command thread idle 65–77%, write-fault time median 0 ms: the port's CPU
  side has headroom; the limit is the GPU at native 1080p. ~35 k write faults/s at peaks
  (streaming), cheap here.
- New Game intro movie crashed once at ~200 FPS (DL_PANIC "Mutex is not initialized"): bbport's
  AvPlayer race, not fully fixed by its synchronous StateReady; BB_FPS=60 avoids it.

M7 compares at the same internal resolution and detail on this PC.

The 53, by library: kernel 14 (event flags, PRT aperture, Neo mode, time zone, module info),
PlayGo 7, Videodec 6, Np 6, Http 5, ErrorDialog 4, NpTrophy 3, SystemService 2, NetCtl 2,
SaveDataDialog 1, Pad light bar 1, LibcInternalExt 1, DiscMap 1.

Every change: A/B in one run behind a toggle bit, result written here; a change that loses is
deleted, not kept behind a switch.

## M1 inventory: runtime exports only issn_pc has (121)

| issn_pc file | Count | What |
|---|---|---|
| `runtime_services.c` | 62 | sce::Json (15), Http/Https (4), MsgDialog (4), NpScore/NpTus/NpWebApi/NpTrophy (21: offline answers, Paper Trail), PlayGo (8), SaveDataDialog (5), SystemService (4), NetCtl (2) |
| `runtime_issn107.c` | 20 | what update 01.07 calls: ErrorDialog, Neo mode, Np*A, PRT aperture, unwind module info |
| `runtime_eventflag.c` | 7 | event flags (new file) |
| `runtime_videodec.c` | 6 | Videodec (new file; FFmpeg) |
| `runtime_kernel.c` | 8 | setcontext/sigreturn, argc/argv, module info |
| `runtime_pad.c` | 5 (+4 key names) | light bar, pad handle |
| `runtime_savedata.c`, `runtime_ajm.c` | 2 | TransferringMount, MP3 frame parse (`runtime_mp3.c`) |
| `cpu_check.c`, `isa_rewrite.c`, `isa_emulate.c` | — | MOVBE/F16C/BMI1/LZCNT/SSE4A rewrite (not exports: loader) |

Game hooks (`src/*_hook.h`, ~1.2k lines): actor, cheat, damage, dash, exposure, FOV, hero, mouse,
orb, Paper Trail, view, redzone guard. These patch the eboot; they move as they are, except
`exposure_hook.h`, whose mailbox is read by the GPU side (see below).

## GPU interface: issngpu_* that bbgpu lacks

| issngpu | Plan |
|---|---|
| `apply_game_patches`, `mark_game_main_thread` | axylpup's core patches (particle late read): re-evaluate at M5; likely dropped |
| `cpu_write` (write merge, file reads) | not needed: no buffer write traps in place; file reads touch pages first (bbport) |
| `dump_gpu_state`, `frame_count` | watchdog: map to bbport's frame stats |
| `exposure_mailbox`, `exposure_attached` | M5: exposure read in place |
| `choice_begin/poll`, `note_game_saved`, `note_trophy` | UI: on bbport's overlay (`overlay_banner`, trophies) |
| `mouse/pad sensitivity`, `spray_pose`, `saved_key_map` | input: on bbport's pad filters (`add_pad_filter`) and settings |

GPU-side Second Son code in issn_pc `gpu/shim/issn_*.cpp`: overlay, settings, exposure, orbs,
actors, view, region/LOD, perf stats. Graphics-core workarounds (readback diff, reclaim, futex,
submit-lock heal, write log) are not carried over unless M2–M5 show the same problem.

## Known gap: shader recompiler correctness for Second Son

issn_pc's `gpu/VENDOR.txt` lists recompiler fixes bbport lacks, taken from AYOUB1080p's build and
upstream shadPS4 after b4e7ae7: legacy multiply in V_MAC/V_MAD_LEGACY_F32, 1D image atomics,
WaveMemoryBarrierPass and multi-wave LDS barriers (the game's compute relies on 64-lane GCN waves
in lockstep: workgroups wider than the host subgroup need barriers), FORCE_UNNORMALIZED S#,
append-buffer lane offset, V_TRUNC_F64 / V_MIN_F64, geometry invocation count, readlanes before
tessellation/ring passes, default sampler for undefined S# fields. Needed at M2 (particles,
smoke, lighting); each one a separate commit with the frame it fixes.

Test dump: `G:\Games\issn-pc\CUSA00004`, eboot sha256 `2d1ca796…39ab` = 01.07 (its param.sfo
is a DLC's; issn_pc checks the eboot hash, not APP_VER).

## Known gap: async compute

bbport runs ASC queues as coroutines on the GPU thread and drains the A/B draw pipe on every ASC
packet (`docs/SHADPS4_EXIT_PLAN.ru.md` §3.1, §5). Bloodborne sends none; Second Son sends them
every frame. M3 replaces that with a compute queue per guest ASC queue and timeline semaphores for
cross-queue labels and `WAIT_REG_MEM` (bbport's own planned step 1, §7).
