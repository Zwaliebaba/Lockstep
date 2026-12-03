# LockStep: Universe — Blueprint

*LockStep: Universe* is an asynchronous multiplayer strategy game about growing a small settlement
into a spacefaring society within one solar system. Players establish industry, connect settlements,
negotiate dependencies, and commit fleets across distances that make every decision take time.

This document describes the intended game: its experience, governing principles, and open design
questions. Examples illustrate that intent; exact quantities, timings, and balance rules remain to
be established through play.

**The opening promise: you can afford your next expansion, but you cannot yet afford to lose it.**

---

## 1. The experience

You open the app after work. A distant observation has reached your settlement: a rival has
launched what appears to be an attack toward your main shipyard. The current estimate gives you
two weeks of simulated time before an encounter. You have time to act, but every response consumes
something you were counting on elsewhere.

Moving equipment would occupy the transports supplying your newest outpost. Expanding another
yard would delay the ships already promised to an ally. Diverting a fleet would leave a shipment
unprotected. You do not know whether the rival has committed everything, whether the apparent
target is correct, or whether the offer of assistance in your inbox is sincere.

You make a choice, give instructions, and leave. When you return, some consequences have arrived
and others are still approaching.

The tension comes from understanding a situation, committing scarce capacity, and living with
the result. Players should be able to anticipate a crisis without being able to undo its cost.
Long preparation gives losses meaning: a shipyard matters because of the people, journeys, and
opportunities invested in it.

The target audience enjoys planning, reading other people, and following a shared story over
several days or weeks. The game should fit into ordinary life, with a mobile experience built
around brief visits and a digest of what changed. The target match brings together six to twelve
societies, with enough room for trade, rivalry, and shifting coalitions.

## 2. Starting small

The player controls a society. Its settlements, people, industry, and fleets are parts of the same
responsibility. In the first playable version the society starts in one orbital settlement with
modest industry, limited reserves, and one freighter available for expansion. Home can provide
its inhabitants' essentials. Establishing an outpost creates the first regular demand on that
freighter.

Later expansion can depend on trade for materials or capabilities the society lacks. The opening should make
those dependencies understandable without demanding that a beginner solve an entire industrial supply chain.

Early choices compete for capacity the player can recognize. A transport sent to establish an
outpost cannot simultaneously supply another settlement. A vessel under construction occupies
facilities and materials that could have improved local industry. Reserves provide security at
the cost of an expansion that could have started sooner.

The first successful expansion creates the first vulnerability. A useful operation away from
home needs transport, maintenance, and supplies. It earns its place in the society by providing
something worth sustaining. Discovering a deposit creates an opportunity; extracting and
delivering its output makes that opportunity useful.

Players should learn through a small number of consequential commitments. With only a few
vessels, they can follow individual journeys and remember why each was ordered. As the society
grows, recurring work becomes something to delegate, and attention shifts toward priorities and
the health of the whole network.

## 3. Growth and the core loop

The core loop is **observe → establish → connect → commit → reassess**. It operates across three
overlapping stages.

| Stage | What the player is trying to do | What makes it difficult |
|---|---|---|
| Establish | Secure essential supplies, useful industry, and reserves | Every investment competes for scarce capacity |
| Connect | Develop outposts, trade, and specialized settlements | Growth creates dependencies across distance |
| Contest | Protect access, influence neighbours, and sustain competing commitments | Forces and supplies take time to reach where they are needed |

Military pressure grows from the same economy that supports civilian growth. An early armed
vessel can represent a substantial share of everything the society can build. Its construction
should have an opportunity cost the player remembers; its replacement should be a decision with
a horizon.

Growth should keep producing choices. Greater capacity supports more ambitious commitments,
while a larger network exposes more connections to disruption. A successful society gains both
options and responsibilities. Diplomacy, geography, and the cost of projecting power must leave
smaller societies useful roles and ways to influence a stronger neighbour.

## 4. Physics gives the game its shape

The setting is one solar system, governed by physical constraints. Travel and communication obey
finite speeds. Vessels have inertia, limited propulsion, and finite resources. Settlements and
industrial sites occupy locations whose orbits affect access over time. Faster-than-light travel,
instantaneous material delivery, and instantaneous remote control have no place in this design.

Technology can be more advanced than today's, but its assumptions must be explicit and consistent.
The propulsion model is a major open decision: it determines how expensive journeys are, how
often routes are useful, and how much freedom a ship retains after departure.

