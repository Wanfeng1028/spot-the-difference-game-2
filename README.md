[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Wanfeng1028/spot-the-difference-game-2/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Wanfeng1028/spot-the-difference-game-2/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

# Twinview — Spot the Difference

Two near-identical pictures sit side by side, but a few details have quietly
changed: a sun puts on sunglasses, a lighthouse stripe changes colour, a skater
glides onto a frozen pond. Find every difference, build a scoring streak, and
clear all four scenes.

Every picture is painted with canvas code at load and every sound is
synthesized with WebAudio — there are no image, font or audio assets, and the
game makes zero network requests.

## The scenes

| Scene | Differences | Watch out for |
| --- | --- | --- |
| 1. Meadow Morning | 6 | a cottage roof, a vanished cloud, a pink sunflower |
| 2. Harbor Dusk | 8 | a lit lighthouse beam, a dark window, a missing gull |
| 3. Snowy Village | 10 | a snowman's hat swap, vanished string lights, a new skater |
| 4. Starlit Fairground | 12 | a purple carousel horse, a party hat, a changed firework |

## How to play

- **Mouse / touch:** click either picture where the two differ. A green ring
  stamps both copies, and the counter shows how many are left to find.
- **Keyboard:** arrow keys (or WASD) move the golden ring, **Enter** marks,
  **H** asks for a hint, **P** pauses, **M** mutes, **R** restarts.
- **Scoring:** each find is worth 100 points, multiplied by your streak
  (finds chained within 15 seconds raise the multiplier up to ×3). A wrong
  click costs 75 points and breaks the streak; a hint costs 100 points and
  pulses a ring around one remaining difference, with a 20-second cooldown.
- Finish a scene for a speed bonus and up to three stars. Best scores, times
  and stars per scene are saved in `localStorage`.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

`serve.ts` is a tiny static server for `game/` (Node 22+, standard library
only). Any static HTTP server works just as well — `game/index.html` is the
whole game, with no build step.

## Handing in

`main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR` outside the grader) and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game staged with `?shot=cover`,
`?shot=harbor`, `?shot=title` and `?shot=win` (see `shots.json`).

Built for [make.fun](https://make.fun/r/9q000x24) — referral code
`9q000x24` (make.fun/r/9q000x24).
