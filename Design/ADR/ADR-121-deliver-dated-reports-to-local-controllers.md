# ADR-121 — Deliver dated reports to local controllers

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

The society owns distant assets. Observations from one site take time to reach another, and a disconnected human still needs routine work to continue. [Blueprint](../blueprint.md)

## Options considered

A simultaneous faction-wide view keeps UI simple and erases propagation delay. A full sensor and relay simulation offers rich play but couples the first cargo mission to unchosen sensor hardware. Dated local facts with direct light-speed delivery can demonstrate the information boundary using a cargo manifest.

## Decision

**Gameplay direction confirmed by the owner on 2026-12-03.** Between visits, alert the player only when a report that has reached headquarters identifies a time-sensitive threat to people or a settlement’s essentials. A routine blocked shipment appears in the digest. The crew follows the shortage policy in [ADR-120](ADR-120-admit-and-reserve-individual-commands.md).

For the civilian fixture a site observes its own inventory, departures and arrivals. The observer records source, subject, observed instant, position or quantity, provenance and report ID. Address a copy to a specific receiving controller. Keep observation, receipt and any prediction-for instant distinct. A later receipt of an older observation adds history without overwriting newer observed state.

Assume unobstructed direct propagation in the fixture. Deliver at the first representable instant when a light front emitted from the sender's position at send time reaches the recipient at its position at reception. Use 299,792,458 m/s and round travel time upward. Bracket within the supported ephemeris and report an unreachable recipient or horizon explicitly. A co-located controller can read its own facts in phase order. Remote commands use the same causal rule. Stable report IDs, receipt ordering and a per-seat cursor support reconnects.

A standing supply order loads the authorized quantity only when that stock is available, takes an eligible trip with sufficient reserve, and holds and reports when a constraint fails. Decisions read only that controller's delivered knowledge and local state. The server builds each seat's view from what has reached its headquarters. A player's distant ship, another player's assets and bot inputs all use that boundary.

## Consequences

Local freight can keep operating while a player sleeps. Headquarters can temporarily show a shipment overdue when it has already arrived. The delayed report reconciles that experience. Clients can render extrapolations identified as estimates.

## What this changes elsewhere

Stage 4 replaces the relevant instant visibility and tick-based digest assumptions for the new model. The acceptance test should inspect the serialized payload and check the local controller's inputs.

## Open questions

Which local observations establish a threat to people or essentials in each scenario? The civilian playtest should check that alerts are understandable and routine shortages stay quiet.
