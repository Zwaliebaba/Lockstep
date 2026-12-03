# Mobile C2 design system

Proposed tokens for the future mobile client; not replacements for the current prototype's DesignTokens.h.

| Token | Hex |
|---|---|
| Background | #080F15 |
| Surface | #14232D |
| Separator | #263640 |
| Primary text | #E2E8ED |
| Secondary text | #8FA2AF |
| Friendly | #8DC4CE |
| Warning | #E9B55B |
| Hostile | #D96959 |
| Unknown | #72838E |

Use IBM Plex Sans for prose and IBM Plex Mono for data, preserving the existing typographic identity. Proposed logical sizes: 12 metadata, 14 secondary, 16 body, 20 section title, 28 key metric. Allow system text scaling and wrapping. Use 4/8/12/16/24 spacing, 16 side margins, subtle 1-unit separators, 4–8 radius. Touch targets at least 44pt iOS / 48dp Android; use safe areas. Target WCAG AA contrast; dim strokes are decorative only, not essential labels.

## Tactical grammar
| Meaning | Shape / treatment |
|---|---|
| Friendly fleet | Cyan rectangle with heading chevron |
| Neutral fleet | Grey circle with neutral label |
| Hostile assessment | Red diamond with explicit assessment |
| Unknown contact | Grey hollow diamond with question mark |
| Settlement | Square with central dot |
| Shipyard | Square with dock bars |
| Mining | Hexagon with pick symbol |
| Industry | Square with factory silhouette |
| Transport | Rectangle with cargo bars |
| Supply route | Thin cyan line with direction arrows |
| Observation source | Circle with sensor arcs |
| Observed position | Solid marker and observation timestamp |
| Last known position | Solid marker with age label |
| Estimated current | Hollow marker with estimate epoch |
| Future position | Hollow marker with future timestamp |
| Committed trajectory | Solid line for own known plan |
| Uncertain trajectory | Dashed line and translucent uncertainty region |
| Potential intercept | Crosshair with estimated time window |

Affiliation and epistemic status are separate dimensions: fill, shape, line and text supplement colour. Never use red alone to imply confirmed hostility. A planned route is not proof of actual position.

## Components
Header: society, simulated clock, status and notifications. Resource strip: local/aggregate scope explicit, tap for breakdown. Priority card: severity, subject, consequence, confidence and one primary action. Bottom sheet: collapsed summary, expanded details, dismiss without losing map context. Order card: draft / transmitting / received / executing / completed / failed, with timestamps and recoverable versus spent resources. Timeline: labelled simulated time, uncertainty windows, no invented precision. Navigation: five equal destinations, selected icon and label. Buttons: one primary action per view, disabled reason visible, confirmation for irreversible commitments.

Loading, offline and stale states preserve last-known data with age and disable submission until authoritative confirmation. No optimistic execution. Screen reader labels include affiliation, confidence and time. Validate contrast, touch bounds, text scaling and map label collisions on actual devices.
