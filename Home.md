# ✈️ FlightWall

A live departure-board wall display of the aircraft directly overhead — built for a
Samsung Frame TV, usable in any browser, installable as a PWA on phones and tablets.

**Live app: https://kristinnthor.github.io/flightwall/**

<img width="2400" height="500" alt="image" src="https://github.com/user-attachments/assets/144a62a4-8758-4dd6-9a0c-81c65cb84425" />


## Quick start

1. Open the app and fill in your location, radius (km), and a label.
2. COPY LINK gives you a personal URL like
   `…/flightwall/#lat=64.14&lon=-21.94&r=50&label=HOME`
3. Open that URL on any device — the wall configures itself from the URL.
   Config lives only in the URL and the browser; there is no server.

On the board: the ⚙ gear (or **OK** on a TV remote) reopens settings; **RESET**
wipes the saved config for a fresh start.

## Setup guides

- **[TV Setup](TV-Setup)** — install FlightWall as a real app on a Samsung
  Frame TV (2022+), including the set-and-forget settings checklist.
- **Phones/tablets:** Add to Home Screen (Chrome: *Install app*, iOS Safari:
  *Share → Add to Home Screen*). The board is landscape-only — Android launches
  in landscape automatically; iOS renders rotated until you turn the device.

## What's on the board

Per aircraft: flight number · airline (or registered operator for charters and
cargo) · route · aircraft type · registration · altitude (ft, with climb/descent
arrows) · ground speed (kt) · distance (km) · compass bearing. A spotlight strip
shows a photo of the nearest aircraft. Routes are shown only when the aircraft's
live position plausibly lies on the route's corridor — a dash means "unknown",
never a guess.

## Data sources

[airplanes.live](https://airplanes.live) (live positions, non-commercial) ·
[adsbdb.com](https://www.adsbdb.com) (routes, airlines, operators) ·
[hexdb.io](https://hexdb.io) (fallback routes, airports, operators) ·
[planespotters.net](https://www.planespotters.net) (photos, credited & linked).

Not for operational/navigational use.
