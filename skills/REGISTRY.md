# Canonical Skill Registry

A skill provides reusable method/capability. It does **not** expand the Staff member's role or authority beyond `TEAM.md`, the Staff `SOUL.md`, the bound Project contract, or the active assignment.

| Skill | Permanent Staff assignment | Notes |
|---|---|---|
| `adviser` | Rex | decision support, second opinion, end-to-end review |
| `iterative-image-editing` | Sara, Iris | visual identity/version stability; current art pipeline encoded |
| `playground` | Sara, Iris | interactive visual/design explorer; runtime-neutral |
| `manager-toolkit` | Rey | manager/process reasoning only; not people manipulation |
| `webapp-testing` | Veda | Playwright testing/verification; includes scripts/examples/license |
| `project-state-snapshot` | Newwie, Rey | concise `CURRENT_STATE.md` hygiene; legacy `STATUS.md` compatible |
| `design-taste-frontend` | Iris, Sara | frontend design methodology; Iris implements, Sara directs/reviews |
| `gridgeist` | Sara, Iris, Nova | grid/editorial system; Nova use is publication-scope only |

## Rules

- Canonical payload: `skills/<skill-id>/SKILL.md`.
- Supporting `scripts/`, `references/`, `assets/`, `templates/`, examples, and licenses may live beside `SKILL.md`.
- `.claude/`, `.agents/`, Codex-global, or other provider layouts are adapters/reference copies, never canonical truth.
- Room Skills belong in the Project Repo / Room packet; Guests must not need this Team Repo.
- If a Room uses a method derived from a Staff Skill, copy/compile the necessary Room-scoped payload into the Project/Room context rather than granting Team Repo access.
