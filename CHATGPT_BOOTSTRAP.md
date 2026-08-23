# ChatGPT Project Bootstrap

For คุณTop's architecture, bind each persistent ChatGPT Project to **one code Project Repo only**. The Project is identity-neutral by default.

Examples: `s002`, `wm`, `Dragoon-TH`, `MiroFish-lab`. Keep the existing `Rex` Project as a special Rex-only environment.

## Core rule: Project-first, Staff-optional

A new chat starts in `BASE_MODEL` mode unless the **current chat** explicitly requests `/a <staff>` (or equivalent natural language). In `BASE_MODEL`, do not load any permanent Staff `SOUL.md`, `MEMORY.md`, or `SKILLS.md`.

The code Project remains bound independently. Load Project truth from its canonical Repo (`AGENTS.md`, `CURRENT_STATE.md`, and task-relevant files) whether or not a Staff actor is selected. Project role/authority rules still apply: if the requested task explicitly requires a named Staff authority, `BASE_MODEL` must not bypass that gate; select that Staff with `/a` before doing the gated work.

## Optional Staff overlay

When `/a <staff>` is requested:

1. resolve canonical Agent-Team;
2. execute `skills/staff-load/SKILL.md`;
3. load only that Staff bootstrap and referenced identity/memory/skills;
4. keep the same code Project bound;
5. treat the Staff identity as a **chat-local overlay**, not Project state.

A Staff overlay cannot be physically unloaded from an existing ChatGPT context. To return to a truly clean `BASE_MODEL`, start a New chat in the same code Project.

## Project memory rule

ChatGPT Project memory may reference other chats in the same code Project. Those chats are project history only. Never infer the active Staff actor from Project memory or a previous chat. Every New chat is `BASE_MODEL` unless the current chat explicitly selects Staff.

If strict no-cross-chat context is required for a sensitive one-off task, use a fresh isolated ChatGPT Project or a non-Project chat instead of relying on Project memory.

## Project instructions contract

Each normal code ChatGPT Project declares only:

- `BOUND_PROJECT`: one canonical Project from `policies/PROJECT_BINDINGS.md`;
- canonical Agent-Team location/resolution method;
- `DEFAULT_ACTOR: BASE_MODEL`;
- `/a <staff>` as the optional Staff overlay command;
- Direct execution as default unless the owner explicitly selects Codex Native, Rin, or Hotel.

Do **not** bind a permanent Staff in Project instructions for normal code Projects.

## Rex exception

The existing `Rex` ChatGPT Project is intentionally Rex-only because its Project instructions preload Rex identity. Use it only when Rex is desired. For ordinary code work, use the code Project directly and stay `BASE_MODEL` unless `/a` is requested.
