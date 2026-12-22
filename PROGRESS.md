# Iron Phoenix native PC port — progress log

## Goal
Run Iron Phoenix (Xbox, XDK 5849, internal name "XBlade", title id 0x53410003) as a native
Windows game with modern rendering (high res / widescreen / high fps).

## Current status (branch `gtx1060`, 2026-12-20)
Steam Deck (Proton, SteamOS) crash/hitch fixes, 2026-12-19/20 (Deck numbers: scripted Yama Hall fights,
Game Mode; Windows GTX 1060 Yama Hall unchanged at 60.0 fps after each change):
* `vp.c voice_work_dispatch` waited once on `work_finished` and asserted all workers were done;
  condition waits return spuriously (far more often under Wine) -> abort (exit 3). Now loops on
  `workers_pending`.
* ISR delivery (ke.cpp): a dispatch-lock holder blocked entering `g_int_lock`, or polling
  KeQuerySystemTime / the stall exports, now counts as stopped at a safe point (it parks on
  `g_int_lock` while an ISR waits). Every emulated MMIO access (patched-site stub and first-fault
  handler, cpu/mmio.cpp `ke_interrupt_safe_point`) is a safe point too: DSound spins at DISPATCH_LEVEL
  reading the APU FIFO free count, and under Wine that loop sits in host MMIO code where freezes
  rarely landed (ISR wait 12.3 -> 0.2 ms; 50-150 ms hitches gone; concurrent-ISR fallbacks 117 in
  5 min -> 2 in 12 min). "isr" stats line has a "parked" count; failed freeze points are logged (capped).
* Crash at 0x261118 (DSound ISR, NULL voice slot): apu.c `update_irq` re-derived FETINTSTS from
  FECTL on every call, so the front-end trap interrupt acted as a level; the ISR's ISTS ack while
  still trapped re-raised it and the same idle voice was notified twice, the second time after
  DSound had freed the slot (also: HALTED was mistaken for TRAPPED). FETINTSTS is now raised once in
  `fe_method` when SE2FE_IDLE_VOICE traps; `XB_APU_LEVEL_TRAP=1` = old. Deck: old crashed after
  ~90 s, new ran 16 min with 0 of 18 notifications repeated, 59.9 fps.
* Diagnostics: `XB_RING=1` event ring (APU FE trap reads/writes, PIO methods, idle-voice reports,
  ISR entry/exit, detours on DSound's voice-slot free / stop timeout / idle notify / stop
  completion), written by the crash handler and `--dump-after`. A crash in Xbox code also logs how
  the running ISR was admitted (`ke_isr_crash_info`) and dumps all threads.

GTX 1060 / i5-7500 pass (2026-11-21/22, [docs/GTX1060_PROGRESS.md](docs/GTX1060_PROGRESS.md)): the
4-thread CPU, not the renderer, was the limit (game thread spinning on occlusion results, APU at
real-time limit). Fixed: SSE2 float conversion and libsamplerate `lrint`, HRTF history buffer, DSP
interpreter fast paths, occlusion wait instead of spin (`XB_VIS_WAIT=0` = old), conservative depth
for emulated `gl_FragDepth` (`XB_NO_CONSERVATIVE_DEPTH=1`), asynchronous log (`XB_LOG_SYNC=1`),
background shader compiles (`XB_SHADER_ASYNC=0`), Vulkan occlusion queries inside the render pass
(`XB_VK_QUERY_OUTSIDE_RP=1`). New `frames:` log line (exact flips, worst gap) and
`perf_maps.py --ordinary` (HLE bridges off). Matrix 4: all 14 arenas 59.74-60.03 fps mean, two
2 s intervals below 58 in total. Vulkan: Warship 33 -> 40 fps (blocking submits remain). Intel untested.

