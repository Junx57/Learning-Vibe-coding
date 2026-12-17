---
name: slice
description: Break an aligned task into independent, modular, end-to-end verifiable slices with explicit Blocked by dependencies so mid-course changes stay localized, then wait for user approval before execution.
disable-model-invocation: true
---

# Slice

Decompose the active task in `.agent-work/<task-slug>/STATE.md` into small, independent, verifiable units so that if requirements or reality change mid-way, already-finished work remains valid and untouched.

## Slicing Rules
1. **Modular & decoupled**: Each slice should own a clean, self-contained scope so changing or dropping one slice causes minimal ripple to others.
2. **End-to-end verifiable**: Each slice ends in a concrete, checkable state (a working unit, a verified calculation/plot, a cited research section, or a complete argument section) — avoid half-baked horizontal layers that cannot be checked on their own.
3. **Explicit dependency edges**: Every slice declares `Blocked by:` (`None` or the exact slice numbers/titles that must finish first). Only add a blocking edge when a genuine dependency exists.
4. **Right-sized**: Each slice should fit comfortably in a single focused execution pass without overflowing context.

## Process

### 1. Load current state
- Read `.agent-work/INDEX.md` and the target `.agent-work/<task-slug>/STATE.md` (plus `GLOSSARY.md` if present).
- Inspect relevant workspace files so slices reflect the actual state of the workspace.

### 2. Draft slices for review
Present the proposed breakdown to the user as a numbered list:
- **Slice `<NN>` — `<Title>`**
  - **Blocked by**: `None` or `<NN>`
  - **Delivers**: Concrete artifact or state produced
  - **Verification**: Exact check to confirm this slice passed

If the user has NOT mentioned enabling subagents, keep execution single-agent by default. You may add one short line noting how many slices are independent in case the user wants to explicitly authorize subagents later.

Ask the user to confirm:
- Is the granularity right (too coarse or too fine)?
- Are the blocking edges accurate?
- Ready to approve and proceed to `/run`?

### 3. Write slice files upon approval
Once the user approves:
1. Create one file per slice under `.agent-work/<task-slug>/slices/<NN>-<slug>.md` using the template below.
2. Update `.agent-work/<task-slug>/STATE.md` (`Status: sliced` and populate `Slice Progress`) and `.agent-work/INDEX.md`.
3. Wait for `/run` (or execute immediately if the user explicitly says "approved, run it").

## Slice File Template

```markdown
# <NN>: <Slice Title>

- **Status**: pending
- **Blocked by**: None
- **Expected Output**: <paths or concrete artifact>

## Scope
<Concise description of what this slice accomplishes and what it does NOT touch>

## Acceptance & Verification
- [ ] Check 1
- [ ] Check 2

## Execution Notes
- _(Filled upon completion: verified facts, output paths, caveats)_
```
