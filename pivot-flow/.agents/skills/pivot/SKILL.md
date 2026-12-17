---
name: pivot
description: Adapt an in-flight or completed task when requirements, findings, or constraints change, using actual landed workspace artifacts as the source of truth and minimizing rework to remaining slices.
disable-model-invocation: true
---

# Pivot

Real work uncovers surprises. Use `/pivot` whenever requirements change, a premise fails during `/run`, or new findings reshape the plan — preserving verified work and updating only what truly needs to change.

## Process

### 1. Ground in reality first (Artifacts > Old Plan)
- Read `.agent-work/<task-slug>/STATE.md` and existing `slices/`.
- Inspect the **actual landed artifacts** in the workspace (code, scripts, data, drafts, notes). Treat what actually exists and has been verified on disk as the authoritative baseline — not outdated assumptions from earlier chat turns.

### 2. Clarify the delta (lightweight)
- If the user's change request introduces new ambiguity or changes the **Verification Contract** or **Hard Boundaries**, ask 1 quick frontier round (with recommended answers) to confirm the delta.
- Do not re-grill parts of the task that have not changed.

### 3. Re-plan with minimal blast radius
Classify existing slices cleanly:
- **Keep (`done`)**: Verified artifacts that remain valid under the new direction. Do not redo them.
- **Revise (`revised` / `pending`)**: Unfinished or affected slices whose scope, dependencies, or verification checks must be updated.
- **Drop (`obsolete`)**: Slices no longer needed (mark `Status: obsolete` with a 1-line reason instead of silently deleting history).
- **Add (`pending`)**: New independent slices required by the change.

### 4. Present the pivot diff and confirm
Show the user a concise change summary:
- What stays intact (already landed & valid)
- What is revised / dropped / added
- Updated dependency order and verification criteria

Once confirmed:
1. Update `.agent-work/<task-slug>/STATE.md` (record the pivot reason, date, and updated Verification Contract) and affected files in `slices/`.
2. Update `.agent-work/INDEX.md`.
3. Proceed to `/run` if the user says to continue immediately, otherwise wait for `/run`.
