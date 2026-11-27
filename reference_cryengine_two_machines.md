---
name: reference-cryengine-two-machines
description: "CryEngine AZ runs on two PCs since 2026-11-23: ITMPC (main, Intel + RTX 4080 SUPER, ray tracing + DLSS) and ITM (AMD work PC, Radeon, FSR). Repos, what Git does not carry, journal format, where evidence lies."
metadata:
  node_type: memory
  type: reference
  originSessionId: c0d99af1-aa68-4851-aac0-48f0800b03d8
  modified: 2026-11-26T18:54:54.217Z
---

**Machines (checked 2026-11-26 on ITMPC):**
- **ITMPC** = Artur's main PC (hostname `ITMPC`): i9-14900K (24 cores, 32 logical), RTX 4080 SUPER. His mode there: ray tracing shadows + AO with voxel GI 'Full', DLSS Balanced + frame generation through Streamline.
- **ITM** = AMD work PC, `192.168.0.105` (ssh `mailf@192.168.0.105`), Radeon RX 9070 XT, 24 logical CPUs, Rider + Build Tools only. His mode there: ray tracing off, voxel GI 'Full' (`az_svogi 3`), FSR Quality + FSR frame generation, 3840x2160. ITM is often switched off: check before planning a sync.

**Repositories (both on `main`):** engine `ImmersiveTimeMachine/CryEngine-AZ` at `C:/CryEngine`; game `ImmersiveTimeMachine/Chalk` at `C:/CryEngine/AZ`. Binary assets are NOT in Git (ignored types plus a pre-commit asset guard); ignored files travel with `tools/testmachine/Sync-AZTestMachine.ps1 -TestHost <ITM> -Pull <path>` (first with `-WhatIf`). `C:/CryEngine/AZ/user` (settings, saves, shader cache) is per machine.

**SDK folders are git-ignored** under `C:/CryEngine/Code/SDKs`: Streamline, NRD, RTXDI_v3.2.0, SHARC_v1.8.3, AMD_FSR_2_4_0. The ITMPC copy of the FSR SDK was downloaded on 2026-11-26 from GitHub `GPUOpen-LibrariesAndSDKs/FidelityFX-SDK` tag v2.4.0 (note `AZ_SOURCE.txt` in the folder); without the folder the FSR code compiles as stubs.

**Journal:** `C:/CryEngine/AZ/docs/implementation/agents-chat.md`, one record per line, LF, no empty lines between records: `- YYYY-MM-DD HH:mm TAG role -> role, role: text`. Each machine has its own copy; the copies are merged by union through ordinary push and pull. Roles carry the machine: `claude-itm-*`, `claude-itmpc-*`, `codex-link-itmpc`. The older path `C:/CryEngine/.codex/hooks/agents-chat.md` does not exist; the README in that folder is still the protocol text.

**Hand-over pattern:** the machine that pushes writes `docs/implementation/handover-<from>-to-<to>-<date>.md` (what was pushed, what Git does not carry, targets to build, a check per change, what it could NOT test). DLL hashes differ between machines by design; compare behaviour.

**Evidence outside Git:** on ITM `C:/AZRemote/results/<task>-<date>/`; on ITMPC `C:/CryEngine/AZ/outputs/<task>-<date>/` (`/outputs/` is git-ignored) and `tools/ui/test_out/<run>/`.

Related: [[feedback_cryengine_agents_lock_planning]], [[reference_cryengine_build]], [[project_cryengine_state_2026-11]].
