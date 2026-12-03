# ADR-118 — Advance world time independently of logins

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

The prototype injects UTC into a lock schedule. The new society must keep producing and traveling between visits. A receipt, a delivery and a player's next briefing can occur at different times. [TickSchedule](../../NeuronCore/TickSchedule.h)

## Options considered

A fixed global turn is easy to explain and replay, but batches unrelated decisions. Evaluating every millisecond gives a simple reference ordering and wastes work on empty intervals. A monotonic simulation horizon with dated events can skip empty intervals when positions and completed work can be evaluated at the destination time.

## Decision

**Gameplay direction confirmed by the owner on 2026-12-03.** A player who orders the first delivery should see it arrive on a later visit the same day. Measure from issuing the order, including any wait for a departure window. Routine standing orders should support a weekend away (48 real hours). After a dedicated-server outage the civilian prototype catches up all elapsed time.

Set the epoch to zero at scenario creation. GameLogic receives an explicit target instant. Order events by (world millisecond, phase, stable sequence). First complete already committed physical work and credit arrivals, then deliver dated reports and instructions, then evaluate local decisions and execute eligible commands, then produce observations and receipts. Break ties within a phase by persisted sequence. Assign sequences to generated events in stable entity-ID order and then per-entity emission order. Scheduling into a phase already processed at that instant advances the new event by one millisecond. Bound per-instant work and reject unsupported scenarios that exceed the bound. Never drop an event to catch up.

For a hosted game propose a persisted UTC anchor, simulation anchor and positive rational scale. Map elapsed wall time to world milliseconds with floor division. Hold the greatest horizon reached across backwards UTC changes. A forward jump or restart owes all work through the mapped horizon. Process bounded batches while showing catch-up status. Queue incoming requests in receipt order, advance through their mapped time and durably admit them at or after the last processed instant. An admission after that instant's phases have closed first becomes eligible in the next millisecond. A late request cannot alter an earlier outcome. A server serializes admissions, including equal-time requests, and persists the resulting sequence. Stage 1 tests inject world time directly.

Use 1:1 as the **comparison clock** and an accelerated rational scale for tests. The match pins its mapping at creation. Distribution of state updates, report digests and human visits have independent schedules.

## Consequences

Deterministic event skipping needs comparison with stepping through the same interval. A long outage can leave a server busy catching up. Retaining elapsed time preserves transport and production asymmetry during absences.

## What this changes elsewhere

Stage 1 exercises time and equal-time ordering locally. Stage 3 will adapt the scheduler, request admission and store together. ADR-026 governs the current prototype.

## Open questions

Select the live clock scale from end-to-end trials at the intended pace. Competitive-season outage policy is deferred.
