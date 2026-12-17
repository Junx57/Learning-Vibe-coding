---
name: run
description: Execute all approved ready slices in batch with real verification, honoring opt-in subagent authorization (<= 5 cap), stopping only on completion, repeated premise failure (2x), or irreversible/out-of-bounds actions, and ending with review and next-session entry points.
disable-model-invocation: true
---

# Run

Autonomously execute approved slices for `.agent-work/<task-slug>/` in batch while maintaining strict verification rigor, workspace boundaries, and user sovereignty.

## Mandatory Disciplines
Always apply:
- `engineering-core` (real evidence over claims, fact vs inference, attack-the-premise, minimal clean output)
- `subagent-gate` (default 0 subagents; only spawn if the user explicitly authorized subagents, dynamic <= 5 cap by need and difficulty)
- `workspace-boundary` (no files outside workspace; temporary artifacts strictly inside `.agent-work/<task-slug>/tmp/`; never auto `git commit` or `git push`)

## Process

### 1. Resolve target task & ready frontier
- Read `.agent-work/<task-slug>/STATE.md` and all files in `.agent-work/<task-slug>/slices/`.
- Identify the **ready frontier**: slices with `Status: pending` whose `Blocked by` slices are all `done`.
- Never re-run or redo slices already marked `done` unless the user explicitly asks or a real contradiction is discovered.

### 2. Batch-execute ready slices
Work through all ready slices continuously without pausing after each slice:
- **If subagents are NOT explicitly authorized by the user**:
  - Execute ready slices sequentially in the main agent.
  - After each slice, run its `Acceptance & Verification` checks with real evidence, update the slice file (`Status: done` + `Execution Notes`), and update `STATE.md`.
- **If subagents ARE explicitly authorized by the user**:
  - Follow `subagent-gate`: dynamically decide how many subagents to dispatch (`0..5`, never exceeding 5), assign non-overlapping write scopes, and match model tier to slice difficulty.
  - Briefly state each subagent's task and chosen model tier so execution stays transparent.
  - Integrate outputs, verify against real artifacts, and update slice files and `STATE.md`.

### 3. Hard stop triggers (pause and report immediately)
Stop the batch ONLY when one of these three conditions occurs:
1. **All slices are done** -> proceed to Step 4 (Final Review & Handoff).
2. **Attack the premise (`2x` failure)**: Two consecutive attempts under the same assumption fail verification. Stop immediately, write down the failing assumption and real evidence, save current state in `STATE.md`, and ask the user whether to adjust or run `/pivot`.
3. **Irreversible or out-of-bounds action**: An action would violate `Hard Boundaries`, delete important user data, or perform an irreversible external action.

### 4. Final Review & Next-Session Entry Point
When all slices are complete:
- **If subagents were NOT authorized**:
  1. Switch to an objective reviewer mindset in the main agent and perform a comprehensive self-review against `STATE.md`'s **Verification Contract**, `GLOSSARY.md` (if any), and `engineering-core`. Fix any real issues found.
  2. In the final reply, explicitly include:
     - A clear prompt: *"If you would like an independent subagent to run one extra objective final review pass, let me know to enable a subagent."*
- **If subagents WERE authorized**:
  1. Dispatch **1 independent high-capability subagent** with a fresh context window to review all deliverables against `STATE.md`'s **Verification Contract** and `engineering-core`.
  2. Resolve verified findings and re-verify.

### 5. Close out state (No auto Git commit)
- Update `.agent-work/<task-slug>/STATE.md` (`Status: completed` or `paused-on-premise`) and `.agent-work/INDEX.md`.
- Do NOT run `git commit` or `git push`.
- In both `STATE.md` and the final reply, always include a **Next-Session Entry Point** section:
  1. **Deliverables & Modified Files** (exact workspace paths, convenient for the user to review or commit).
  2. **Verified Conclusions** (facts vs remaining caveats/open questions).
  3. **How to Continue / Next Stage**: exact files to reference if starting a follow-up stage or continuing work.
  4. **How to Change / Pivot**: which artifacts are stable and which parts can be cleanly revised via `/pivot`.
