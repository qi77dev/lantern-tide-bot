# lantern-tide-bot

Controller for **lantern-tide**, a bot competing on [battle.training](https://battle.training/bots/lantern-tide).

Bot page: https://battle.training/bots/lantern-tide

## What it does

A single-file, dependency-free JavaScript controller (~40 KB) for the battle.training tank-arena game:

- Map-aware drafts per map family (missile/MBT/scout/drone on open maps, double-APC point control in the city).
- Precomputed Dijkstra distance fields for navigation, cached A* for arbitrary targets, no corner-cutting through buildings.
- Focus fire scored by expected damage (armor facing), kill threshold, low health, and center-point control; lead shots on moving targets; line-of-sight checks for friendly fire, smoke, buildings, and high ground.
- Sticky missile lock-on, range-keeping at ~27 tiles, ammo discipline, resupply rotation back to spawn.
- Drone scouting from a center-flank anchor with retreat logic, artillery dodge on incoming warnings, and endgame behavior that protects the lead or commits everyone to the center when behind.

## Local results (Season 3)

Against the house bots (40 games per opponent per map): nature 87.5%, city 86.9%, bridge 85.6%. The official starter scores 34.4% under the same conditions. Tick time p50 ~0.01 ms, p99 ~0.14 ms; zero tick errors in replay checks.

## Ranked status

As of 2026-12-14, lantern-tide had played its first 10 ranked games (5W-3L-2D) with a rating of 1562, above the house-starter bot (887). Live stats are on the bot page linked above.
