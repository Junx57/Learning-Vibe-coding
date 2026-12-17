---
name: checkpoint
description: Either save a clean, verifiable pause/completion state with standardized next-session entry points (without auto git commit), or resume an existing task in a fresh conversation without redoing verified work.
disable-model-invocation: true
---

# Checkpoint

Own clean handoffs across sessions so long-running or multi-stage work never loses progress or wastes tokens repeating verified steps.

Determine from the user's request whether this call is **Save (pause / close out)** or **Resume (pick up in a new session)**.

---

## Mode A: Save (Pause or Close Out)

1. **Stop at a safe boundary**: Finish the current atomic step or leave it cleanly noted; start nothing new.
2. **Keep everything inside workspace**: Ensure all temporary files live in `.agent-work/<task-slug>/tmp/` (clean up obsolete temp clutter if safe). Never write handoff files to `%TEMP%` or `/tmp`.
3. **Never auto-commit**: Do NOT run `git commit` or `git push`. Instead, list the formal workspace files created or modified so the user can review and commit whenever they choose.
4. **Update `STATE.md` and `INDEX.md`**:
   - Stamp the current date and time, noting that claims were verified as of this timestamp.
   - Reference deliverables, slices, and logs by workspace path — do not paste large file contents.
   - Record:
     - **Landed Artifacts & Verified Facts** (what is proven done)
     - **Remaining Slices / Open Items** (exact next step)
     - **Known Caveats / Gotchas** (what failed or must be watched out for)
     - **Next-Session Entry Point** (clear instructions for resuming, pivoting via `/pivot`, or starting a linked next stage via `/align`).
5. **Reply concisely** with the saved state summary, modified deliverable paths, and the exact entry point for the next conversation.

---

## Mode B: Resume (Session Pickup)

1. **Locate the task**: Read `.agent-work/INDEX.md` and the target `.agent-work/<task-slug>/STATE.md` (plus `GLOSSARY.md` and pending files in `slices/`).
2. **Treat prior verified state as authoritative**:
   - Check briefly whether referenced files on disk were modified externally since the `STATE.md` timestamp.
   - **Do NOT re-run completed verifications or redo finished slices** unless there is evidence of external change or a contradiction.
3. **Summarize & confirm resume point**:
   - State in 3-5 bullets: what is already verified and inherited, whether anything drifted on disk, and the exact next ready slice (or proposed `/pivot` if the user brought new requirements).
   - Continue directly into `/run` or `/pivot` as directed by the user.
