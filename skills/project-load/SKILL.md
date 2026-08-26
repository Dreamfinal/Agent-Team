---
name: project-load
description: Load a named Project Repo using the canonical project-state protocol. Use for `/p <project>`, open/load/resume requests, or reconstructing current project context without making changes.
---

# Project Load

Follow `../../BOOTSTRAP.md` as the canonical session-state contract. `/p <project>` changes `ACTIVE_PROJECT` only: it must preserve `ACTIVE_ACTOR` and `ACTIVE_EXECUTION_MODE`.

1. Read `../../policies/PROJECT_BINDINGS.md` to resolve the owner-facing name/alias to the authorized standalone Project Repo.
2. Read `../../policies/PROJECT_STATE_PROTOCOL.md`.
3. Follow its `/p <project>` procedure exactly.
4. Never assume or fall back to the legacy `AI_Project/Project` path as canonical state.
5. Read the bound Project Repo's `CURRENT_STATE.md` as the canonical present-state snapshot.
6. Bind that exact Project Repo as `ACTIVE_PROJECT` for later `/s`; do not reset, replace, or auto-load `ACTIVE_ACTOR`, and do not change the execution mode.
7. If the binding is `PAUSED`, load only when the owner explicitly asked for it and do not infer resume/execution.
8. If the requested project is `DEAD`, report that owner classification instead of rebuilding/using it unless the owner explicitly changes the classification.
9. Do not edit files or begin implementation during a load-only command.
10. Report a compact current-state summary and wait unless the owner combined `/p` with an explicit work request.