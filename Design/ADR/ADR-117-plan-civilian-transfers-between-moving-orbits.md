# ADR-117 — Plan civilian transfers between moving orbits

**Status:** Proposed

**Date:** 2026-12-03

**Decided by:** SOLAR-01 Stage 0 design session, proposed for owner review.

**Supersedes:** —

## Context

The first test needs a freighter to meet a moving outpost and pay for both departure and arrival. The existing galaxy gives each lane a designer-supplied duration. Its map coordinates have display units. [Galaxy](../../GameLogic/Galaxy.h)

## Options considered

A general gravity integrator can represent many bodies, arbitrary thrust and encounters across frames. It requires a vehicle model, convergence tests and a planner that can find those paths. Prescribed circular orbits with two-impulse Hohmann transfers have an independent analytic solution and expose departure windows, travel time and finite reserves. They support fewer destinations and maneuvers.

## Decision

**Gameplay direction confirmed by the owner on 2026-12-03.** For the first playable freight route, departure commits the ship to its destination. The player can reconsider while the ship is waiting for its window.

For the headless milestone, use a planar, prograde, primary-centred inertial frame. Facilities co-move with their circular host orbits. A journey stays in one frame. Select a departure window by advancing the two bodies to a phase at which the destination will be opposite the departure point after half a transfer ellipse. Evaluate the ship along that ellipse. On arrival, the second impulse matches the destination's **velocity**. Support outward and inward trips. Requesting departure out of phase yields the next feasible window within the planning horizon or a reason it cannot be scheduled.

Use ideal impulses for this fixture. Quote both burns in advance and reserve their sum against the vessel's available delta-v at its certified loaded mass. Consume each allocation at its burn. Keep cargo mass, payload capacity and maneuver reserve as separate quantities. A vessel with too little reserve or excessive cargo stays at its origin. Replanning before departure releases unspent allocations. Once underway the committed arrival burn remains reserved. The first planner offers no mid-course diversion.

Use an integer millisecond since scenario epoch, signed metres for Cartesian coordinates, millimetres per second for velocity and delta-v, integer kilograms and signed nanoradians for input phase. The scenario fixes the gravitational parameter and epoch state. For this slice support the two primary/radius pairs in the [reference cases](../Plans/SOLAR-01-Stage-0.md#reference-journeys), radii between each pair's endpoints, and queries from epoch to 730 simulated days inclusive. Limit fixture payload/capacity inputs to 0–1,000,000 kg and maneuver reserve to 0–100,000,000 mm/s inclusive. Coincident orbits require a different local maneuver and are outside this planner. Reject an unknown frame, a range violation, an unrepresentable result or an arrival outside that horizon before mutating state.

Evaluate position from epoch and a trajectory's elements. Use checked integer or fixed-point arithmetic and range reduction. Specify intermediate widths, product/division order, constants, approximation bounds and iteration limits in the implementation. Cubing a radius in metres in a 64-bit integer exceeds its range even for the near case. Use scaled ratios or checked wide intermediates and prove bounds at both ends. Round displayed/reference positions to the nearest metre (ties away from zero), burn charges upward individually and physical transition times upward to the next representable instant. An uncertainty interval that straddles a rounding boundary needs refinement or an explicit failure. Pin reference debits and transition times in both build configurations.

## Consequences

The return trip requires another window and another pair of burns. The slice supports local orbital facilities and a separate solar-distance test. It excludes surface launch, multi-primary transfers, continuous thrust, and freely steering fleets. Numerical accuracy and deterministic replay are separate acceptance tests.

## What this changes elsewhere

Stage 1 adds a headless GameLogic path under R16. The graph prototype continues to use its existing rules.

## Open questions

Extension to other vessel types and propulsion systems remains a later design choice. The numeric model and tolerances for the Stage 1 tests are engineering proposals.
