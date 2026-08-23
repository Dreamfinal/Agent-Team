# Agent-Team — Runtime Entry Point

This repository is the canonical home of permanent AI staff identities, stable cross-project memory, permanent staff skills, role/authority definitions, and team policies.

## Session bootstrap

For ChatGPT, use `CHATGPT_BOOTSTRAP.md`: each persistent ChatGPT Project should bind one Staff actor + one code Project Repo so Project instructions/memory cannot mix Staff or project context across chats.

1. Read `USER.md`.
2. Read `TEAM.md`.
3. Select the permanent Staff actor requested by the owner. `/a <staff>` is the canonical Staff-binding command.
4. Load `agents/<staff-id>/AGENTS.md` and only the identity/memory/skills it references.
5. Bind a Project Repo separately. Project state must never be inferred from this Team Repo.
6. Staff binding and Project binding are independent and may arrive in either order.
7. Direct Agent is the owner's default execution mode unless the owner explicitly selects Codex Native, Rin, or Hotel for the task.

## Session commands

- `/a <staff>` binds a permanent Staff identity via `skills/staff-load/SKILL.md` without changing the active Project/worktree.
- `/p <project>` loads a bound Project Repo via `skills/project-load/SKILL.md` without changing the acting Staff.
- `/s [project]` saves verified canonical state via `skills/project-save/SKILL.md`.
- `/a` and `/p` are orthogonal and may be combined in one message, for example `/a dex /p s002`.
- `/p` and `/s` use `CURRENT_STATE.md`; migrated projects must not create new `STATUS.md` files.

## Supported execution modes

1. Direct Agent
2. Codex Native
3. Rin
4. Hotel

Rin and Hotel are separate modes. Hotel must not depend on Rin runtime.

## Hard boundary

Permanent identity is not project state. Do not store project source, project current-state snapshots, Hotel room execution state, Rin mailbox/log state, Codex scratch, runtime caches, or project backups here.
