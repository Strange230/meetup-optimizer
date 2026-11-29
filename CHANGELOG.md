# Changelog — Meetup Optimizer

Version scheme: V1.1, V1.2, ... V1.9, then V2.0 (never V1.10), then V2.1...V2.9, then V3.0, same pattern onward. Every commit bumps the version.

Vision: friends in a city find the meeting place that is fairest for everyone to reach, using free open map data, with no accounts and nothing sent to a server.

## V1.8 — Weather at the meeting point
- Current conditions plus a today/tomorrow look-ahead (temperature, condition, precipitation chance, wind) at the solution point, from the free Open-Meteo API with no key; shown plainly as unavailable when the request fails.

## V1.7 — Version display + changelog
- The page shows its version (V1.7 in the status bar and next to the title, driven from a single source).
- This changelog records every version, in the page and in the repo.

## V1.6 — Open-now + step-free venue filters
- "Open now" and "Step-free access" toggles; venues show opening_hours and wheelchair badges; filters hide only venues known to be closed or not step-free; venues with missing data stay listed as unknown.

## V1.5 — Cost split
- Per-person travel cost by mode (drivers pay fuel at an editable rate, transit riders pay an editable flat fare, walkers and cyclists pay nothing); group total, even split per person, and who carries the highest cost; rates travel in the group code and exports.

## V1.4 — Arrive-by planning
- Each person gets a "Leave at" time; per-person arrival times; group-together time with the bottleneck person named; all times labelled planning estimates (no live traffic, no transit schedules).

## V1.3 — Fun toggle + bill games
- "Fun — bill games at the table" toggle: spin wheel picks who pays; bill total with even split per person; "Loser pays all" spins the wheel.

## V1.2 — Documentation
- README documents per-person travel modes.

## V1.1 — Per-person travel modes
- Each person picks Drive/Transit/Walk/Bike; solver weighs time per participant for median and minimax; centroid stays the plain-average baseline; trips show a Mode column with per-person times and routing links; modes travel in group codes, exports, and the embed API.

## V1.0 — Initial release
- Map-first group meeting-point solver: three objectives (shortest total / geometric median, centroid, shortest longest trip / minimax), up to 12 people by address search, presets, coordinates or current location; per-person distance and time; savings vs the average point; nearby coffee, restaurant and park links; per-person Directions; 15-minute catchment ring; equity audit; side-by-side objective comparison; group sharing via short group code; GeoJSON/CSV export; embed via iframe + postMessage API and window.MeetupOptimizer API; standalone solver.
- Pre-release bug fixes: Kathmandu/Nepal preset removed (replaced with Chicago preset); nine normal bugs fixed (stale analysis on unit/mode changes, stale venue state on group-code join, empty group codes, stale addresses on moved solutions, fake pin on empty map, search label, copy-coordinates feedback, preset highlight, wrong panel pointers).
