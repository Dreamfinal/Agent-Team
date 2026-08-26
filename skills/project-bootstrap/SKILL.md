---
name: project-bootstrap
description: Bootstrap or register a canonical code Project Repo so Project-first sessions can reach Agent-Team Staff without binding a permanent Staff identity. Use for creating, importing, registering, or migrating a Project Repo.
---

# Project Bootstrap

Use this Team-level workflow whenever a code Project becomes canonical under the owner workspace.

1. Preserve the Project Repo's existing implementation/history; do not reset, clean, or rewrite history as part of bootstrap.
2. Ensure the Project root has `AGENTS.md`. Preserve all project-local rules and add exactly one **Optional Staff binding** section based on `../../templates/PROJECT_AGENT_TEAM_BRIDGE.md` if equivalent routing is not already present.
3. Ensure Project state uses root `CURRENT_STATE.md` under `../../policies/PROJECT_STATE_PROTOCOL.md`; do not create a parallel `STATUS.md` current-state source.
4. Register the canonical project name, useful aliases, owner classification, remote repo, and preferred local checkout in `../../policies/PROJECT_BINDINGS.md` when the owner has supplied/approved those facts.
5. Staff truth remains only in Agent-Team. Never copy Staff `SOUL.md`, `MEMORY.md`, `SKILLS.md`, or Team memory into a Project Repo.
6. The owner-machine Codex global bridge may make `/a` work before repo bootstrap, but it is an adapter, not canonical Project truth. Keep the repo-local bridge for portability to other machines/runtimes.
7. Make the operation idempotent: do not duplicate a bridge, binding row, or state file when one already exists.

Acceptance: a Project-first session can keep the current Project bound, resolve `/a <staff>` through canonical Agent-Team, and load the requested Staff without changing the Project working directory.