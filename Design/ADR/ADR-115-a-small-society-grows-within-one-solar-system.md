# ADR-115 — A small society grows within one solar system

**Status:** Accepted

**Date:** 2026-12-03
**Decided by:** Owner, in the discussion of physically constrained space warfare and the request
to revise the blueprint as a design document.
**Supersedes:** The earlier gameplay direction in `Design/blueprint.md`. Existing implementation
ADRs retain their engineering requirements until concrete replacements are decided.

---

## Context

The owner wants the slow pace to arise from the physical realities of space: long journeys,
limited means to change a commitment, and information that takes time to arrive. The illustrative
experience is seeing a distant attack approach well before it can have consequences. The player
controls a society with settlements, industry, and fleets, and that society starts small.

The previous blueprint describes a galaxy of systems connected by authored lanes, a fixed order
cadence, ship-count combat, and a scripted Exile second act. It also mixes the game's design with
code inventories, engineering references, dated findings, and a development roadmap. The owner
has requested a revised design document reflecting the discussion and a cleanup of that material.

The inspected prototype still uses a graph whose coordinates are for drawing, lane costs for
movement, and system-local combat based on ship counts. It does not model orbital trajectories,
physical supply, or communication delay. A new design direction must not imply that these systems
already exist.

## Options considered

### A. Keep the existing galaxy game and add realistic fiction

The lane graph, global visibility rules, economy, and combat remain the design target. Fiction
explains long travel and the cost of commitments. This preserves a compact, familiar ruleset and
the existing prototype's fit to the target, but physical constraints do little to determine play.
It cannot support the requested treatment of supply, delayed observations, and a small society
growing through interdependent settlements without further changes.

### B. Reorient the game around a small society in a physically constrained solar system

The intended experience follows settlement growth, industry, transport, diplomacy, and fleets
within one solar system. Physical constraints give journeys and campaigns their duration.
Delegation and readable planning make that duration practical for asynchronous play. This fits
the owner's direction, but opens substantial questions about the economy, travel technology,
information, combat, and match structure. It is a new design target rather than a description of
the current prototype.

## Decision

**B.** The blueprint describes a society starting small within one solar system. Its growth and
conflicts are shaped by physical travel, finite resources and productive capacity, delayed
information, and commitments that cost something to reverse. It remains an asynchronous strategy
game centered on planning, diplomacy, and returning to an operations digest. The blueprint is a
design document; implementation status, engineering history, and migration work belong elsewhere.

The owner has settled the direction and player scale. Exact propulsion, resource categories,
starting equipment, clock scale, order cadence, combat rules, and victory conditions remain open.
The revised blueprint develops design intent and examples within that distinction.

The owner's follow-up asks whether a common order lock is still needed. The blueprint recommends
a slowly advancing shared universe with asynchronous player orders, distinguishing event timing
from the rhythm of human visits. Shared order windows remain an alternative to test for fairness
and attention demands. This is a working recommendation; the exact clock and order cadence are
not selected by this ADR.

## Consequences

Supply and transport become part of the intended economy. A trade relationship must account for
delivery, and an outpost needs a functioning connection to the society it serves. Fleet capability
depends on readiness, support, and location as well as numbers. Observations and predictions must
be distinguishable, with age and communication delay affecting what a player can know.

Physical realism is judged by the decisions it creates and the clarity of their consequences.
Simulated time may be compressed while preserving the relationships between travel, communication,
and production. Local automation and standing instructions support play across sleep, work, and
time zones. An unavoidable loss should leave meaningful society-level choices where possible.

The previous fixed cadence, scoring arithmetic, automatic capture, and sealed-region recovery
are not carried forward as settled rules for this setting. Their design replacements require
separate decisions. The new blueprint preserves the intent of bounded matches, meaningful
placement, structured diplomacy, and recovery after a setback without presenting the earlier
mechanisms as physical necessities.

This direction is substantially more demanding than the existing graph game. Realism could
produce inaccessible planning or periods without useful decisions. The blueprint therefore
includes attention, delegation, legibility, and anticipation as criteria for playtests, alongside
physical consistency.

## What this changes elsewhere

- `Design/blueprint.md`: rewritten as design intent, including the small opening, growth,
  physical constraints, society-scale conflict, practical pacing, and open questions. Code
  inventories, historical commentary, engineering references, and the development roadmap are
  removed.
- `Design/README.md`: identifies the blueprint's scope and precedence for future gameplay design,
  and corrects the stale description of its sections.
- Existing ADRs and plans: remain records of the prototype and its engineering requirements.
  Earlier blueprint section citations refer to the document at the cited time, available through
  repository history. They do not establish the revised target's implementation status.
- `AGENTS.md`: no conformance rule changes. Physical modeling does not authorize weakening
  determinism, adding dependencies, or changing the presentation baseline.
- Code: unchanged. Orbital travel, material supply, command latency, observation delay, and
  delegated operations require future designs and implementation work.

## Open questions

The blueprint's final section owns the list of open gameplay choices. Before implementation,
concrete designs must resolve those choices and identify which existing implementation ADRs they
replace. In particular, the physical model must be selected without silently relaxing `AGENTS.md`
R16's determinism requirements. No implementation approach or migration sequence is selected here.
