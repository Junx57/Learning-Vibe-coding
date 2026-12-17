---
name: subagent-gate
description: Strict opt-in governance and dynamic orchestration rules for subagents. Enforces 0 subagents by default, requires explicit user authorization to enable subagents, caps concurrent subagents at 5, and guides the main agent to assign tasks and model tiers by need and difficulty.
---

# Subagent Gate (Opt-In & Dynamic Orchestration)

Subagent usage is strictly controlled by the user to protect quota, reduce coordination overhead, and keep execution transparent.

## 1. Opt-In Only (Default = 0 Subagents)
- **Default state**: `0` subagents. Execute everything in the main agent.
- **Hard rule**: Do NOT spawn any subagent unless the user has **explicitly authorized** subagents in the current task or prompt (e.g., "开启子智能体", "使用子智能体", "并行跑", "enable subagents", "use a subagent for review").
- Authorization applies only to the task/session where the user granted it (record `Subagents Authorized: yes` in `.agent-work/<task-slug>/STATE.md`). Never assume authorization carries over silently to unrelated tasks.

## 2. Dynamic Orchestration When Authorized (Cap <= 5)
When the user authorizes subagents, the **main agent acts as orchestrator** and dynamically decides count, assignment, and model tier — **<= 5 is a hard ceiling, not a target**:
- **Dispatch by real need (`0..5`)**:
  - If a task is small or tightly coupled, dispatch `0` or `1` subagent even when authorized.
  - Only run multiple subagents in parallel when slices are genuinely independent and have **non-overlapping write scopes** (never let two subagents edit the same file concurrently).
  - Never exceed **5 concurrent subagents**.
- **Match model tier to task difficulty**:
  - **Lightweight / fast model**: bulk file reading, log scanning, literature/source gathering, mechanical formatting, or routine checks.
  - **High-capability model**: complex reasoning, core architecture/modeling/coding, difficult debugging, and the final objective review.
- **Guard the main context**: Instruct subagents to return concise, structured findings and artifact paths rather than raw log dumps.
- **Stay transparent**: Before or when dispatching, briefly state each subagent's role, scope, and chosen model tier.

## 3. Final Review Rule
- **Subagents NOT authorized**: The main agent performs a full objective self-review after all slices complete, then adds a single-line prompt at the end of the reply offering to run 1 independent subagent review if the user chooses to enable it.
- **Subagents authorized**: After all slices complete, dispatch **1 independent high-capability subagent** with a fresh context to perform the final objective review against `STATE.md`'s Verification Contract.
