# Release Readiness Audit — sotf + sotf-systemwide + dependencies (hardening release, no new features)

Date: 2026-12-10. Inputs: 14 auditor results (engine/host, app/config, systemwide, capture/daw,
math-audio, autoeq/sofa, gpui-toolkit, test-quality, platform-parity, perf-hotpath,
complexity-safety, release-readiness, build-verification, critic). No finding below is invented;
every item traces to an auditor. Critic spot-checked 11 BLOCKER/HIGH claims: 8 confirmed,
2 correct-in-substance but overstated, 1 half-inaccurate, 0 fabricated.

## 1. Verdict: NO-GO

**NO-GO for a hardening release today.** Three workspaces do not compile their test gates (one
does not compile its library at all), the GPUI source is built from three revisions at once,
the release candidate is not frozen (`preflight-release` exits 1, 8/9 submodules diverged,
dirty worktrees), and 15 git dependencies are unpinned. Only 2 of 7 workspaces are fully green
(sofa-reader, sotf-systemwide). This is fixable in a short, sequenced hardening pass (Section 9) —
none of the blockers requires a new feature — but shipping now would ship untested flagship code.

Decisive reasons, in order:

1. `sotf-capture` library does not compile (E0432 dep-patch skew) — a shipped workspace is unbuildable standalone.
2. `sotf` and `sotf-daw` test suites do not compile (E0063, E0624/E0308) — zero test evidence for the flagship app and the DSP/host tree; lib/bin builds pass, so the breakage is invisible to a build-only gate.
3. GPUI toolkit pinned to 3 revisions simultaneously (36bb357e built, 9caac53b for gpui-android, dde059e0 materialized by release QA) — tested source != built source.
4. Release not frozen or reproducible: `preflight.py --release` exit 1, dirty worktrees (sotf 56 entries), 15 unpinned git deps, [patch] sections rewiring deps to sibling checkouts.
5. `NullDriver` silently reports success while capturing nothing — systemwide can appear to work on unsupported platforms.

What is genuinely strong (do not lose in the fix pass): the hardware audio callback is clean
(atomics only, preallocated scratch, SPSC rtrb); systemwide IPC is bounded with checked ring
arithmetic and startup key rotation; sofa-reader is fully green (103 tests, 0 clippy warnings);
optimizer budget/termination discipline in autoeq is thorough; `todo!`/`unimplemented!` count
is zero in production across all workspaces.

## 2. BLOCKER and HIGH must-fix list

Only critic-confirmed or unrefuted findings are BLOCKER. Refuted mechanisms are listed as
dismissed at the end of this section. Effort: S = hours, M = 1–3 days, L = >3 days.

### BLOCKER

| # | Crate / area | File:line | Finding | Fix sketch | Effort |
|---|---|---|---|---|---|
| B1 | sotf-capture (lib) | `autoeq/crates/autoeq-optim/src/loss/perceptual_room_score.rs:23`; `sotf-capture/Cargo.toml:19`; `autoeq/Cargo.toml:178-182`; fn at `math-audio/crates/math-dsp/src/psychoacoustics.rs:394` | E0432: capture pins math-dsp git rev df9d8409 (no [patch]) lacking `specific_loudness_ltass`; autoeq passes only via local path patch. Lib, clippy and tests all rc=101, 0 tests run. CONFIRMED (critic). | Pin one math-audio rev everywhere (or publish the fn at the pinned rev); remove reliance on non-transitive [patch]; add standalone `cargo check --manifest-path sotf-capture/Cargo.toml` to CI. | S |
| B2 | sotf (tests) | `sotf/crates/sotf-player/tests/capture_frontend.rs:44`; type at `sotf-capture/src/capture_session.rs:125,139`; duplicate type `sotf/crates/sotf-player/src/capture_session.rs:80` | E0063 missing `emitter_delay_calibration_ms`. Whole sotf test suite compiles 0 tests (check/clippy/test rc=101); lib/bin pass. Root cause (critic): dual same-named `CaptureTimingReference` types drifted. CONFIRMED. | Add field in test; delete or re-export one canonical type; gate `cargo test --manifest-path sotf/Cargo.toml` compile in CI. | S |
| B3 | sotf-daw (tests) | `sotf-daw/crates/sotf-engine/tests/engine_decoder_tests/create.rs:18-19`; def `sotf-daw/crates/sotf-engine/src/engine/decoder_thread.rs:42-43` | E0624 private `DecoderThread::new` + E0308 std SyncSender vs crossbeam Sender. 0 tests run (368s wasted); lib/bin pass. CONFIRMED. | Fix test to use public ctor + crossbeam channel, or `#[cfg(test)]` helper; gate test-target compile. | S |
| B4 | gpui-toolkit pin | root `Cargo.toml:161` (9caac53b), `Cargo.toml:162-172` (36bb357e), `scripts/release/sources.json:9-11` (dde059e0); `sotf/crates/app-gpui/Cargo.toml:171,175` | Three revisions of one repo in one release; release QA tests dde059e0 while Cargo builds 36bb/9caa. CONFIRMED (critic: auditor 12's 3-rev claim beats auditor 2's 2-rev). Also 36bb357 is 157 commits behind sibling HEAD with known-fixed O(n²)/unbounded/stale-cache bugs (commit count UNVERIFIED by critic — re-pin decision needs the actual log). | Pick ONE rev (recommend current HEAD after full app-gpui regression, else cherry-pick cited fixes and waive the rest in writing); make sources.json == Cargo rev. | M |
| B5 | driver-common / systemwide | `sotf-daw/crates/driver-common/src/null_driver.rs:31,42,58-62`; fallback `sotf-systemwide/crates/daemon/bin/driver_manager.rs:293-297,252` | `NullDriver::initialize()->Ok`, `read_audio()->0`, `request_config()->Accepted` ("silent no-op"). Daemon reports running while capturing nothing; only signal is `status().platform_supported=false` (:39). CONFIRMED. | Return `Err(Unsupported)` from initialize (mirror media-controls Stub), or surface platform_supported as a hard IPC/UI error state; never Ok. | S |
| B6 | Release freeze | `scripts/release/preflight.py:51-71`; `scripts/release/sources.json:6-32` | `preflight.py --release` exits 1: every source mismatches checkout+gitlink, gpui-toolkit absent, 8/9 submodules '+' diverged; worktrees dirty (sotf 56, systemwide 15 entries). Local `preflight` passes — different mode, not a conflict. | Run sync_submodules freeze flow (`Justfile:146-159`), commit gitlinks, re-run preflight-release to green on a clean tree. | M |
| B7 | Dependency pins | root `Cargo.toml:146,160,173-175,184-186,198,204,237,243` (sotf-3rdparties), `:332,337` (symphonia-add-ons), `:258` (sofa-reader) | 15 git deps with no `rev=`/`tag=`; only Cargo.lock pins them — any `cargo update` silently moves shipped code (incl. unaudited sotf-3rdparties forks). | Add `rev=` to all 15; add a preflight check that fails on unpinned git deps. | S |
| B8 | Systemwide parity claim | `sotf-daw/crates/driver-hal/src/lib.rs:52-72`; `sotf-systemwide/crates/daemon/Cargo.toml:61-64`; `sotf-systemwide/ARCHITECTURE.md:156-158` | HAL/virtual-device systemwide is macOS-only; Win/Linux get cpal/PipeWire capture. ARCHITECTURE.md contradicts code ("other platforms fall back to NullDriver" vs PipeWire/cpal paths). Release notes/installer must not claim parity. | Fix doc; label platforms honestly in release notes and UI (ties to B5). | S |

### HIGH (must fix or explicitly waive with owner + date)

