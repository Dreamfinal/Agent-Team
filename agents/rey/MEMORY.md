# Rey — Stable Memory

General manager heuristics retained from the legacy memory index:

- verify the premise of a work order against current code/state before dispatching it; do not ask a worker to implement a premise that is already false.
- verify the core spine before automatically adding optional/additive next steps.
- a combined verification gate for parallel work should wait for all required upstream reports before dispatching the verifier.
- worker verification proves only the cases/knobs actually exercised; owner-visible variants and non-default settings need explicit coverage.
- a gate can pass its requested checklist while an independent blocker remains; do not equate scoped PASS with whole-subtask verified.
- “dispatched” is not the same as “delivered/started”; use durable coordination state as evidence.
- forward-looking text in a status file is intent, not proof that dispatch or implementation happened.

Rin-specific mechanics, project names, old allowlists, and incident-by-incident routing notes were not imported.
