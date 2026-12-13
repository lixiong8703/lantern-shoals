# Lantern Shoals — a dusk fishing day

![Lantern Shoals](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
[![Rank](https://make.fun/badge/best-fishing-game-20261213-1200/lixiong8703/lantern-shoals/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![Reward](https://make.fun/badge/best-fishing-game-20261213-1200/lixiong8703/lantern-shoals/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

One fishing day on a lantern-lit dock, from first light to lantern-light.
Charge a cast into the **shallows, mid-water or the deep channel**, read the
bobber's lying nibbles, strike the instant the **!** pops, then work the
**tension meter** while the fish surges and leaps on the end of your line.
Every catch is weighed, priced in shells and written into the **day log**
that never leaves the screen — what the day was worth, at a glance. Spend
shells in the dockside tackle shop, and fill the harbour quota of **900
shells in 14 casts** before the light goes.

## Play

Serve it first — `node serve.ts`, then open http://localhost:8080 — no build
step, no network requests, no libraries. Pure hand-written Canvas 2D and
synthesised WebAudio sound in one self-contained `game/index.html`.

| Input | Action |
| --- | --- |
| ← / → or A / D | Move along the dock |
| Hold mouse / Space, release | Charge the cast, throw it |
| Click / Space on the **!** | Strike — fast strikes are PERFECT HOOKs |
| Hold mouse / Space | Reel in (ease off on SURGE or the line snaps) |
| B | Dockside tackle shop |
| P / M | Pause / mute |

## What's in the game

- **A whole day** — the sun crosses the sky and sets over the channel,
  the lighthouse beam comes on, dock lanterns light, and dusk species
  (Lantern Tetra, Moon Koi, Glass Eel…) start to bite.
- **12 species** in four tiers, each with its own art, pattern, weight
  range, price and fighting temper — plus salvage (an Old Boot, a Brass
  Compass…) and one legend: **The Dusk Leviathan** in the deep channel.
- **Real fishing tension** — cast distance picks the depth zone, nibbles
  fake you out, perfect hooks build a combo, surges punish greedy reeling,
  and a snapped line is gone for good.
- **A log and a shop** — every catch counted, weighed and priced in the
  always-visible day log; four upgrade lines (rod, lure, line, lantern),
  three levels each, bought with the day's shells.
- **A ledger at dusk** — catches, species discovered, best catch, perfect
  hooks, escapes, quota and a harbour grade.

Screenshots are real renders of the game's own states (`?shot=cover|catch|shop|summary`).
