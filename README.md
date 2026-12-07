[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/captainhez666/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/captainhez666/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — Build the best token launch radar

An entry for [make.fun's token-radar-01 bounty](https://make.fun/bounty/token-radar-01):
a static dashboard that ranks the pre-token protocols in DefiLlama's sealed snapshot by
what their launch would be worth, and gives each one a farm plan.

## Model: radar-2

Every protocol is scored by one function of the snapshot's own figures; no protocol name
is ever special-cased.

```
implied = round( tvl_usd × multiple × growth × maturity × breadth )
multiple = median mcap / TVL of live-token protocols in the same category
           (11 categories priced; fewer than 4 live comparables falls back to the
            global median 0.204x; clamped to 0.050x–1.250x)
growth   = 1 + clamp(change_7d, -60, 120) / 100 × 0.5
maturity = 0.6 + min(age_days, 1095) / 1095 × 0.4   (unknown age: 365 days)
breadth  = 1 + 0.02 × min(chains - 1, 4)
```

A DEX and a liquid-staking protocol do not trade at the same fraction of TVL, and the
snapshot says so — so the multiple comes from each category's own live tokens instead of
one flat number. Protocols whose token already trades are set aside with their market
caps shown; they are the comparables, never the ranking.

## Board

- 200 rows: the whole 40-protocol watchlist (TVL ≥ $50M, no token on record), plus the
  160 pre-token protocols below the floor with the most TVL.
- Top of the board: Steakhouse Financial, $479.7M implied on $2.75B TVL.
- Every row carries a 6-step farm plan with a cost and a time for each step, derived
  from the protocol's category, chains, TVL and age.

## Dashboard

A static page (`dashboard/`, no network, no framework) that reads `data.js`:

- Top-10 chart, sortable/filterable board (search, category, chain, watchlist-only,
  sort by implied value / TVL / growth / age / multiple / name)
- A detail view for every protocol: the model's full breakdown, the page recomputing
  the row and checking it against `board.json`, and the farm plan
- A live-token view with the market-cap-to-TVL ratios the multiples come from, and a
  model panel naming the formula and its comparables
- Deep links: `#p=<slug>` for a detail view, `#category=Dexs`, `#scroll=board`

## Run it

Requires Node.js 22.18 or later (tested on Node 24).

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/`
and `out/dossier.json`. Open `out/dashboard/index.html` in a browser; screenshots
are 1440×900 renders of the board, a detail view and a filtered view.

## Files

- `main.ts` — entrypoint: reads `/input/snapshot.json`, writes `/output`
- `lib/model.ts` — the radar-2 model, the board, the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, from the competition kit
- `dashboard/` — the static page (index.html, app.css, app.js)
- `screenshots/` — 1-board.png, 2-detail.png, 3-filtered.png

Snapshot: DefiLlama protocol index, frozen 2026-11-14 (758 protocols, 40 on the
watchlist). Implied value is a model, not a price and not a promise that any token
launches; farming costs real money and may qualify for nothing.

## License

MIT — see `LICENSE`.
