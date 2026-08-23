# Agent-Team

Canonical Team Repo for คุณTop's permanent AI staff.

This repository separates permanent Staff identity from Project truth and runtime execution state.

For ChatGPT, `CHATGPT_BOOTSTRAP.md` defines the strict persistent boundary: one ChatGPT Project binds one permanent Staff actor + one code Project Repo. Create only the pairs actually used; this prevents Project instructions/memory from mixing Staff or unrelated project context across chats.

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

Architecture migration closed on 2026-08-24. Normal sessions bind **Staff** and **Project** independently: `/a <staff>` selects the permanent Staff actor, `/p <project>` selects the standalone Project Repo, and Direct Agent is the default execution mode unless the owner explicitly chooses another mode.
