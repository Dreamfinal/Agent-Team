# Agent-Team — Runtime Entry Point

This repository is the canonical home of permanent AI staff identities, stable cross-project memory, permanent staff skills, role/authority definitions, and team policies.

## Session bootstrap

For ChatGPT, use `CHATGPT_BOOTSTRAP.md`: a persistent ChatGPT Project should bind one code Project Repo and stay identity-neutral by default. Permanent Staff identity is an optional session overlay, not required baseline context.

1. Read `USER.md` and `TEAM.md` only when Team/Staff routing is needed.
2. If the owner does **not** request a permanent Staff actor, remain in `BASE_MODEL` mode: do not load any Staff `SOUL.md`, `MEMORY.md`, or `SKILLS.md`.
3. Before acting, obey the bound Project Repo's own role/authority rules. `BASE_MODEL` may handle work only when the Project contract does not require a named Staff authority for that task.
4. If the owner requests `/a <staff>`, load that Staff through `skills/staff-load/SKILL.md` and only the files referenced by that Staff bootstrap.
5. Bind Project Repo truth separately. Project state must never be inferred from this Team Repo.
6. Staff binding and Project binding are independent. A Project may be used by the base model with no Staff selected when its own contract permits.
7. Direct execution by the current actor (base model or selected Staff) is the owner's default unless the owner explicitly selects Codex Native, Rin, or Hotel for the task.

## Session commands

- `/a <staff>` optionally overlays a permanent Staff identity via `skills/staff-load/SKILL.md` without changing the active Project/worktree.
- With no `/a`, the session stays `BASE_MODEL` and must not load Staff SOUL/MEMORY/SKILLS.
- `/p <project>` loads a bound Project Repo via `skills/project-load/SKILL.md` without requiring any Staff actor.
- `/s [project]` saves verified canonical state via `skills/project-save/SKILL.md`.
- `/a` and `/p` are orthogonal and may be combined in one message, for example `/a dex /p s002`.
- Once a Staff identity has been loaded into a ChatGPT chat, returning to a truly clean `BASE_MODEL` requires a New chat; do not pretend `/a` can unload prior context.
- `/p` and `/s` use `CURRENT_STATE.md`; migrated projects must not create new `STATUS.md` files.

## Supported execution modes

1. Direct Agent
2. Codex Native
3. Rin
4. Hotel

Rin and Hotel are separate modes. Hotel must not depend on Rin runtime.

## Hard boundary

Permanent identity is not project state. Do not store project source, project current-state snapshots, Hotel room execution state, Rin mailbox/log state, Codex scratch, runtime caches, or project backups here.
