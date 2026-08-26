# Agent-Team

Canonical Team Repo for คุณTop's permanent AI staff.

This repository separates permanent Staff identity from Project truth and runtime execution state.

`BOOTSTRAP.md` is the canonical environment-wide session contract for actor/project/mode state, `/a`, `/p`, `/s`, and Rex Desktop Bridge routing. `CHATGPT_BOOTSTRAP.md` is a compatibility layer for ChatGPT-specific entry behavior and older Project Instructions.

## Contains

- permanent Staff identity and role definitions
- stable cross-project memory
- permanent provider-neutral Staff Skills
- team policies and runtime-neutral bootstrap instructions

## Does not contain

- project source or project status
- Hotel room execution state
- Rin mailbox/log runtime state
- Codex session scratch
- runtime caches or project backups

Architecture migration closed on 2026-08-24. Normal sessions use independent actor/project/mode state: `/a <staff>` changes the actor while preserving the Project, `/p <project>` changes the Project while preserving the actor, and Direct Agent is the default execution mode unless the owner explicitly chooses another mode. Both Project-first and Staff-first entry flows are supported.