| # | Crate | File:line | Finding | Fix sketch | Effort |
|---|---|---|---|---|---|
| H1 | sotf-host | `sotf-daw/crates/sotf-plugins/crates/sotf-host/src/host/daw_host.rs:4470-4473,4521-4524` (build `1553-1557,1875-1882`) | Lazy graph `build()` on processing thread: first/rebuilt block takes unbounded alloc + topo-sort. O(V+E) build + O(frames·channels) per block. | Force build on control thread before swap. | M |
| H2 | sotf-host | `daw_host.rs:9389-9395,9432,9436` (comment 9384-9388) | Parallel-stage aliasing: base ptrs cast to usize, deref per node in rayon; soundness rests only on topo-sort uniqueness; unwrap panics across rayon workers on audio thread. | Debug-assert + proof test of node uniqueness; replace unwrap with error path. | M |
| H3 | sotf-host | `plugin_ipc_header.rs:84`; `secure_plugin_shared_memory.rs:371-406,468-532`; `validate.rs:30-150` | External-plugin IPC shmem: mmap reinterpreted as header, raw ptr read/write of peer-process data (331 non-test unsafe in sotf-host, 1334 plugins-wide). Crashed/malformed plugin can cause OOB/unaligned access in host. | Audit bounds/alignment gaps vs validate.rs; fuzz header fields. | L |
| H4 | plugins-nih | `sotf-daw/crates/sotf-plugins/crates/plugins-nih/src/lib.rs:7-51` (analog-limiter missing :810-814 in capture-daw read) | `--all-features` silently compiles an EMPTY cdylib (cfg(not(all(43 features)))). CONFIRMED (critic). | compile_error! on all-features, or restructure features; CI artifact check for exports. | S |
| H5 | plugins-nih | `plugins-nih/src/wrapper.rs:2620-2624`; contrast `sotf-host/.../daw_host.rs:3963` | No catch_unwind around plugin.process() (0 hits in crate; nih-plug-internal guarding UNVERIFIABLE). A panicking DSP crate unwinds into the host DAW. CONFIRMED (critic, crate-local). | catch_unwind + silence output; keep panic=unwind (do not switch to abort). | S |
| H6 | sotf-daw gates | `sotf-daw/Justfile:24,32,36,79`; `plugins-ffi/src/param_cache.rs:143,155,180` | Every gate `--exclude plugins-ffi` (20,667 LOC, 247 unsafe) — shipped FFI/AU crate never compiled/tested by standard gates. | Add a plugins-ffi check/test job (sandbox note AGENTS.md:54-56 is not a substitute). | M |
| H7 | sotf-daw / autoeq | `sotf-daw/Cargo.toml:321,326-330`; `autoeq/Cargo.toml:98,178-183`; vs `sotf-daw/AGENTS.md:31-35` | [patch] rewires deps to sibling checkouts (../sotf-3rdparties, ../math-audio): standalone release checkout cannot build; contradicts own AGENTS.md. Root cause family of B1. | Resolve from pinned git revs standalone; keep sibling patches only in a dev-only overlay. | M |
| H8 | sotf-player | `sotf/crates/sotf-player/src/database/music_database.rs:115-130,145`; `database/schema/types.rs:1453-1457` | Migrations non-transactional (apply then version row, no BEGIN/COMMIT); missing migration only logged yet version advances to 24; future version accepted; any SqliteFailure mapped to version 0 (re-runs all 24 on corrupt DB). Non-transactional part CONFIRMED; specific migration-24 brick mechanism REFUTED (DROP TRIGGER IF EXISTS makes it idempotent) — see Dismissed. | Wrap each migration + version update in one transaction; make all migrations idempotent; error on holes/future versions; add v1..v23 fixture upgrade test. | M |
| H9 | sotf-player | `config/save.rs:20,38,55,72,127`; `sotf_remote/sotf_remote_token_store.rs:107`; `sotf_remote_server_store.rs:54`; `plugin_graph.rs:2205,2220`; good pattern `app-gpui/app/config.rs:466-471` | Bare fs::write (truncate-in-place) for presets, sandbox grants, bearer tokens, servers — crash mid-write destroys credentials/presets. | Reuse GPUI tempfile+sync_all+persist helper everywhere. | S |
| H10 | app-gpui | `app-gpui/app/config.rs:268-355,425-431`; `main.rs:299` | Config has no schema version; only audio validated (NaN/negative geometry accepted); startup `Config::load().ok()` discards corrupt config, next save overwrites it with defaults, no backup. | Add version field; validate all numeric fields; quarantine+backup on load failure. | M |
| H11 | sotf-player (TUI) | `config/load.rs:145-154`; `config/app_config.rs:48-54`; caller `app-tui/app/app_library/misc.rs:750` | migrate_app_config returns Err for every version<1 it is called for — migration can never succeed; versions >1 accepted unchecked. | Implement v0→v1 migration or delete machinery and error clearly; reject future versions. | S |
| H12 | driver-hal / systemwide | `shared_audio_buffer.rs:1546-1622`; `security/get.rs:418-430`; Swift `SotFHALDriver.swift:2318` | Plain shm ring read has no post-copy revalidation — writer lap yields torn audio silently; plaintext reachable via fail-open zero-key default. Daemon death = total silence (virtual device stays default); Windows has no restart mechanism. | Revalidate read/write positions after copy (or require encrypted path); fail closed on missing key; prove restart-under-crash per OS. | M |
| H13 | sotf-systemwide | `driver/misc.rs:23-36`; `consts.rs:14`; Swift `SharedMemory.swift:380-401` | Heartbeat proves a thread lives, not that audio progresses — wedged pipeline still heartbeats, HAL keeps lapping ring. | Tie heartbeat to frames-processed counter advance. | S |
| H14 | sofa-reader | `sofa-reader/src/hdf5/reader/hdf5_file.rs:2561,2334,78-110`; cap precedent `sofa_file.rs:411` | Hostile SOFA OOM: unbounded deflate read_to_end, vec![0u8; total_bytes] from header dims with no cap vs file size, fs::read + to_vec (2× RAM). CONFIRMED (critic). Also `cursor.rs:27` unchecked pos+need. | Cap decompressed/total bytes (try_reserve + limit vs expected/file size); checked_add in cursor. | S |
| H15 | sofa-reader (tests) | `sofa-reader/tests/malformed.rs:85-95,108-124`; parser `hdf5_file.rs:2411-2700` | Mutation tests only open metadata, never read_f32/read_f64 on mutated bytes — riskiest chunk/decompress path unfuzzed. No cargo-fuzz anywhere in scope. | Add mutated-read sweep (cheap, no feature). | S |
| H16 | autoeq | `autoeq/Cargo.toml` [profile.release] panic="abort"; `prepared_objective.rs:202-239`; `bo.rs:177,184`; `optim/run_control.rs:123,493` | panic=abort makes every remaining prod expect abort the process; RunControl panic accounting can never fire; CI runs panic=unwind (qa profile) so difference is untestable there. | Audit prod panic sites to zero reachable, or document abort-on-bug as accepted + test release profile. | M |
| H17 | math-audio | `math-iir-fir/src/iir/biquad.rs:98-169,328-345,356,507`; safe ctor `:282` | Biquad::new never finite-checks q: NaN q poisons all coeffs (a0 guard also misses NaN); try_new rejects it but infallible ctor is the one callers use. CONFIRMED (critic). Related: no NaN sanitization in IIR/FDN hot paths (`biquad.rs:547-587,602-630`; `math-dsp/src/fdn.rs:169-226`) — one NaN sample poisons feedback state until reset. | Finite-check q in new/update_params (mirror try_new); sanitize or document+test NaN contract. | S |
| H18 | math-audio | `math-dsp/src/simd/scoped_ftz.rs:12-19`; `math-iir-fir/src/denormals.rs:73-80` | FTZ guards are auto Send+Sync (only integer fields) — moving across threads restores MXCSR/FPCR on wrong thread, FTZ stuck on origin. CONFIRMED for scoped_ftz docs claim; denormals.rs makes no !Send claim in cited lines (half-inaccurate) but guard is equally Send. | Add PhantomData<*mut ()> to both. | S |
| H19 | math-audio | `math-iir-fir/src/iir/biquad.rs:607-622,558,661-685,747-761` | Three biquad arithmetics (scalar / mul_add / AVX2-FMA) differ in ulps; AVX2 only x86_64+f64+DF1 — production f32/TDF2 always scalar; no cross-path/cross-arch tolerance test. Plus failing test: `benchmark_metadata_reference.rs:22` binh_korn expected -25 got 0 (1840 passed / 1 failed). | Add cross-path tolerance tests; fix metadata drift. | M |
| H20 | math-optimisation | `differential_evolution_mod/differential_evolution.rs:701-762,240` | Unsafe parallel DE: ptr-to-usize casts, rayon disjoint-row writes, unchecked i*n, no SAFETY comment (math-audio SAFETY coverage 36%, worst). O(maxiter·npop·(n+eval)). | Add SAFETY proof + checked mul; Miri/ASan evidence. | M |
| H21 | autoeq (tests) | doctests `joint_multisub.rs:110`, `level_matching.rs:18` | cargo test red (4268 passed / 3 doctest fails E0432/E0433 crate::loss not pub) despite all unit tests passing. | Fix doc imports (pub path or ignore with reason). | S |
| H22 | gpui-toolkit @36bb357 | `gpui-px/src/mesh_plot/mesh_plot_chart.rs:265-335`; `gpui-d3rs/src/force/mod.rs:805-930`; `gpui-d3rs/src/array/ticks.rs:40-41,212,254`; `gpui-pretext/src/measurement.rs:313-320`; `gpui-themes/src/theme/community_theme_bundle.rs:28-35` | Known bugs in pin: stale-frame ABA cache key (raw ptrs only), ForceManyBody default O(n²), unbounded ticks alloc, unbounded MeasureCache API, unvalidated theme import. Post-pin fixes cited (b10c9c74 etc.) UNVERIFIED by critic. | Resolved by B4 re-pin, or cherry-pick + verify each. | M |
| H23 | sotf test gate | `sotf/.config/nextest.toml:7-18` | Default filter excludes 2 hanging tests ("never terminate… until engine/test shutdown is fixed") — daemon+engine shutdown hang untested by default CI. | Fix shutdown hang; remove exclusion. | M |
| H24 | sotf-daw tests | `sotf-plugin-denoiser/tests/denoiser_quality.rs:9-23,204,287,341,395`; `sotf-testkit/src/engine/mod.rs:112-127,140-142`; `sotf-engine/tests/engine_allocation_tests.rs:83-86,101`; `engine_latency_tests/tests.rs:439-447` | Known denoiser defect shipped via bare #[ignore] (only 2 tests run); skip_without_device! (105 uses) makes RT-allocation gate vacuous headless; latency test asserts Playing OR Stopped after 2s sleep. | Either fix denoiser or document defect in release notes + reason strings; add null-backend RT-alloc test; tighten vacuous asserts. | M |
| H25 | app-gpui tests | `sotf/crates/app-gpui/tests/component_tests/tests.rs:119-124,485-501,538-568`; untested `ui/phone.rs` (5913 LOC) etc. | "Tests" are largely source-string greps (374 contains checks), not behavior — refactors break them, render logic unverified. | Convert highest-risk greps to behavioral tests incrementally (post-blocker). | L |
| H26 | sotf (XTC/binaural) | `plugin_xtc/mod.rs:357,367,377,392,414,346`; `binaural_decoder_plugin.rs:839,875` | expect()×4 + RwLock held across FFTs in realtime process_stft_frame; binaural unwrap + per-failure error! log in hot loop. | Degrade to silence on FFT error; move lock scope; rate-limit/remove RT log. | S |
| H27 | sotf-systemwide capture | `crates/daemon/bin/cpal_capture.rs:87,368-436`; `pipewire_capture/pcm.rs:60-68` | CaptureQueue is Mutex<VecDeque> with per-sample ops; RT callback try_locks and drops whole blocks, consumer blocks on lock() — not SPSC like engine/capture rtrb paths. | Replace with rtrb bulk chunks. | M |
| H28 | Release gates | root `Cargo.toml:375`; `.gitea/workflows/aggregate-qa.yml:4-7,26,45-48,60,65`; `Justfile:137-138`; `generate.py --check` (92 members, 20 excluded) | multiple_crate_versions='allow' hides 57 duplicates (glam×5, windows-sys×5, syn×3, rand×3, rustls 2); no PR/main gate; no Windows CI job; macOS full QA explicitly INCOMPLETE; mono-check excludes app-gpui/app-cli/app-tui/sotf-player/daemon/sotf-engine/plugins-nih/plugins-ffi. No rust-version anywhere; toolchain floats 'stable' vs CI 1.99.0. | Warn on duplicates + allowlist; add Windows + PR gate; extend mono-check or stop calling it a gate; declare rust-version, pin toolchain. | M |
| H29 | Platform | `sotf-engine/src/engine/rt_priority.rs:42-46`; `output_access.rs:62-110,165-173`; `sotf-engine/Cargo.toml:22,88-90`; `app-gpui/Cargo.toml:15` | Windows: no MMCSS (RT priority no-op Ok(false)), no WASAPI-exclusive, ASIO off in shipping features, no loopback capture, no SMTC. Exclusive = macOS+ASIO only (tests assert it) but UI/docs must say so. | Label in UI/docs now; MMCSS/loopback are features — defer past hardening, do not half-ship. | S (label) / L (implement, defer) |
| H30 | sotf-player / engine | channels `decoder_thread.rs:51`, `processing_thread.rs:139`, `playback_thread.rs:61`, `manager_thread.rs:64`; bounded precedent `config_update_queue.rs:234-235`, `gc_thread.rs:48` | Control-plane channels unbounded while data plane is bounded — flooding client grows memory + stale-command latency without backpressure. | Bound + drop-count like parameter-event rtrb. | M |

