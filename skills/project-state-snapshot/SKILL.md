---
name: project-state-snapshot
description: Keep a Project Repo's current-state file concise and reconstructable instead of allowing it to become a transcript or changelog. Use when CURRENT_STATE.md or an explicitly equivalent project status snapshot has grown stale, repetitive, or history-heavy.
---

# Project State Snapshot

A current-state file is a compact reconstruction point, not a diary.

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

For legacy projects that still use `STATUS.md` as their explicit canonical current-state file, apply the same snapshot semantics without renaming the file unless migration of that project is separately approved.
