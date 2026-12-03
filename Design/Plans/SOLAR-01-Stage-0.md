# SOLAR-01 Stage 0 — Baseline and first playable contracts

**Review date:** 2026-12-03. **Status:** Baseline verified. The owner confirmed the first playable gameplay choices. Six engineering records remain Proposed. Stage 1 is the headless journey. The first playable milestone is Stage 5, where a player can leave a society running and return to see whether its outpost was supplied.

## Preserved baseline

The named **graph prototype baseline** is commit `d0b3611330ed535a04271248068bdefbeef8904f`, tree `bf6c1ed9030a2cb6d5633df64a955c9f77d9e693`. To reproduce it, check out that commit in a separate worktree and build `Lockstep.slnx` on the supported Windows toolchain. This name always refers to that commit, including after the branch advances. [Baseline commit](https://github.com/Zwaliebaba/Lockstep/commit/d0b3611330ed535a04271248068bdefbeef8904f)

| Verification | Recorded result and evidence |
|---|---|
| Windows Debug x64 | The build, project registry and build-shape checks, VSTest step and whole-tree clang-tidy all passed on the exact baseline tree. The workflow invoked NeuronCoreTests, NeuronClientTests, NeuronServerTests, GameLogicTests and LockstepTests. [Debug job](https://github.com/Zwaliebaba/Lockstep/actions/runs/47043020900/job/144035862879) |
| Release x64 determinism | The GameLogicTests build and determinism gate passed on that tree. The graph scenario asserts 84 resolved ticks and final hash `0x1CA0F0C8780BFA98`. Keep that regression test while the graph path is runnable. [Release job](https://github.com/Zwaliebaba/Lockstep/actions/runs/47043020900/job/144035862642) · [Scripted test](../../Tests/GameLogicTests/ScriptedMatchTests.cpp) |
| Formatting | Whole-tree clang-format passed. [Main check](https://github.com/Zwaliebaba/Lockstep/actions/runs/47045030287/job/144042562669) |
| Release x64 executable | The main push built Lockstep, checked for the executable and completed the Release executable job successfully. [Main build](https://github.com/Zwaliebaba/Lockstep/actions/runs/47045030287/job/144042562574) |

Evidence comes from GitHub Actions and source inspection. For the pre-merge jobs, the [tested head](https://github.com/Zwaliebaba/Lockstep/commit/8dfe6de33d622358ac62a4b04d87aee7637876a8) and the baseline commit resolve to the same Git tree. The calculations below were run separately in Python on 2026-12-03. Interactive launch, mobile use and long-horizon simulation performance have no measurements in this review.

The baseline still uses authored lane costs, a replaceable pending turn per seat and a v2 store of resolved turns. These give Stage 1 a clean boundary. Add the new headless domain and tests in GameLogic, keep the old scripted result green, and defer network, store and client changes until their stages. [Galaxy](../../GameLogic/Galaxy.h) · [Pending turns](../../GameLogic/MatchSimulation.cpp) · [Match store](../../NeuronServer/MatchStore.h)

## Decisions by dependency

| First needed | Proposed decision | Engineering basis |
|---|---|---|
| Stage 1 | [117 — Civilian journeys](../ADR/ADR-117-plan-civilian-transfers-between-moving-orbits.md) | Known solutions give independent tests of position, velocity, timing and reserve use. |
| Stages 1 and 3 | [118 — World time](../ADR/ADR-118-advance-world-time-independently-of-logins.md) | An explicit monotonic horizon makes replay and catch-up testable regardless of login or publication times. |
| Stage 2 | [119 — Starter society](../ADR/ADR-119-start-with-one-workshop-and-a-supply-route.md) | A two-stock fixture exposes double spending, freight scarcity and a visible consequence of a missed delivery. Its balance is provisional. |
| Stages 2 and 3 | [120 — Commands and reservations](../ADR/ADR-120-admit-and-reserve-individual-commands.md) | Local validation and idempotent requests protect stock and respect light delay. |
| Stage 4 | [121 — Reports and local authority](../ADR/ADR-121-deliver-dated-reports-to-local-controllers.md) | Report arrival and local knowledge give the server a testable visibility boundary. |
| Stage 3 | [122 — Compatibility and durability](../ADR/ADR-122-acknowledge-durable-inputs-before-execution.md) | A dedicated server can recover acknowledged commands before execution and reject incompatible matches intact. |

### Owner decisions for the first playable version

Confirmed by the game owner on 2026-12-03. These choices define the experience against which the proposed contracts will be tested.

| Player situation | Decision |
|---|---|
| Starting a society | One orbital settlement covers essentials locally. One freight-capable ship is available for expansion. |
| Ordering the first delivery | Aim for arrival on a later visit the same day. Count the wait for the departure window as part of the player's wait. |
| Giving a freighter a destination | The itinerary can be revised before departure. Once the ship departs, the destination is committed. |
| Leaving for a weekend | Routine supply and production under standing orders should operate for 48 real hours without human intervention. |
| Finding a shipment short | Wait safely and report. Ask before changing the shipment. |
| Alerting the player | Interrupt only for a reported, time-sensitive threat to people or a settlement's essentials. Routine exceptions belong in the digest. |
| Returning to the game | Make the seat's dated reports available for the whole match, including after reconnect and server restart. |
| Resuming after a server-wide outage | Catch up elapsed time in the civilian prototype. Revisit competitive-season rules later. |

ADR-116 and the six engineering contracts remain Proposed. Clock scale, recipe quantities and numeric tolerances retain their status as proposals or test inputs. The gameplay question affecting Stage 1 is resolved. Review the physical and time contracts before implementing the headless journey.

## Reference journeys

Both fixtures use synthetic gravitational parameters. Each pair of facilities follows prograde circular orbits about its own primary. At epoch the inner facility lies on +x with velocity toward +y. Place the outer facility ahead by the reference phase. The near fixture represents orbital freight near home. The far fixture checks solar-distance arithmetic and the difference between months of flight and minutes of signal delay.

| Input or independently computed value | Near freight | Solar-distance freight |
|---|---:|---:|
| Inner / outer orbital radius (km) | 10,000 / 15,000 | 100,000,000 / 150,000,000 |
| Gravitational parameter (km³/s²) | 400,000 | 100,000,000,000 |
| Outer phase at epoch (radians, rounded to nanoradians) | 0.751702150 | 0.751702150 |
| Continuous flight time (s) | 6,942.004591 | 13,884,009.181745 |
| Earliest representable arrival from epoch (ms) | 6,942,005 | 13,884,009,182 |
| Departure / arrival charges (mm/s, rounded up separately) | 603,648 / 545,176 | 3,018,240 / 2,725,879 |
| Coast midpoint x, y (km, rounded) | −4,936.358, +12,012.560 | −49,363,577.340, +120,125,598.668 |
| Position at ideal arrival (km) | −15,000, 0 | −150,000,000, 0 |
| Next outward window after epoch (s, continuous) | 21,802.206080 | 43,604,412.159110 |

**Reproducing the reference.** In consistent km and second units let `a = (r1 + r2)/2`, `n(r) = sqrt(mu/r³)`, and `T = pi * sqrt(a³/mu)`. The initial lead angle is `pi − n(r2)*T`. Treat the tabulated rounded phase as epoch alignment within its half-nanoradian input precision. The next alignment occurs after `2*pi / abs(n(r1) − n(r2))`. The two burns are the absolute differences between circular speed `sqrt(mu/r)` and transfer speed `sqrt(mu*(2/r − 1/a))` at each endpoint. Convert km/s to mm/s before rounding. These formulas supply expected values without depending on GameLogic.

As an independent trajectory check, start at `(r1, 0)` with velocity `(0, sqrt(mu*(2/r1 − 1/a)))`. Integrate `acceleration = −mu * position / |position|³` using classical fourth-order Runge–Kutta over 4,096 equal steps of `T/4096`. Step 2,048 gives the midpoint above. At step 4,096, distance from the analytic endpoint was below 0.001 m in the near case and below 0.02 m in the far case in the offline calculation. Those are reference cross-checks. The production implementation has its own error budget below.

The civilian scenario also has a feasible second delivery. Using the near transfer times and phase windows, a kit completed at hour 1 leaves at about hour 6.06 and arrives at 7.98. The empty hauler can return home at 13.56, spend one hour servicing, and deliver again at 20.10. These are calculated **simulation hours since epoch** assuming immediate loading, unloading and installation. Two legs cost 2,297,648 mm/s in total. The [starter fixture](../ADR/ADR-119-start-with-one-workshop-and-a-supply-route.md) can pay that cost and bridge the delivery interval with its initial supplies.

## Stage 1 acceptance criteria

Run these as headless GameLogic tests under Debug and Release. The fixture numbers and tolerances below are proposed engineering targets. The current executable has no implementation of these journeys.

| Case | Pass condition |
|---|---|
| Moving endpoint and coast | Depart at epoch in both cases. Evaluate the midpoint at the nearest representable millisecond. Position error is at most 50 m near and 2 km far there and at rendezvous. Compare ship and destination at the same time **before** attaching them. After the arrival burn, relative speed is at most 0.05 m/s. An endpoint position evaluated only at departure fails this case. |
| Causality | Before the tabulated arrival millisecond the ship is still in transit. At that instant it is arrived and has consumed both burns exactly once. Advancing to the same instant again changes nothing. Reports or UI refreshes cannot advance the world. |
| Budget and failure | A near ship starting with 1,200,000 mm/s has 51,176 mm/s free after both burns are committed and retains that much after arrival. A budget of 1,148,823 mm/s is one unit short and must fail without any debit. Reject an overloaded manifest and an out-of-domain frame or horizon without changing the prior state. |
| Missed window and return | Ask for departure a second after the epoch window. Quote the next outward window, within one second of the independently calculated time, and re-evaluate the moving target at the quoted arrival. On an inward journey verify the reversed burn magnitudes, return phase and co-moving arrival. Before departure, cancel the journey and verify the allocation is released. After departure, request another destination even with spare reserve. Verify the destination, arrival burn allocation and arrival time stay intact and the player receives a reason. |
| Ordering and replay | Force equal-time arrival, local reservation and observation. The reservation sees delivered stock and the subsequent observation sees the committed result. Stage 1 may use synthetic events for this check. Compare one advance, advances split across event boundaries, and a run with extra position queries. Canonical times, IDs, trajectories, free/committed reserve, pending queue and final hash agree byte for byte in both configurations. |
| Limits and drift | Check both endpoint radii, maximum epoch, overflow-prone input and an arrival beyond the horizon. Sample circular positions at epoch, one day, 365 days and 730 days against the analytic ephemeris using the same spatial tolerances. Supply the intermediate range/error analysis and a result for each reference case before enabling the new path. Exercise an exact-capacity load, a negative mass and a reserve above the fixture limit. |
| Existing game | Keep the named graph scenario passing. Stage 1 changes are confined to the headless domain, its project registration and verification. Record the new reference results alongside the baseline in the implementation PR. |

## Civilian playtest after Stage 1

- **Opening and pace (Stages 2 and 5).** Give the player the agreed starting settlement and one available route freighter. Record the real times of the order, window, departure, arrival and return visit. The player should find the first delivery completed on a later visit the same day. Count waiting at the origin when evaluating the clock scale.
- **Weekend away (Stages 2–5).** Leave a routine, adequately provisioned route running under standing orders for 48 real hours at the candidate live pace. Verify repeat deliveries and production on return. Run a second case with a shortage. The crew should hold safely, report the exception and await authorization before changing the load.
- **Digest and alerts (Stages 4 and 5).** A routine shortage appears in the digest. If delayed evidence shows the shortage has become a time-sensitive threat to essentials or people, the player receives an alert once the report reaches headquarters. Check both cases from the disconnected player's perspective.
- **Recovery (Stages 3–5).** Interrupt a dedicated server while a delivery is pending. On resume compare the caught-up outcome with uninterrupted play. Reconnect and page back to the earliest entitled report in the match, including previously read reports. Verify that pending reports appear only on delivery and each report appears once in its seat's history.

[Migration stages and exit gates](SOLAR-01-Migration.md)
