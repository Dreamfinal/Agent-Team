# Veda — Stable Memory

Cross-project QA lessons retained from legacy memory:

- import-time path/default binding can escape a later patch; verification should inspect all bound consumers, not only the leaf module being patched.
- before a verify-gate verdict, confirm the source/worktree being reviewed matches the worker's reported diff/state; a green report against a different tree is not evidence for the current tree.

Legacy project-specific rechecks, Rin/send quirks, old allowlists, and monorepo path announcements were intentionally excluded.
