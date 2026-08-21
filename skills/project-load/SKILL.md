---
name: project-load
description: Load a named Project Repo using the canonical project-state protocol. Use for `/p <project>`, open/load/resume requests, or reconstructing current project context without making changes.
---

# Project Load

1. Read `../../policies/PROJECT_STATE_PROTOCOL.md`.
2. Follow its `/p <project>` procedure exactly.
3. Resolve the Project Repo independently from the Team Repo; never assume the legacy `AI_Project/Project` path.
4. Read `CURRENT_STATE.md` as the canonical present-state snapshot.
5. Bind the resolved Project Repo as the active project for later `/s`.
6. Do not edit files or begin implementation during a load-only command.
7. Report a compact current-state summary and wait unless the owner combined `/p` with an explicit work request.
