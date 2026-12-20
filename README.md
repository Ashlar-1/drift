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
