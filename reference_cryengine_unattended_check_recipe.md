---
name: reference-cryengine-unattended-check-recipe
description: "Working recipe (used 2026-11-26 on ITMPC) for checks in CryEngine AZ while Artur is away: lock and hold commands, build, direct game launch with a scenario, console idioms, an empty shader cache run, journal append."
metadata:
  node_type: memory
  type: reference
  originSessionId: c0d99af1-aa68-4851-aac0-48f0800b03d8
  modified: 2026-11-27T01:09:55.863Z
---

All commands from PowerShell, Python with `-I`. Agent name = one stable role for the task (e.g. `claude-itmpc-verify`); always pass `--agent`, a launch without it takes the lock under a stale default name.

- **State:** `python -I C:/CryEngine/AZ/tools/ui/agent_lock.py status` (lock, holds, queue, running GameLauncher/Sandbox/builds).
- **Before editing shared engine or game sources:** copy the files and the installed DLL + PDB to `C:/CryEngine/AZ/outputs/<task>-<date>/before/`, then `agent_lock.py hold <agent> <minutes> <paths...>`; `unhold <agent>` after the build.
- **Build one target (Profile):** `python -I C:/CryEngine/AZ/tools/ui/ib_build.py <Target> --agent <agent> [--paths ...]`. Targets: `CryRenderD3D12`, `Cry3DEngine`, `AZ` (Game.dll), `AZNoesis`, `AZSave`. No game may run during a build.
- **Launch with a scenario, no debugger:** `python -I C:/CryEngine/AZ/tools/ui/run_game_test.py <run name> <scenario.txt> --map <level> --timeout <s> --agent <agent> [--extra "-devmode +cvar value"]`. It takes the launch lock, snapshots and restores Artur's saves, ends its own launcher (never `quit`), and writes `tools/ui/test_out/<run name>/` (full `game.log`, filtered `log.txt`). A crash = no "scenario ended" line and a non-zero exit code; an assert dialog stops the wait.
- **Scenario lines** (`<delay s> <console command>`, delays count only during gameplay; scenarios live in `tools/ui/scenarios/`):
  - marks: `echo CHK_X text`; reading a cvar = its bare name;
  - real keys: `az_traversal_key w down|up|tap`, `lshift down` (sprint), `maxis_x N`;
  - camera: `az_weapon_input look <pitch> <yaw>` (VF_CHEAT: launch with `--extra "-devmode"`);
  - place: `az_campaign teleport <x> <y> <z> [yaw]`;
  - saves: `az_save_autosave 0` first, `az_save manual`, `az_load latest` (reloads the level, then the prewarm page);
  - NPCs: `az_npc_sight 0`, `az_npc_log 1` (crowd and brain lines appear in the log only with it), `az_chalkie_remove`, `az_chalkie_spawn <variant> <distance> <angle>`, `az_chalkie_list`;
  - health: `az_health`, `az_health damage N`, `az_health full`.
- **Empty shader cache run:** move `C:/CryEngine/AZ/user/shaders/cache` (and copy `shadercachemisses.txt`, `shaderlist.txt`) aside, run, delete what the run generated, move the original back. Script kept: `C:/CryEngine/AZ/outputs/itmpc-verify-20261126/run_cold.ps1` (does N launches and restores also on failure).
- **Journal record:** append one LF-terminated line; helper `outputs/itmpc-verify-20261126/journal.py <text file>` adds the time stamp. Say PLAN/HOLD before the work and RESULT after it, with file hashes and what was NOT done.

**Traps paid for on 2026-11-26:**
- **The display sleeps when Artur is away** (timeout 1 hour; synthetic game input does not reset it). With DLSS frame generation every level load then spends 10-14 s in `LEVEL_LOAD_ENDING` ("Textures startup streaming finished in 10.x sec") against 0.4 s with the display on, and before the fix of that day a load could stand still. Say in the result that a run was made with the display asleep; do not compare its load times with daytime runs. Check: idle seconds through `GetLastInputInfo`, `powercfg /query SCHEME_CURRENT SUB_VIDEO VIDEOIDLE`.
- **A/B of two builds:** keep the old DLL + PDB, swap them in `bin/win_x64` between launches (`outputs/itmpc-verify-20261126/swap_dll.ps1`, `run_one.ps1`), and always put the new one back. One launch per build proves nothing for a rare fault: before blaming a new crash on a change, grep `C:/CryEngine/AZ/LogBackups/error_*.log` for the same module and top frames (the nvwgf2umx crash in `CCommandList::End` of that day was already there on 2026-10-29).
- `[CVARS]: [CHANGED] variable [x] from [0] to [0]; Marked as [VF_CONST_CVAR]` at start is NOT a refused value: read the cvar back in the game (a bare cvar name in the scenario).
- `echo` is not a console command (the log says "Unknown command"), but the scenario runner logs every line, so `echo CHK_...` still works as a mark.
- Free meters already in the log: `AZ_MH_POSE frames=N` every 3 s (frames per second = delta / 3); `r_AZFirstSightLog 1` prints frames whose render-object compile took 8 ms or more (`[AZ first sight] ... wallMs ... firstCalls`); `SetGlobalState ... 'A'->'B' N seconds` gives every load stage; helper `outputs/itmpc-verify-20261126/reload_times.py <run>...`.
- A launch that stands still: `python -I tools/ui/hang_stacks.py <pid> <out.txt>` twice a few seconds apart (read-only, shows CPU per thread), before the harness ends it.
- A `run_in_background` shell command is not cut at 10 minutes; a foreground one is.
- **A guess about a rare crash goes into the build together with a counter or a log line** that fires when the guessed condition really happens, and comes out again when the counter stays silent or the crash count does not drop. On 2026-11-26 four plausible guesses about the driver crash were refuted this way in about an hour; none stayed in the tree. Read a cvar's real value in the game before reasoning about a mechanism that depends on it (`e_LodTransitionTime` was 0 on ITMPC, the review assumed 0.5).
- **GPU fault with no useful CPU stack** (DEVICE_HUNG 0x887A0006): read the Windows System log, provider `nvlddmkm` (id 153 = reset, id 13 = Xid text such as "SM Warp Exception: MMU Fault"), then relaunch with `+r_RayTracingDRED 1`: the report `C:/CryEngine/dx12_device_removed_<pid>_*.txt` gives the fault address and the operation codes around the unfinished one. Pass names are missing on the Streamline-wrapped queue, so match the codes against the stage's code. A CPU crash in `CDescriptorHeap::Init` or `GetGlobalDescriptorBlock` AFTER a device loss is a consequence (CreateDescriptorHeap on a removed device), NOT a full heap. Paid on 2026-11-26 (Woodland).
- The log of a direct GameLauncher launch is `C:/CryEngine/game.log` (engine root); `C:/CryEngine/AZ/game.log` is an old file that only collects crash text.
- Never stop a running batch script by killing it: the restore of the shader cache and of the saves sits in its `finally` and in the harness. Let it finish, or write the batch so that it checks a stop file between launches.

Related: [[reference_cryengine_two_machines]], [[feedback_cryengine_agents_lock_planning]], [[reference_cryengine_test_level_l000]], [[feedback_cryengine_check_runs_for_asserts]].
