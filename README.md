[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/w508739670-web/makefun-curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/w508739670-web/makefun-curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

# Northlight Curling Club

A complete top-down curling match in one static page: four ends against the
house skip, eight stones a side, hammer to the team that did not score.
Under an aurora wash, on pebbled ice, with real curl, sweeping and takeouts.

![Northlight Curling Club](screenshots/2-play.jpg)

## How to play

- **Drag back** anywhere to aim — the dotted line previews weight and curl,
  the bar shows throwing weight. **Release** to deliver.
- **A / D** (or ← / →) set the turn before you throw; **S** for no turn.
  The stone curls toward the turn as it slows.
- **Hold SPACE** (or the mouse) while your stone runs to **sweep**: the
  brush trail polishes the ice, the stone runs farther and curls less.
- **R** restarts the match, **M** mutes. Sound is synthesized — granite
  clicks, sweeping hiss, end-of-end chimes. No audio files, no network.

## The match

- 4 ends (a tied match goes to an extra end), 8 stones per side per end,
  alternating throws, non-hammer team first.
- Scoring is real curling scoring: the team with the stone closest to the
  button scores one for every stone nearer than the opponent's best.
- The hammer (last stone) passes to the team that did not score; a blank
  end keeps the hammer where it is.
- House hog-line rule: a delivered stone that stops short of the far hog
  line without touching another stone is removed. Stones through the back
  line or off the side are out.
- The house skip plays shots, not random throws: draws to the button,
  guards its shot stone, and drives yours out with takeouts when the way
  is clear — with human error on line and weight.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
cd game && python3 -m http.server 8080   # then http://localhost:8080
```

Screenshot scenes (the frames in `screenshots/`): `?shot=start`,
`?shot=play`, `?shot=end`, each with `&seed=1`.

## Layout

- `game/index.html` — the whole game: canvas rendering, physics
  (friction, curl, elastic collisions), AI skip, sound. No dependencies.
- `main.ts` — the entry program (Node 22): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`
  via the vendored make.fun library in `vendor/makefun-game.ts`
  (copied from the competition kit unchanged).
- `screenshots/` — real renders of the game (title, mid-end sweeping
  into the house, match result).

MIT licensed; see `LICENSE`.
