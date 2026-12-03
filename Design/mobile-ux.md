# Mobile UX

Future design target; [blueprint](blueprint.md) governs mechanics. [Visual direction](visual-design.md) and [tokens](ui-design-system.md) govern presentation.

## Navigation
```mermaid
flowchart TD
  C[Command] --> D[Operations digest]
  C --> M[Map object detail]
  D --> I[Intelligence assessment]
  I --> A[Course of action]
  A --> O[Order review]
  O --> T[Order status and timeline]
  C --- F[Fleets]
  C --- S[Industry]
  C --- P[Diplomacy]
  C --- N[Intelligence]
  F --> T
  S --> T
  P --> T
```
Five persistent tabs: Command, Fleets, Industry, Diplomacy, Intelligence. Preserve scroll and map selection when switching. Detail screens use back navigation; bottom sheets dismiss without changing orders.

| Screen | Hierarchy | Primary action |
|---|---|---|
| Command | Clock/status → map → priority issue | Assess issue or select asset |
| Fleets | Exceptions → missions → readiness and reserves | Inspect mission |
| Industry | Shortages → settlements → production and local stocks | Review settlement |
| Diplomacy | Pending proposals → commitments → history | Review proposal |
| Intelligence | Priority reports → age/source → confidence and assumptions | Assess contact |
| Course of action | Objective → alternatives → costs and timing | Review selected draft |
| Timeline | Upcoming events → time windows → dependencies | Inspect commitment |

## Returning visit
Show changes since last visit, group routine activity and rank exceptions by consequence. Map highlights selected issue; full digest remains one tap away. The player can page back to delivered reports from the whole match. Between visits, alert only for a received report of a time-sensitive threat to people or a settlement's essentials. A routine blocked shipment stays in the digest. Quiet state shows plan healthy and next event.

## Decision flow
Assess observed facts separately from predictions; compare divert escort, reinforce yard, prepare evacuation or retain current plan (illustrative). Each option exposes objective, materials, propellant, transport and production commitments, communication delay, execution window, risk assumptions and displaced commitments. Draft locally; review before transmitting. Show authoritative receipt and execution separately; a sent order is not an executed order. Cancellation is a new request where appropriate and explains recoverable and spent capacity. Standing instructions govern local actions while absent.

## Screen references
- [Command](Mockups/command.svg)
- [Fleet mission](Mockups/fleet-mission.svg)
- [Intelligence](Mockups/intelligence.svg)
- [Course of action](Mockups/course-of-action.svg)
- [Settlement](Mockups/settlement.svg)
- [Diplomacy](Mockups/diplomacy.svg)
- [Timeline](Mockups/timeline.svg)

Static wireframes, not running-client captures. Values and names are examples only. Clock scale, propulsion, resource taxonomy, scoring and mobile deployment architecture remain open. Test on narrow and large phones, with large text and intermittent connectivity; measure time to understand a threat and complete an order without misunderstanding its status.