### Journeys are commitments

A journey depends on where its destination will be when the vessel arrives. Available departure
times, travel duration, cargo, and maneuver reserves shape the practical choices. Reversing an
order cannot instantly reverse a vessel's motion or recover resources already spent. On the first
playable freight route, the destination becomes final at departure. The wait for a window gives
the player time to reconsider before the freighter leaves.

Useful trajectories, fuel sources, repair facilities, and transport infrastructure give the map
its geography. Routes can be represented simply, but their usefulness must arise from physical
conditions and infrastructure. Players need to see how access changes over time, including the
future opportunities they are planning around.

### Information has a journey too

An observation describes an event at an earlier time. A report should distinguish when something
was observed from when the report arrived, and distinguish an observation from a prediction. A
known trajectory can support an estimated current position without providing a fresh observation.

Light crosses distances within a solar system in minutes to hours. The much longer delays of a
campaign come primarily from travel, construction, and supply. The game must preserve that
distinction when compressing time.

Detection depends on emissions, geometry, distance, and sensors. A powerful engine burn may be
conspicuous without revealing a vessel's cargo, reserves, intentions, or exact combat capability.
Knowing an object exists is different from knowing what it can do.

### Useful realism

Players choose destinations, missions, cargo allocations, and acceptable risks through readable
plans. The game explains the physical consequences of those choices. The detailed mathematics
can stay behind that explanation.

The standard for including a physical detail is whether it creates a meaningful decision and
whether the player can understand its consequences. Simplification should preserve the tradeoffs
that give the game its character: distance, limited reserves, delayed knowledge, and costly
changes of plan.

## 5. Time, attention, and delegation

The pace is deliberately slow because commitments take time to unfold. Travel, production, and
construction give players time to anticipate events and consider responses.

Simulated time and real time are separate design choices. A journey lasting weeks in the setting
can occupy a shorter interval for players. Any compression must preserve the relative timing of
movement, communication, and production. Exact match length, clock scale, and order cadence are
open questions. The first delivery should arrive on a later visit the same day. The player's wait
starts when they issue the order and includes the time spent waiting for a departure window.

The recommended direction is a slowly advancing shared universe in which players issue orders
asynchronously. Journeys, production, and local operations continue while a player is away.
Instructions take effect when they reach the relevant operation and their conditions allow it.
This gives each commitment its own timing instead of requiring every society to act at a common
deadline.

Discrete updates can make progress readable without becoming mandatory order deadlines. A digest
can collect routine exceptions for the next visit. An alert between visits is reserved for a
dated report of a time-sensitive threat to people or a settlement's essentials. A returning
player can review their society's delivered reports from the whole match.

Shared order windows remain an alternative if they materially improve fairness or reduce the
pressure to keep checking. Their cost is an extra wait unrelated to a journey, construction, or
communication. The choice should be tested against the intended pace and the ability to leave
a society running safely between visits.

The game must let a player make a useful decision in an ordinary visit, understand what they have
left in motion, and leave with a plan. Long periods in which nothing can be influenced are a
design problem, even when the underlying journey is plausible. Planning, negotiation, and local
development should continue while distant commitments unfold.

Fast local events are handled by crews and autonomous systems under standing instructions. A
player can set mission priorities, conditions for withdrawal, and the risks a vessel may accept.
New remote instructions take time to arrive and may reach an operation after its circumstances
have changed. The player needs to know which instructions are active and which are still in
transit.

Routine supply and production need delegation as the society grows. A recurring operation should
report changes to its assumptions. If a freighter cannot fill an authorized shipment, its crew
waits safely and reports the shortage. Changing that shipment requires the player's approval.
Growth should increase strategic responsibility without multiplying routine taps.

Sleep and work must be compatible with competent play. The game cannot depend on a human being
online for the final seconds of an encounter. Warning, standing instructions, and clearly
communicated commitments must support useful play across time zones. A player should be able
to leave a provisioned society running under standing orders for a weekend of 48 real hours.
A player returning after a shortage should be able to see what stopped, when, and why.

## 6. Settlements, industry, and supply

A settlement is a place people inhabit and depend on. Industry turns available inputs and
capacity into useful output over time. Transport makes that output available somewhere else.
Local stocks and deliveries therefore matter alongside total productive capacity.

The economy should expose a small set of understandable constraints. A shortage of materials,
propellant, transport, or manufacturing capacity can create different problems; the exact resource
categories and their level of abstraction remain open. The player must be able to answer what
an operation needs, where it comes from, when it arrives, and what happens if it does not.

