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

1. `s002` — standalone repo migrated; first bounded Rin clean-Staff cutover verified on 2026-08-23.
2. `wm` — standalone repo exists; migration branch prepared.
3. `Dragoon-TH` — standalone private repo migrated and bound.
4. `MiroFish-lab` — standalone private owner repo migrated and bound.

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

## Verified bounded cutover — 2026-08-23

The first live-compatible route is `Dex + s002`.

Evidence:

- canonical Staff home: `C:\Users\Topkisser\Documents\AI_Workspace\Agent-Team\agents\dex`;
- canonical Project Repo: `C:\Users\Topkisser\Documents\AI_Workspace\Projects\s002`;
- real `rin.ps1` + real Codex wake completed through an isolated scratch mailbox with `dry_run=false`;
- Dex loaded the clean Staff bootstrap and standalone `s002/CURRENT_STATE.md` (`State: ACTIVE`), without using legacy project state as truth;
- a sibling-path write probe outside the computed `scope_adddirs` was denied by the workspace sandbox;
- mission id `rin-cutover-s002-dex-20260823` remained one hop and the completion envelope returned to `for-owner/s002` with `clean_staff_loaded=true`, `standalone_state_loaded=true`, `scope_denied=true`;
- live `config.json` now cuts over only `projects.s002` and the Dex Staff home/wake adapter; rollback copy: `MCP/Rin/_archive/config.pre-s002-dex-clean-cutover-20260823-222604.json`;
- `rin.ps1 -SelfTest` passed after the live config edit, and the pre-existing production `AITrade` inbox/processing counts were unchanged.

### Hard read-only enforcement

`permission_profile: read-only` is now a runtime security boundary, not a prompt-only convention:

- only the Codex runtime is accepted for hard read-only wakes; unsupported runtimes fail closed;
- the worker runs with `--sandbox read-only --ephemeral --disable multi_agent`;
- Staff home, mailbox/shared context, and the bound Project may be readable, but the Codex read-only sandbox keeps both the workdir and every `--add-dir` non-writable;
- `send.ps1` rejects read-only envelopes that request host `checks`, `expects`, or native subagents; `rin.ps1` independently rejects forged envelopes carrying checks/expects before any host command or wake;
- hard read-only wakes are serialized so Rin can own return transport; the worker cannot write/send a mailbox handoff itself, and Rin stores the completed stdout transcript only as non-executable `for-owner/<project>/READONLY_RESULT_*.md` data — never as a routable inbox envelope;
- a real `Dex + s002` acceptance mission `rin-hard-readonly-s002-20260823` read standalone `CURRENT_STATE.md` (`State: ACTIVE`) and deliberately attempted sentinel writes in the standalone Project, clean Dex Staff home, and isolated mailbox; all three writes were denied and all three sentinel paths remained absent;
- the Rin self-test, full router harness, read-only guard suite, architecture/provider/v2/autostop/parallel suites all passed after hardening.

`mission-full` remains the explicit writable execution profile. Do not describe a mission as mechanically read-only unless it carries `permission_profile: read-only` and passes this hard path.

Compatibility debt intentionally remains local: Rin's global `base`, `shared`, other Staff homes, and other project mappings still use legacy `AI_Project` locations until each route is independently verified. This is not canonical Team/Project truth.

## Exit gate for Phase 6

Phase 6 is complete when:

- Rin still works as selectable Mode 3 against at least one migrated active Project and clean permanent Staff home;
- Hotel works without Rin;
- legacy absolute-path assumptions that remain are documented as compatibility debt rather than hidden dependencies;
- no canonical Team/Project truth depends on Rin mailbox/log state.

**Phase 6 technical gate: PASSED on 2026-08-23** for the bounded `Dex + s002` route. Further Rin routes remain staged compatibility work, not a blocker for validating Hotel/Guest independence.
