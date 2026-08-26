# Project State Protocol

Provider-neutral protocol for loading and saving canonical Project Repo state. Session-state transitions are governed by `../BOOTSTRAP.md`; this protocol must not change `ACTIVE_ACTOR` or execution mode unless the owner separately requests that change.

## Canonical files

Every migrated Project Repo uses:

- `DESIGN_SPEC.md` — what the project is and the durable design/product contract.
- `ROADMAP.md` — phases, gates, and intended progression.
- `CURRENT_STATE.md` — concise current snapshot and resume point.
- `DECISION_LOG.md` — durable decisions and rationale.

Optional machine/reconstruction files may exist, but they must not replace these four sources.

`CURRENT_STATE.md` is the only canonical filename for present project state in the new architecture. Do not create new `STATUS.md` files.

Project state belongs to the bound Project Repo, never Team memory, Rin mailbox history, chat transcripts, or provider runtime state.

Project name/alias → repository resolution is routing metadata owned by `PROJECT_BINDINGS.md`; it does not replace project truth.

## `/p <project>` — load

1. Resolve the requested name/alias through `PROJECT_BINDINGS.md`; do not assume or fall back to legacy `AI_Project/Project` as canonical state.
2. Respect owner classification: ACTIVE may bind normally; PAUSED binds only on explicit owner request and does not imply resume; DEAD is not rebuilt/used unless the owner changes its classification.
3. Resolve/fetch the authorized standalone Project Repo declared by the binding.
4. Read project `AGENTS.md` if present.
5. Read `CURRENT_STATE.md` completely.
6. Read `DECISION_LOG.md` active decisions only unless history is required.
7. Read `DESIGN_SPEC.md` and `ROADMAP.md` as needed for the current assignment.
8. Read only files explicitly named by current state/resume point or current assignment.
9. Bind this exact Project Repo as `ACTIVE_PROJECT` for the session while preserving `ACTIVE_ACTOR` and `ACTIVE_EXECUTION_MODE` exactly as-is.
10. Report current state, active work, blockers/gates, next action, and binding decisions.
11. Loading alone performs no implementation or project-state mutation.

Do not scan the entire repository by default.

## `/s [project]` — save

Saving Project state must preserve `ACTIVE_ACTOR`, `ACTIVE_PROJECT` binding semantics, and `ACTIVE_EXECUTION_MODE`; `/s` is not an actor or mode transition.

1. Use the active bound Project Repo, or resolve the explicitly supplied project through `PROJECT_BINDINGS.md`.
2. Re-read current source files, test/build evidence, `CURRENT_STATE.md`, and active decisions before writing.
3. Update `CURRENT_STATE.md` only with verified current truth; replace the snapshot instead of appending a diary.
4. Update `DECISION_LOG.md` only when a durable decision was added, changed, or superseded.
5. Keep `CURRENT_STATE.md` concise: current phase/Hotel, in-progress work, blockers, next action, and authoritative pointers.
6. Verify that referenced paths, decision IDs, blockers, and next actions exist or are explicitly pending.
7. Preserve unrelated concurrent edits.
8. Report what state changed and whether `DECISION_LOG.md` changed.

`/s` does not imply commit, push, publish, Rin dispatch, Hotel opening, or personal-memory changes unless the owner separately authorized them.

## Naming migration

For an active project being migrated from `STATUS.md`:

1. create/verify `CURRENT_STATE.md` from current truth;
2. update operational references, scripts, manifests, checks, and current plans to `CURRENT_STATE.md`;
3. preserve historical records whose literal mention of `STATUS.md` describes past behavior;
4. add a decision noting the naming migration when needed for future interpretation;
5. retire `STATUS.md` only after no live workflow requires it.