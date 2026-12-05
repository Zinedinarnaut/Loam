# Changelog

## 2026-12-06

- Recorded all 46 Windows commit guard samples during a 45-second RTX 5060 Ti startup. Headroom went from 19.02 GiB before resume to 11.20 GiB on the first poll and reached 7.95 GiB at its lowest. The run reloaded the 98.5 MB pipeline cache. All 14 captures were black.
- Verified in three isolated CPU tests that Windows write-watch detects identical descriptor writes through the creation and copy APIs and a direct memory store. Defrag’s in-game descriptor tracking remains open.

## 2026-12-05

- Verified that the 98.5 MB pipeline cache reloads on the refreshed RTX 5060 Ti adapter ID. A 45-second input-free startup skipped the optional memory scan and retained normal memory reporting and guard checks. Captured frames stayed black.
- Verified Defrag’s root signature identity through the guest root, compute pipeline, and command-list APIs in CPU tests. Clearing or resetting the list invalidates the recorded binding. Releasing the root makes a previously recorded identity ineligible.
- Extended Defrag’s CPU fixture through simulated submission and fence completion. It accepts a valid zero cap value and rejects an identical-byte descriptor rewrite, a released heap or root signature, and completion from another queue.
- Compared write-watch journal assembly with four Windows write-watch replies in a CPU fixture. Direct insertion preserved the ordered dirty-page generations and removed one temporary buffer of 8–32 bytes for each dirty reply.

## 2026-12-04

- Reloaded the 9.7 MB RTX 5060 Ti pipeline cache and archived a 98.5 MB replacement after a 185-second input-free startup. Captured frames were black, and the game never reached the opening mission.
- Confirmed Defrag’s `b5, space1` binding from the exact shader’s resource metadata. CPU tests verified that the root recorded at pipeline creation and the bound root must refer to the same live object. In-game root binding remains unverified.
- Created a D3D12 device on the desktop-connected RTX 5060 Ti using its exact adapter ID. The input-free startup saved a 9.7 MB partial pipeline cache. The window closed before the menu or opening mission could be verified.
- Verified that Defrag’s test observer preserves a pending pipeline decision if the worker later reports failure. Existing pipeline readiness and scheduling tests passed.

## 2026-12-03

- Added CPU tests for the Defrag table at command recording. The tracker requires a qualified compute root and a current heap, rejects stale and cross-list bindings, and excludes bundle command lists. Runtime observation is still pending.
- The menu test found two Direct3D entries with the same RTX 5060 Ti name and distinct adapter IDs. The diagnostics selector now accepts the exact ID and rejects ambiguous matches. CPU tests and adapter inventory queries passed. A live replay with the exact selector is still pending.
- Exercised the deferred Defrag cap read end to end on the CPU. The fixture checks the original allocation’s bounds and identity, reacquires the descriptor and verifies a complete four-byte Windows read. It accepts zero and rejects partial reads and allocation replacement.
- Built an opt-in CPU diagnostic to measure submission lock wait, descriptor materialization and deferred-list preparation separately. The opening-mission measurement is pending.
- A guarded timing replay closed before the opening mission. Sampled Windows commit headroom stayed above the reserve, with a minimum of 17.47 GiB. The run yielded no opening-mission frame times or mesh timestamp samples.

## 2026-12-02

- Verified CPU checks for selecting the exact failed Defrag dispatch and reading its cap. The test-only checks reject partial descriptors, stale descriptor generations and allocations released or replaced during a read. The in-game observation is pending.
- Added CPU checks for the Defrag cap binding. The test-only resolver rejects stale, misaligned and truncated views. A successful read of zero remains a valid sample. The game’s dispatch still needs a verified backing allocation.
- Reproduced a three-record allocator interleaving in the Defrag fixture. Both whole-wave drain orders preserve the final count and record membership, and both produce a different indexed layout from the interleaving.

## 2026-12-01

- Traced Defrag’s shared cap from its constant-buffer binding through the leader’s shared-memory write and the group barrier. The CPU fixture isolates the read that a GPU probe needs to observe.
- Verified that the inner Defrag compare-and-swap retry retires at least one pending lane per round with its peer parked. Given valid addressing, coherent reads and ordered atomics, a Wave64 wave needs at most 64 rounds. The two enclosing scans have bounds of 1,024 slot visits per round and eight rounds when the shared cap is at most 1,024, with coherent shared memory and stable counts. Shared slot allocation can make output order observable.
- Verified a standalone Wave32 cap observer on the RTX 5060 Ti. A reader in a different hardware wave read back 0, 1,024 and 1,025 from the expected constant-buffer word with different values beside it. The in-game cap still needs observation.

## 2026-11-30

