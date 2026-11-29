# Meetup Optimizer

A map-first tool that finds the fairest place for a group to meet — built on free, open map data, with nothing sent to a server.

Open `index.html` in a browser and it just works. No build step, no backend, no account.

## What it does

Add up to 12 people by address, coordinates, or current location, and it solves for the best meeting point under three different definitions of "best":

- **Shortest total** — the geometric median: minimises the group's total travel.
- **Centroid** — the most equal point: the arithmetic centre of the group, so nobody is systematically the odd one out.
- **Shortest longest trip** — the minimax point: minimises the worst single person's trip.

Each person also picks their own travel mode — Drive, Transit, Walk, or Bike — and the solver weighs travel *time*, not just distance, so a driver and a walker in the same group are never counted the same. Times are planning estimates derived from distance and mode speed.

Venue results can be filtered by **Open now** and **Step-free access**, using each place's `opening_hours` and `wheelchair` tags from OpenStreetMap. Every venue shows honest badges — Open now / Closed now / Hours unknown, and Step-free / Step-free · limited / Not step-free / Access unknown. A filter hides only venues *known* to be closed or not step-free: places with missing or unparseable data always stay listed as unknown, on the list and on the map.

Weather at the meeting point comes from the free Open-Meteo API — no key needed. The Analysis panel shows current conditions plus a today/tomorrow look-ahead (temperature, condition, precipitation chance, wind) at the solution point, in the group's chosen units. If the request fails, the panel says so plainly instead of showing stale data.

## What Google Maps and Apple Maps don't do

- **A three-way fairness solver** — compare all three objectives side by side instead of getting one "centre" with no explanation.
- **Per-person travel modes** — mixed modes in one group, weighed by time: the meeting point moves toward the walker, not just the middle of the map.
- **An equity audit** — per-person distance and time, and how much each person saves versus meeting at the average point.
- **Venues ranked by group travel** — nearby coffee, restaurant, and park options ordered by what they cost the group as a whole, not by distance from one person.
- **Open-now and step-free venue filters** — filter the venue list by opening hours and wheelchair access from OpenStreetMap; places with no data stay listed as unknown instead of being silently dropped or falsely claimed.
- **Weather at the meeting point** — current conditions plus a today/tomorrow look-ahead at the solved point, from free Open-Meteo data with no key; shown as unavailable when the request fails instead of guessed.
- **A catchment ring** — the area every member can reach, so the group sees what is actually in range for everyone.
- **Group-code sharing** — share a short group code instead of a link; friends paste it in to join. Nothing is uploaded anywhere.
- **GeoJSON / CSV export** — take the solved points and per-person numbers into any other tool.

## Version history

The page shows its current version (V1.8). Every change bumps the version — V1.1, V1.2, ... V1.9, then V2.0 (never V1.10), then V2.1...V2.9, then V3.0, same pattern onward. The full history of what each version included and changed lives in [CHANGELOG.md](CHANGELOG.md).

## Use it inside another app

This is a reusable tool, not just a standalone page. The solver and the map UI are self-contained in `index.html` — embed it in an iframe or lift the solver logic into your own system. See the in-app Integrate panel for the embed example.

## Live demo

Serve this repo with GitHub Pages: Settings → Pages → deploy from the `main` branch, and the demo runs from `index.html`. Or just open `index.html` locally — everything is inlined and works offline except the map tiles and address search, which use public OpenStreetMap / Nominatim services.

## Data & privacy

- Map tiles and geocoding: OpenStreetMap and Nominatim (free, open data).
- Locations are shared only through the group code you copy yourself. Nothing is sent to any server by this tool.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, build on it.
