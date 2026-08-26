# Agent-Team — Runtime Entry Point

This repository is the canonical home of permanent AI staff identities, stable cross-project memory, permanent staff skills, role/authority definitions, and team policies.

## Global session contract

1. Read `BOOTSTRAP.md` first. It is the canonical environment-wide contract for `ACTIVE_ACTOR`, `ACTIVE_PROJECT`, execution mode, `/a`, `/p`, `/s`, and Rex Desktop Bridge routing.
2. Read `USER.md` and `TEAM.md` only when Team/Staff routing is needed.
3. If no Staff actor is explicitly supplied by the current entry context or selected in the current session, remain `BASE_MODEL` and do not load Staff `SOUL.md`, `MEMORY.md`, or `SKILLS.md`.
4. Before project work, obey the active Project Repo's own `AGENTS.md` and authority rules. Project truth must never be inferred from this Team Repo.
5. Direct execution by the current actor is the default unless the owner explicitly selects Codex Native, Rin, or Hotel.

## Session commands

- `/a <staff>` → `skills/staff-load/SKILL.md`; changes `ACTIVE_ACTOR` and preserves `ACTIVE_PROJECT`.
- `/p <project>` → `skills/project-load/SKILL.md`; changes `ACTIVE_PROJECT` and preserves `ACTIVE_ACTOR`.
- `/s [project]` → `skills/project-save/SKILL.md`; saves verified canonical Project state without changing actor or execution mode.
- Creating/importing/registering a new canonical code Project → `skills/project-bootstrap/SKILL.md`; installs the Project→Agent-Team bridge without binding permanent Staff.
- `/a` and `/p` are orthogonal and may be combined in either order.
- A clean `BASE_MODEL` reset in ChatGPT requires a New chat after Staff identity content has been loaded.
- `/p` and `/s` use `CURRENT_STATE.md`; migrated projects must not create new `STATUS.md` files.

## Supported execution modes

1. Direct Agent
2. Codex Native
3. Rin
4. Hotel

Rin and Hotel are separate modes. Hotel must not depend on Rin runtime.

## Hard boundary

Permanent identity is not project state. Do not store project source, project current-state snapshots, Hotel room execution state, Rin mailbox/log state, Codex scratch, runtime caches, or project backups here.
