# ChatGPT Bootstrap Compatibility Layer

`BOOTSTRAP.md` is the canonical global session contract. Read it first.

This file keeps ChatGPT-specific entry behavior and compatibility for Project Instructions that still reference `CHATGPT_BOOTSTRAP.md`.

## ChatGPT entry state

- If the current entry context explicitly supplies a Staff actor, preserve that actor as `ACTIVE_ACTOR`.
- Otherwise start the chat with `ACTIVE_ACTOR = BASE_MODEL`; never infer Staff from Project memory or previous chats.
- If Project Instructions declare `BOUND_PROJECT`, resolve it as the initial `ACTIVE_PROJECT` and read that Project Repo's `AGENTS.md` + `CURRENT_STATE.md` before project work.
- Staff and Project binding remain orthogonal: `/a` changes actor only; `/p` changes project only.
- Direct Agent remains the default execution mode unless the owner explicitly selects Codex Native, Rin, or Hotel.

## Recommended Project Instructions

A normal code ChatGPT Project only needs to declare its bound Project and point to the global contract, for example:

```text
BOUND_PROJECT: s002
CANONICAL_PROJECT_REPO: C:\Users\Topkisser\Documents\AI_Workspace\Projects\s002
CANONICAL_AGENT_TEAM: C:\Users\Topkisser\Documents\AI_Workspace\Agent-Team

เมื่อเริ่ม New chat:
- อ่าน CANONICAL_AGENT_TEAM\BOOTSTRAP.md
- Bind/Activate BOUND_PROJECT และอ่าน AGENTS.md + CURRENT_STATE.md ของ Project
- ทำงานตาม global session contract และ Project-local rules
```

Do not bind a permanent Staff identity in normal code Project Instructions. Staff remains an explicit session overlay unless the current entry context is intentionally Staff-first.

## New Project bootstrap

When a new canonical code Project is created/imported/registered, execute `skills/project-bootstrap/SKILL.md`. The Project Repo should carry the standard Project→Agent-Team bridge from `templates/PROJECT_AGENT_TEAM_BRIDGE.md` so `/a <staff>` remains portable across runtimes and machines. Owner-machine Codex may also provide a global bridge, but that adapter does not replace the repo-local contract.

## ChatGPT context limitation

Once permanent Staff identity content has been loaded into a conversation, it cannot be physically removed from that conversation context. A later `/a <other-staff>` is an intentional handoff; a truly clean `BASE_MODEL` context requires a New chat without an explicit Staff actor.

The existing Rex ChatGPT Project may remain a deliberate Rex-first exception if its entry context intentionally supplies Rex identity.
