# ADR-116 — Replace the game model within the existing architecture

**Status:** Proposed

**Date:** 2026-12-03
**Decided by:** Migration design session, as a recommendation requested by the owner after
merging ADR-115 and the revised blueprint.
**Supersedes:** —. Implementation contracts remain in force until their replacements are recorded.

---

## Context

ADR-115 changes the gameplay target from a galaxy graph with synchronized turns to a small society
within a physically constrained solar system. The owner asks whether the existing codebase can
be migrated or should be restarted.

The inspected baseline is main at 95ce06404040ce9f7886e8c63df0748e559f1b91. Its gameplay uses
display-only positions, authored lane durations, territory income, ship-count combat, and one
pending order set per player. Those structures cannot express the new design without substantial
replacement. Time also affects the session, replay format, protocol, and client UI.

The architecture provides useful independent foundations: NeuronServer does not link GameLogic;
its Simulation interface carries opaque payloads; generic codecs and framing already exist;
and the desktop renderer and input are separate from the rules. Generic server tests use a
CountingSimulation rather than a real game. These are source-level findings, not new runtime
or performance measurements.

## Options considered

### A. Restart the application in a new repository or stack

A restart avoids the old domain vocabulary and could choose a mobile-oriented stack immediately.
It also requires rebuilding generic infrastructure and verification before the new gameplay has
shown its value. No inspected architectural coupling requires discarding the engine or repository.
A mobile client still needs a platform decision regardless of the server migration.

### B. Expand the existing graph game until it approximates the new setting

This keeps the executable playable and initially changes fewer types. However, lane progress,
global turn replacement, immediate departure visibility, and local ship-count melee are assumptions
spread across gameplay, protocol, replay, and UI. Adding special cases around them risks preserving
the old rules while only changing their names. Reducing the tick interval does not remove those
semantics.

### C. Replace the gameplay model in stages inside the existing architecture

Keep the generic facilities and project boundaries, build the new domain headlessly, then adapt
the runtime and client contracts to it. Validate a civilian settlement/transport/outpost loop
before warfare and full product presentation. Preserve the graph prototype as a baseline during
the transition and remove its active path after the replacement has passed its gates.

This retains useful work and gives each change a testable purpose. It requires discipline around
temporary coexistence and explicit version changes; it is substantial game development, not a
small configuration migration.

## Decision

**Recommend C.** Keep the repository, generic engine facilities, and authority boundaries. Replace
the gameplay domain and revise turn-specific runtime, persistence, wire, and UI contracts through
the stages in [SOLAR-01](../Plans/SOLAR-01-Migration.md).

This proposed ADR records an execution recommendation. It does not choose the unresolved physical
or gameplay rules, implement the migration, or supersede an engineering contract by implication.
The plan identifies the concrete decisions and verification required before dependent work.

## Consequences

The first useful replacement is a small society sustaining an outpost through real journeys and
deliveries. A new command has an identity, timing, durable admission, and an execution lifecycle;
the world can advance independently of human visits. Remote knowledge and local automation follow
explicit information rules.

Scheduling, command admission, disk writes, publication, and digests can no longer be coupled to
one six-hour lock. The old replay and wire formats need explicit new versions. Old match stores
remain records of their own model rather than being converted into invented physical states.

Temporary development selection of either simulation must not become two authoritative worlds
inside one match or a permanent commitment to ship both games. The new path becomes the default
only after a useful networked slice is validated. The plan includes retirement of the old path.

The existing desktop renderer accelerates validation. The mobile product uses the merged mobile
design documents and requires its own presentation implementation, platform ADR, and device
verification. Keeping the repository is not a claim that the D3D12 client is already portable.

## What this changes elsewhere

- `Design/Plans/SOLAR-01-Migration.md`: adds source findings, reuse/replacement boundaries,
  dependencies, design gates, implementation stages, compatibility treatment, and exit tests.
- `Design/README.md`: links the migration plan separately from the blueprint's game design.
- `Design/Plans/4X-01-CoreLoop.md` and `4X-02-ServerAndClient.md`: identify the new migration plan
  for future gameplay work while retaining their historical implementation record.
- `AGENTS.md` and existing Accepted ADRs: unchanged. Specific implementation changes must record
  any supersession or amendment before relying on it.
- Code: unchanged by this planning session.

## Open questions

SOLAR-01 Stage 0 lists the contracts needed before dependent implementation. These include the
physical approximation, deterministic numerics, simulated time, starting economy, command and
observation rules, and durability guarantees. The mobile deployment technology and revised match
ending remain separate decisions. No calendar estimate or performance claim is adopted here.
