# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/ph506988859-cmyk/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/ph506988859-cmyk/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama protocol snapshot, ranks genuine pre-token protocols by an implied value, and shows a reader how to farm each one. Entered in [make.fun's "Build the best token launch radar" bounty](https://make.fun/bounty/token-radar-01).

## Run it

```sh
node main.ts
```

Reads the sealed snapshot from `/input/snapshot.json` and writes the board, the dashboard data, the dashboard, the screenshots and the dossier to `/output`. Outside the grader's container, point it at a snapshot and an output directory:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

## How it works

- **Genuine pre-token only.** The board ranks the 40 watchlist protocols plus every genuine pre-token protocol below the $50M floor. A protocol counts as genuine when it records no token and is not a wrapped, staked or bridged product of a token that already trades (no Bridge / Liquid Staking / CEX category, no version marker, no whole word wrapped, staked or staking in the name, no exchange prefix). Wrapped products of trading tokens are set aside, not ranked as launches.
- **The radar-2 model.** Implied value follows from the snapshot's own figures, and no protocol name is special-cased: `implied = round(tvl_usd ^ 0.7 x 150 x (1 + clamp(change_7d, -60, 120) / 100 x 1.0) x (0.5 + min(age_days, 1460) / 1460 x 0.8) x (1 + 0.04 x min(chains, 8)))`. TVL enters on a log scale, so size has diminishing returns and momentum and tenure can move a row.
- **Farm plans.** Every row carries seven steps, each with a cost and a time, derived from the protocol's category, chains, TVL and age. A multi-chain protocol gets a step to repeat the core action on a second chain; a single-chain one gets a step to do a second kind of action.
- **The dashboard.** A static page (no network, no framework): a sortable, filterable board, a live-token view set aside with market caps, a per-protocol detail view with the model's full breakdown, and a sandbox that re-runs the model with different weights.

## Files

- `main.ts` — the entry point: reads the snapshot, writes `board.json`, `data.js`, the dashboard, the screenshots and `dossier.json`.
- `lib/model.ts` — the radar-2 model, the board builder and the farm plans.
- `dashboard/` — the page: `index.html`, `app.css`, `app.js`.
- `vendor/makefun-board.ts` — make.fun's dossier library.
- `screenshots/` — the board, a detail view and a filtered view.
- `LICENSE` — MIT. `README.md` — this file.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