## Status at the start of this branch (`main`, 2026-11-21)
Firm-60 progress (the `fastpath` work, now on `main`; details and numbers in
[docs/RENDERER_INVESTIGATION.md](docs/RENDERER_INVESTIGATION.md#driver-thread-findings-2026-11-21)):
the OpenGL renderer thread was waiting on NVIDIA's threaded-driver worker; any call needing a
reply (glGenQueries, glMultiDrawArrays, glFinish, glFenceSync, query reads) absorbed the backlog,
so the PROF scopes blamed our own code. Measure with `XB_GL_CALL_PROFILE=1` ("gl calls:" line,
per-function time on the renderer thread) and `--profile S,N` + `XB_PROFILE_GPU_ONLY=1` (1 kHz
samples of the renderer thread only). Fixed: query-object pool, glDrawArrays loop instead of
glMultiDrawArrays, fence-based flip stall, lazy glActiveTexture, cached buffer bindings, dirty
check memo, program-dirty only on change, incremental vertex-constant uploads, late occlusion
results by default (`XB_OCCLUSION=exact` = old), bulk method handlers. Warship heavy phase
26-34 -> 59-60 fps (71-83 at --hz 120); Castle Entrance pre-spawn overview (4,500 draws/frame)
18 -> 53-56; all 14 arenas 59-60 in two full matrices (`tools/perf_maps.py --mode off`).
Steam Deck fixes branch merged (SteamOS crash/hang, ISR, audio). Each change has a kill switch
(see the doc). Vulkan unchanged (~30 fps on Warship). Tried and reverted: unlocking pfifo during
report reads, write-watch epoch pre-scan (no gain). GTX 1060 / Deck / Intel untested - next step
is a build for the user to run there (`XB_GL_CALL_PROFILE=1` logs help attribute driver cost).
Open: Castle Entrance pre-spawn overview (53-56 fps, ~4,500 draws/frame); Vulkan per-submit waits;
results on the other target machines.

## Checkpoint history (newest first)

Firm-60 diagnosis (2026-11-21): the busiest OpenGL scenes saturate the serial
graphics worker. Night Demon Warship's heavy frames took about 30 ms with
roughly 1,400 draw batches per frame. The old Castle Entrance 18 fps sample
was on the pre-spawn spectator view, which submitted over 4,500 draw batches
in one frame. See the latest measurements and resume notes in
[docs/RENDERER_INVESTIGATION.md](docs/RENDERER_INVESTIGATION.md#firm-60-investigation-2026-11-21).

Desktop controls checkpoint (2026-11-15): gameplay-only mouse look and requested
mouse/button/modifier mappings are implemented. Enter confirms menus; Esc backs
out; either pauses gameplay. Held-key context/focus latches and an Alt+Enter guard
prevent accidental second actions. Both builds, native input tests and 30 Python
tests pass. A live Yama Hall run verified gameplay/pause/Settings/back/resume
states. This session has no foreground desktop, so physical capture/camera feel
and focus transitions still need interactive testing. Details, binary hash and
resume checklist: [docs/DESKTOP_INPUT_PROGRESS.md](docs/DESKTOP_INPUT_PROGRESS.md).

Host texture-state checkpoint (2026-11-15): actual GL stage/target bindings and
per-object anisotropy now have a bounded state snapshot, driver verification and
a kill switch. All 14 available arena scenes passed, including ten transitions
and 2,143,704 sampled GL state checks. Ordinary-play Castle fast/reference both
held 59--60 fps; texture setup measured 0.681 / 0.815 us per callback. This cuts
driver calls but does not establish uncapped FPS gains or firm 60 across maps.
Both builds, 30 Python tests and four native tests pass. Content/alias checks
remain active. Details and next constant-packet boundary:
[docs/TEXTURE_STATE_PROGRESS.md](docs/TEXTURE_STATE_PROGRESS.md).

Multi-map regression investigation (2026-11-15): the user's Yama Hall/Summoning
Altar 1 fps report revealed owned-buffer cache thrashing (55 GB uploads and
43,008 evictions). Capacity buckets, recent-frame protection and per-frame work
budgets now fall back to the existing vertex path instead of churning. All 14
available arena scenes now have runtime coverage: an 11-map continuous session
plus mode-specific checks. The reported maps recovered without recurrence of
1 fps; normal-session windows recorded Yama Hall 51--60 and Summoning Altar
45--60 fps. Firm 60 remains unmet, with other-map dips recorded explicitly.
Both builds, 28 Python tests and three native tests pass; progress is in
[docs/MULTIMAP_PROGRESS.md](docs/MULTIMAP_PROGRESS.md). The earlier one-map
checkpoint below must not be treated as broad map validation.

Owned vertex-buffer checkpoint (2026-11-15): bounded OpenGL GPU ranges have
per-draw content-shadow comparisons and sampled GPU-readback verification.
The final Buddha Cave verifier passed 15.6 million attribute binds and 3,837
sampled GPU checks. Same-build normal/reference runs averaged 32.72 / 37.03 fps
in different encounters: no overall speedup is established, and firm 60 is unmet.
Both renderer builds, 22 Python tests and three native tests pass. This remains
independently opt-in (`run-hle-buffers.cmd`); ordinary launchers keep it off. See
[docs/HLE_BUFFER_PROGRESS.md](docs/HLE_BUFFER_PROGRESS.md).

Resource/state checkpoint (2026-11-15): observed resource identity revisions and
owned vertex-input deltas are implemented. Native preparation retains SDK general
state processing and replaces vertex-input command generation on tested draws;
legacy resource allocation/content coherence is still active. See
[docs/HLE_RESOURCE_PROGRESS.md](docs/HLE_RESOURCE_PROGRESS.md). No speedup or
firm-60 achievement is established; `run-hle-resources.cmd` is independently opt-in.

Indexed HLE checkpoint (2026-11-15): runtime audit found heavy direct indexed
coverage in Buddha Cave. Owned indexed packets now bypass guest index-payload
generation/decoding, with 3.2 million original-stream comparisons matched and
full gameplay runs on GL and Vulkan. See
[docs/HLE_INDEXED_PROGRESS.md](docs/HLE_INDEXED_PROGRESS.md) and `run-hle.cmd`.
Firm 60 remains unmet; direct resource/state ownership is the next boundary.

High-level bridge checkpoint (2026-11-15): opt-in DrawVerticesUP host packets now
render menus and Buddha Cave, with original-packing conformance and fallbacks.
See [docs/HLE_D3D8_PROGRESS.md](docs/HLE_D3D8_PROGRESS.md) for tests, measured
limits, launcher and the next frontend boundary. This remains hybrid rendering;
the firm-60 goal and complete high-level state/resource replacement are open.

Renderer investigation (2026-11-15): user-reported Vulkan regression reproduced
in Buddha Cave. CPU timing, resolution probes and a post-window stack sample
are recorded in [docs/RENDERER_INVESTIGATION.md](docs/RENDERER_INVESTIGATION.md).
OpenGL remains the ordinary-play baseline. A high-level D3D8 frontend is assessed
as a justified prototype, not a completed renderer or a promised 60 fps solution.

Vulkan continuation (2026-11-14): a separately selectable Vulkan backend now
builds and runs a full scripted match on RTX 2070. Reproduction, measurements,
remaining feature gaps and next steps are in [docs/VULKAN_PROGRESS.md](docs/VULKAN_PROGRESS.md).
The 60 fps performance goal remains unmet; retain the OpenGL fallback.

## Architecture (decided 2026-10-11)
Xbox code is 32-bit x86 -> it runs natively, no CPU emulation.
- `build/ironphoenix.exe` = 32-bit exe, image base 0x10000. `src/reserve.S` + section merging
  (see build.sh) reserve 0x11000-0x4B0000 inside our own image; default.xbe sections are copied
  there at their original VAs. Our code lives above 0x4B0000.
- **Hybrid header page** at 0x10000: XBE header (0..0xBE4) + 'MZ' + e_lfanew=0xC00 + copy of our
  PE NT headers at 0xC00 (Windows/DLLs keep reading PE headers through the module base!).
- Kernel: 145 xboxkrnl imports reimplemented in `src/kernel/*` (thunk table at 0x30b900 is
  filled by xbe_resolve_kernel_imports). Unimplemented ones fall back to weak logging stubs
  generated by `tools/gen_kernel_table.py` -> `src/kernel/ktable.gen.cpp`.
  build.sh fails if an implementation's stdcall arg count mismatches the stub (@N decoration).
  Some Rtl* are forwarded straight to ntdll (binary compatible) — see misc.cpp kNtdllForwards.
- fs: segment: Xbox KPCR fields read via fs:[0x20/0x24/0x28/0x58] and TLS via fs:[4] are
  patched (45 sites, `src/cpu/fs_sites.gen.inc`) into calls to stubs reading an XThreadBlock
  (fake KPCR+ETHREAD) whose pointer is in a Windows TLS slot. SEH (fs:[0]) works natively.
  Xbox TLS: block sits *below* fs:[4]; _tls_index is negative (-(size/4)).
- Timing: XAPI QueryPerformanceCounter is raw rdtsc @733MHz -> hooked to scaled host QPC.
  D3D rdtsc helper at 0x22FAA0 hooked too.
- IRQL >= DISPATCH_LEVEL = global host lock (Xbox code uses it as a single-CPU lock). DPC thread,
  timer thread (also updates KeTickCount), interrupts: ke_fire_interrupt(irq).
- Memory: Xbox physical RAM window 0x80000000 (64MB, retail layout, NV2A instance memory at top
  per MmClaimGpuInstanceMemory). Contiguous allocator in mm.cpp.
- Files: \Device\CdRom0 -> --game dir, \Device\Harddisk0\PartitionN -> --save dir\PartitionN.
- HLE hooks (JMP at function entry, symbols from XbSymbolDatabase -> src/symbols.gen.h):
  input (XInitDevices/XGetDevices/XInput* -> host XInput + keyboard), XMountUtilityDrive,
  XNetStartup/WSAStartup (offline).

### Graphics decision (2026-10-11)
Game makes ~500 calls to 127 D3D functions, almost no inline pushbuffer use. Chosen approach:
**virtual NV2A** — game's own D3D8 lib runs natively; we emulate the GPU (MMIO at 0xFD000000 via
PAGE_NOACCESS + VEH instruction decode; PFIFO/PGRAPH/PCRTC...), porting xemu's
hw/xbox/nv2a (pgraph + OpenGL renderer) out of QEMU. Dirty tracking of guest RAM via
MEM_WRITE_WATCH/GetWriteWatch. Resolution scaling from xemu's surface scale.
Audio (later): DSound pokes APU MMIO 0xFE820000 directly -> HLE DSound (or LLE via xemu APU).

## Layout
- `extracted/`  full ISO contents (tools/xiso.py). default.xbe here. Run with --game ../extracted
- `src/`        runtime sources. `build.sh` builds `build/ironphoenix.exe` (incremental).
- `tools/`      xiso.py, xbe.py, xdis.py (disassemble VA), find_fs_patches.py, gen_*.py
- `toolchain/`  llvm-mingw 20261006 (bin/i686-w64-mingw32-clang++)
- `third_party/` XbSymbolDatabase (CLI built to bin/), Cxbx-Reloaded (reference only)
- `notes/`      symbols_raw.txt (450 XDK symbols), kernel_imports.txt, kernel_sigs.json, ...
- Git repo root = `port/` (2026-11-08). Game files, build/, toolchain/, bin/, scratch/, reference repos
  (Cxbx-Reloaded, dsp56300-ref) are gitignored. libsamplerate/nv2a_vsh_cpu/xxHash/XbSymbolDatabase are
  submodules. CI: .github/workflows/build.yml (windows-latest, downloads llvm-mingw, `nightly` release (overwritten)
  on every push to main). Generated files (symbols.gen.h, ktable.gen.cpp, fs_sites.gen.inc) are committed
  because CI has no game XBE.
- Run: `cd build && ./ironphoenix.exe --game ../extracted --save ./save [--scale N] [--aspect 16:9|4:3]
  [--stretch-ui] [--hz N] [--fullscreen] [--novsync] [--renderer opengl|vulkan] [--mouse-sensitivity X]
  [--no-mouse-capture] [-vk] [-vf]`
  (-vk kernel log, -vf file log) -> build/ironphoenix.log
- Python: capstone installed (pip --user -i https://pypi.org/simple)
- NOTE: bash heredocs in this environment eat backslashes; write C files with the Write tool.

### GPU port details (2026-10-11)
xemu nv2a copied to `src/nv2a/` (pfifo/pgraph/gl/glsl + register blocks). Compat layer in
`src/nv2a/compat/` (nv2a_compat.h = QEMU/glib subset; qemu_win32.c threads/timers; glo_wgl.c =
WGL offscreen contexts; glad GL 4.6 loader in third_party/glad). `nv2a_host.c` replaces xemu's
nv2a.c: MMIO 0xFD000000 trapped (cpu/mmio.cpp VEH decoder; also emulates in/out port I/O),
RAMIN = plain RAM at 0xFD700000, IRQ thread -> ke_fire_interrupt(3), vblank thread 60Hz,
dirty tracking via GetWriteWatch (RAM window allocated MEM_WRITE_WATCH), tcg_enabled()=false
(xemu's KVM path: surfaces downloaded eagerly). Presenter `src/video/present.cpp` (window,
gamma palette shader, Alt+Enter/F11 fullscreen, --scale N internal res, --fullscreen, --novsync).
Edits to xemu files: pbus.c rewritten, display.c uses surface size, pfifo.c sets ready flag,
include paths rewritten (hw/xbox/nv2a/ prefix dropped).
NOTE: python open() defaults to GBK here - always pass encoding='utf-8'.

## Status
- [x] ISO extracted, XBE parsed, toolchain, symbol DB
- [x] loader + kernel; game boots: XAPI init, T:/U:/Z: mounted, reads Script/*.cs, opens glog.txt
- [x] virtual NV2A ported (see "GPU port status" above); D3D init OK, pushbuffers processed
- [x] APU ported (src/apu, DSP interpreter; tools/patch_dsp_cpu.py + patch_dsp_trace.py re-apply
      fixes to a pristine xemu dsp_cpu.c: missing DSP56300 ops, asr bug, opcode-table shadowing bug,
      unmapped memory). WASAPI output via SDL3 shim (src/audio/audio_out.cpp). ACI model (aci.cpp).
      EEPROM audio = stereo (the AC-3 EP encoder needs EP ROM nobody emulates).
- [x] NIC ported (src/net, tools/port_nvnet.py), link down -> XNet/XOnline start like an unplugged console.
      Raw disk \Device\Harddisk0\Partition0 -> save/Partition0.img (zeros = no Live accounts).
- [x] All Xbox allocations (virtual/pool/system) come from the 0x80000000 physical window (mm.cpp).
- [x] Lock2DSurface tiled-aperture (0xF0000000) patched out (hle/fixes.cpp).
- [x] Game runs 60s+ without crashing; the INTRO MOVIE RENDERS (screenshots via --shot-every N).
- [x] (2026-10-16) Squashed picture fixed: VGA CR 0x39 (interlace) must init to 0xFF, else xemu
      doubles the display height. AvSetDisplayMode decodes resolution from the mode's CRTC index.
- [x] RAM: flat window 0x80000000..0x90000000. Low 128 MB = device RAM (write-watched, contiguous
      allocs, NV2A instance memory kept at retail 64MB-0x20000); high 128 MB = heap/pool (XAPI's NT heap
      reserves 4/8/16 MB segments and commits little - reservations would otherwise exhaust RAM).
- [x] Game runs 5+ minutes: logos, ESRB, intro movie (overlay), then the IN-ENGINE 3D ATTRACT DEMO
      renders correctly (castle courtyard, combat, textures, lighting).
- [x] Menus + full offline flow work (scripted with --input "6:start,...,62:down,66:a,..."; timing
      varies run to run). Title -> Play Offline -> Deathmatch -> Great Wall -> Kai -> Ember Sword ->
      match loads, bots join, match clock runs. (Play Xbox Live -> New Account -> launches dashboard
      = HalReturnToFirmware exit; expected.)
- [x] PERF FIXED: in-match 5 fps -> 59 fps (vsync-capped). Causes: (1) GetWriteWatch over all RAM on
      every dirty query -> now once per pfifo kick epoch (g_nv2a_kick_epoch); (2) xemu's KVM path
      downloaded ~50 render targets/frame -> now tcg_enabled()=true with *page-protection access
      callbacks* (nv2a_host.c: surfaces PAGE_NOACCESS after each pusher batch, Xbox-code fault ->
      xemu callback (lazy download) + unprotect; emulator-thread faults just unprotect; NtRead/WriteFile
      call nv2a_host_cpu_access first). mem-dirty upload check kept active.
      Tools: --profile START,SECS -> build/profile.txt, summarize with tools/symprof.py;
      "perf:" log line every 2 s (xemu NV2A counters).
- [x] Real gameplay works in real time (deathmatch, HUD, bots).
- [x] (2026-10-17) AUDIO verified: --audio-dump FILE.wav records the APU mix; levels sane, no clipping,
      plausible spectra (menu music/match sfx). build/sample_match.mp3 = 20 s in-match sample.
- [x] WIDESCREEN: the game supports it natively - with the AV widescreen flag set it builds a 16:9
      projection (anamorphic in 640x480) and keeps HUD proportions. --aspect 16:9 (default) | 4:3 sets
      both the flag and the presenter aspect. Default window 1600x900.
- [x] HIGH RES: default internal scale 3 (1920x1440) holds 60 fps; --scale 4 ~47 fps (GPU-thread bound).
- [x] PERF round 2 (all in nv2a_host.c / reports.c / display.c / present.cpp / hle/fixes.cpp):
      * GetWriteWatch in a 32-bit process: the WOW64 thunk cost scales with the *output count* passed
        (count 32768 = ~50 us even for one page). Now per-range, per-kick-epoch page stamps, exact count.
      * Occlusion queries: hook D3DDevice_GetVisibilityTestResult - a still-pending query returns that
        index's previous result (game used to spin ~50% of its time). reports.c also defers GL query
        readback (cached value per report offset, results collected when available).
      * Presenter only requests a display sync when g_nv2a_display_gen changes (flip/CRTC/overlay).
      * pgraph_gl_sync uses glWaitSync (GPU-side) instead of glClientWaitSync; presenter waits on
        g_nv2a_display_fence GPU-side.
      * Vsync via DwmFlush pacing with swap interval 0 (a vsync'd SwapBuffers throttled the emulated
        GPU's shared GL context -> 35-60 fps; now steady 60).
- [x] HIGH FPS: game time is real-time based (match clock correct at any vblank rate). --hz N sets the
      emulated vblank rate; --hz 120 gives ~75-85 fps in matches (limit = GPU thread: xemu pgraph + GL
      driver per-draw cost). Default stays 60.
- [x] (2026-10-17, user report: "random <1 s halts" + "lights flash") STUTTER FIXES:
      * 0.5 s freezes: DSound spins at DISPATCH_LEVEL waiting for a voice-off acknowledged by its ISR,
        while our ISRs needed the same global IRQL lock -> waited for DSound's 0.5 s timeout. ke.cpp now
        has g_dispatch_lock (IRQL>=2) + g_int_lock (IRQL>2). ke_fire_interrupt: TryEnter dispatch lock
        for 1 ms (normal, serialized); if still held, freeze the holder (SuspendThread while it is in
        Xbox code) and run the ISR (uniprocessor preemption semantics - DSound's ISR and DPC-level code
        share voice tables without locks, true concurrency crashed). DPCs queued by an ISR run inline
        right after it when the dispatch lock is held (no extra thread hop).
      * 50-100 ms hitches: (a) D3D's interrupt DPC read NV_PGRAPH_INTR, which took pg->lock held by
        the renderer for whole GL methods -> pgraph_read is lock-free except RDI_DATA; (b) DSound DPC
        waited for the APU frame thread's d->lock via voice_lock -> voice_lock is lock-free atomics
        (+ apu_lock_from_cpu hand-off for gp/ep writes).
      * MMIO trap-and-patch (cpu/mmio.cpp): after the first fault, an Xbox MMIO instruction (>=5 bytes)
        becomes a jmp to a per-site stub calling the emulator directly. 9 us -> ~0.1 us per access;
        GPU notify-interrupt round trip 0.15 -> 0.05 ms (~1000/s). XB_NO_MMIO_PATCH=1 disables.
      * dirty-tracking epoch now bumps only on DMA_PUT changes (user.c), not every kick; deferred
        report glFlush once per batch.
      * Result: matches run a steady 59-60 fps, no in-play hitches > 50 ms in scripted runs.
- [x] Occlusion queries: real results are smooth (logged per index). Pixel counts now round UP when
      dividing by scale^2 (small glow quads read 0 -> effects flashed). Exact results are the default
      again (fast now); XB_FAST_OCCLUSION=1 re-enables the stale-but-nonblocking shortcuts.
      Lighting flicker NOT reproduced in recordings (bonfire = natural animation) - awaiting user retest.
      Engine facts: query objects = pool 0x3c0f88 (12-byte slots, allocated at match load, stable);
      SFX/item visibility = (result != 0), tolerates late results.
      Debug env vars: XB_STALL_DUMP=s/XB_STALL_MS=ms (watchdog thread dumps + nv2a state),
      XB_IRQL_LOG (long DISPATCH holds, slow DPCs), XB_DPC_SAMPLE, XB_MMIO_SLOW, XB_VIS_LOG,
      XB_GPU_POLL (2 ms GPU idle poll), XB_MMIO_BENCH; "hitch:" log lines for >50 ms flip gaps.
- [x] (2026-10-31, user log: low fps early in rounds, occasional stutter; flicker back in fast mode)
      * Heavy maps: Buddha's Cave = last entry of Map Select (10x Down; scripted input in
        tools/inputs/buddha_cave.txt). ~1000 draws/frame, GPU-thread bound.
      * Aliasing render targets (512x256 swizzled vs 320x240 linear at the same address) were
        evicted+recreated every frame: memory_region_set_client_dirty merged the GPU's own download
        writes as CPU writes -> now only discards OS write records (nv2a_host.c). Surface up/downloads
        now scale on the GPU (NEAREST blit via cached native-size scratch textures, surface.c) instead
        of CPU expand/shrink of 9x data. Main FBO attachment state cached, unbinds deferred (fb_attach /
        fb_flush_pending). GL error/FBO asserts only with XB_GL_DEBUG=1 (validated clean).
        Great Wall 38 -> 57 fps, Buddha's Cave 38 -> ~45-54 fps (36k draws/s busy, was 29k).
      * 0.5 s freezes, second cause: the APU idle-voice notification is an FE trap + interrupt; DSound
        DPCs run *inline on the APU interrupt thread* (my earlier optimization) spun waiting for that
        very interrupt. Inline DPCs now only for NV2A interrupts (ke_fire_interrupt_ex). Also
        vp.c voice_work_dispatch skips locked voices after 2 ms instead of stalling the frame.
      * Occlusion: XB_OCCLUSION=exact (default, flicker-free) | fast (stale, caused light flicker)
        | late. exact costs little now.
      * Shader disk cache on (build/shaders + shader_cache_list, list rewritten without flushing).
      * GPU-thread phase timers: "gpu time:" log line (PROF_SCOPE in compat header).
      * Remaining: ~200-300 ms pause at the first frame of a match; per-draw cost ~25 us (rebinds,
        texture/shader binding, GL submission).
- [x] (2026-11-01, user logs: RTX 2070 three maps + GTX 1060/i5-7500 Buddha's Cave; logs kept as
      build/ironphoenix_user_rtx2070.log, build/ironphoenix_gtx1060.log)
      * Buddha's Cave still recreated 2-3 render targets per frame: 0x5c70000 is used both as a
        512x256 R5G6B5 swizzled target (ping-pong with 0x5cb0000) and a 320x240 A8R8G8B8 linear one.
        surface.c now PARKS a surface displaced by a different-layout alias (swizzle/format differ):
        GL texture kept, no readback; restored when that target is bound again. Same-layout overlaps
        still use xemu's download+invalidate. XB_NO_SURFACE_PARK=1 = old behavior. Visually A/B'd.
      * False "CPU wrote this surface" reports: GetWriteWatch reports an all-zero page as written
        when it is read after a NOACCESS->READWRITE change (Windows turns it back into a demand-zero
        page). GPU-only render targets are all zeros in RAM, so the access protection made them look
        modified -> re-uploaded on every bind for the first ~10 s of a match. Fixes: read faults now
        re-enable pages READONLY (a write faults again -> READWRITE), and a surface keeps a hash of
        its RAM from the last upload/download; a write-watch report with identical bytes is ignored
        ("memdirty N (unchanged M)" in the gpu time line).
      * Shader warm-up: cache files from another GPU/driver (copied build folder, driver update)
        used to be deleted and every shader compiled mid-game (GTX 1060 log: 85 compiles, 40-170 ms
        each, 2.7 s freeze at match start). Their ShaderState is now recompiled on the disk-reload
        thread with its own shared context during boot (313 shaders ~14 s on the 2070 machine, all
        before the title screen) and rewritten for the current driver. XB_NO_SHADER_WARM=1 disables.
      * Result (2070): Buddha's Cave busy phase ~38-49 -> ~50-60 fps; GPU thread surf_update
        ~520 -> ~160 ms per 2 s, 0 downloads/creates.
      * NVIDIA "threaded optimization" (driver default) runs a worker thread that spin-waits
        (GetExitCodeThread ~300k calls/s, ~40% of a core). Likely costly on 4-core CPUs (i5-7500).
        tools/nvprofile.c (build/nvprofile.exe get | set on|off | delete) manages an NVIDIA driver
        profile for ironphoenix.exe - NOT applied/tested yet (needs the user's OK; changes driver
        settings). Debug: XB_HOOK_GECT=1 counts the driver's GetExitCodeThread calls.
      * Profiler (--profile) now also records the direct caller of syscall stubs ("syscall stub
        returns to ..."): system-call time is over-weighted by the sampler (suspension lands there).
        Debug env: XB_MEMDIRTY_LOG, XB_FAULT_LOG (surface page faults with module/eip).
      * Remaining: ~180-200 ms pause at the first frame of a match; 2 s gap during boot logos.
- [x] (2026-11-08, user report: "some UI stretched in widescreen, some not" + "menu sound effects gone")
      * WIDESCREEN UI: the game draws all 2D in 640x480 screen space (Im2D, w == 1) and the anamorphic
        16:9 output stretches it. The devs only fixed a hand-picked set: scripts multiply some sizes by
        WIDTH_RATIO (Script/UI/UILib.cs: 0.75 when IsWideScreen()), and 4 engine HUD spots read the
        flag too. Fix: the GPU squashes every w == 1 draw on the 640x480 display surface horizontally
        to 4:3 around the center (uiSquash uniform, vsh-ff.c / vsh-prog.c / vsh.c), except passes
        whose texture stage 0 is a render target (full-screen scene composites; pg->ui_stage0_is_surface
        set in gl/texture.c). hle/fixes.cpp makes the engine's widescreen getter (0x3e4f0, flag byte
        0x364af5) return 0 so nothing is squeezed twice, and inlines the real flag read into the 3D
        camera's call (0x15cc0) so the 16:9 projection stays. Name tags are 3D billboards projected
        on the CPU (w != 1), unaffected. --stretch-ui restores the original look. (Side bars on menus:
        fixed by the full-width rule below.)
      * Shader disk cache key (xemu_version in compat/qemu_win32.c) is now "ironphoenix-glsl2":
        BUMP IT WHENEVER GENERATED GLSL CHANGES, or users' cached binaries load stale shaders.
      * MENU SOUNDS: short UI sounds (ui_06_flip_y on every cursor move, ...) never started a voice.
        XACT streams them from Z:\Sound.xwb (opened async, no FILE_SYNCHRONOUS_IO_*). Its stream
        prepare (0x2c6695) reads packet 1, then for a one-packet sound finds nothing left for packet 2
        (0x2c4f31 -> 0x2c524b), asks 0x2bcd5d whether a read is still in flight and, with none, clears
        the stream's ready bit (0x2c5269) - the sound is dropped. On hardware the read is still pending
        then. NtReadFile completed everything synchronously. Fix (kernel/io.cpp): reads on async handles
        with an explicit offset read the data at once but return STATUS_PENDING and complete 2 ms later
        on a worker thread (IoStatus, event, APC to the issuing thread); waits on such a file handle
        wait for its "no I/O pending" event (io_wait_object, ke.cpp nt_wait). Writes stay synchronous.
        Verified: voices start on every cursor move, audible transients in --audio-dump; intro movie,
        music and matches unchanged.
      * New debug switches: XB_VOICE_LOG (APU voice on/off), XB_READ_STACK=<file offset> (guest call
        stack of NtReadFile at that offset), tracepoint options TRACE_STACK=N (return addresses),
        TRACE_HEX=N / TRACE_STR=N (dump memory / string at stack slot N), TRACE_AFTER_MS=N (ignore early
        hits), TRACE_DEDUP=1 (log only register changes, per esi). tools/xref.py: call/ref finder over a
        cached linear sweep of the XBE (calls VA | refs VA | func VA).
      * (same day, follow-up) TRULY WIDESCREEN UI:
        - Full-width 2D draws stay unsquashed (gl/draw.c ui_unsquash_full_width: screen-x extent of
          an inline-array draw computed on the CPU from c0/c3/VPOFF; spans the whole width ->
          uiSquash = 1). Menu background, cloud layers, full-screen fades and bars fill 16:9.
        - HUD anchored to the screen sides: hle/fixes.cpp hle_file_override() serves patched copies
          of Script/UI/UILib.cs (adds HUDL/HUDR = -/+133) and UIHud.cs (status bar group + its AbsCoord
          children, hit combo, phoenix stone, mission item, hint/say/kill-message bands and their
          slide-in, iconX[] button cluster) from save/patched/. Each patch must match an exact count
          or the file stays original. Engine radar center x (.rdata float 0x312928, 680) -> 813.
          offset = 400*(1/s-1) in 800x600 UI units, s = (4/3)/aspect.
        - TEXTURE REPLACEMENT (src/video/texture_replace.cpp, hook in gl/texture.c): textures keyed
          by xemu's data hash. XB_TEX_DUMP=1 -> build/textures_dump/<hash>.png (upright: this game's
          UI textures are bottom-up, dump and load flip). build/textures/<hash>.png|jpg replaces
          (WIC decode, resized to k x original size, k<=8; linear textures get texScale = k).
          Menu background "bkg" = e798c2050382c4dc (512x512 DXT1, also behind the scroll screens);
          user to supply a 16:9 version (reference: E:\IronPhoenix\menu_background_4x3.png).
      * (same day, user report: Round Over paper + ink bars stretched past the scroll rollers) The big
        scroll (UIScroll.cs style 7, 840 wide: round/game over, server list) and its "brush2" row bars
        (exactly 800 wide, UI2.cs/UI.cs) tripped the full-width rule while the rollers stayed 4:3. Script
        patches narrow them to 4..796 so they stay squashed; bar ends hide under the rollers. Verified
        on Round Over + Winner screens (test: temporarily SetGameMaxTime(20) in Sn/rule_deathmatch.cs).
        Any future 2D element sized to the full 800 width is stretched to 16:9 by that rule - patch it
        the same way if it belongs to a 4:3 frame.
      * UI scripts are plain text in extracted/Script (UI/*.cs, AI*.cs, Default.cs lists the engine
        natives) - relevant for future bot-AI work.
- [x] (2026-11-09, user logs: Steam Deck SteamOS crash at boot; Win11 on Deck ~25-30 fps + audio stutter
      on a small map with 7 bots, --scale 1)
      * STEAMOS CRASH: EXCEPTION c0000005 at 0x22e9d4 info=[0 ffffffff] right after D3D's `out 80c0`. 32-bit
        Wine raises a #GP on wbinvd/invd/rdmsr/wrmsr as an access violation at 0xffffffff (its i386
        is_privileged_instr lacks them; Windows reports STATUS_PRIVILEGED_INSTRUCTION). Reproduced with Wine 9
        and a synthetic XBE (wbinvd + NV2A MMIO read): old build crashes identically, new one runs.
        cpu/mmio.cpp now emulates these on that AV signature, and rewrites cli/sti/wbinvd/invd/clts/wrmsr into
        same-length NOPs after the first trap (DSound has ~16 wbinvd sites - each was a kernel trap, and a
        signal round trip under Wine). Startup log names the host ("host: Wine x.y" / "Windows").
      * Deck/Win11 log (AMD GL driver 22.40, 4C/8T Zen 2): GPU thread busy ~80% (PUSHER 1.5-1.6 s per 2 s,
        ~25k draws/s, ~30 us/draw), of which `reports` 350-440 ms (≈1200 blocking occlusion reads per 2 s;
        cheap on NVIDIA, not on AMD GL) and ww sync ~110 ms. Plus NOP-interrupt round trips avg 0.5-1.2 ms
        (0.05 ms on the dev PC) = 300-500 ms per 2 s of GPU-thread idle waiting for the guest ISR.
        APU: utilization 0.90-0.97 and 1300-1480 frames/s (< 1500 needed) -> the audio stutter.
      * Instrumentation for the next logs: "dirty:" line adds IRQ-thread wake latency; "isr" line adds GPU irq
        dispatch-lock wait and ISR+DPC time; "apu:" line splits vp / locked-voice wait / dsp and shows the
        worker count.
      * APU changes: frame thread + voice workers at THREAD_PRIORITY_HIGHEST; voice workers default to
        min(4, logical CPUs / 2) instead of one per logical CPU (xemu wakes all of them every 0.67 ms frame);
        XB_VP_WORKERS=N overrides. XB_AUDIO_DSP=0 = xemu's "use DSP" off (VP mix only, no GP/EP programs).
      * To try on the Deck: XB_OCCLUSION=late, XB_AUDIO_DSP=0, mesa_glthread=true (SteamOS).
      * Larger options (not started): (1) port xemu's Vulkan pgraph backend - AMD's Windows GL driver is the
        weak spot, RADV/NVIDIA Vulkan have far lower per-draw cost; 32-bit Vulkan ICDs exist on all three
        targets. (2) HLE D3D8 -> D3D11/Vulkan (Cxbx-style, no pushbuffer/surface emulation) - highest ceiling,
        months of work. (3) DSP: JIT or native replacements for the XDK effect programs. (4) native Linux build
        (signals/mmap instead of VEH/VirtualAlloc) only if Proton overhead (write-watch emulation, slow SEH
        dispatch) turns out to matter.
- [x] (2026-11-10, user report: in-match voices / weapon clashes sound blurry, pickups clear; xemu sounded better)
      * Our vp/ is identical to xemu master (only port changes: lock-free voice_lock, locked-voice skip, worker
        count, logs). Difference vs the user's xemu: xemu's config default is use_dsp = false (DSP off, MON_VP
        mix); we run the DSP path.
      * BUG (xemu too, DSP path only): after the HRTF a voice is a left/right-ear pair, but the mixbin loop used
        samples[b % channels] - a mono 3D voice sent the LEFT-ear signal to all 4 HRTF bins and lost the right ear
        (head-shadowed = muffled for sources on the right). MON_VP mixed both ears, so xemu's default was fine.
        Fix (vp.c voice_process): HRTF bins 0-3 take ear b % 2, bins 4-7 (effect sends) the pre-HRTF signal.
        Untested on hardware (no game here).
      * Also suspicious: the voice low-pass (fmode 1 = DLS2+I3DL2 on 3D voices) is a Chamberlin SVF whose
        coefficient f = 2^(fc/4096) is clamped to 1.0 = an 8 kHz cutoff even fully open. The fc -> Hz mapping is
        xemu's guess. XB_VOICE_LOG now prints fc and the resulting Hz per voice (at start and +100 ms).
      * A/B switches: XB_AUDIO_HRTF=0, XB_AUDIO_VOICE_LPF=0, XB_AUDIO_HRTF_FIX=0 (see README).
- [x] (2026-11-10, user log: SteamOS (Proton, Wine 11.0) boots to the menu now; HANGS when a match starts)
      * Log: match shaders compile, ~170 draws, then from ~726.9 s nothing: pfifo loop never iterates again
        (PUSHER/reports 0 calls), APU MMIO 0 (game threads stopped too), vblank IRQs still delivered, dispatch lock
        free. Not occlusion "late" mode (outstanding reports keep the pfifo loop polling). Root cause unknown.
      * Hang watchdog is now always on: after 10 s without a presented frame (once the game has presented),
        3 thread dumps + nv2a state (XB_HANG_DUMP=0 off / =N seconds). Dumps are symbolized at runtime from the
        exe's own COFF symbol table (function+offset for our code, module+offset for DLLs, xbox:VA for game code)
        plus likely return addresses scanned from each stack. The pfifo thread logs its tid at start.
- [x] (2026-11-11, user logs with the hang watchdog, occlusion exact + late: same hang) ROOT CAUSE + FIX:
      * Dump: pfifo thread blocked inside Mesa in glTexImage2D(..., NULL) called from
        pgraph_gl_render_surface_to_texture (first render-target-as-texture of a match); all other threads wait on it.
      * Just before, generate_texture() uploads the surface's guest memory directly (glTexImage2D(texture_data)),
        and render-target pages are PAGE_NOACCESS (surface access callbacks). Windows: the driver's fault reaches
        access_fault_handler, which disarms. Wine: Mesa runs Unix-side; Wine's handle_syscall_fault abandons the
        call and returns STATUS_ACCESS_VIOLATION to the PE thunk (only a WARN) - Mesa's teximage() still holds
        ctx->Shared->TexMutex, so the next glTexImage2D deadlocks. Reproduced with Wine 9 + llvmpipe
        (scratch test: upload from NOACCESS memory "returns", VEH never called, next glTexImage2D hangs).
      * Fix: compat/gl_guest_guard.c wraps glad's pointers for every GL call taking client memory
        (Tex(Sub)Image2D/3D, CompressedTex*, BufferData/SubData, ReadPixels, GetTexImage). For a pointer into
        guest RAM it computes the exact byte range (from (UN)PACK row length/image height/alignment and the
        format/type) and disarms it first (nv2a_gl_guest_access = what an emulator-thread fault does). Also
        covers vertex.c's glBufferSubData from guest RAM and surface downloads into guest memory.
        Rule: never hand a guest pointer to a host API that may run Unix-side without disarming it first.
- [x] (2026-11-11, user uploaded default.xbe + Script/ -> extracted/ is a local symlink, never commit game files)
      * Confirmed: 0x22e9d4 = wbinvd (D3D init, after `mov [0x80000000], eax`). Scan of privileged instructions
        at real instruction boundaries: the only cache/MSR instruction in executed code is that wbinvd; DSOUND
        "rdmsr/wrmsr/invd/clts" hits are DSP images/tables. cli/sti/in/out are reported by Wine correctly.
      * VOICE FILTER, from the code: XACT (0x2c4bda) is the only SetFilter caller. DLS2 mode: cutoff Hz clamped
        0..8192 -> 0x2c76ee: <30 Hz -> 0x8000, >8000 Hz -> 0, else FC = 4096*log2(2 sin(pi*hz/48000)); resonance
        0x2c774c: q = 32768*10^(-min(dB,22.5)/20). So xemu's f = 2^(FC/4096) (SVF coefficient, max 1.0 = 8 kHz)
        and q/0x8000 are exactly right - the 8 kHz ceiling is by design. FCA = coef0 | coef1<<16 (fc | q).
        For 3D buffers in mode 0 DSound forces FMODE 3 (I3DL2 only - xemu: no LPF).
      * XACT also calls SetEG (0x2c315f); the multi envelope (EG 0) puts lFilterCutOff into ENV1.EF_FCSCALE
        (CMcpxVoiceClient::SetEG 0x263bce). xemu ignored it (FIXME). Now fc_eff = FC + fcscale*32*ef, mirroring
        xemu's pitch modulation (p + ps*32*ef). XB_AUDIO_FC_ENV=0 disables; voice log prints fcscale/ef.
      * Every map sets an I3DL2 reverb (Script/Sn/*.cs SetAudioEnvironment(ENVIRONMENT_CITY/ROOM/...)): with the
        DSP on, 3D voices send into it (xemu's default DSP-off has no reverb at all). XB_AUDIO_REVERB=x scales
        sends to mixbin 10 (DSMIXBIN_I3DL2) for A/B by ear.
- [x] (2026-11-11, user log: SteamOS now plays matches; crashed after some minutes)
      * EXCEPTION c0000005 at 0x261118 on the APU IRQ thread: DSound's ISR read a null voice-client slot
        ([ecx+voice*4+0x88]) - ISR run concurrently with DPC-level code. Log: 74 contested ISRs, only 19 frozen,
        47 gave up (SuspendThread/GetThreadContext are slow under Wine and the holder is often in host code,
        e.g. APU MMIO emulation). Second hole: when the holder released the lock during a freeze attempt,
        freeze_dispatch_owner returned null and the ISR ran without the dispatch lock at all.
      * ke_fire_interrupt_ex: after the 1 ms TryEnter phase, loop {TryEnter dispatch lock | freeze the holder if
        it is in Xbox code}, dropping g_int_lock between attempts so a holder needing it can progress; run
        concurrently only after 100 ms (logged "not freezable for 100 ms").
      * SteamOS perf (Deck, DSP off, scale 1): median 27 fps, GPU thread ~75% busy (PUSHER ~1.5 s / 2 s), write-watch
        sync 120-235 ms / 2 s (Wine emulates write watches), APU utilization 0.2-0.3 with the DSP off.
- [ ] next ideas: GPU-thread per-draw cost (profile pgraph_gl draw path / shader binding), config file,
      "\??\" empty-path NtCreateFile (2x at startup), XcDESKeyParity stub. (Controller rumble is done:
      XInputSetState forwards the motor speeds to the host pad, hle/input.cpp.)
Debug tools: --dump-after N / F12 (all-thread dump), --trace ADDR,... (int3 tracepoints; TRACE_FLOATS=N env
dumps 16 floats at stack arg N), --profile START,SECS (+ tools/symprof.py: per-function totals and the
Xbox caller of time spent in system DLLs), --audio-dump FILE, "perf:" log line (fps, write-watch, reports),
bin/dspdis.exe (DSP disassembler), XTRACE_ENABLED/XPROBE_VALUE/XTRACE_STREAM in dsp_cpu.c.
- [x] audio (LLE APU), movies (XMV via PVIDEO overlay) work
- [x] enhancements: resolution scale, widescreen, fps (see above)

## Performance continuation (2026-11-14)

See [docs/PERFORMANCE_STATUS.md](docs/PERFORMANCE_STATUS.md) for the repository
audit, current experiments, validation results, local artifacts, and remaining
work. Keep that checkpoint current when resuming this branch.

- Cache repeated fixed GL state calls, with invalidation around clears and
  render-to-texture drawing (`XB_NO_FAST_STATE=1` restores original submission).
- Cache uniform values per program, including the full-width UI override;
  allocate caches only for programs used in draws (`XB_NO_FAST_UNIFORMS=1`).
- Reuse snapshot texture storage and copy compatible normalized color images
  without a fullscreen shader pass (`XB_NO_FAST_COPY=1` restores original path).
  Debug mode compares initial copies against reference shader output.
- Fix input scripts silently truncating after 64 presses. `--input-only` isolates
  automation from physical controllers/keyboard; ordinary input is unchanged.
- Fix linker failures being accepted as successful builds with an old executable.
- Add `tools/perf_run.py` and `tools/perf_report.py`: sequential cave tests,
  explicit elapsed-time windows, preserved logs/screenshots, invalid-run warnings.
- Initial RTX 2070 scale-3 cave timing samples: original 40.17 fps mean, cached
  state/uniforms 57.48 fps mean (120–184 seconds). Combat varies across runs;
  these are provisional observations, not a guaranteed speedup or a firm 60 fps.
- Final same-executable comparison: all optimizations 41.31 fps mean, all three
  disabled 39.66 fps mean. Combat varies; a large repeatable FPS gain is not
  established. See the checkpoint for per-phase measurements and limitations.
- HD 530 is the user's provisional Intel target. GTX 1060, Deck/Proton, and Intel
  validation remains necessary. No new performance guarantee on those machines.

### Second pass: vertex submission and Vulkan assessment

User retest reported fewer, but still present, frame-rate drops. Cache the guest
VAO's attribute formats, enables, and constant values, and bind its common array
buffer once per draw. Preserve dirty checks, uploads, and separate inline buffer
identities. `XB_NO_FAST_VERTEX=1` restores original vertex calls.

`XB_GPU_TIMING=1` adds nonblocking timestamp sampling (one in 64 draw flushes).
These samples measure command spans including uploads, dependencies, and possible
CPU-supply gaps; they do not measure total GPU frame time. Keep diagnostic timing
off in ordinary play. `tools/perf_run.py` supports both options and reports GPU
sample averages weighted by sample count. Five report tests pass.

Detailed CPU phase timing is now opt-in (`XB_CPU_TIMING=1`) instead of reading
the host timer throughout every draw during ordinary play. The runner enables it
unless `--no-cpu-timing` is supplied. Six report tests pass, including FPS-only
logs without phase instrumentation. Normal FPS/dirty counters still run.

See [docs/VULKAN_ASSESSMENT.md](docs/VULKAN_ASSESSMENT.md) for the upstream xemu
Vulkan integration assessment, dependencies, current validation, and paired runs.

Final second-pass validation passed actual VAO assertions, all 32 snapshot pixel
comparisons, and 11 report/driver-test guard/restoration tests. Normal 60 Hz,
scale-3 cave run averaged 42.12 fps (samples 25–61); still below a firm 60.
The temporary NVIDIA application-profile threading-off experiment averaged
38.09 fps in another fight and did not establish a benefit. Its newly created
profile was deleted and original absence verified. No driver override remains.
Implementation checkpoint `8c69912`; final game executable SHA256 begins
`62226e2eeb98f731`. Detailed logs/reports and remaining work are linked above.