- Moved away from the barred window with three short inputs on the RTX 5060 Ti. The new view stayed lit for more than a minute after the last input and Windows stayed above its memory reserve. The 70-second input-and-recovery window measured 4.23 FPS, 230 ms median and 282 ms at the 95th percentile across 281 complete intervals.
- Profiled 256 settled frames of the prison window on an RTX 5060 Ti. The four largest pipeline ranges were mesh-related and totaled 15.1 ms per frame. Named ranges include other GPU work between pipeline binds.
- Added CPU checks for strided Defrag shared-memory stores. The checks distinguish both destinations and flag cross-wave writes that overlap another wave’s accesses. The private Defrag fixture also verifies the upper helper’s incoming execution masks, including the loop restore. A follow-up fixture verified that its two strided LDS store footprints are disjoint at a shared cap of 1,024 and can overlap by four bytes at 1,025. The runtime cap and progress guarantees still need verification.
- Read the final indirect arguments for eight compatible Cascading Shadows startup calls after GPU fence completion. All eight were 0 × 1 × 1. A dispatch with work and its visible output are still pending.
- An RTX 5060 Ti fixture verified the fence readback for the new mesh timing probe’s two timestamp layouts. The probe records GPU time around host mesh commands and the indirect argument clamp recorded on the same list. A matched title measurement is pending.

## 2026-11-29

- Verified a synthetic Defrag shared-memory handoff across 256 lanes on the RTX 5060 Ti. The test preserved the restored values while the other wave published into the same storage. The tightest layout audited from the game’s shader leaves 48 dwords for all scheduler state and other overhead.
- Used the host shader translator’s zero initialization for unmapped vector inputs to reduce Defrag’s saved state. In the CPU audit, all 18 lane-read sites fit with the other wave parked at the first barrier. The largest site uses 7,632 of 8,192 dwords before scheduling overhead. The in-game pipeline remains open.
- Checked which half of a Wave64 supplies the first active lane and where shader execution resumes after the exchange. All 266 enabled shader tests passed.
- Captured the second compatible Cascading Shadows command on RTX. It also submitted `0 × 1 × 1` workgroups. All sampled R8 and RGBA8 values matched across the capture. A dispatch with work still needs verification.
- The first warmed RTX upload-gap trial timed out before world rendering.
- Retried the warmed test with one Continue input at the timing used in the earlier successful replay. In the same stationary view, joining 256-byte gaps reduced sampled upload ranges by about 30%. Both modes measured 184 ms median across five alternating phases each.

## 2026-11-28

- Checked the shared-memory layout at all five barriers in Defrag. Rebuilding the logical thread index and one constant on resume brings the largest layout to 8,068 of 8,192 dwords, with 124 dwords available for scheduler and exchange state. The in-game pipeline check remains open.
- Captured the same two Cascading Shadows textures immediately before the target dispatch and before its follower on one RTX command list. The R8 plane and RGB channels of the RGBA8 texture matched at both points. The effect on the rendered scene remains open.
- Read back the final arguments for the first sampled Cascading Shadows command on RTX. The record was `0 × 1 × 1`, which launched zero workgroups. Raw R8 and all four RGBA8 channels stayed identical. A later invocation still needs a capture.
- Checked Defrag’s packed state transport against a CPU reference for all 128 lanes in both arrival orders. The first cross-wave exchange still exceeds the shared-memory budget.
- Ran the alternating upload-gap test on the RTX 5060 Ti. It reached the opening prison window and stopped at the Windows memory reserve before the full comparison finished.

## 2026-11-27

- Compared changed-only and full buffer uploads on RTX 5060 Ti with Wide hashing. In the same stationary Series S scene, sampled card uploads fell from 107.5 to 46.2 MB per frame. Median frame time moved from 190 to 188 ms across five alternating phases per mode.
- Captured both Cascading Shadows textures at the same dispatch boundary on the RTX 5060 Ti with the shadow pass enabled and skipped. The scene differed between runs. The visual check is still open.

## 2026-11-26

