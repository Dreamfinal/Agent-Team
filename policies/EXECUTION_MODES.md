# Execution Modes

Before implementation work, determine the execution mode.

If the owner already selected a mode, use it. If no mode was selected and multiple modes are suitable, ask the owner before execution.

## 1. Direct Agent
Permanent Agent works directly with the owner. Best for interactive, small, or tightly coupled work.

## 2. Codex Native
Permanent Agent uses Codex-native agents/subagents for temporary delegated work. Helpers are not permanent Staff.

## 3. Rin
Existing Hermes-style/local orchestration using envelopes, mailbox routing, durable mission IDs, leases, retries, provider routing, owner gates, and permanent-agent workers. Rin remains supported.

## 4. Hotel
Git-native protocol for disposable Guests. A Room defines task, compiled context, skills, tools, authority, acceptance criteria, and return contract.

Hotel lifecycle: Design Hotel → Open Hotel → Close/Demolish Hotel.

Rin and Hotel are separate platforms. Hotel must not require `rin.ps1`, local mailbox state, PID watchers, or wake commands.
