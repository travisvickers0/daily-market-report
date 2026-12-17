# Market reports

Two reports written in plain language for people learning how markets work.

- **Daily Market Report**: one page per US trading day. The day's index moves, a scoreboard, what moved the market, the biggest S&P 500 movers, market health and breadth, sectors, futures, rates and the Fed, volatility, and what is on the calendar next.
- **Weekly Market Report**: one page per week. The week's theme, a scoreboard, the big stories, market health, sectors, factors, the economy and the Fed, sentiment, AI news, an asset table, the week ahead and a lesson of the week.

For learning, not investment advice.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The front page. Always shows the latest trading day, with a "Past reports" list near the bottom. |
| `days/YYYY-MM-DD.html` | One page per trading day, kept as it was published. The first day is 2026-12-15. |
| `weekly/index.html` | The weekly report. Always shows the latest week, with its own "Past reports" list. |
| `weekly/weeks/YYYY-MM-DD.html` | One page per week, named by the week's last trading day. The first week is 2026-12-11. |
| `.nojekyll` | Tells the host to serve the files exactly as they are. |

Every page is a single self-contained HTML file: no build step, no outside scripts, fonts or trackers. Any static host can serve this folder as it is.

## How it updates

The pages are built automatically. Each weekday evening, after the 4:00 PM Eastern close, a run adds that day's page under `days/` and replaces `index.html`. Each Friday evening a run adds that week's page under `weekly/weeks/` and replaces `weekly/index.html`. Older pages are not changed.

Please do not edit the HTML by hand: the next run replaces the two front pages.
