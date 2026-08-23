# Execution Modes

Before implementation work, determine the execution mode.

The owner's default is **1. Direct Agent**. Here `Agent` means the current direct actor: by default this may be `BASE_MODEL` with no permanent Staff context; `/a <staff>` optionally overlays a permanent Staff identity. Use Mode 1 unless the owner explicitly selects Codex Native, Rin, or Hotel. A mode change affects execution transport, not Project binding and does not require Staff selection.

Project binding is independent from mode: resolve the selected project through `PROJECT_BINDINGS.md`, then load project truth through `PROJECT_STATE_PROTOCOL.md`.

## 1. Direct Agent

The current actor works directly with the owner. The actor defaults to `BASE_MODEL` unless the owner requests `/a <staff>`; permanent Staff SOUL/MEMORY/SKILLS are therefore not baseline context. Best for interactive, small, or tightly coupled work.

## 2. Codex Native

Permanent Staff uses Codex-native agents/subagents for temporary delegated work. Helpers are disposable runtime workers, not permanent Staff, and inherit no authority outside the parent's active assignment/lane.

## 3. Rin

Existing Hermes-style/local orchestration using envelopes, mailbox routing, durable mission IDs, leases, retries/reclaim, provider routing, owner gates, and permanent-Staff workers.

Rin remains supported. Migration/cutover rules live in `RIN_COMPATIBILITY.md`; mailbox/log/runtime state is not canonical Team/Project truth.

## 4. Hotel

Git-native protocol for disposable Guests. A Room defines bounded objective, compiled control context, Room-local skills, source/write authority, tools/capabilities, checks, acceptance criteria, and standard return contract.

Hotel lifecycle: Design Hotel → Validate/Open Hotel → Guest execution/review/integration → Close Hotel → Demolish Hotel.

Hotel's protocol implementation may be vendored into Project Repos from the approved Hotel protocol repository. Ordinary Guests must not need Agent-Team access.

## Hard mode boundary

Rin and Hotel are separate platforms:

- Rin orchestrates permanent Staff through a local runtime.
- Hotel coordinates disposable Guests through Git/GitHub project/control/claim state.

Hotel must not require `rin.ps1`, local mailbox state, PID watchers, local wake commands, or a continuously running owner PC.

Codex Native helpers are also not Hotel Guests unless they explicitly enter a Hotel through the same Guest/claim/Room contract.