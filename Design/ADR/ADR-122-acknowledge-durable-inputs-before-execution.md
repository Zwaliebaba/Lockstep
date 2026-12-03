# ADR-122 — Acknowledge durable inputs before execution

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

The dedicated server replays a version 2 store of locked turns. Pending instructions can precede their delivery by days. The current save path removes the destination before renaming a temporary file. [Store layout](../../NeuronServer/MatchStore.h) · [Save procedure](../../NeuronServer/MatchStore.cpp)

## Options considered

Saving only executed actions is compact and loses acknowledged future work on restart. A snapshot database could accelerate recovery and expands the R13 storage contract. One versioned input history supports replay and can preserve the existing server/game boundary.

## Decision

**Gameplay direction confirmed by the owner on 2026-12-03.** A returning player can review their seat’s dated reports from the entire match. Preserve or deterministically reconstruct authorized history across a dedicated-server restart, including reports older than the most recent reconnect cursor. Page results by stable cursor and keep requests bounded. The cursor marks reading progress and does not expire older reports.

Create new solar matches with an explicit new store format, wire protocol version and pinned scenario/model/rules identities. Validate all versions, lengths and seat bindings before admission. Reject incompatible peers and stores with a reason. Keep the graph build and original stores retrievable together. Opening an old store with the new model must leave its bytes intact.

For dedicated resume, durably record the clock anchors, authoritative input order, command identity and payload, dedupe result and committed horizon needed to reproduce receipts. Install the accepted input and its scheduled delivery as one replayable transaction before replying. Replay derives local allocations, mission progress, delivered reports and the pending queue. Canonical verification includes those fields as well as positions and stocks. A duplicate after reconnect recovers the first outcome. A reply can be lost after a successful commit.

Preserve a single logical match store under R13. Validate a Windows replacement protocol that flushes the candidate and installs it without first unlinking the good destination. Fault tests must show recovery to a complete old or new generation for the declared failure model, including interruption before acknowledgement, after acknowledgement and on initial creation. An acknowledged admission must survive process restart. On uncertain commit stop admitting work, recover the committed generation, then resolve a retry by its identity. Refuse resume on unrepairable corruption and preserve the original for diagnosis. Power-loss durability requires separate evidence on the supported filesystem before claiming it.

Host-and-play retains its existing session lifetime. The client can reconnect to a persistent dedicated server and cannot create its own authoritative history.

## Consequences

Replaying longer histories costs time. Measure it before deciding on checkpoints, extra files or databases. Crashes can leave clients uncertain about a reply while the server has a definite answer.

## What this changes elsewhere

Stage 3 needs an explicit R13 amendment for accepted inputs replacing locked-turn records and decisions superseding the relevant parts of ADR-024 and ADR-042. This proposal grants no new runtime file or library permission.

## Open questions

Measure full-match history size and replay cost with the agreed retention before selecting storage optimizations. Keep request deduplication identities for the match lifetime in the first implementation.
