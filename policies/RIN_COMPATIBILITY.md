# Rin Compatibility — Mode 3

Rin remains a supported, separate execution mode. This migration must not intentionally replace it with Hotel or make Hotel depend on it.

## Mode boundary

```text
Rin
= local Hermes-style orchestration of permanent Staff

Hotel
= Git-native protocol for disposable Guests
```

Rin may use permanent Staff identity/project bindings from the new architecture, but Rin mailbox/leases/logs/runtime state never become canonical Team or Project truth.

## Durable vs runtime state

### Canonical outside Rin

- Staff identity / permanent Staff memory / permanent Staff skill assignments → `Agent-Team`.
- Project source / `DESIGN_SPEC.md` / `ROADMAP.md` / `CURRENT_STATE.md` / `DECISION_LOG.md` → each standalone Project Repo.
- project name → repo routing → `PROJECT_BINDINGS.md`.

### Rin-local runtime

Keep Rin implementation/config/runtime data local as appropriate:

- router/scripts;
- mailbox/staging/inbox/processing/done/dead-letter/deferred state;
- leases/runs/hops/delivery bookkeeping;
- local logs/PID/panel preferences;
- provider wake adapters;
- local reliability/retry/reclaim state.

These may be backed up for operations/audit, but they do not override canonical Project state.

## Cutover principle

Do not break a working Rin route merely because the new Team/Project path exists.

During migration:

1. keep legacy `AI_Project` paths available until the corresponding Rin route has been migrated and verified;
2. migrate active project bindings one at a time, not all routes in one bulk edit;
3. migrate permanent Staff wake homes only after that Staff's clean Agent-Team home is complete;
4. preserve mailbox history/runtime state unless a separate retention/cleanup gate approves archival/deletion;
5. never use `git reset --hard`, `git clean`, bulk mailbox deletion, or history rewrite as migration cleanup;
6. do not make Hotel opening/claims conditional on Rin being online.

## Target Rin binding

After local compatibility verification, a permanent Staff wake should conceptually bind:

```text
Staff home
→ authorized clean Staff context under Agent-Team

project:<alias>
→ PROJECT_BINDINGS.md
→ standalone Project Repo

mission envelope
→ assignment authority / project scope / provider routing
```

Implementation may continue to use local compatibility configuration/adapters. Provider-specific wake syntax is an adapter, not identity truth.

## Active project cutover order

Owner classification on 2026-08-21:

1. `s002` — standalone repo exists/migrated.
2. `wm` — standalone repo exists; migration branch prepared.
3. `Dragoon-TH` — standalone repo migration in progress.
4. `MiroFish-lab` — private owner fork migration pending.

PAUSED routes should not be eagerly migrated merely to make the table complete. DEAD projects must not be resurrected as active Rin routes.

## Local verification gate per migrated route

A route is not cut over until local evidence shows:

1. Rin config resolves the intended Staff + standalone Project path.
2. provider wake command starts the intended permanent Staff identity.
3. the worker can read the bound Project's `CURRENT_STATE.md` without requiring legacy project state.
4. hard project scope/permissions still prevent unintended cross-project writes.
5. a bounded test envelope is delivered atomically to the correct worker/project.
6. mission ID / project tag / lease/retry/reclaim behavior still works.
7. return/handoff reaches the intended mailbox route.
8. owner-gate/dead-letter behavior remains intact.
9. the legacy route can still be restored until the new route is accepted.

Only after this evidence may the old path be considered compatibility-only.

## Staff cutover verification

Do not bulk-switch all Staff at once. For each Staff:

- confirm clean `AGENTS.md / SOUL.md / MEMORY.md / SKILLS.md` loads;
- confirm no project is treated as permanent home;
- confirm Rin-specific mission context is assignment/runtime context, not written into permanent memory;
- confirm provider adapters do not override Staff role/authority;
- confirm required permanent skill paths resolve from Agent-Team or an adapter generated from it.

## Exit gate for Phase 6

Phase 6 is complete only when:

- Rin still works as selectable Mode 3 against at least one migrated active Project and clean permanent Staff home;
- Hotel works without Rin;
- legacy absolute-path assumptions that remain are documented as compatibility debt rather than hidden dependencies;
- no canonical Team/Project truth depends on Rin mailbox/log state.

Until local execution is available, this file is a cutover contract only—not evidence that Rin compatibility has passed.