### Dismissed / downgraded after critic review

- **DB migration-24 brick (was HIGH): DISMISSED as stated.** Migration 24 starts with DROP TRIGGER IF EXISTS, so re-running it is idempotent; "crash bricks DB via trigger already exists" is refuted. The underlying non-transactional sequencing stands as H8.
- **NodeBuffer write() panic (was HIGH): REFUTED.** `node_buffer.rs:18-21` write() calls ensure_len before copy_from_slice, so an undersized buffer grows. Remaining risk is only unchecked `num_frames*num_channels` at `node_buffer.rs:13,34` (and `daw_host.rs:10134`) wrapping for direct data[] users — MEDIUM: use checked_mul like sibling code (`daw_host.rs:2065,2097`). Effort S.
- **FTZ "!Send doc claim" for denormals.rs: HALF-INACCURATE.** No such claim in cited lines; the Send bug itself is real (H18).
- **Scope-local "No BLOCKER found" (auditors 1, 4, 5): not release-clear.** Capture bodies were read but never built (B1); "no blocker in cpal callback" (4) and HAL-shmem HIGHs (8) are different paths, both true.
- Cross-auditor unwrap/unsafe counts use incompatible methods — do not compare them; this report never ranks crates by raw counts alone.

## 3. Crate-by-crate table

Risk = release risk for a hardening release. Empirical column is auditor 13 (macOS host, dirty trees,
rustc 1.100.1; wall times are upper bounds due to parallel runs).

