# Project Binding Registry

This registry resolves owner-facing project names to standalone Project Repos. It is routing metadata only; it must not contain project current state, blockers, task history, Hotel occupancy, or project deliverables.

## Resolution order

For `/p <project>` or equivalent natural-language project binding:

1. normalize the requested name case-insensitively;
2. resolve an exact canonical name or alias from this registry;
3. prefer an existing authorized local checkout that matches the binding;
4. otherwise bind/fetch the declared GitHub repository through an available authorized GitHub runtime;
5. load that Project Repo's `AGENTS.md` and `CURRENT_STATE.md` under `PROJECT_STATE_PROTOCOL.md`;
6. never fall back to legacy `AI_Project/Project/<name>` as canonical state.

A missing/ambiguous binding is a routing question, not permission to guess a repository.

## Owner classification — 2026-08-21

| Canonical project | Aliases | Classification | GitHub Project Repo | Preferred local checkout |
|---|---|---|---|---|
| `s002` | `S002` | ACTIVE | `Dreamfinal/s002` | `Documents/AI_Workspace/Projects/s002` |
| `wm` | `Wildermyth`, `wildermyth_mod_thai` | ACTIVE | `Dreamfinal/wildermyth_mod_thai` | `Documents/AI_Workspace/Projects/wm` |
| `Dragoon-TH` | `dragoon-th`, `Dragoon TH` | ACTIVE | `Dreamfinal/Dragoon-TH` | `Documents/AI_Workspace/Projects/Dragoon-TH` |
| `MiroFish-lab` | `mirofish`, `MiroFish` | ACTIVE | `Dreamfinal/MiroFish-lab` | `Documents/AI_Workspace/Projects/MiroFish-lab` |
| `Rex Desktop Bridge` | `Rex-Desktop-Bridge`, `Rex Desktop` | ACTIVE | `Dreamfinal/Rex-Desktop-Bridge` | `Documents/AI_Workspace/Projects/Rex Desktop Bridge` |

## Paused projects

All legacy projects not listed ACTIVE or DEAD by the owner on 2026-08-21 are `PAUSED` during migration. `/p` may load a PAUSED project only when the owner explicitly asks for that project; loading must not imply resume/execution.

Their standalone Project Repo bindings are intentionally not fabricated before migration/classification work reaches them.

## Dead projects

The owner marked these as dead and not to be used again:

- `fixdriver`
- `s003`
- `SDXL anime` / `SDXL`
- `S001`

Do not create new Project Repos, Hotels, project state, or active bindings for DEAD projects. Legacy material remains preservation/archive input until the owner later authorizes deletion.

## Boundary

This registry answers only **where a project lives / whether it is active for routing**. Once bound, all product truth and lifecycle state come from that Project Repo. If this registry conflicts with a Project Repo's current state about implementation details, the Project Repo wins for project truth; owner classification/routing decisions here still control whether migration should actively operate on that project.