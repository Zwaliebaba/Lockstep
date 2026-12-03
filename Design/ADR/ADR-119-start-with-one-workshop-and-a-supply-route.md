# ADR-119 — Start with one workshop and a supply route

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

The opening needs a viable settlement, an economically useful destination and a recognizable cost for expansion. The blueprint leaves starting equipment and quantities open. [Blueprint](../blueprint.md)

## Options considered

An opening dependent on inter-society trade creates diplomacy immediately and ties viability to other players. A locally viable starter and one scarce hauler can demonstrate a complete supply loop in a fixed scenario with one player. A broad recipe tree would expose more specialization and make the cause of the first shortage harder to isolate.

## Decision

**Gameplay direction confirmed by the owner on 2026-12-03.** The player begins in one orbital settlement that covers its own essentials, with one route-capable freighter available for expansion.

Propose a fixed civilian fixture with one inhabited orbital settlement, one workshop slot, a depot, a freight vessel and a local utility craft that cannot carry route cargo. Home covers its population's essentials and can replenish supplies and maneuver reserves locally. Track two cargo stocks, construction material and supplies, in kilograms. Workshop time, payload capacity and maneuver reserve are separate constraints.

Use these authored fixture values to make the competing investments testable. Home opens with 100 kg of material and 40 kg of supplies. One outpost kit consumes 60 kg of material and weighs 60 kg. A workshop expansion consumes 60 kg of material. Each occupies the only slot for one simulated hour. The hauler carries 100 kg and has 2,400 m/s of usable delta-v when serviced at home. It can carry the kit and 40 kg of supplies together. Start construction locally or reserve the same stock for a kit. Only one of those two commitments can succeed immediately.

An installed kit uses 10 kg of supplies per six simulated hours of operation, consuming a batch at the start of each cycle and producing 20 kg of exportable material on completion. Without the next batch the outpost pauses. Home replenishes 10 kg of supplies per six hours up to depot capacity of 100 kg and can service the hauler before each round trip. Home servicing consumes one simulated hour at the depot and restores the certified reserve. Local supply production and servicing are explicit boundary assumptions for this fixture. Freight moves both ways. A supply mission can leave material at the outpost until a hauler picks it up. The desk test uses the near journey geometry in the [stage brief](../Plans/SOLAR-01-Stage-0.md#reference-journeys).

## Consequences

Four opening supply batches provide 24 simulated hours of operation. The fixture can exercise a second delivery, a missed delivery and a restart without another society. A larger workshop is an alternative investment for the opening decision. Full household consumption, local industry upgrades and propulsion production need balancing in later playtests.

## What this changes elsewhere

Stage 2 introduces local stock ledgers, cargo and workshop reservations. These quantities are test data and carry no claim about a balanced opening.

## Open questions

Stock quantities, recipes, supplementary craft and the opening orbital location within the system still need playtesting.
