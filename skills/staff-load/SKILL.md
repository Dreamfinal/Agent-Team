---
name: staff-load
description: Bind a permanent Staff identity to the current session without changing the active Project Repo. Use for `/a <staff>`, `open <staff>`, or `use <staff>` requests.
---

# Staff Load

Follow `../../BOOTSTRAP.md` as the canonical session-state contract.

`/a <staff>` is an **actor transition**: it selects who is acting, sets `ACTIVE_ACTOR`, and must preserve `ACTIVE_PROJECT` and `ACTIVE_EXECUTION_MODE`. It does not select a project and must not change the current working repository. If no Staff actor was supplied by the current entry context or selected in this session, remain `BASE_MODEL` and do not load any permanent Staff SOUL/MEMORY/SKILLS.

1. Resolve `<staff>` case-insensitively against `../../TEAM.md`. Canonical IDs are: `rex`, `sara`, `iris`, `rey`, `dex`, `maya`, `veda`, `newwie`, `nova`.
2. Read `../../AGENTS.md`, `../../USER.md`, and `../../TEAM.md` from the canonical Agent-Team Repo.
3. Read `../../agents/<staff-id>/AGENTS.md`.
4. Load only the Staff identity/memory/skill files referenced by that Staff bootstrap (normally `SOUL.md`, `MEMORY.md`, `SKILLS.md`, plus explicitly referenced supporting files).
5. Keep any already-bound Project Repo active and preserve the current execution mode. Do not `cd` into Agent-Team and do not treat the Staff home as a project workspace.
6. If no Project is bound yet, Staff selection is still valid; set only `ACTIVE_ACTOR`, leave `ACTIVE_PROJECT` unset, and wait for `/p <project>` or an explicit project/work request.
7. In ChatGPT, prefer selecting one Staff actor at the start of a new chat. Previously loaded Staff context cannot be physically removed from that chat's context window. A later `/a <other-staff>` is therefore an intentional handoff, not a clean identity reset; for strict Staff isolation, start a new chat and select the new Staff there. In project-first runtimes such as Codex, a later `/a <other-staff>` may replace the acting Staff while preserving the Project binding.
8. Temporary Codex helpers and Hotel Guests are not permanent Staff and are never selected through `/a`.
9. If Agent-Team cannot be resolved from the current environment, fail clearly instead of inventing a Staff identity.

## Project-bound runtime bootstrap

When the runtime starts inside a Project Repo (for example Codex), resolve the Team Repo in this order:

1. explicit `AGENT_TEAM_HOME`, if configured;
2. `../../Agent-Team` relative to the standard `Documents/AI_Workspace/Projects/<project>` checkout layout;
3. an already-authorized local Agent-Team checkout discovered by the runtime.

After resolving it, execute this skill while keeping the Project Repo as the working repository.

## Examples

- No `/a` — keep the current Project and work as `BASE_MODEL`; load no Staff identity/skills.
- `/a dex` — overlay Dex; keep the current Project.
- `/a sara` then `/p s002` — overlay Sara, then load S002.
- `/p wm` then `/a veda` — keep WM bound and overlay Veda.
- `/a dex /p s002` — when both commands arrive together, apply Staff binding and Project binding independently, then perform the requested work.
- In ChatGPT, to go from a Staff-loaded chat back to clean `BASE_MODEL`, start a New chat; do not simulate an unload.