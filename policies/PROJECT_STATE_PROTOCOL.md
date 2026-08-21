# Project State Protocol

Provider-neutral protocol for loading and saving canonical Project Repo state.

## Canonical files

Every migrated Project Repo uses:

- `DESIGN_SPEC.md` — what the project is and the durable design/product contract.
- `ROADMAP.md` — phases, gates, and intended progression.
- `CURRENT_STATE.md` — concise current snapshot and resume point.
- `DECISION_LOG.md` — durable decisions and rationale.

Optional machine/reconstruction files may exist, but they must not replace these four sources.

`CURRENT_STATE.md` is the only canonical filename for present project state in the new architecture. Do not create new `STATUS.md` files.

Project state belongs to the bound Project Repo, never Team memory, Rin mailbox history, chat transcripts, or provider runtime state.

## `/p <project>` — load

1. Resolve the requested Project Repo; do not assume a legacy `AI_Project/Project` path.
2. Read project `AGENTS.md` if present.
3. Read `CURRENT_STATE.md` completely.
4. Read `DECISION_LOG.md` active decisions only unless history is required.
5. Read `DESIGN_SPEC.md` and `ROADMAP.md` as needed for the current assignment.
6. Read only files explicitly named by the current state/resume point or current assignment.
7. Bind this Project Repo as the active project for the session.
8. Report current state, active work, blockers/gates, next action, and binding decisions.
9. Loading alone performs no implementation or project-state mutation.

Do not scan the entire repository by default.
## `/s [project]` — save

1. Use the active bound Project Repo, or resolve the explicitly supplied project.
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
