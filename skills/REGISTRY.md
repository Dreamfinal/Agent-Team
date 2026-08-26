# Canonical Skill Registry

A skill provides reusable method/capability. It does **not** expand the Staff member's role or authority beyond `TEAM.md`, the Staff `SOUL.md`, the bound Project contract, or the active assignment.

| Skill | Permanent Staff assignment | Notes |
|---|---|---|
| `staff-load` | All Staff | `/a <staff>`; change `ACTIVE_ACTOR` while preserving Project and execution mode |
| `project-load` | All Staff | `/p <project>`; change `ACTIVE_PROJECT` while preserving actor and execution mode |
| `project-save` | All Staff | `/s [project]`; save verified canonical Project state without changing actor/project/mode bindings |
| `project-bootstrap` | All Staff | create/import/register canonical Project Repo; install Project→Agent-Team bridge and binding metadata idempotently |
| `adviser` | Rex | decision support, second opinion, end-to-end review |
| `iterative-image-editing` | Sara, Iris | visual identity/version stability; current art pipeline encoded |
| `playground` | Sara, Iris | interactive visual/design explorer; runtime-neutral |
| `manager-toolkit` | Rey | manager/process reasoning only; not people manipulation |
| `webapp-testing` | Veda | Playwright testing/verification; includes scripts/examples/license |
| `project-state-snapshot` | Newwie, Rey | concise `CURRENT_STATE.md` hygiene |
| `design-taste-frontend` | Iris, Sara | frontend design methodology; Iris implements, Sara directs/reviews |
| `gridgeist` | Sara, Iris, Nova | grid/editorial system; Nova use is publication-scope only |

## Rules

- Canonical payload: `skills/<skill-id>/SKILL.md`.
- `staff-load` / `project-load` / `project-save` / `project-bootstrap` are Team-level workflows available through root `AGENTS.md`; Staff indexes may also reference them for discoverability.
- `/a` changes the acting permanent Staff only; `/p` changes the bound Project only. Neither command silently changes the other binding.
- Supporting `scripts/`, `references/`, `assets/`, `templates/`, examples, and licenses may live beside `SKILL.md`.
- `.claude/`, `.agents/`, Codex-global, or other provider layouts are adapters/reference copies, never canonical truth.
- New/migrated projects use `CURRENT_STATE.md`; do not create a parallel `STATUS.md` current-state source.
- Room Skills belong in the Project Repo / Room packet; Guests must not need this Team Repo.
- If a Room uses a method derived from a Staff Skill, copy/compile the necessary Room-scoped payload into the Project/Room context rather than granting Team Repo access.