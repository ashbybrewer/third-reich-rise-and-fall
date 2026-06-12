# The Third Reich: Rise and Fall

*Wing II · The World War · The War Room Atlas · 1933–1945*

**[▶ Open the live visualization](https://ashbybrewer.github.io/third-reich-rise-and-fall/)**

Twelve years from seizure to ruin — production, fronts, and the cold arithmetic of defeat.

## What you're looking at

A war-room ledger of the Third Reich's twelve years: territorial control on real European geometry, industrial production against the Allies' (Harrison's GDP series), and the fronts collapsing inward. Includes a detailed Stalingrad drill-down — the hinge where initiative died. The instrument's argument is arithmetic: the defeat was structural, and the numbers say when.

## How to explore

Move through the years with the timeline controls; open the Stalingrad drill-down for the day-by-day hinge. Production and front panels run in parallel.

## Sourced vs. modeled

Every figure on the board is labeled for what it is. Archival and census-derived numbers carry **SOURCED**; constructed indices, interpolations, and forecasts carry **MODELED**. The line is never blurred.

## Build

The entire piece is one self-contained `index.html` — React 18 and all data inlined, only fonts load from a CDN. No servers, no API keys, no install. Open it anywhere, it runs forever.

The original JSX source lives in `src/`. To rebuild from source, use the esbuild pipeline in [war-room-atlas](https://github.com/ashbybrewer/war-room-atlas):

```
node build/build.mjs src/<file>.jsx
```

## Authorship

Designed and directed by **William Brewer** (Nashville, Tennessee). Built in collaboration with AI (Anthropic's Claude). The research direction, historical judgment, error-catching, and product decisions are the human contribution — the framing says so honestly, because that honesty is the point.

Part of [**The War Room Atlas**](https://github.com/ashbybrewer/war-room-atlas) — interactive instruments for reading power.

Licensed MIT — free to use, adapt, and teach with.
