# Lanterns of the Hollow Vale

[![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/morcy23/lanterns-hollow-vale/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/morcy23/lanterns-hollow-vale/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

An original turn-based tactics game built for the make.fun bounty
[Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).

The vale's lanterns have gone dark and the Gloam walks the old roads. Lead four
lantern-bearers — a Warden, a Ranger, a Pyromancer and a Cleric — through three
grid battles against husks, stingers, brutes, hexers and the Gloam King.
Relight the vale, one lantern at a time.

## Play

Open `game/index.html` in a desktop browser. One static file, no network
requests, no build step. Mouse or keyboard (arrows + Enter, A attack,
Q ability, Space wait, U undo move, Esc cancel). Units at or below 25% health
pulse as a low-HP warning, and the combat forecast shows critical-hit damage.

## What's inside

- 10x7 grid battles x3, initiative turn order, BFS movement with terrain costs
- Forest/ruin defence, hill range+damage, impassable water, counterattacks,
  critical hits, combat forecast, undo move, enemy AI, reinforcements, boss
- Four hero classes with cooldown abilities (Shield Wall, Volley, Ember Nova,
  Mend), five enemy types, synthesized sound, battle log

## Build the entry output

```sh
node main.ts   # Node 22.18+
```

MIT licensed.
