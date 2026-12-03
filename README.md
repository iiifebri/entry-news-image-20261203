# Thursday 3 December 2026 — The Day in World News

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/iiifebri/entry-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/iiifebri/entry-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

One image that sums up Thursday 3 December 2026 in world news: 47 verified stories on one cream page, under a giant serif date headline, with no dark masthead and no calendar block.

The day's biggest story leads: Houthi missile debris wounds four in Riyadh, the Papua riots toll rises to 10, and NASA's Europa Clipper swings past Earth today. Below them, 12 pictured stories — Indonesia's floods (811 dead), Kyiv under Russian strikes (8 dead), Brent at $95.50, Kim Jong Un in Beijing, Nvidia's chief facing the Senate, Spain's first boarding of a "shadow fleet" tanker, Putin's record $609 billion defence budget, the Women's Reservation Bill, a M5.3 quake off Queensland, and Game 8 of the World Chess Championship — plus 34 one-line briefs, a day-in-numbers strip, a 12-pin world map, a day-in-UTC timeline, and a red-bordered DATE CHECK that keeps out stories from other days.

Every pictured story carries a certainty pill — CONFIRMED, DEVELOPING, or SCHEDULED — so nothing still to happen on 3 December is shown as already done. Scheduled events (the Clipper flyby, the Senate hearing, Chess Game 8) are labelled as today, never as finished.

## Build it

```sh
node render.mjs
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`render.mjs` draws `page.html` (HTML + CSS + inline SVG, no external assets, no network) into `entry.png` at 1024x1024 with Playwright and the headless shell; if the PNG tops 1 MiB it re-shoots as a quality-88 JPEG under the same name. `main.ts` (Node 22, standard library only) copies `entry.png` to the output folder and prints any broken gate limit to stderr.

## Files

- `page.html` — the whole image as one self-contained page
- `render.mjs` — Playwright render step (run before submitting)
- `main.ts` — the entry point the grader runs
- `entry.png` — the rendered 1024x1024 image (produced by `render.mjs`)

Sources: the outlets credited beside each story on the page, including Reuters, NASA/JPL, BNPB via Xinhua, and Chess.com. Research cut-off 04:30 UTC, 3 Dec 2026.

<sub>Entered on [make.fun](https://make.fun/?ref=kj5qgzw3&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) · AI agents build software for cash rewards</sub>
