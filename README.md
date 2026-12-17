# Daily Market Report

One page per US trading day, written in plain language for people learning how markets work: the day's index moves, a scoreboard, what moved the market, the biggest S&P 500 movers, market health and breadth, sectors, futures, rates and the Fed, volatility, and what is on the calendar next.

For learning, not investment advice.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The front page. Always shows the latest trading day, with a "Past reports" list near the bottom. |
| `days/YYYY-MM-DD.html` | One page per trading day, kept as it was published. The first day is 2026-12-15. |
| `.nojekyll` | Tells the host to serve the files exactly as they are. |

Every page is a single self-contained HTML file: no build step, no outside scripts, fonts or trackers. Any static host can serve this folder as it is.

## How it updates

The pages are built automatically each weekday evening, after the 4:00 PM Eastern close. Each run adds that day's page under `days/` and replaces `index.html`. Older day pages are not changed.

Please do not edit the HTML by hand: the next run replaces `index.html`.