- Verified a synthetic two-wave shared-memory test for Defrag on an RTX 5060 Ti. The in-game pipeline still fails. Confirmed another Cascading Shadows dispatch and recorded where its two output textures transition. The visual check is still open.
- Added the matched hash comparison to the README and updated the sustained gameplay target to 33.3 ms per frame.
- Reached the prison checkpoint on an RTX 5060 Ti with the Series S profile. The serial hash run measured 3.24 FPS, 304 ms median, and 330 ms p95 over 269 frames.
- Added an opt-in parallel GPU buffer hash. A separate wide-hash run with limited texture catch-up reached the bunks at 3.15 FPS over 60 seconds. The Windows memory guard ended the run. The camera and texture settings differed from the serial run.
- Reduced shader buffer windows to 1 MiB and shortened their tails. Wide mode measured 4.97 FPS, 195 ms median, and 226 ms p95 across 278 frames in a 60-second barred-window sample. This was a different runtime preset from the earlier runs. The run reached its 12-minute limit with no new NVIDIA driver errors and about 5.5 GiB of Windows commit headroom near the end.
- Repeated the 60-second barred-window sample in Serial mode on the same `780a22f` runtime, RTX 5060 Ti, and Series S preset. Serial measured 3.21 FPS, 306 ms median, and 348 ms p95 across 182 frame intervals. Neither window had shader pipeline creation. GPU send, hash, and compare averaged about 116 ms per frame in Serial and 11 ms in Wide.
- Added a configurable Windows window title. Verified that frame counter updates keep the configured title.
- Added a PowerShell helper for measuring frame intervals from diagnostic logs.
- Posted the source snapshot with its license and upstream credits. BCPack tables stay outside Git and are supplied at build time when needed.
- Made Loam public and added the generated progress page, benchmark history, resolver inventory, and README badge.
- Added generated tile maps and count badges to README Status. The registry audit includes ordinal bindings and corrects the Windows total to 149 entries. The GFX10 panel counts names in the public opcode tables.
- Reworked README Status to match AnyPS5's badge row and treemaps. The shader panels show which opcode values have names in Loam's GFX10 tables.
- Added short WASD pulses for offline diagnostics that respect input from a physical stick. Verified movement away from the barred window in the opening prison room.
- Recorded 3.28 FPS, 303 ms median, and 328 ms p95 across 170 intervals in a stationary 60-second window with the lower-memory preset. Four follow-up runs reached the Windows commit reserve. Windows logged no new NVIDIA driver or display-reset events during those runs.
- Verified Direct3D 12 GPU upload heaps on an RTX 5060 Ti. A 1.5 GiB upload budget measured 5.15 FPS and 194.36 ms mean frame time over a stationary 60-second window. The test kept rendering through movement before reaching the Windows memory reserve. A 2 GiB trial reached the same reserve as the scene loaded. Windows logged zero display-driver resets in both runs.
- Switched the shader status map to synthetic decoder probes. It now shows the 64-bit VOPC, VOP2, and VOP1 forms in VOP3 and lists recognized opcodes by family.
- Added DXIL translation for the VOP3 packed-byte average instruction, `v_lerp_u8`. Verified independent byte rounding on an RTX 5060 Ti and WARP.
- Fixed disassembly for the SMEM instructions `s_memtime`, `s_memrealtime`, and `s_get_waveid_in_workgroup`. They now print just their destination register.
- Replaced the headline status tiles with the GTA VI playability roadmap. Each tile records the evidence and its completion check. Opcode and resolver maps remain available in the source reference.
- Restored the dense status grid in the README, with separate work tiles for missing pipelines, VOP3, and SMEM. The smaller cells show individual checks.
- Restored the original library and GFX10 treemaps in README Status and documented what accounted for the pipeline skips.
- Put the remaining DXIL work inside the VOP3 and SMEM tiles and added a matching row for missing pipeline checks.
- Scoped the pipeline tiles to the observed RTX opening-room work and distinguished rejected shader signatures from per-frame skips.
- Rechecked pipeline failures on an RTX 5060 Ti with runtime `4e137e5`. The status generator can wrap longer local labels inside the same tile grid.
- Listed the four shader entry names tied to the verified RTX failures in the README status grid.
- Enabled wave32 translation for a single 64-lane compute wave when Loam can verify that the widened branches synchronize safely. The particle visibility shader passed DXIL validation and created its D3D12 pipeline on an RTX 5060 Ti in a standalone probe and a fresh Loam boot, where the game also bound the pipeline.
- Fixed descriptor tracking for memory accesses guarded by EXEC. The alpha prefilter now passes DXIL validation and creates its D3D12 pipeline on the RTX in a standalone probe and a fresh Loam boot.
- Kept verified shader checks in the README grid and gave them a green marker. Particle visibility and alpha prefilter passed their pipeline checks.
- Added an experimental Wave32 path that splits a guest workgroup into two host workgroups while preserving guest IDs. Direct and indirect compute dispatches expand X for this path. Enable it for a selected DXBC container with `VICTORY_VIRTUAL_WAVES=separate-groups` and `VICTORY_VIRTUAL_WAVES_DIGEST` set to the container's digest in hex.
- Validated and dispatched the cascading-shadow pipeline in the opening scene on an RTX 5060 Ti. The prison yard rendered with visual artifacts. Defrag remains open.
