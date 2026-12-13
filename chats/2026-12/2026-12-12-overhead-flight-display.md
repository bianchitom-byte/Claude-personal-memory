# Overhead flight display (DIY Avioframe)

- **Date:** 2026-12-12
- **Source:** claude.ai/Cowork (via Notion Memory entry; no Drive transcript)

## What was asked
A DIY version of Avioframe (a display of the aircraft flying over the house) to run on an old tablet.

## What was built
- "Overhead": a single HTML page with three views: Overhead poster of the nearest flight, Radar scope, split-flap Board.
- Data: free ADS-B feeds (adsb.lol, with airplanes.live and adsb.fi as backups); adsbdb.com for routes, aircraft types and photos.
- v2 (same day): split-flap Overhead view, light/dark themes switching at sunset, swipe between views, and a "My flight" view (route map before flying, live tracking with auto-takeover in the air).
- Pictures: photos of the actual aircraft (planespotters.net) by default; generic type-matched illustrations as fallback; optional folder for Tom's own livery images. No branded livery art included.
- Fallback illustrations redrawn from real dimensions (10 type families); Tom said they "look rubbish". Norebbo all-white templates tested and look right on both themes; the display now auto-crops and cuts out Norebbo JPGs dropped into `html/liveries`.

## Decisions
- Host on the UGREEN NAS (BIA-NAS) as a Docker project: nginx on port 8095, also relaying the feeds to avoid CORS. Fallback: Home Assistant `/local/`. Claude-hosted artifacts can't call outside feeds, so it must run on the home network.
- Planned install path `/volume2/docker/overhead`, `.env` blank initially.
- My flight sources: calendar ICS proxied by the NAS (TripIt feed recommended over Google, which would expose the whole calendar on the LAN), optional FlightAware AeroAPI key (Personal tier, ~$0.50–0.75 per flight against the $5/month free allowance), free ADS-B for live position.

## Outcome
- Remote install not possible (NAS admin page wouldn't load from the Mac mini's built-in browser). Tom will install it himself.
- Files saved in Google Drive folder "Overhead flight display": `Overhead-v2.zip`, `INSTALL-ON-NAS.md` and three Norebbo test screenshots.

## Productising (exploratory, not decided)
- Market: Avioframe Mini $89 / Live $129; FlightWall $175; NearestPlane £139.99; FlightTrackerLED $400.
- Constraint: free ADS-B feeds, ADS-B Exchange and planespotters photos are non-commercial or need a licence; FR24 API allows commercial use; AeroAPI Standard bans commercial situational displays.
- Suggested: built-in ADS-B radio (Pi Zero 2 W + RTL-SDR + 7" panel + wooden frame, ~£70–85), optional "My flight" subscription, price ~£179–199, test demand with paid ads first.

## Open threads
- Install on the NAS; test the old tablet's browser (only demo mode tested so far).
- Kiosk setup (Fully Kiosk on Android or Guided Access on iPad); smart-plug charge cycle for the tablet battery.
- Decide on AeroAPI key and TripIt feed; optional RTL-SDR on the NAS; FR24 API Explorer ($9/month) not wired in.
- Decide what Norebbo images to buy (all-white $9 JPG / $14 PNG; liveries from $12); confirm free images are OK for home use.
- Productising: decide whether to pursue; check employer's outside-business policy first.
