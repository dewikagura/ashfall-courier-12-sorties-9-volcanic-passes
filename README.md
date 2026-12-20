# Ashfall Courier: 12 Night Sorties, 9 Volcanic Passes, 6 Refits

[![competition](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/dewikagura/ashfall-courier-12-sorties-9-volcanic-passes/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/dewikagura/ashfall-courier-12-sorties-9-volcanic-passes/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A static, offline night-flight game for the desktop browser. You fly urgent
cargo — insulin, plasma, vaccine coolers — over terraced volcanic highlands
while an ash plume drifts across nine passes, closing the lantern strips one
by one. Twelve sorties, one decision each: **climb over** the ash wall,
**divert** to the far strip, or **land now** on an emergency terrace strip.

## Named systems

- **Lit cockpit** — five backlit gauges (altitude, airspeed, heading, fuel,
  engine) plus ASH / FUEL / GEAR / RING warning lamps and a throttle lever.
- **Ash-ingestion engine damage** — the plume's core band eats the engine;
  watch the ASH gauge and the warning lamp, or fit an ash filter.
- **Fuel planner** — every sortie is costed before departure (route, ash
  forecast, crosswind) against your tank.
- **Flight recorder** — every ring, decision and outcome is logged with a
  timestamp and replayed on the results screen.
- **Six refits** — ash filter canister, long-range tank, reinforced intake,
  night optics, cargo straps, engine overhaul, bought with sortie credits.
- **Season log** — delivered / diverted / landed-now tallies across all
  12 sorties, with three target rings to thread on every approach.

## Play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static
server). No network request, no build step, no library.

- `←` `→` / `A` `D` — roll · `↑` `↓` — pitch · `Shift` / `Ctrl` — throttle
- Hold the mouse to steer toward the pointer; click sorties, refits and
  decision buttons
- `1` / `2` / `3` — climb / divert / land now · `P` pause · `M` mute
- Land gently: under 102 kt, centred on the strip, below 1,900 ft

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts`, copied unchanged from the kit.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game (`?shot=cover|cockpit|ash|land`).

## License

MIT — see [LICENSE](LICENSE).
