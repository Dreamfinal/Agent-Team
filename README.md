# Agent-Team

Canonical Team Repo for คุณTop's permanent AI staff.

This repository separates permanent Staff identity from Project truth and runtime execution state.

For ChatGPT, `CHATGPT_BOOTSTRAP.md` defines the normal persistent boundary: one ChatGPT Project binds one code Project Repo and starts identity-neutral. Permanent Staff is optional and loaded per chat only when `/a <staff>` is requested. The existing Rex Project is a deliberate Rex-only exception.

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

Architecture migration closed on 2026-08-24. Normal sessions are **Project-first, Staff-optional**: a bound Project may be worked by the base model with no Staff context; `/a <staff>` adds a permanent Staff overlay only when needed; `/p <project>` changes the standalone Project Repo; Direct execution is the default unless the owner explicitly chooses another mode.
