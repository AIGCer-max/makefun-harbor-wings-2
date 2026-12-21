# Harbor Wings — Golden Ring Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/AIGCer-max/makefun-harbor-wings-2/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/AIGCer-max/makefun-harbor-wings-2/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

Second-edition entry for the make.fun flight-game contest: a sunset harbour,
a striped lighthouse, a shoreline town, and twelve glowing gates to thread.

## Flying

Steer with the mouse, WASD, or the arrow keys. Shift and Ctrl work the
throttle, Space gives a boost, and R restarts the course. Passing through a
gate scores 100 points; a bullseye through its centre scores 150.

## Instruments

Altitude, speed, heading and vertical speed sit in the lower-left panel,
with an artificial horizon under the aircraft. The next gate glows, shows
its distance, and gets a guide arrow whenever it drifts off-centre.

## Build notes

Everything is one self-contained `game/index.html`: canvas drawing, flight
model, scenery and instruments, with no libraries and no network requests.
Serve it with `node serve.ts` or open the file in a desktop browser.
