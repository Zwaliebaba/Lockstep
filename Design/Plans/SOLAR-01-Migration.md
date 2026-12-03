# SOLAR-01 — Migrate to a society within one solar system

**Status:** Stage 0 baseline verified. The [Stage 0 review and Stage 1 acceptance criteria](SOLAR-01-Stage-0.md) record the proposed contracts and confirmed gameplay choices. Implementation has not started.
**Assessment date:** 2026-12-03.
**Source baseline:** [main at 95ce06404040ce9f7886e8c63df0748e559f1b91](https://github.com/Zwaliebaba/Lockstep/commit/95ce06404040ce9f7886e8c63df0748e559f1b91).
**Design authority:** [Blueprint](../blueprint.md), [ADR-115](../ADR/ADR-115-a-small-society-grows-within-one-solar-system.md).
**Migration recommendation:** [ADR-116](../ADR/ADR-116-replace-the-game-model-within-the-existing-architecture.md).

## 1. Recommendation and scope

Keep the repository and its architecture. Replace the gameplay model in stages.

The new design needs a new world model, economy, movement, information model, and command lifecycle.
Trying to stretch systems, lanes, and one order set per player into those concepts would spread
exceptions throughout the program. Those parts deserve a clean replacement. The existing engine,
server boundaries, binary transport, rendering tools, and test organization provide useful
foundations for that replacement.

This is substantial new game development inside the existing application. It is not a change to
the six-hour interval, and it does not require restarting the whole project or choosing another
engine. The Windows client remains the first working testbed. The mobile product needs its own
presentation implementation and platform decision.

This plan covers the path from the current prototype to the revised game, including the mobile
direction in [visual design](../visual-design.md), [the design system](../ui-design-system.md), and
[mobile UX](../mobile-ux.md). It does not choose every open mechanic in the blueprint. Stage 0
resolves the choices that subsequent work depends on; later mechanics are designed when their
prerequisites can be exercised.

The assessment is from source inspection. No application build, numerical experiment, performance
benchmark, or human playtest was performed for this document. Effort percentages and calendar
estimates would be unreliable before the physical and runtime models are selected.

## 2. What survives and what changes

| Area and evidence | Treatment | Reason |
|---|---|---|
| NeuronCore byte readers/writers, Archive, Id, Prng, socket framing | Keep the generic mechanisms and their tests | Bounds checking, identities, serialization, and reproducible inputs remain useful |
| [Simulation](../../NeuronCore/Simulation.h) and the project dependency boundaries | Preserve the separation; revise the interface | Opaque game payloads remain useful, but Submit/Resolve/LockedTurn describe editable turns |
| [TickSchedule](../../NeuronCore/TickSchedule.h), [Session](../../NeuronServer/Session.cpp), and HostedServer | Adapt scheduling and session behavior | Clock injection remains appropriate; lock arithmetic must become a mapping to simulation time |
| [MatchServer](../../NeuronServer/MatchServer.cpp), [Protocol](../../NeuronCore/Protocol.h), and MatchConnection | Keep connections and framing; replace message semantics | Current Orders replaces a turn; State carries seconds to lock and per-tick digests |
| [MatchStore](../../NeuronServer/MatchStore.h) | Keep the idea of a versioned, replayable match; replace the turn log format and write policy | Accepted commands and pending deliveries must survive before their execution |
| NeuronClient device, canvas, fonts, shapes, camera, and pointer input | Reuse for the desktop testbed | They draw and receive input independently of the old game rules |
| [Galaxy](../../GameLogic/Galaxy.h), GalaxyGenerator, Match, MatchRules, TickResolver, and Melee | Replace the gameplay domain and algorithms | Display-only coordinates, authored lane times, territory income, and ship-count melee do not express the new game |
| Orders, Snapshot, TickLog, MatchSimulation, and BotPolicy | Replace their domain records and policies; retain useful serialization and testing patterns | The new model needs commands, observation history, resource flows, delegated missions, and dated events |
| [MatchState](../../LockstepClient/MatchState.h), SnapshotView, MapRender, and MainPage | Rebuild their game-facing models and interactions; reuse suitable controls and drawing primitives | Lane selection, locks, exact battle verdicts, and fixed tick labels reach deeply into these screens |
| Existing tests | Keep engine coverage; replace gameplay scenarios deliberately | Framing and parser tests retain value; a test requiring instant public departures describes the old design |
| Mobile presentation | Implement as a product client after the shared contracts stabilize | D3D12 and the fixed landscape canvas are desktop facilities, not a mobile UI |

The interface boundary is the main reason a full restart is unnecessary. NeuronServer already
routes bytes without linking GameLogic. Tests even drive it with
[CountingSimulation](../../Tests/NeuronServerTests/CountingSimulation.h), rather than a real
galaxy. Preserve that property while changing the meaning of time and commands.

### Assumptions that must be removed together

[MatchSimulation::Submit](../../GameLogic/MatchSimulation.cpp) overwrites one pending order set
per player. Resolve consumes that set and clears it. Independent missions cannot use that model
unchanged: a new instruction for one ship must not erase a construction request or another ship's
standing instructions.

Session writes resolved turns and calls Persist after every resolution. A much smaller step would
produce many empty turn records and repeatedly rewrite an expanding history. Its in-memory digest
history is eight ticks, which would stop representing a useful absence interval.

MatchServer publishes when a tick changes. Its protocol and client connection expose a lock
countdown. SnapshotView derives the day from tick / 4 and sets totalDays to 21. Changing the server
interval alone would leave the player looking at the old game's time and order semantics.

The existing MatchStore::Save removes the destination before renaming its temporary file. Despite
its atomicity comment, that sequence has a period with no destination file. Durable command
acknowledgements need a tested replacement procedure; the current comment is not evidence that
the requirement is already met.

## 3. Migration method and engineering boundaries

Preserve a runnable version of the graph prototype in repository history and a named baseline
before switching the executable. Develop the new domain in the existing GameLogic project, with
headless tests first. During the transition, a development entry point may select either
simulation at match creation. A session has one authoritative simulation throughout its lifetime.

Temporary coexistence is scaffolding with a removal gate in Stage 8. The plan does not commit to
maintaining two shipped games. Avoid long-lived parallel copies of the renderer, transport, or
server. Change their shared contracts through focused commits with meaningful tests.

New types and filenames are selected by each implementation step. Concepts such as world time,
body, settlement, vessel, trajectory, command, observation, and mission belong in GameLogic.
Names in this plan are concepts, not declarations of types that already exist. A body and a
settlement need distinct identities; relabeling SystemId as both would preserve an ambiguity the
new design needs to remove.

The existing engineering constraints remain in force:

- Simulation time is explicit input. No clock reads inside GameLogic.
- Arithmetic, iteration, event ordering, and random inputs must produce reproducible results.
  An orbital model does not authorize replacing deterministic arithmetic with unchecked floating
  point. Select units, ranges, rounding, overflow handling, and accuracy tests before the solver.
- NeuronServer remains independent of GameLogic. The executable remains the composition root.
  Per-player information is filtered before it crosses the network boundary.
- C++ files remain in flat project directories. Additions and removals update the owning project
  and filters. Builds continue through Lockstep.slnx.
- The current Windows stack, dependencies, and presentation baseline remain unchanged until
  a specific platform ADR changes them.
- R13 still permits one logical match store and one instrumentation log on the server. An input
  journal can evolve that store. Persisted state checkpoints, additional files, a database, or
  client-side persistence require their own decisions and any necessary AGENTS.md amendments.

## 4. Stage 0 — Set the contracts and preserve a baseline

**Outcome:** a small, testable target with explicit physical and temporal assumptions.

Record separate ADRs for decisions that have alternatives. Resolve these before implementing the
dependent stages:

| Contract | What must be decided | First dependent stage |
|---|---|---|
| Physical model and numerics | Spatial frames, units, supported ranges, propulsion, transfer approximation, error bounds, and deterministic arithmetic | 1 |
| Time | Simulation epoch and resolution, wall-time mapping, clock scale, receipt ordering, equal-time events, server downtime, and backwards clock handling | 1 and 3 |
| Starting society | A viable settlement, its industrial seed, essential inputs, initial vessels, and a minimal resource vocabulary | 2 |
| Commands | Identity, admission, deduplication, delayed delivery, execution, replacement, cancellation, and resource reservation rules | 2 and 3 |
| Observation and local authority | Observation versus receipt time, sensor simplification, moving recipients, local knowledge, and standing instructions | 4 |
| Compatibility and durability | Protocol/configuration/store versions, supported resume behavior, acknowledgement guarantees, and persistence failure behavior | 3 |

The working pacing recommendation is a slowly advancing world with asynchronous commands. A
bounded deterministic step and a queue of scheduled events are a practical first implementation
candidate. The exact quantum remains a decision: it must resolve relevant communication and
encounter timing without exposing a global order deadline. Rounding must not deliver information
or execute a command before its permitted time.

For the first physical model, evaluate prescribed body orbits and a bounded transfer model before
committing to a general orbital solver. Any simplification must still rendezvous with the
destination's future position, consume limited maneuver resources, and make departure conditions
matter. Static lanes with new names would not satisfy the milestone. Defer general N-body
dynamics and detailed vehicle engineering unless a demonstrated gameplay requirement needs them.

Start with a fixed, reproducible scenario. A procedural solar-system generator can follow after
the scenario works. Scenario data must fit the current embedded/configuration rules.

Capture a baseline using the required builds, checks, and existing tests. Record results rather
than copying old test counts or timing claims. The graph prototype can still run throughout the
initial headless work.

**Exit gate:** each blocking contract has a recorded choice, a reference scenario and numerical
bounds exist, and the baseline checks have actual results. Open weapon catalogs, research trees,
and season rules do not block these foundations.

## 5. Stage 1 — World time, bodies, and journeys

**Depends on:** Stage 0's physical and time contracts.

Introduce authoritative physical coordinates and world time independently of rendering. Define
bodies, settlement locations, vessels, mass/cargo limits, propulsion reserves, and trajectories
at the detail selected for the slice. Keep authoritative values separate from the camera's
display coordinates and any schematic scale.

Implement planning and evaluation for the supported journey model. A plan states departure,
arrival, destination position, resource commitment, and remaining options to change the mission.
Insufficient reserves or an infeasible rendezvous produces an explanation, not a fabricated ETA.

Exercise the world headlessly. Verify the orbit/transfer model against independently calculated
reference cases and its documented error bounds. Verify resource consumption and bounded changes
of motion. Replaying a scenario must reproduce state; changing the number of harmless display
updates must not change its outcome. Any future fast-forward optimization must preserve the
events and results of the reference stepping method.

**Exit gate:** a vessel can make a feasible journey between moving locations, arrive within the
chosen model's accuracy, and retain only the maneuver options its reserves allow. No lane cost
determines authoritative movement.

## 6. Stage 2 — The smallest society and its supply loop

**Depends on:** Stage 1 and the starting-society/command contracts.

Build the new world state around settlements, local stocks, facilities, construction, transport,
and missions. Use the smallest resource vocabulary that demonstrates the constraints selected
in Stage 0. Keep reserve stock, productive capacity, and cargo capacity distinct where each
creates a decision.

Make construction consume specified inputs and capacity over time. Reserve or spend resources at
defined lifecycle points and record the result. A new command cannot spend the same resources
already committed elsewhere. Material produced at one settlement becomes available elsewhere
only through a completed delivery.

The reference scenario starts with one viable settlement and enough capability to expand. The
player can choose between developing local industry and using scarce transport to establish an
outpost. The outpost provides a useful output and requires continued support. Its first
interruption should have a visible consequence the player can understand.

Support a minimal recurring supply mission. Missions have priorities and clear exception states;
they do not require a new order every simulation step. Crews and automation use explicit local
instructions. Human presence is not required for normal production or transport to continue.

**Exit gate:** the settlement can build, load, dispatch, deliver, and sustain an outpost in a
headless scenario. Stocks cannot become negative or be spent twice; a missed delivery affects
the operation that depended on it. Replaying the same commands reproduces the same stocks,
journeys, pending work, and exceptions.

## 7. Stage 3 — Durable asynchronous commands and a revised server contract

**Depends on:** Stages 0–2.

Evolve Simulation, Session, TickSchedule, MatchStore, Protocol, MatchServer, MatchConnection, and
HostedServer as one contract change, delivered in focused commits. Keep payload decoding and
gameplay validation in GameLogic. Update CountingSimulation and server tests to exercise the new
contract without learning the game's types.

### Three independent cadences

Separate simulation progression, accepting commands, and publishing player updates. Digests have
their own aggregation cadence. A simulation step may contain no human command and need not produce
a network message or a disk rewrite. Use an explicit persisted wall-time anchor and clock mapping;
GameLogic receives simulation time, never an ambient clock.

Bring the world forward to the admitted receipt time before placing a new command. A request
received after downtime must not be inserted into the simulated past. Catch-up must be bounded
so that it does not starve connections, while preserving all required events and showing a clear
catch-up state. Forward and backward clock changes must follow the selected time contract.

### A command is an identified action

Replace whole-turn replacement with independently identified commands. The server assigns an
authoritative receipt/admission sequence and simulation time. Retrying an identified request
returns the same receipt and cannot duplicate construction, deliveries, or expenditure.

Distinguish local draft, submission awaiting confirmation, authoritative admission, instruction
delivery, execution, and completion/failure. Validate identity, ownership, syntax, and basic
admissibility at receipt; revalidate time-dependent preconditions when the instruction reaches
its operation. Admission does not promise that execution will still be possible.

An amendment or cancellation is a new identified request. It follows communication and physical
constraints, including the possibility of arriving after an action is irreversible. It cannot
silently edit already recorded history or refund resources already consumed.

### Persistence before acknowledgement

Introduce explicit configuration, protocol, and store versions. A new store records the initial
configuration, scenario/seed, and a deterministic input journal with timing and ordering,
including accepted commands and cancellations that have not yet executed. It retains enough
identity information to answer retries after a restart. Hashes cover scheduled events, active
missions, reserved stocks, and observer knowledge as those features arrive.

Record the simulation/model version and configuration identity explicitly; field counts alone
cannot distinguish equal-shaped records with different meanings. Record the simulation horizon
needed to reproduce a saved hash. Supersede the relevant turn-storage decisions and update R13's
turn-specific wording in that implementation change, while preserving the one-store boundary.

Acknowledge durable admission only after the promised persistence boundary succeeds. Define what
the server does if a write fails; copying the old behavior of continuing after a failed persist
would make that acknowledgement false. Crash tests must cover the interval between admission,
writing, acknowledgement, delivery, and execution.

Avoid a record for every player on every empty step. Begin with replayable input history and an
explicit time horizon. Measure replay and store growth before deciding whether checkpoints are
necessary. If checkpoints become necessary, record the change to ADR-024 and R13 before adding
persisted world state. The journal and any compatible indexing must remain within the sanctioned
logical store.

Implement and fault-test a replacement procedure that preserves the last valid store if a write
or replacement fails. Do not copy the destination-delete/rename sequence as proof of atomicity.

### Publication and receipts

Version and revise Welcome/State to carry world time, state revision, clock mapping, receipt
status, and report cursors as appropriate. A state revision is not a simulation tick. A client
may learn of an accepted command without time advancing, and many steps may pass without a new
report. Bound payload sizes, command queues, retained history, and catch-up work.

At this stage expose only the slice's authorized own-operation views. Do not send an unrestricted
world snapshot as temporary support for the client.

**Exit gate:** independent commands survive retries and server restarts, including commands still
in transit; reconnect returns authoritative receipts and current authorized state; advancing
without a connected player continues the society; and publication/persistence frequency does not
scale automatically with every internal step.

## 8. Stage 4 — Dated knowledge and local autonomy

**Depends on:** Stages 1–3 and the observation/local-authority contract.

Separate world truth from each society's knowledge. Model observation/emission time, receipt
time, source, and prediction epoch. Deliver observations and instructions through scheduled
events with the selected propagation approximation, including moving recipients. Inference may
estimate a current position; it must not read an unobserved action from world truth.

Local crews or autonomous controllers act on their own available observations and active standing
instructions. A distant player's stale strategic view must neither freeze them nor grant them
remote knowledge. Define when shared reports reach partners and which provenance they retain.

Replace lane-distance fog and the rule that every departure is immediately public. Build
per-player views from delivered knowledge and authorized own-operation facts. Projected future
positions and outcome estimates carry assumptions. A client cannot receive hidden trajectories,
orders, or current states and merely choose not to draw them.

Ownership does not provide instantaneous knowledge of a distant friendly vessel either. Its
reported state follows the communication model; a current position derived from its known plan
is labelled as a prediction. Server admission of a player's request is distinct from the
in-world confirmation that a remote vessel received or executed it.

Introduce an event/report stream with stable identities and a reconnect cursor. Retain each
seat's delivered reports for the whole match. Aggregate routine events into a digest and let the
player page through the underlying dated reports, including reports read on earlier visits.
Persist or deterministically reconstruct the report history needed after server restart; keeping
it only in memory would lose the returning player's account of events.

Tests should prove both what a viewer receives and what is absent from the serialized payload.
Include an unobserved maneuver, a report that arrives late, a partner receiving an older report,
and a command delivered after a local mission has already changed state. Bots use the same
knowledge boundary as human players; local controllers have only their designated local inputs.

**Exit gate:** two societies can hold different, properly dated pictures of the same situation;
remote orders have a visible delivery lifecycle; local automation runs through an absence; and
replay reproduces both world state and what each society has learned.

## 9. Stage 5 — A playable networked civilian slice

**Depends on:** Stages 1–4.

Wire the new simulation into the existing executable's host/join/serve paths. Replace the
game-facing view models and SnapshotView adapter. Remove the six-hour countdown, lock-dependent
controls, tick/4 day conversion, and whole-turn resend behavior from the new path.

Use the current desktop renderer and controls to show bodies, settlements, known vessel
positions, supply connections, a mission timeline, and a prioritized digest. Explain schematic
scale. Display forecasts with their epoch and source assumptions. An order review shows its
costs, competing commitments, timing, and recoverable versus spent resources. Receipts update
the screen without optimistically claiming execution.

Implement the early flow end to end: review the settlement, plan construction, prepare a cargo
mission, dispatch it, establish the outpost, and leave the recurring supply instruction active.
Reconnection after an absence explains changes, shortages, and the next expected event.

The slice must run over TCP, including local host-and-play, and survive a dedicated-server
restart. A frozen client may animate dated predictions for presentation, but cannot create new
knowledge or authorize actions.

**Human gate before warfare:** a small trusted group can understand and complete the expansion
flow, explain its opportunity cost, and leave it running for 48 real hours. Test both an accelerated
session and the intended pace. If waiting produces no useful anticipation or delegation fails,
revise the loop and clock before adding combat content.

**Exit gate:** this is a coherent, playable example of the new game, not a visual reskin of the
graph prototype. Record observed confusion, attention demands, and replay/performance results.
Set numerical performance budgets from those measurements and the chosen operating envelope.

## 10. Stage 6 — Diplomacy, pressure, and survival

**Depends on:** the civilian slice passing its human gate.

Choose a minimal conflict model and record its ADRs before replacing Melee. Define encounter
conditions, detection, defense, withdrawal, blockade, facility control, and surrender at the level
needed for a contested supply network. Do not transfer a population and all industry automatically
because an opposing fleet arrived.

Build the approaching-threat scenario: a credible observation reaches the society before an
anticipated encounter, with uncertainty about its outcome. Responses can include reinforcement,
diversion, evacuation, negotiation, or retaining the current plan. Each draws on capacity already
needed elsewhere. Local instructions resolve fast encounters without a final-second human action.

Replace trade-lane income with structured agreements that produce real commitments: delivery,
access, observation exchange, escorts, or restraint. Show what is promised, what is enforceable,
what has been dispatched, and how breach becomes known. Cooperation cannot reveal fresh remote
knowledge instantly.

Add recovery from surviving means: people, vessels, supplies, industrial capacity, access, and
allies. The old sealed region and automatic exile runway are not assumed. Choose a bounded-match
scoring/end model that accounts for commitments still in transit and does not leak hidden
capabilities through its standings.

Retarget the old bots to the new observation and command model. Start with understandable
policies useful for regression scenarios; validate social behavior with people rather than
treating repetitive bot matches as proof of balance.

**Exit gate:** a contested scenario has meaningful civilian and military choices, predictable
command semantics, and a plausible route through a serious loss. Coalition behavior, shared
resources, and simultaneous claims on scarce capacity are covered explicitly.

## 11. Stage 7 — The mobile product client

**Can begin after:** Stage 5 stabilizes the command, knowledge, and timeline contracts.
**Can progress alongside:** Stage 6; it need not wait for a complete warfare feature set.

Start with the merged mobile design documents and their wireframes. Implement Command, Fleets,
Industry, Diplomacy, and Intelligence navigation with the digest-to-assessment-to-order-review
flow. Include time-labelled reports, delayed-order status, local stock scope, standing
instructions, and timeline context.

Select deployment and client technology in a platform ADR before changing code. Identify exactly
which current constraints need revision, including R12's graphics/presentation baseline, the
one-executable shape, R13's client persistence rules, and R14 if dependencies are proposed. Keep
the server/GameLogic authority boundary. Mobile still receives an observer view and sends commands;
it does not need the authoritative simulator linked into its UI.

Real mobile matches use a separately running dedicated server. Suspending or closing the phone
client must not suspend the society. An embedded host remains useful for local development and
practice, with its lifetime stated explicitly.

Reuse protocol semantics and portable logic where appropriate. Audit platform coupling before
claiming a code port: the socket implementation, Win32 shell, D3D12 renderer, compiled shaders,
and MSVC test harness are not a ready-made mobile client. The old mobile-portability reference
contains historical measurements and is not a current effort estimate.

Test actual devices, large text, narrow layouts, accessibility, intermittent connectivity,
background/resume behavior, and uncertain command receipt. Preserve last-known data with its age
and avoid offline optimistic execution. Notification policy needs its own attention test.

**Exit gate:** a player completes the same expansion and order lifecycle on a phone, can leave
safely, and can recover an authoritative picture after network loss without duplicate actions.

## 12. Stage 8 — Complete the transition and retire the graph path

**Depends on:** Stages 5–7 and the chosen match/absence rules.

Run complete, bounded matches at the intended pace. Validate the starting economy, meaningful
placement, recovery, diplomacy, attention demands, and the treatment of absences. A short
accelerated session cannot establish whether a multi-day commitment remains interesting.

Make the new world the default. Remove the temporary graph selection, old Galaxy and lane-only
movement, whole-turn Orders path, ship-count Melee, outdated snapshot fields and adapters, and
lock-specific UI and test scenarios once no supported caller requires them. Update the owning
projects, filters, startup presets, release documentation, and examples in the same changes.
Archive superseded implementation plans when their replacement is complete.

Rebuild the new regression corpus around journey/resource invariants, delivered knowledge,
command lifecycle, crash/restart, deterministic replay, local autonomy, and completed matches.
Retain generic engine coverage. Retire a test because its old rule has been superseded, with the
replacement coverage identified; do not make a failing old expectation pass by renaming it.

Ship versioned new matches. Preserve old stores and the baseline executable for their original
model; refuse incompatible stores and peers before interpreting their payloads. Do not translate
lane progress or territory credits into invented physical states. If active prototype matches
need to finish, let their existing build finish them separately before cutover.

**Exit gate:** the new path is the only supported game, all required checks are green, no obsolete
turn contract controls its behavior, and the retained release/store policy is documented.

## 13. Dependencies and implementation boundaries

```mermaid
flowchart TD
  S0[0: Contracts and baseline] --> S1[1: Time and journeys]
  S1 --> S2[2: Society and supply]
  S2 --> S3[3: Durable commands and runtime]
  S3 --> S4[4: Knowledge and autonomy]
  S4 --> S5[5: Playable civilian slice]
  S5 --> S6[6: Diplomacy and conflict]
  S5 --> S7[7: Mobile client]
  S6 --> S8[8: Full matches and retirement]
  S7 --> S8
```

Early implementation PRs should establish one verifiable result at a time: numerical primitives
and a reference journey; local stocks and one construction; a transport delivery; identified
commands and durable receipts; delayed reports; then the playable screen flow. Keep the application
building between those steps. The first client change should expose a working new operation,
rather than replace every panel before any new rule can run.

Stages 0–5 are the priority. They test the reason to build this game. New weapon families,
extensive research, procedural variety, accounts/seasons, and visual polish should not delay that
answer. Public hosting and service access need their own operational work; the current token
system is suitable only for the existing trusted-test context.

## 14. Decisions and verification owed by implementation

This document and proposed ADR-116 recommend an execution strategy. They do not silently supersede
implementation ADRs. Record replacements and amend conformance rules in the implementation
changes that actually alter those contracts.

| Existing decision | Treatment required |
|---|---|
| ADR-018 and AGENTS.md R16: determinism | Preserve; add numerical bounds and cross-configuration reference cases |
| ADR-019: phase behavior | Keep order independence; replace the six gameplay phases with explicitly ordered timed events |
| ADR-021: combat arithmetic | Supersede when the chosen conflict model is implemented |
| ADR-022: remembered fog | Preserve knowledge history; replace lane visibility and instant public departures |
| ADR-023 and its amendments: score, ending, absence | Replace the affected rules after their new designs are selected |
| ADR-024, ADR-042, and R13: persistence/resume | Replace turn storage with a versioned durable input journal; decide any later checkpoint exception explicitly |
| ADR-025: byte-shaped simulation boundary | Preserve opacity and dependencies; revise the turn-specific methods |
| ADR-026: schedule | Preserve injected time and complete progression; replace player-lock timing |
| ADR-028 and ADR-050: roles and client separation | Retain for the testbed; record mobile-specific changes before implementation |
| ADR-044: returning-player history | Replace tick-count retention with report identities, cursors, and full-match access to dated reports |
| ADR-049: serialization | Reuse bounded-record mechanisms; add explicit version contracts |
| ADR-051 and phase-zero presets | Replace presets with scenarios that preserve the new model at different clock scales |

For each implementation PR, run the applicable repository checks, build Debug and Release through
the solution, and run all affected suites with meaningful coverage. Exercise actual rendering and
input when they change. Keep the required whole-tree gates and CI; a parser test is not a substitute
for a restart scenario, and a passing replay hash is not a test of physical accuracy.

The additional essential scenarios are equal-time event ordering, late cancellation, duplicate
submission after lost acknowledgement, restart with instructions in transit, failure during store
replacement, an unobserved maneuver absent from the wire payload, supply interruption, and an
48-hour real-world absence governed by local instructions.

Measure long-horizon replay, memory/history growth, catch-up latency, publication cost, and visual
readability before enlarging the scenario. Report the scenario and measurement method with every
result. There is no supported performance claim for the new model yet.

**First implementation session:** use the [Stage 0 review](SOLAR-01-Stage-0.md) and the agreed
physical and time contracts to build Stage 1's headless reference journey. Leave the existing
playable prototype available until the new civilian slice earns the switch.
