# ADR-120 — Admit and reserve individual commands

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

Submitting orders currently replaces a seat's complete pending slate. A supply mission must coexist with construction and survive an unrelated fleet instruction. [MatchSimulation](../../GameLogic/MatchSimulation.cpp)

## Options considered

Replaceable batches make editing a turn simple. Individually identified actions carry more lifecycle state and support independent retries, receipts, and commands arriving at different sites. Centrally reserving every remote asset immediately would give the issuer instantaneous influence and leak remote availability.

## Decision

Identify a request by match, seat and client-generated request ID. Validate the authenticated or session-bound issuing seat as supported by the host, schema, bounds and authority to issue the request. Store its payload identity, admission sequence and receipt. An identical retry returns the prior receipt and latest authorized status. Reusing the ID with different content is a conflict. An acknowledgement of admission says the instruction entered the delivery queue.

At delivery the local controller revalidates current ownership, mission preconditions and available stocks, capacity and reserves. Atomically claim all required local resources in stable order or record a local rejection with no partial claim. Include already reserved and consumed quantities in availability. Move stock between available, reserved, aboard, consumed and delivered exactly once. A completed cargo delivery credits only its destination. A queued recurrence receives a distinct activation identity for each occurrence. Return outcomes to headquarters through dated reports.

An amendment or cancellation is a new identified instruction referencing the original. On local delivery release only resources still revocable. A cargo already loaded needs an unloading action when physically possible. A departure burn already spent is final. Equal-time cancellation and execution follow the phase and sequence contract in [ADR-118](ADR-118-advance-world-time-independently-of-logins.md). Persist the dedupe key with the queue before promising a durable admission.

## Consequences

A player can see an admitted instruction later rejected at its destination. The UI can show the last reported commitment and its age. A competing instruction cannot reserve the same local resource twice, including after a lost reply.

## What this changes elsewhere

Stage 2 can exercise the local ledger headlessly. Stage 3 changes the server interface and wire messages while keeping game payload decoding in GameLogic.

## Open questions

Which condition should prompt a local controller to seek human approval for an alternative? The first supply mission can use a simple hold-and-report policy while that experience is tested.
