---
name: align
description: Clarify the goal, verification criteria, hard boundaries, and key terms for a new or next-stage task through lightweight frontier grilling, then initialize .agent-work/<task-slug>/STATE.md without writing bloated upfront specs.
disable-model-invocation: true
---

# Align

Establish a crisp, shared understanding of **what** the user wants and **how we will prove it works**, without over-specifying implementation details that may change once real work begins.

## Process

### 1. Check existing tasks first
- Read `.agent-work/INDEX.md` if it exists.
- If the user is building on a prior stage or task, inspect that prior task's `.agent-work/<prior-slug>/STATE.md` and referenced artifacts so you do not ask the user for facts already recorded.

### 2. Investigate facts yourself
- Finding **facts** (reading workspace files, checking tools, inspecting existing outputs) is the agent's job. Never ask the user a question you can verify directly from the workspace.
- Reserve questions strictly for **decisions** only the user can make.

### 3. Grill the decision frontier in rounds
Ask only the **frontier** — decisions whose prerequisites are already settled. Present the whole frontier in one concise round, numbered, each with a recommended default so the user can reply quickly:

```markdown
Q1 - **<Topic>**: <Concise question and key options>
-> Recommended: <Your recommendation and brief reason>
```

Keep alignment lightweight. Only settle four things:
1. **Goal & deliverables**: What concrete outcome/artifact should exist when this task is done?
2. **Verification contract**: What 2-4 objective checks will prove the deliverable is genuinely right (e.g., runnable output, numerical/formula checks, primary-source citations, logical/style checks)?
3. **Hard boundaries**: What must NOT be changed, touched, or assumed?
4. **Key terms / symbols (optional)**: Only if domain terms or notation could cause ambiguity, seed `.agent-work/<task-slug>/GLOSSARY.md`.

Do NOT lock down fragile low-level implementation details upfront; let execution and real artifacts refine them.

### 4. Initialize task state
Once the user confirms alignment:
1. Choose a short, descriptive `<task-slug>` (e.g., `01-lit-review`, `sim-baseline`, `auth-refactor`) that does not collide with existing folders in `.agent-work/`.
2. Create `.agent-work/<task-slug>/STATE.md` using the template below (and `GLOSSARY.md` if needed).
3. Register the task in `.agent-work/INDEX.md`.
4. Do NOT start execution yet unless the user explicitly asks; suggest running `/slice` next.

## `STATE.md` Template

```markdown
# Task State: <task-slug>

- **Status**: aligned
- **Updated**: <YYYY-MM-DD HH:MM>
- **Linked Prior Task**: <prior-slug or None>
- **Subagents Authorized**: no (opt-in only)

## Goal & Deliverables
- ...

## Verification Contract
- [ ] Criterion 1 (objective, verifiable)
- [ ] Criterion 2 (objective, verifiable)

## Hard Boundaries
- ...

## Landed Artifacts & Verified Facts
- _(None yet)_

## Slice Progress
- _(Run `/slice` to generate independent slices)_

## Next-Session Entry Point
- **Continue**: Run `/slice` to break this task into independent verifiable slices.
- **Pivot / Change**: Run `/pivot` with updated requirements at any time.
```
