# Front gate tablet dashboard (Hearth)

- **Date:** 2026-12-21
- **Source:** claude.ai/Cowork (via Notion Memory entry; no Drive transcript)

## What was asked
A tablet dashboard for the front gate in Tom's Hearth design system: doorbell camera takeover on ring, tap for live view, and Open, Hold open and Close buttons.

## What was built
- A first interactive prototype ([Hearth Front Gate](https://claude.ai/artifact/3qx9KNanJCcBoT2aPQAZWd)). Tom's verdict: "ok, but not great"; he disliked both illustrations.
- Tom then supplied his own approved design (blue-grey arched gates, bronze lights, day/night, landscape/portrait), which replaces the prototype.
- Claude built that as a Home Assistant card plus install guide, tested only in a simulated Home Assistant 2026.12.3. No real device was operated.
- Package `front-gate-dashboard.zip` (8.3 MB, includes `INSTALL.md`), saved by Tom to the Home-OS folder in iCloud. A shortened install guide is in the Notion Memory entry.

## Behaviour to remember
- Starts in test mode: taps send nothing until "Send real commands" is switched on.
- An unanswered ring closes after 90 seconds, live view after 5 minutes. Hold the clock for 1.5 seconds to show Home Assistant's menus. Dashboard address: `/front-gate/gate`.

## Findings
- Remootio 3 is installed at the gate with its position sensor (confirmed by Tom), but is not yet in Home Assistant; its API still needs enabling.
- The doorbell is a Ring Battery Doorbell 2K Plus. Its motion sensors, and the other Ring motion sensors, are unavailable in Home Assistant. Support arrived in ring-doorbell 0.11.2; Home Assistant 2026.12.3 uses 0.11.1. No live camera or doorbell press is visible either.
- Gate Light 1 and 2 are online.
- Remootio alone supports timed holds from closed only; ending a hold early, or holding when already open, needs an extra relay.
- The gate also has a Videx system controlled by text message (exact model not confirmed). Tom raised it as an option for hold open.

## Suggested by Claude, not decided
- Add a small local dry-contact relay for hold open, keep Videx as backup, and leave the gate board's auto-close on (replaces an earlier suggestion to turn it off). Needs Wentworth Gates to confirm the wiring.
- Android tablet with Fully Kiosk; wired PoE doorbell later.

## Outcome
Not installed. Claude's connection cannot write files or dashboards to Home Assistant, and Tom paused the install on 2026-12-21.

## Open threads (to resume)
- Install the card in test mode; connect Remootio; get the Ring doorbell working in Home Assistant.
- Choose the tablet; decide on the hold relay.
- Confirm photocells with Wentworth Gates, then a supervised first test with everyone clear of the gate before switching on real commands.
