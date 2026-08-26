# Agent-Team Global Session Bootstrap

This file is the environment-wide session contract for normal work across ChatGPT Projects and supported execution runtimes. It defines **session state and routing**, not Project implementation truth and not permanent Staff identity content.

## Independent session state

Track these states independently:

- `ACTIVE_ACTOR` — `BASE_MODEL` or one explicitly selected permanent Staff actor.
- `ACTIVE_PROJECT` — one canonical Project Repo, or none.
- `ACTIVE_EXECUTION_MODE` — `Direct Agent` by default; `Codex Native`, `Rin`, or `Hotel` only when the owner explicitly selects it.

Changing one state must not silently reset the others.

## Initial state

Resolve initial state only from the **current entry context**:

1. If the current entry context explicitly supplies a Staff actor, set `ACTIVE_ACTOR` to that actor. Otherwise use `BASE_MODEL`.
2. If the current ChatGPT Project/invocation declares `BOUND_PROJECT`, resolve and bind it as `ACTIVE_PROJECT`. Otherwise `ACTIVE_PROJECT` may remain unset until `/p <project>` or an equivalent request.
3. Start in `Direct Agent` unless the owner explicitly selected another execution mode.
4. Never infer `ACTIVE_ACTOR` from Project memory, another chat, Project state files, or historical Team memory.
5. Do not load permanent Staff `SOUL.md`, `MEMORY.md`, or `SKILLS.md` unless the current session explicitly selects that Staff.

This supports both entry directions:

- Project-first: bound Project + `BASE_MODEL`, then optional `/a <staff>`.
- Agent-first: explicit Staff actor + no Project, then optional `/p <project>`.

## State transitions

### `/a <staff>` — actor transition

- Execute `skills/staff-load/SKILL.md`.
- Set `ACTIVE_ACTOR` to the selected Staff.
- Preserve `ACTIVE_PROJECT` exactly as-is.
- Preserve `ACTIVE_EXECUTION_MODE` unless the owner separately changes it.
- Natural-language equivalents such as `เรียก Sara มาช่วย` have the same semantics.

### `/p <project>` — project transition

- Execute `skills/project-load/SKILL.md`.
- Set `ACTIVE_PROJECT` to the resolved canonical Project Repo.
- Preserve `ACTIVE_ACTOR` exactly as-is; `/p` must never reset Staff back to `BASE_MODEL` or load a different Staff.
- Preserve `ACTIVE_EXECUTION_MODE` unless the owner separately changes it.
- Natural-language open/load/resume Project requests have the same semantics.

`/a` and `/p` are orthogonal and may be combined in either order. `/a sara /p s002` and `/p s002 /a sara` must converge on the same session state: `Sara + s002`.

### `/s [project]` — state save

- Execute `skills/project-save/SKILL.md`.
- Save verified state only to the active/resolved canonical Project Repo.
- Preserve actor and execution mode.

## Canonical ownership

- Project Repo: implementation, architecture, project-local instructions, decisions, and current state.
- Agent-Team: permanent Staff, Staff skills, team policy, session/bootstrap/routing contracts.
- Runtime state, chat history, Rin mailboxes, Hotel room state, Codex scratch, and legacy `Documents\AI_Project` paths are not canonical Project truth.

When a Project is bound, read its `AGENTS.md` and `CURRENT_STATE.md` before project work. Project-local authority rules remain binding regardless of which actor is active.

## Rex Desktop Bridge routing

Use Rex Desktop Bridge as the primary local execution stack:

- **Serena (Code/Repo)** — codebase, repository, symbols, LSP, diagnostics, refactor, semantic editing.
- **RDC (OS/CLI)** — filesystem, shell, processes, command line, Windows/system operations.
- **Rex Desktop (GUI + Vision)** — screenshots, Windows UI Automation, computer vision, window control, mouse/keyboard.

Default routing priority:

`Semantic/structured tool → OS/CLI → UI Automation → Vision/coordinate interaction`

Choose one dominant execution path by task intent and avoid needless capability hopping. If one capability is unavailable, fall back only where capabilities genuinely overlap; the three workers are not interchangeable replicas.

Rex Desktop Bridge GUI is the sole normal control center. Do not open Serena dashboard/gui-log or separate worker GUIs unless explicitly needed for debugging.

## ChatGPT context boundary

Once permanent Staff identity content has been loaded into a ChatGPT conversation, it cannot be physically removed from that conversation context. A later `/a <other-staff>` is an intentional handoff, not a clean reset. To return to a truly clean `BASE_MODEL` ChatGPT context, start a New chat without an explicit Staff actor.
