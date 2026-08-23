# ChatGPT Project Bootstrap

For strict isolation in คุณTop's architecture, bind a ChatGPT Project to **one permanent Staff actor + one code Project Repo**. Create only the pairs that are actually used.

Examples: `s002 · Sara`, `s002 · Dex`, `wm · Veda`. Keep the existing Rex Project as Rex-only.

## Why this boundary

ChatGPT Project instructions apply to every chat in the Project, and Project memory may reference other chats in that same Project. Therefore a Team-wide or code-project-only ChatGPT Project can mix Staff context across chats. A Staff×Project boundary keeps both identity and project context isolated.

## Project instructions contract

Each ChatGPT Project must declare exactly:

- `BOUND_STAFF`: one canonical Staff from `TEAM.md`;
- `BOUND_PROJECT`: one canonical Project from `policies/PROJECT_BINDINGS.md`.

At the start of each chat:

1. Resolve canonical Agent-Team through the authorized local checkout.
2. Load `skills/staff-load/SKILL.md` for `BOUND_STAFF`, then load only that Staff's referenced identity/memory/skills.
3. Resolve and load `BOUND_PROJECT` through `skills/project-load/SKILL.md`, including the Project Repo's `AGENTS.md` and `CURRENT_STATE.md`.
4. Do not preload or switch to another permanent Staff in the same ChatGPT Project.
5. Do not bind another code Project in the same ChatGPT Project.
6. Direct Agent is the default execution mode unless the owner explicitly selects Codex Native, Rin, or Hotel.

## Memory setting

Use **Project-only memory** when available for these pair Projects. This keeps project chats from referencing conversations outside that Project. Canonical Staff and Project truth still comes from Agent-Team and the bound Project Repo, not ChatGPT memory.

## Clean changes

To change Staff while keeping the same code Project, open the corresponding other ChatGPT Project (for example `s002 · Sara` -> `s002 · Dex`). To change code Project, open a Project bound to that other repo. Do not use `/a` or `/p` as a clean identity/project reset inside a bound ChatGPT Project.

`/a <staff>` remains canonical for project-first runtimes such as Codex and for explicitly neutral sessions that do not rely on ChatGPT Project memory.
