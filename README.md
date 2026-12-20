# Drift

A one-file browser game. No build step, no dependencies — open `index.html` and it runs.

Drag to move. Collect the gold orbs. Dodge the red shards. Holding slows time down,
but the charge drains while you hold it and refills when you let go, so it's a
decision you make rather than a free ride. The bar along the bottom is that charge;
it turns red when you're nearly out.

Keyboard works too: arrows or WASD, space to start.

## Playing it

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## How it's built

Everything is in `index.html` — markup, styles, and a single `<script>` with a
`requestAnimationFrame` loop. The canvas is drawn at device pixel ratio, capped at 2,
so it stays sharp on retina screens without burning fill rate on phones.

A few details worth knowing if you're reading the code:

- **The charge.** `energy` goes down at `0.42/s` while held and up at `0.20/s` when
  released. Holding drains faster than it refills, which is what makes it a cost.
  Below `0.02` the slow-time cuts out entirely.
- **No cheap deaths.** Shards won't spawn directly on top of the ship — the spawner
  retries up to 24 times to find a column at least `3.6` ship-radii away. There's
  also a `2.2s` grace period at the start of each run.
- **It gets harder.** Spawn rate and shard speed both scale with score, so the
  opening is gentle and the pressure builds on its own.
- **Best score** lives in `localStorage` under `drift_best`.

## License

MIT.

## Drift 3D

`drift3d/` holds a second version of the same game in real 3D, built on Three.js.
Same rules — drag to steer, gold to collect, red to dodge, hold to slow time —
but the corridor is a tunnel of rings that recedes into fog, and the camera
trails the ship instead of staring down a fixed axis.

The camera is the interesting part. It sits off-axis and behind the ship, so the
rings read as ellipses rather than a flat bullseye, and it eases toward the ship
rather than snapping to it — the lag is what produces the parallax. The aim, by
contrast, is exact: it points at the ship's own position, every frame. Easing the
aim as well was the bug that kept pushing the ship off-centre while you dragged.

`three.module.js` is vendored next to it, so there is still no build step and no
network dependency. Serve the folder the same way and open `drift3d/index.html`.
