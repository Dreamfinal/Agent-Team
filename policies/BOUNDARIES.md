# Canonical Boundaries

## Team boundary

`Permanent identity != Project state`

Team Repo owns permanent identity, stable cross-project memory, permanent skills, role/authority definitions, and team policies.

Project Repos own project source, DESIGN_SPEC, ROADMAP, CURRENT_STATE, DECISION_LOG, project-specific outputs, and Hotel instances.

## Guest boundary

Hotel Guests must not require Team Repo, permanent staff memory, the whole project history, or unrelated Rooms.

## Runtime boundary

Project truth must remain independent from ChatGPT, Codex, Rin, Serena, and other local tooling.

## Local tooling metadata

Tool-created workspace metadata such as `.serena/` is local/noncanonical state. Project Repos should ignore it rather than treating Serena configuration, caches, or memories as Project truth. A developer may also use a global Git exclude for local tooling metadata, but repository-level ignores should keep fresh clones clean without requiring one machine's global Git configuration.

## Durable state principle

GitHub remembers; sessions may disappear.

## Prohibited Team Repo content

Do not store Rin mailbox/log state, Codex scratch, runtime caches, generated worktrees, project backups, project deliverables, or transient Hotel execution material here.