Construction commits materials and productive capacity before it provides a return. Expansion,
maintenance, reserves, research, and military production compete for the same society's means.
A prosperous economy should retain useful decisions beyond completing a checklist of upgrades.

Specialization makes cooperation valuable. A neighbour may be able to supply a capability more
efficiently than the player can develop it locally. Trade increases what both societies can do,
while creating dependencies that affect their future choices. Physical goods still need transport
and delivery; signing an agreement cannot make a distant shipment immediately available.

Technological development should open meaningful changes in capability or efficiency. Its benefits
must reach the places and equipment that use them. The research structure and the process for
upgrading existing assets remain open.

## 7. Fleets and conflict

Fleets protect journeys, support expansion, threaten infrastructure, and make commitments credible.
Their practical value depends on location, readiness, endurance, equipment, and support. Counting
hulls alone cannot fully describe what a force can accomplish.

Warfare centers on sustaining a society while placing pressure on an opponent's ability to sustain
theirs. A refinery, shipyard, transport operation, or repair facility can matter because of the
activities that depend on it. Keeping a useful facility intact can be more valuable than
destroying it. Blockade, escort, denial of access, and negotiated withdrawal should provide
objectives alongside destruction.

An encounter can involve long preparation and a brief decisive exchange. The player chooses
objectives, positioning, support, and standing instructions in advance. Local systems execute
those instructions as events unfold. An engagement should be explainable through the conditions
that produced it, even when the player could not know all of them beforehand. Predictions must
state their assumptions and uncertainty.

### The approaching threat

Detecting a launch does not establish its target or guarantee that it will succeed. A maneuvering
ship may retain options that a settlement or a vessel with depleted reserves lacks. Whether an
attack can be detected, avoided, or defended against depends on the physical situation and the
technology involved.

The example of an attack visible weeks before its arrival expresses the desired anticipation;
its duration is illustrative. A player should be able to see a crisis developing while every
response carries a cost elsewhere. Defending a yard might consume reserves, occupy production,
delay an evacuation, or require abandoning another commitment.

An unavoidable loss can still leave meaningful choices about evacuation, negotiation, salvage,
and rebuilding. A doomed asset should not force its player to spend the remaining warning period
watching without influence over their society.

### Control and occupation

Military access, control of a facility, and the cooperation of its population are different
conditions. Defeating a defending fleet does not automatically transfer an entire planet's
industry and inhabitants into productive service.

Taking and holding a settlement requires a credible means of establishing control and sustaining
it. The level of detail for occupation and surrender is open, but the costs and consequences must
be visible before the player commits to them.

## 8. Diplomacy and trust

Distance and specialization make relationships materially useful. Players negotiate deliveries,
access, shared observations, escorts, and restraint. Every agreement should identify what each
side promises, when it matters, and how the other party will learn whether it was fulfilled.

Diplomacy uses structured proposals and signals that can be read and answered in a short mobile
visit. Free-text chat is outside the core design. The proposal vocabulary must be expressive
enough for cooperation and warnings to be practical among strangers.

Trust develops through observable commitments: a shipment dispatched, an escort positioned, an
observation shared, or a promise broken. Information exchange follows the same limits as other
communication, and a shared report retains its age and source.

An agreement's enforcement must be explicit. A promise and a guaranteed transaction are different
things. Players must understand what a partner can still refuse and what has already become
physically committed. Reputation and the reactions of other societies give betrayal consequences.

## 9. What the player reads and orders

The proposed portrait-first military C2 presentation is specified in [visual design](visual-design.md), [UI design system](ui-design-system.md) and [mobile UX](mobile-ux.md). These describe the future experience, not a change to the current Windows implementation or the simulation rules.

The primary surface is an operations digest: what changed, what it means, and which decisions
deserve attention. Threats, shortages, failed assumptions, and approaching commitments take
priority. Routine activity is summarized so a growing society remains readable.

The digest connects to a map and a timeline. The map shows settlements, useful routes, observed
objects, and the dependencies between them. The timeline shows planned departures, expected
arrivals, construction, deliveries, and known threats. Together they let players inspect both
where something matters and when it matters.

Observed facts, older reports, and inferred positions must be visually distinguishable. A contact
should expose its observation time, the source of the report, and the assumptions behind its
prediction. A rival's unobserved decision remains unknown; an estimate must never masquerade as
a fresh sighting.

