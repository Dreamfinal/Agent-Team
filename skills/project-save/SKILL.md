---
name: project-save
description: Save verified work into a bound Project Repo canonical state. Use for `/s`, save/checkpoint requests, or when CURRENT_STATE.md and decisions must be refreshed after work.
---

# Project Save

Follow `../../BOOTSTRAP.md` as the canonical session-state contract. `/s` saves Project state and must preserve `ACTIVE_ACTOR`, `ACTIVE_PROJECT`, and `ACTIVE_EXECUTION_MODE`.

1. Read `../../policies/PROJECT_STATE_PROTOCOL.md`.
2. Follow its `/s [project]` procedure exactly.
3. Re-read current evidence and the latest state before writing.
4. Update `CURRENT_STATE.md` only from verified current truth.
5. Update `DECISION_LOG.md` only when a durable decision changed.
6. Preserve unrelated concurrent edits and decision history.
7. `/s` does not imply commit, push, publish, Rin dispatch, Hotel actions, or personal-memory changes.
8. Report briefly what was saved and whether the decision log changed.
