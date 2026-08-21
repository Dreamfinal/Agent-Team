---
name: project-state-snapshot
description: Keep a Project Repo's `CURRENT_STATE.md` concise and reconstructable instead of allowing it to become a transcript or changelog.
---

# Project State Snapshot

`CURRENT_STATE.md` is a compact reconstruction point, not a diary.

## Preserve

1. where the project is now;
2. active phase / Hotel;
3. work in progress;
4. blockers;
5. next action;
6. pointers to authoritative artifacts.

## Sweep procedure

1. Read the Project Repo's state contract, roadmap, decision log, and active manifests needed to verify current truth.
2. Keep facts that are still current, unresolved, or required to reconstruct the next action.
3. Remove completed step-by-step history, repeated verification logs, stale future language, and transcript-style narration.
4. Preserve durable decisions in `DECISION_LOG.md`; do not bury decisions only in the snapshot.
5. Keep project-specific evidence in the Project Repo. Do not move project state into Team memory.
6. Do not commit/push unless the active repo policy or owner instruction authorizes it.

## Naming rule

New and migrated projects use root `CURRENT_STATE.md` as the sole current-state/resume file. During migration, update live references/scripts/manifests before retiring the legacy filename; historical records may keep literal old-name mentions only when describing past behavior.