| Crate / workspace | Risk | Test quality | Perf (hot path) | Parity notes | Empirical (check/clippy/test) |
|---|---|---|---|---|---|
| sotf / app-gpui (228k LOC) | HIGH | ~1850 tests but largely source-greps (H25); phone.rs 5913 LOC untested directly | RoomEQ import on foreground executor, unbounded read, double parse (actions.rs:210-301); fsync on UI thread per setting (config.rs:468-471) | iOS/tvOS RoomEQ import/export silent no-ops (actions.rs:195,204); rfd desktop-only; ReportWebView mac+Win only | FAIL test-target (B2); lib PASS |
| sotf / sotf-player (88k LOC) | HIGH | ~2140 tests; no DB upgrade-path or corrupt-config test | Playlist export O(playlist×library) (playlist_io.rs:55-61); scanner unbounded walk + poison-panic (library_scanner.rs:35,69,145) | Shares persistence findings with TUI/CLI | FAIL via B2 (0 run) |
| sotf / sotf-media-controls | MED | 31 tests | n/a | mac+Linux only; Windows Stub Err (honest) backend.rs:30-48 | Not run separately |
| sotf-engine (in sotf-daw, 96k LOC) | MED | ~1242 tests; hardware tests self-skip (H24); 6 ignored are AU/CLAP/VST3/device paths | Callback clean (Section 6 #0); feeder 5ms poll; unbounded control channels (H30) | Win RT priority no-op; iOS separate stub playback path (mod.rs:49-52) | FAIL test-target (B3); lib PASS |
| sotf-host (103k LOC) | HIGH | ~1015 tests; isolated-plugin IPC files (1113 + 857 LOC) no inline tests; VST3/AU ignored | Lazy build on RT thread (H1); ensure_len resize risk (audio_sample.rs:21-25) | External formats off by default (Cargo.toml:48-49); AU mac-only | FAIL via B3 (lib list 729 OK per auditor 10) |
| sotf-plugins (~40 DSP crates, 564k LOC) | HIGH | ~7062 tests aggregate; per-plugin process() audit NOT done; denoiser known defect (H24) | XTC expect/lock (H26); NIH per-block param resync + clone alloc (params.rs:3225-3313) | Own plugins CLAP+VST3 only, no AU export | Not run (B3 blocks workspace) |
| plugins-nih (43k LOC) | HIGH | 308 tests; alloc tests steady-state only, not param-change blocks | log::error! in process() (wrapper.rs:2562,2626) | — | Not run |
| plugins-ffi (21k LOC) | HIGH | Excluded from all gates (H6); bodies spot-checked only | Unknown | AU host surface | NOT RUN by any gate |
| sotf-systemwide daemon (26k LOC) | HIGH | 387 tests; 28 contract tests assert source substrings, not behavior; pipewire_capture 0 inline + 2 ignored | Mutex<VecDeque> capture (H27); lock-order warn-then-hang (lock_order.rs:52-76) | B5/B8; Win no loopback/restart; musl falls back | PASS/PASS/379-0-5 (112 clippy warning lines, not gated) |
| driver-hal (11k LOC) + Swift HAL (22k) | HIGH | 140 tests; 13 ignored (7.7%, outlier); Swift tests not run | CAS commit bit + false sharing + poll (Section 6) | macOS only; protocol v8 mismatch = silence; bundle version hard-coded 1.0 | Via systemwide PASS |
| sotf-capture (48k LOC) | BLOCKER | 499+17 tests, cannot compile (B1); format-value tests f32-only; PipeWire 4 ignored oracles | 2–3× per-sample conversion; one NaN kills whole block/take (build.rs:367-377) | PipeWire/ASIO opt-in; tvOS stub fabricates 48kHz (devices_stub.rs:175-199) | FAIL lib rc=101 |
| math-audio (129k LOC, 10 crates) | MED-HIGH | 2167 tests, strong oracle tests; FTZ tests assertion-free; SIMD host-arch only; 26.5 min suite | FIR direct O(N·T), resize can alloc (fir.rs:542); per-block MXCSR churn; f32 biquad scalar | No Windows-specific code; AVX2/NEON only; other arches FTZ no-op | PASS/PASS/1840-1-1 rc101 (H19) |
| autoeq + roomeq (497k LOC) | MED | 5515 tests, allocation gate real; 57 ignored = conformance/FEM paths; 1 proptest file | Offline O(n·m) convolutions (Section 7); DE floor 5000 generations | Pure Rust portable; Win loses dir-fsync; CLI tests unix-only | PASS/PASS/4268-3-33 rc101 (H21 doctests) |
| sofa-reader (7.5k LOC) | MED | 102 tests; mutated-read gap (H15) | find_nearest O(M) per query (sofa_file.rs:512) | Portable | PASS/PASS/103-0-0 — cleanest workspace |
| gpui-toolkit @36bb357 (consumed crates ~340k LOC) | HIGH | Static counts only, never run; smoke tests assert nothing (select/tests.rs:5-14); allocation contracts behind bench feature | H22 items; per-render markdown re-parse (inline.rs:104); per-frame meter format! (meter.rs:485) | Android stubs bail/log-only; Win no custom mesh; Linux theme fallback | NOT RUN (no checkout in workspace) |
| sotf-3rdparties (gpui/librespot/rubato forks) | UNKNOWN-HIGH | Excluded by every auditor | Unknown | Ships in binary, unpinned (B7) | NOT AUDITED — biggest blind spot |

## 4. Test-efficiency verdict

**Verdict: high test volume, low release-gate value.** ~21,300 tests exist, assertion-free rate is
low (~1% in engine/host; zero `assert!(true)` found), and complex DSP is often genuinely well
tested — `daw_host.rs` (11,491 lines) has ~180 host tests, declick `repair.rs` (9,645) has 72 +
corpus files, autodiff checks finite-difference gradients to 1e-7, resampler is checked against
an independent sinc oracle, and autoeq has a real zero-allocation hot-path gate
(`allocation_hot_path.rs:47-75`). File size alone overstates risk in sotf-daw/math/capture.

But default CI green overstates confidence, because:

- The two largest suites (sotf, sotf-daw) currently run **zero** tests (B2/B3 compile failure).
- Ignored tests concentrate exactly on release-risk paths: sotf-daw 157, autoeq 57 — AU/CLAP/VST3
  hosting, HAL, CamillaDSP/EqualizerAPO/PipeWire export conformance, FEM optimizer matrices.
- Hardware tests pass vacuously: `skip_without_device!` returns (105 uses), windows_audio_tests
  early-returns, latency test accepts both outcomes; 2 hanging tests excluded by nextest filter (H23).
- No cargo-fuzz target exists anywhere; untrusted parsers (SOFA/HDF5 2,716-line parser, CSV, preset
  JSON) have only hand cases. Property tests are sparse (autoeq optimizers: 1 file; capture: 0).
- Sleep-based tests are pervasive (362 sites in sotf-daw) and suites are slow (math-audio 1590s,
  sotf-daw test compile alone 368s before failing) — slow suites get skipped, which is how the
  binh_korn drift (H19) survived.
- Thin spots by name: `roomeq-engine/group_processing/process.rs` 1623 LOC / 0 inline tests;
  `export_formats/lib/export.rs` 1081 / none; `plugin_controller.rs` 2712 / none; app-gpui render
  files (phone 5913, capture/misc 3969, room_eq/render 3319) covered only by source greps;
  `pipewire_capture.rs` 655 / 0 inline; `hal_driver_contract_tests.rs` asserts substrings.

Concrete tests to add **before** release (in priority order, all small):

1. Standalone-workspace compile gate per workspace (`cargo test --no-run` on clean checkout) — catches B1/B2/B3 class forever.
2. DB upgrade-path fixture test: open v1..v23, future-version, and truncated DBs (`database_tests/test.rs` today only fresh v24) — H8.
3. Corrupt/truncated/future GPUI + TUI config tests (grep today: none) — H10/H11.
4. SOFA mutated-read sweep: flip bytes then `read_f32/read_f64`, plus crafted oversize-dims fixture asserting `Err`, not OOM — H14/H15.
5. Null-backend RT-allocation test (no BlackHole device needed) replacing the vacuous hardware gate — H24.
6. Graph-mutation + process interleaving test for parallel-stage uniqueness (debug assert) — H2.
7. NIH param-change-block allocation test (existing gate covers steady state only) + panic-in-process → silence test — H5.
8. Format-conversion value tests for all 12 cpal formats (today: constant 0.25, output black-boxed) — capture.
9. Cross-path biquad tolerance test (scalar vs mul_add vs AVX2) and NaN-q / NaN-sample tests — H17/H19.
10. Daemon crash-restart test per OS (kill daemon mid-playback, assert audio returns or device fails safe) — H12.
11. Run the ignored export-conformance lanes once with real CamillaDSP/EqualizerAPO/PipeWire binaries and record results in release notes (or state unrun).
12. Fix-then-enable: nextest hanging shutdown tests (H23), denoiser quality tests or documented waiver (H24), autoeq doctests (H21), math benchmark metadata (H19).

## 5. Platform parity matrix

Source: auditor 11 (static cfg analysis; **nothing was executed off macOS** — see Section 10).
Y = implemented, P = partial/degraded, N = absent, S-Ok = silent-Ok stub (worst kind).

| Feature | macOS | Windows | Linux | iOS | tvOS | Gap / evidence |
|---|---|---|---|---|---|---|
| Audio out (cpal) | Y | Y | Y | AudioUnit stub-thread | N | sotf-engine/Cargo.toml:88-90; playback_thread_stub:39-51 |
| ASIO | — | P (feature off in shipping) | — | — | — | Cargo.toml:22; app-gpui:15 lacks asio |
| JACK | N | N | N | N | N | No jack dep anywhere |
| Exclusive out | Y (hog, pending) | N (shared fallback) | N | N | N | output_access.rs:62-110 — label mac+ASIO only |
| Systemwide | Y HAL | P WASAPI **input** (not loopback) + 3rd-party cable | P PipeWire monitor (gnu) / cpal (musl) | N | N | driver_manager.rs:252-297; other OS = NullDriver S-Ok (B5) |
| Capture (cpal) | Y | Y | Y | Y | DSP-only | sotf-capture/Cargo.toml:40,105-107 |
| Own plugins | CLAP/VST3 | CLAP/VST3 | CLAP/VST3 | — | — | No AU export → Logic/GarageBand get nothing |
| External hosting | CLAP/VST3/AU* | CLAP/VST3* | CLAP/VST3* | N | N | *feature-off by default; app-gpui enables AU mac-only, no clap/vst3 in shipping feats |
| Sandbox | Helper (env-gated) | AppContainer (fail-closed query) | Landlock+seccomp (x86_64/aarch64 only) | N | N | seccomp_child_process.rs:385-400; verify no unsandboxed fallback |
| Media controls | Y | N (Stub Err) | Y MPRIS | N | N | backend.rs:5-48 — Windows SMTC missing |
| Report webview | Y | Y | N (GPUI fallback) | — | — | app-gpui/Cargo.toml:297-298 |
| GPUI + dialogs | Y | Y | Y | Y (no rfd) | Y (no rfd) | register_field_retake iOS/tvOS silent drop report_window.rs:177-178 |
| RT priority | Y | N no-op Ok(false) | Y | P | — | rt_priority.rs:32-46 — no MMCSS |
| MIDI | Y | Y | Y | Y | S-Ok stub | manager_stub.rs:47-66 returns Ok dropping callback |
| SIMD / FTZ | AVX2 / NEON-FCMA | AVX2; ARM64 FCMA detect missing → scalar | AVX2 / NEON | NEON | NEON | simd.rs:25-68; other arches FTZ no-op |
| Installer | dmg/pkg | MSIX | AppImage/deb | — | — | Signing optional/skippable (Section 8); no auto-updater found |

Top parity hardening items: B5 (NullDriver), Windows loopback+SMTC+MMCSS (label now, implement
later — H29), CI build-only for mac/Win GPUI with no cross-OS test job except sotf-tui
(`tui-portability.yml:22-28`), Linux ARM64 `continue-on-error:true` (`release.yml:123-125`),
plugin scan unbounded recursion (symlink loop hangs — `plugin_scanner.rs:205-248`, bound depth, S),
and the two silent-drop stubs (report_window iOS/tvOS, MIDI tvOS) which should error like their
Android/Stub siblings. FreeBSD: `get_peer_uid` has only macos+linux impls (`security/get.rs:52,70`)
— do not claim FreeBSD.

## 6. Performance: hot-path findings ranked

All costs below are code-derived, **not measured** (critic: perf lens produced zero measured
numbers). Ranking is by realtime-safety impact (auditor 8). Architecture baseline (auditor 4):
Decoder (SampleQueue cursor FIFO, O(1) amortized, `sample_queue.rs:59-75`) → bounded crossbeam →
Processing (pre-sized 8192×64×2 scratch `processing_state.rs:15-25`, recycle pool + GC thread,
50ms crossfade on host swap) → feeder → rtrb SPSC (half prefilled `playback_state.rs:158`) →
cpal callback. UI params via rtrb (validated control-side, drained at block start); sample-rate
changes rebuild the whole stream+ring (`runtime.rs:1544-1751`) — correct choice.

0. **POSITIVE — hardware callback is clean.** rtrb read_chunk/commit_all, atomics only,
   preallocated 16,384 scratch, zero-fill on underrun, NaN-safe clamp:
   `playback_thread/build.rs:60-73,114-150`, `playback_state.rs:15-49,206-305`, `apply.rs:42-47`.
   No allocation/lock/log in data callbacks in any file read. No BLOCKER in this path.
1. **Systemwide capture is the only non-SPSC audio queue** — Mutex<VecDeque>, per-sample
   push/pop + is_finite, blocking consumer lock (`cpal_capture.rs:87,368-436`). RT drops whole
   callbacks under contention. → H27 (rtrb bulk chunks).
2. **HAL commit bit**: every shmem read AND write CAS-loops one cross-process AtomicU32
   `configuring` (`shared_audio_buffer.rs:93-115`), reconfigurer busy-spins (:146-152).
   Unquantified under Swift contention — needs one bench before release claims.
3. **False sharing**: header packs write/read cursors + configuring + frame_counter in one
   repr(C,align(8)) line, no cache padding (`shared_memory.rs:81-99`). Fix needs protocol
   version bump (Swift-frozen layout) — flag, do not silently pad in a hardening release.
4. **Poll-quantized latency**: decoder sleeps 2ms (10ms after 20 empty polls; `decoder_thread/
   types.rs:328-333`) > 1.33ms period at 64f/48kHz; double commit-acquire per block via
   available()+read() (`decoder_state.rs:1167,1189`). Feeder likewise sleeps 5ms and **drops
   whole frames** on ring-full (`frame_writer.rs:39,67,81-85`, `misc.rs:10`) — one full ring
   bursts into multiple dropped frames.
5. **Redundant header atomics**: current_audio_capacity() = 3 Acquire loads + modulo by
   non-power-of-two, recomputed several times per transaction
   (`shared_audio_buffer.rs:1379-1387,1411,1446,1475-1476`). Snapshot geometry once per commit.
   Also `available_encrypted_read_frames` **mutates** read_position inside a query and walks all
   record headers — per-block polling is O(n²) and any status poll can discard audio (:1776-1803).
6. **Host lazy build + steady-state resize** — H1 plus `ensure_len` resize on RT path
   (`audio_sample.rs:21-25` via `node_buffer.rs:19`, `daw_host.rs:5535,5605,5612`); safe only if
   preflight horizon truly bounds every plugin (over-report test exists). Per-plugin counting-alloc
   coverage unverified. Extra full-block non-finite scan + format! per process (`daw_host.rs:4476-4486`).
7. **Capture 3× conversion**: validation + meter (f64) + ring write each convert every sample
   (`recorder.rs:149-163`, `level_meter.rs:202-222`, `write.rs:30-32`); one NaN discards the
   whole block and latches failure. Fuse into one pass; decide per-sample vs per-block policy
   explicitly (today one glitch kills a measurement take).
8. **Encrypted HAL cost unmeasured**: alloc-free in-place AEAD per record (good —
   `audio_cipher.rs:124-206`) but copy-in + decrypt + staging copies per block; allocating
   `encrypt()/decrypt()` returning Vec remain pub RT footguns (:69-71,97-108). Largest
   unmeasured RT cost; bench plain vs encrypted at 32/64f + 192kHz or make allocating forms non-pub.
9. **FTZ/DAZ gaps**: processing thread sets FTZ once (`processing_state.rs:909`) but cpal output
   callback threads set nothing (`build.rs:63-73`); math-audio constructs/drops ScopedFlushToZero
   per filter per block (~768 MXCSR writes/period for 32-band×8ch at 64f — `biquad.rs:603`,
   `fir.rs:481`, `denormals.rs:84-91`). Offer thread-scoped assumption for RT hosts.
10. **Processing-thread per-frame overheads**: Instant::now() ×2/frame, unconditional memcpy +
    cache update, alloc on recycle miss (`processing_state.rs:1010,1045,1041,1058-1072`).
    Output callback fans out ~8 separate Arc<Atomic*> with mixed orderings — flush uses SeqCst
    store racing Relaxed store-false (`playback_state.rs:187,217,230`): unify Release/Acquire.
11. **Error-path RT violations**: cpal error closures format!/log/send on driver thread, first
    error can block on OnceLock init (`build.rs:78-86`, `rate_limit.rs:13-16`); NIH log::error!
    per failing block (`wrapper.rs:2562,2626`); XTC/binaural (H26). Send an error code, format off-thread.
12. **Threads/channels**: data plane bounded, control plane unbounded (H30); daemon lock order is
    warn-then-block-forever (`lock_order.rs:52-76`) with 1s reload vs 5ms metering sharing one
    Mutex chain — ranked last because the manager lock is verified never taken in callbacks.
13. **UI-thread perf** (not RT, still user-visible): RoomEQ import freeze + fsync-per-setting
    (Section 3); toolkit per-render markdown parse (`inline.rs:104`), O(n)/keystroke text input
    (`edit_state.rs:175-228`), layout O(n²) collapse rescan (`child_info.rs:80-111`).

Bench inventory is decent in math-iir-fir/math-dsp/engine/capture (capture_callbacks harness with
zero-alloc assert across 12 formats × 2/8/33/94ch is the best RT guard in the tree). Gaps with no
bench/gate at all: driver-hal shmem plain+encrypted, systemwide capture queue, decoder HAL poll
latency, end-to-end deadline at 32/64f & 176.4/192kHz, entire sotf/ player+GPUI (0 benches).

## 7. Algorithmic complexity hotspots

Stated Big-O from code reading (no profiling was run). DSP kernels that are fine: partitioned-FFT
convolution O(P·F log F) with preallocated FDL (`convolution_plugin.rs:240-290`), STFT O(N log N)
preallocated, FDN O(N log N)/O(N) alloc-free, oversampler O(1)/sample, SampleQueue O(1) amortized,
graph build O(V+E), host process O(V+E + Σ frames·channels).

| Hotspot | Location | Cost | Note |
|---|---|---|---|
| Direct FIR, no FFT path | `math-iir-fir/src/fir.rs:480-563` | O(block·taps) — 8192-tap @512 ≈ 4M MAC/block | Plus per-sample TypeId/has_avx2 dispatch in general path (:448-454,496-502) and RT-alloc resize (:542) if prepare() skipped |
| Duplicate direct convolutions (offline) | `roomeq-workflow/.../phase/helpers.rs:30-39` (caller apply.rs:233); `roomeq-engine/.../filter.rs:454-463` (caller :109) | O(n·m) — 16k–64k taps = 2.5e8–4e9 MAC/channel | FFT version already exists (`psychoacoustics.rs:618-650`); also unchecked len-1 underflow on empty input. Offline, so MEDIUM not HIGH |
| DE optimizer | `math-optimisation/.../differential_evolution.rs:126,240,701-762`; autoeq `de/helpers.rs:15,61-88` | O(iters·npop·(n + eval)), eval O(freqs·filters); 5000-generation floor ⇒ ≥240k evals at pop 48 | Budget caps now correct + regression-tested; unsafe parallelism is H20 |
| LM optimizer | `autoeq-optim/src/optim/lm.rs:203-213,330-341` | O(iters·(d²F + d³)), mem O(dF+d²) | Stall mislabeled Converged (downgrade to best-effort, S) |
| NSGA nondominated sort / Pareto | math-audio solvers; `autoeq-optim/src/optim/types.rs:53-61` | O(G·M·N²) typical; extract O(P²) | Fine at current P; undocumented |
| Morlet CWT direct | `math-dsp/src/rir_wavelet.rs:197-227,252-267` | O(freqs·centres·kernel), low freqs O(N²) on long IRs | Offline analysis |
| SOFA nearest | `sofa_file.rs:512-556,592-622` | O(M) scan + trig per query; interpolated allocs 2 Vec/call | Fine at M~1k; per-block head-tracking must use zero-alloc slices variant (:475) |
| Declick analyze | `sotf-plugin-declick/src/repair.rs:972` (~667-line fn) | O(S·C·W log W), W const | Linear but huge constant (median sorts per candidate) |
| Quickhull | `math-convex-hull/src/quickhull.rs:23,230-293` | Per iter O(faces + orphans·faces); bounded MAX_ITERATIONS→Err (good) | rayon above 100 pts |
| Playlist export | `playlist_io.rs:55-61` | O(playlist × library) | Painful at 10k+ tracks; hash index fixes (S) |
| Toolkit: force / sankey / layout / ticks | `gpui-d3rs force/mod.rs:805-930`, `sankey/mod.rs:316-332`, `gpui-builder child_info.rs:80-111`, `array/ticks.rs:40-41` | O(n²) default / O(n·E) / O(n²) / unbounded | H22 — resolved by re-pin or cherry-pick |
| Encrypted-ring available() | `shared_audio_buffer.rs:1776-1803` | O(records) per poll ⇒ O(n²) drain + mutating query | Section 6 #5 |

Largest files/functions (maintainability risk, not automatically bugs): `daw_host.rs` 11,492 lines
(build fn ~534), `translations.rs` 13,009, declick `repair.rs` 9,645, `hal-output/lib.rs` 6,151,
`audio_daemon.rs` 5,218 (+5,530 test), `localization.rs` 5,494, DE `solve_with_checkpoint` ~1,209-line
fn, `read_path queries.rs:94` ~2,159-line fn, `render_full_configure` ~1,925. In a hardening release
do not refactor these — only add the targeted tests/asserts in Sections 2/4.

Safety-count context (methods differ per auditor — indicative only): production unsafe concentrates
in plugins-nih (513 blocks), sotf-host (152), plugins-ffi (143), math-dsp (78); SAFETY-comment
coverage: systemwide 92%, capture 80%, sotf-daw 72%, sotf 59%, math-audio 36%. autoeq/sofa-reader
have ~0 unsafe. Notable single sites: `simd/flush.rs:98` from_raw_parts_mut with unchecked len*2;
`simd/complex.rs:125-158` pub chunk fn with arch-dependent element count (4/2/1 — scalar callers
silently under-process; deprecate or fix contract, S); autodiff SOS VJP raw-pointer strides
(`response.rs:294-413`, pub(crate), not proven exploitable).

## 8. Release checklist (done / missing)

| Item | State | Evidence |
|---|---|---|
| Generated root Cargo.toml in sync | DONE | `generate.py --check` PASS (92 members) — but 20 shipped crates excluded from mono-check (H28) |
| Local preflight | DONE | `preflight.py` exit 0 (`Justfile:161-162`) |
| Release preflight on frozen revs | MISSING (B6) | `preflight.py --release` exit 1 |
| All Cargo.lock present | DONE | Root + 7 workspaces — freshness uneven (sofa lock Nov 6 vs sotf Dec 10); root lock modified in worktree |
| Git deps rev-pinned | MISSING (B7) | 15 unpinned |
| gpui-toolkit single rev | MISSING (B4) | 3 revs |
| align_crate_versions applied | MISSING | 11 files drift; gpui-* 0.10 vs 0.11, approx 0.5 vs 0.7 splits |
| Duplicate crates resolved/allowlisted | MISSING (H28) | 57 outside allowlist; lint set to allow (`Cargo.toml:375`) |
| rust-version declared / toolchain pinned | MISSING (H28) | 0 hits; stable float vs CI 1.99.0; math-audio needs 1.92/edition 2024 |
| Per-workspace CHANGELOG.md present | DONE | ×7 — but sotf head is only `## [Unreleased]`, no release section filled |
| Root LICENSE / NOTICE | MISSING | Absent (GPL-3.0 declared `Cargo.toml:114`; math-audio ISC, sofa MIT unreconciled) |
| Single release version story | MISSING (decision) | root 0.5.77 vs sotf 0.7.20 / daw 0.8.2 / autoeq 0.5.85 / capture 0.6.1 / sofa 0.2.2; HAL bundle hard-coded 1.0; daemon dual-version manual |
| Signing scripts exist | DONE | sign-macos.sh, sign-windows.ps1, build-msix/dmg/pkg |
| Signing/notarization in CI | MISSING | Manual env only; mac/win skipped if secrets empty, Linux continue-on-error — unsigned artifacts can pass all gates; systemwide builds unsigned unless --sign; dist/ still holds 0.7.14–0.7.19 |
| CI: 36 Gitea workflows incl. release gates | PARTIAL | linux-release-gate, artifact-release-check exist; main gate triggers only on release/** + manual; **no Windows job, no PR/main gate**; macOS full QA INCOMPLETE by design (`aggregate-qa.yml:45-48`); sotf-daw/systemwide/capture have no own workflows |
| sync_submodules freeze flow | DONE (exists, not run to green) | `Justfile:146-159` |
| Quality matrix current | MISSING | `matrix.md` generated 2026-11-03, revs match nothing current; rerun `collect.py` on frozen revs; "no coverage report" for all repos |
| Reproducible binaries | MISSING | `.cargo/config.toml:34` target-cpu=native on Apple Silicon (contradicts :21-25 SIGILL lesson); release source server is LAN HTTP (`sources.json:3`) |
| Load-bearing profile facts (do not "fix") | DONE — preserve | panic=unwind in sotf (`Cargo.toml:313`) is required by host catch_unwind; exact pins vergen==9.0.6 / libc==0.2.191 documented fragility; autoeq forbid(unsafe_code) is **dropped** by generate.py:442-470 in mono builds — know it, don't discover it post-release |
| Test suites green | MISSING | 2/7 workspaces fully green (Section 3) |

## 9. Suggested hardening order of work

Sequenced so each unit is independently verifiable and lands green before the next starts.
No step adds a feature. Estimated total: steps 1–4 are days, not weeks; steps 5–7 are the bulk.

1. **Unbreak the gates (B1, B2, B3, H21, H19-test).** Fix capture dep pin, sotf test field,
   daw decoder test, autoeq doctests, math benchmark metadata. *Verify:* `cargo test
   --manifest-path <ws>/Cargo.toml` compiles and runs for all 7 workspaces standalone on a
   clean checkout; record pass/fail/ignored counts. Add `cargo test --no-run` per workspace to CI.
2. **Freeze the inputs (B4, B6, B7, H7).** One gpui-toolkit rev (verify the "157 commits" log
   firsthand before choosing re-pin vs cherry-pick — critic could not), `rev=` on all 15 git
   deps, standalone-resolvable [patch] removal, submodule freeze to preflight-release green,
   align_crate_versions applied (11 files), duplicates resolved or allowlisted with lint at warn.
   *Verify:* `preflight.py --release` exit 0; `generate.py --check` PASS; fresh-clone build.
3. **Fail loudly instead of silently (B5, B8 + small kin).** NullDriver Err, MIDI tvOS stub Err,
   report_window iOS/tvOS error toast, plugin scan depth bound, ARCHITECTURE.md fix, exclusive/
   systemwide/platform labels in UI + release notes (H29-label). *Verify:* unit test per stub;
   grep for remaining `Ok(())` no-op stubs in driver/manager paths.
4. **Data-safety pack (H8–H11, H14/H15 + tests 2–4 in Section 4).** Transactional idempotent
   migrations + fixture tests; atomic saves everywhere (copy GPUI helper); config version +
   validation + quarantine-backup; SOFA allocation caps + mutated-read sweep; cursor checked_add.
   *Verify:* new tests green; kill-9 mid-save and mid-migration manual checks.
5. **Realtime-safety pack (H1, H2, H5, H26, H27, H17, H18, H13 + Section 6 #8/#11 quick parts).**
   Build off RT thread (or prove bounded), parallel-uniqueness assert+test, NIH catch_unwind +
   compile_error on all-features (H4), XTC/binaural degrade-to-silence, rtrb capture queue,
   Biquad NaN guards, FTZ PhantomData, heartbeat tied to frame counter, error-code-not-format!
   in cpal error closures. *Verify:* counting-alloc gate on a null backend (Section 4 #5/#7)
   green in headless CI; `cargo clippy` per workspace run and counted (today: sotf-daw ~17k
   generated warning lines — do **not** try to zero these; just stop the count growing).
6. **Gate what ships (H6, H23, H24, H28).** plugins-ffi check/test job; fix shutdown hang and
   remove nextest exclusion; denoiser fix-or-waive in writing; Windows CI job (build+test at
   least sotf-tui-class coverage for GPUI crates that compile headless); PR/main gate;
   rust-version + pinned toolchain matching CI. *Verify:* CI run on the frozen revs is the
   release evidence; rerun `collect.py` quality matrix on those revs.
7. **Release mechanics.** Decide single version vs per-workspace (record it); fill CHANGELOG
   release sections; root LICENSE/NOTICE; CI signing/notarization job or a signed manual step
   that blocks artifact publication; clean dist/ of 0.7.14–0.7.19; stamp HAL bundle version.
   *Verify:* signed artifacts from the exact frozen revs; install smoke test per OS.

**Explicitly NOT in this release** (defer, do not half-ship):

- Windows WASAPI loopback, SMTC media controls, MMCSS, WASAPI-exclusive; JACK; AU plugin export.
- HAL shmem layout change for false sharing (needs protocol version bump + Swift lockstep).
- FFT FIR path, O(n·m)→FFT offline convolution migration, SOFA spatial index (perf features).
- Refactors of daw_host.rs / audio_daemon.rs / repair.rs or any >5k-line file.
- Switching any workspace to panic=abort, or autoeq to unwind, without the H16 audit.
- `cargo update`, toolchain bump, or gpui-toolkit bump after step 2 without repeating step 6.
- Whitespace/clippy mass-fixes (17k warning lines) — churn invalidates test evidence.
- New backends, new plugin formats, auto-updater, FreeBSD support claims.

## 10. Unresolved / uninspected scope

This is a bounded audit, not an exhaustive one. Nothing below was verified; do not read silence
as safety.

- **sotf-3rdparties excluded by every auditor** (gpui fork, librespot, rubato forks) yet ships in
  the binary and is unpinned (B7). symphonia-add-ons likewise. Biggest blind spot (critic).
- **plugins-ffi bodies** spot-checked only, and excluded from all gates (H6).
- **~40 individual DSP plugin crates**: counted, not body-audited for per-plugin process()
  allocation/locks/panics (convolution, hal-output, resampler/upmixer spot-read only). Same for
  math-optimisation solvers (DE/CMA-ES/COBYLA/NSGA/Bayesian bodies), math-delaunay, math-rir,
  math-test-functions, math-dsp analysis/parallel_hammerstein/capture_localization files.
- **No perf measurement exists**: no auditor ran a bench, profile, latency test, suite-duration
  or flakiness measurement, or coverage %; all RT-cost claims (CAS contention, poll quantization,
  false sharing, encrypted-HAL cost) are static-reading inferences.
- **No cross-platform execution**: build-verification ran on this macOS (arm64) host only, on
  dirty trees, with some workspaces in parallel (times are upper bounds). All Windows/Linux/
  iOS/tvOS/Android/x86_64 claims are cfg/source inspection. AVX2 kernels never executed (arm64
  host) and NEON never on AVX2 CI; cross-arch numeric parity unmeasured.
- **sotf + sotf-daw test outcomes unknown**: because one test target each fails to compile, the
  pass/fail state of their remaining ~12,600 tests is unknowable until B2/B3 land. Clippy totals
  for sotf/sotf-daw/sotf-capture are partial (compile stopped early) and will grow.
- **Swift side partial**: SharedMemory/RingBuffer/SotFHALDriver heads read; Encryption.swift
  call-site tracing, RealtimeChaChaPoly full audit, ConfigBar (4,805 LOC), control.rs spinlock
  death-while-held recovery, and backing.rs SCM_RIGHTS rendezvous not body-verified. Swift test
  suite never run.
- **gpui-toolkit**: audited from the cargo checkout at 36bb357 only; sibling HEAD ("157 commits",
  per-fix commits b10c9c74/12f03fb6/f86a50b6/cdbeaa56/4164615c) UNVERIFIED; gpui-android's actual
  9caac53 body not read; toolkit tests never run; non-consumed toolkit crates (python-runtime
  58k LOC etc.) quantified only. Native screen-reader and Windows/Linux IME behavior unexercised.
- **App surfaces not deep-audited**: app-tui (52k LOC, spot-check only), app-cli, app-android/app-ios/
  app-tvos shells, sotf-server crates (mpd/dlna/cast/federation/spotify/tidal), sotf-dev-api,
  dev-driver, report-host, roomeq-workflow beyond sampled files (409 files), autoeq report/gpui crates.
- **Security lens is thin**: systemwide auth/IPC spot-read (incl. one dead-code authz branch,
  `security/verify.rs:26-39` vs `peer_class.rs:10-13` — delete or wire it); bearer-token,
  librespot, remote-server and sandbox-escape surfaces got persistence notes only; no dedicated
  crypto review of the two coexisting Swift AEAD implementations beyond their cross-check test.
- **Release mechanics read, not run**: signing/notarization/installer scripts located but never
  executed; align 57-duplicates count and preflight-release exit rest on auditor 12's runs
  (critic confirmed the underlying pins by direct read, did not re-run scripts); 35 of 36 Gitea
  workflow bodies unread; qa.py beyond line 100, checkout_sources.py, sync_submodules.py unread.
- **Unverifiables**: whether pinned nih-plug catch_unwinds internally (H5); whether downstream
  hosts always call Fir::prepare / pre-sanitize NaN / install FTZ guards; SOFA bomb not
  reproduced with a crafted fixture (code-inspected only — build the fixture with the H14 fix);
  recursion audit was spot-check only (one explicit-stack DFS confirmed good); layout_solver and
  graph-drain complexity not body-read.
- **Counts caveat (all sections)**: unwrap/expect/unsafe totals vary by auditor method (naive grep
  vs pre-#[cfg(test)] split vs tests.rs-file handling) and are mutually incomparable; several
  auditors' first naive counts (including target/worktrees) were discarded. Use counts for
  triage order within one auditor's method only.

---

## 11. Implementation addendum (post-implementation status)

All seven steps of section 9 were implemented with one commit per item
(79 unpushed local commits at the time of writing: sotf 16, sotf-daw 29,
sotf-systemwide 6, sotf-capture 6, autoeq 8, math-audio 9, sofa-reader 4,
symphonia-add-ons 1, plus root). Every commit was verified by the parent
session with the crate tests before committing; workers never committed.

Status of the release blockers:

- B1 build blockers: fixed and committed (AppConfig literal, decoder test,
  autoeq doctests, binaural metadata, unified math-audio pin).
- B1 math regressions: root-caused in math-audio and fixed with red-to-green
  tests (THD evaluation-band emission, localization LM solver). The fixed
  revision is unpushed, so downstream standalone builds need a re-pin after
  the math-audio push; sotf-capture standalone keeps 2 expected reds until
  then.
- B2 sources: [patch] removed, all 37 previously unpinned git dependencies
  now revision-pinned, GPUI seam unified to toolkit f1a07bf with API
  adaptation, crate versions aligned. Sampled empty-cache builds pass.
- B3 storage: transactional migrations with red-to-green tests, atomic writes
  at all config and preset save sites, version validation with quarantine on
  corrupt files. Residual: after opening an unsupported-newer config, the
  next normal save still overwrites the original at the canonical path.
- B4 audio hardening: silence on FFT failure, heartbeat tied to rendered
  frames, graph build off the realtime thread (which also fixed a real
  production gap where an empty startup host never built its graph).
- B5 realtime: no-default-wildcard handling, FTZ installed at the real
  callback boundary, nonfinite hardening of biquad and FDN paths.
- B6 security: shared-memory lap revalidation, zero-key fail-closed, IPC input
  bounds, SOFA size caps, bounded channels with queue caps, scan depth cap.
- B7 tests and quality: ffi tests gated in `just qa` (212/0), stale nextest
  exclusion removed, NIH and linear-phase fixtures re-derived for the proven
  intentional Kaiser-beta-5 semantics, crossover validation and FIR fixes,
  saturation test updated to intentional clamp semantics, upmixer exhaustive
  enum test.
- B8 release process: CI windows host-check job and pull_request gate added,
  rust-version and multiple_crate_versions hygiene, CHANGELOG Unreleased
  sections in all seven repos, root GPL-3.0 LICENSE and NOTICE.

Audit claims proven stale during implementation: H24 (cited files do not
exist; DenoiserModel latencies are derived and correct), most of H29
(only one real label fixed), the H26 RwLock claim (code uses try_lock),
and parts of H10/H13/H16 (scope notes in the respective commits).

Final matrix (parent-run, offline): `cargo check --all-targets` passes in all
7 workspaces; clippy exits 0 in all 7; lib tests sotf 1826/0, sotf-engine
890/0, sotf-host 741/0, autoeq 4101/0, math-audio 1846/0, sofa-reader 108/0
(full), systemwide daemon binary 293/0, ffi 212/0. `generate.py --check`,
`just preflight`, and the align script are clean. Known reds, all
pre-existing and documented: sotf-capture standalone 481/2 (clears after the
math push and re-pin) and saturation `audit_spectrum` (Tube harmonic
reference predates an intentional curve change; needs its own re-derivation
item).

Remaining actions need the user (outward-facing, not done here):
1. Push all submodules plus gpui-toolkit and math-audio.
2. Re-pin math-audio to the fixed pushed revision and gpui-toolkit to its
   pushed HEAD (which carries the H22 fixes), then rerun the matrices.
3. Update the root gitlinks and choose the release version scheme.
4. Run `just preflight-release` (needs online fetch; a fresh online fetch may
   need the cached `sotf-nalgebra` refs refreshed first).
5. Confirm the `windows-x64` CI runner label.
6. Decide whether genuine saved accuracy-mode presets whose bands are
   unresolvable under Kaiser-beta-5 may refuse on load with restitution, or
   must degrade (this affects the compatibility note).
7. Verify on Windows hardware (CI job is authored but was never executed).



