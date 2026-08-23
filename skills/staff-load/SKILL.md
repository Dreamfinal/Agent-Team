---
name: staff-load
description: Bind a permanent Staff identity to the current session without changing the active Project Repo. Use for `/a <staff>`, `open <staff>`, or `use <staff>` requests.
---

# Staff Load

`/a <staff>` selects **who is acting**. It does not select a project and must not change the current working repository.

1. Resolve `<staff>` case-insensitively against `../../TEAM.md`. Canonical IDs are: `rex`, `sara`, `iris`, `rey`, `dex`, `maya`, `veda`, `newwie`, `nova`.
2. Read `../../AGENTS.md`, `../../USER.md`, and `../../TEAM.md` from the canonical Agent-Team Repo.
3. Read `../../agents/<staff-id>/AGENTS.md`.
4. Load only the Staff identity/memory/skill files referenced by that Staff bootstrap (normally `SOUL.md`, `MEMORY.md`, `SKILLS.md`, plus explicitly referenced supporting files).
5. Keep any already-bound Project Repo active. Do not `cd` into Agent-Team and do not treat the Staff home as a project workspace.
6. If no Project is bound yet, Staff selection is still valid; wait for `/p <project>` or an explicit project/work request.
7. A later `/a <other-staff>` replaces the acting Staff identity but preserves the Project binding unless the owner also changes it.
8. Temporary Codex helpers and Hotel Guests are not permanent Staff and are never selected through `/a`.
9. If Agent-Team cannot be resolved from the current environment, fail clearly instead of inventing a Staff identity.

## Project-first runtime bootstrap

When the runtime starts inside a Project Repo (for example Codex), resolve the Team Repo in this order:

1. explicit `AGENT_TEAM_HOME`, if configured;
2. `../../Agent-Team` relative to the standard `Documents/Projects/<project>` checkout layout;
3. an already-authorized local Agent-Team checkout discovered by the runtime.

After resolving it, execute this skill while keeping the Project Repo as the working repository.

## Examples

- `/a dex` — bind Dex; keep the current Project.
- `/a sara` then `/p s002` — bind Sara, then load S002.
- `/p wm` then `/a veda` — keep WM bound and switch the acting Staff to Veda.
- `/a dex /p s002` — when both commands arrive together, apply Staff binding and Project binding independently, then perform the requested work.