Every proposed order should explain its purpose, resource commitments, expected timing, and
remaining opportunities to change it. The player needs a clear distinction between a draft,
an instruction awaiting delivery, and an action already under way. Cancellation must explain
what can still be recovered and what is already spent.

A returning player should quickly understand the state of their society and the instructions
already governing it. A quiet visit can be complete after reading and confirming a sound plan.
The game should give players useful decisions when circumstances warrant them.

## 10. Loss, recovery, and a defined ending

Losses should change a society's options without making every setback an immediate end. Reserves,
distributed industry, allies, and evacuation capacity provide forms of resilience that a player
can deliberately invest in.

Losing the original settlement need not end the society if people and useful capabilities survive
elsewhere. Recovery must follow from those surviving means: transport, supplies, access, and a
place to rebuild. A second act should emerge from preparations and relationships the player made
before the disaster. Its detailed rules remain open.

Matches have a defined horizon so players can make a bounded commitment. Placement should make
continued play worthwhile for societies that will not finish first. The exact scoring model,
early ending conditions, and treatment of surrender require design work suited to this setting.
Measures of success should reward a viable society and useful influence, rather than make
destruction the only profitable objective.

Players must understand the relationship between the announced ending and commitments still in
transit. A long journey begun near the end cannot be judged fairly without knowing how it affects
the result. Any standings must explain what they measure and which information is public;
they must not silently disclose capabilities that the observation rules otherwise conceal.

## 11. Where realism must remain enjoyable

The defining constraints are distance, limited capacity, delayed knowledge, and commitments that
are expensive to reverse. Their value is the decisions they create.

| Design risk | What the experience needs |
|---|---|
| Long journeys leave the player with nothing to do | Local development, planning, and diplomacy remain useful while commitments unfold |
| A threat makes defeat certain long before impact | Meaningful evacuation, negotiation, or recovery choices remain at the society level |
| Physical detail overwhelms the player | Readable plans explain costs and consequences without requiring manual calculations |
| Growth produces repetitive work | Standing instructions and recurring operations handle routine activity |
| Constant attention becomes an advantage players cannot resist | Important situations can be handled through advance decisions and delegation |
| A productive early lead becomes permanent | Distance, supply commitments, specialization, and diplomacy leave rivals practical ways to respond |
| Uncertainty makes outcomes feel arbitrary | Reports and explanations separate known facts, assumptions, and information learned afterward |

Playtests should establish whether players understand why a journey is costly, whether early
expansion feels consequential, and whether anticipation produces interest between visits. They
must also reveal whether smaller societies retain useful choices, strangers find reasons to
cooperate, and people can leave routine operations running for a weekend without feeling compelled to monitor them.

An accelerated session can reveal confusing choices and broken incentives. The intended pace
needs its own test, because only time between visits can establish whether waiting creates
anticipation, boredom, or an obligation to keep checking.

## 12. Open design questions

The direction is settled: a society starts small within one solar system, and physical constraints
give its growth and conflicts their pace. The following choices still need concrete rules:

- **Starting conditions and setting.** Which orbit contains the first settlement, what it can produce
  beyond essentials, and why the player societies are independent actors.
- **Technology and travel.** Propulsion assumptions, practical journey lengths, maneuver limits,
  and how orbital opportunities are presented.
- **Economy.** The resource categories, minimum viable industrial base, transport requirements,
  maintenance, and degree of settlement detail.
- **Time and attention.** Simulated time per real day, order cadence, command delays, expected session
  length, signs that essentials are at risk, and treatment of extended outages in competitive seasons.
- **Observation and prediction.** Detection limits, identification, shared information, and how
  confidence and the age of a report affect its presentation.
- **Delegation.** Which standing instructions a player can express, which recurring operations
  can run independently, and when they ask for intervention.
- **Conflict.** Fleet capabilities, defensive options, engagement resolution, blockade,
  occupation, and the costs of committing force.
- **Diplomacy.** The initial proposal vocabulary, trade enforcement, and how reputation becomes
  useful without free-text negotiation.
- **Recovery and endings.** Conditions for a society to survive displacement, surrender rules,
  match duration, scoring, and treatment of actions still in transit at the end.

These choices should be judged together. A propulsion model that makes supply irrelevant, an
order cadence that makes delegation unnecessary, or a match length that ends before commitments
can matter would each undermine the experience this blueprint is meant to create.
