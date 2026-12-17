# Workspace Agent Rules

These rules apply to every new conversation in this workspace (Antigravity, Codex, and any compatible agent).

## 1. Strict Workspace Boundary
- Never create, modify, or download any project file, script, draft, cache, or temporary artifact outside the current workspace root (no `%TEMP%`, `/tmp`, Desktop, or external drives).
- All non-deliverable planning, task state, drafts, temporary scripts, and intermediate artifacts MUST live inside `.agent-work/<task-slug>/` (which is gitignored).

## 2. Cold-Start Orientation
- At the start of a new conversation, read `.agent-work/INDEX.md` first if it exists.
- Determine whether the user's request continues an existing `<task-slug>`, starts a new stage referencing a prior task, or opens a parallel independent task. Never overwrite another task's folder.

## 3. User Sovereignty (Subagents & Git)
- **Subagents are opt-in only**: Default to **0 subagents**. Do NOT spawn subagents unless the user explicitly asks to enable/use subagents or run in parallel. When authorized, orchestrate dynamically by task need and difficulty with a hard cap of **<= 5 subagents**.
- **No automatic Git commits**: Never run `git commit` or `git push` automatically; the user decides when to commit.

## 4. Workflow Skills (`.agents/skills/`)
- **User-invoked workflow stages**:
  - `/align` — Clarify goal, verification criteria, boundaries, and key terms; initialize `.agent-work/<task-slug>/STATE.md`.
  - `/slice` — Break work into independent, verifiable slices with explicit `Blocked by` dependencies; wait for user approval.
  - `/run` — Execute approved ready slices in batch with real verification; stop only on completion, premise failure (2x), or irreversible action.
  - `/pivot` — Re-plan remaining slices against actual landed artifacts when requirements or findings change.
  - `/checkpoint` — Save verified state and next-session entry points, or resume an existing task without redoing verified work.
- **Model-invoked disciplines**: `engineering-core`, `subagent-gate`, `workspace-boundary`.
