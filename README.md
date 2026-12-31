# ♠ Poker Stats

A small, fast dashboard for my home-game poker results: cumulative profit, average result per session in buy-ins with a confidence interval, drawdown and a full session log, filterable by game type, year, month and venue.

**Live:** [heyitssupro.github.io/Poker-Stats](https://heyitssupro.github.io/Poker-Stats/)

<!-- Add a screenshot named screenshot.png to the repo, then remove this line's comment markers:
![Poker Stats dashboard](screenshot.png)
-->

## What it shows

- **Game-type tabs:** Cash, Tournaments and All, to the left of the year tabs. The page opens on Cash. The tabs only appear when the data has both cash games and tournaments.
- **Cumulative profit chart:** plotted against session number, in ₹ or in buy-ins (BI) using the switch on the chart.
- **Second chart, depending on the tab:**
  - **Cash:** running average BI per session, with a shaded 95% confidence interval from the 10th session on.
  - **Tournaments:** cumulative ROI.
  - **All:** cumulative profit split into a cash line and a tournament line, which add up to the first chart.
- **Eight stat cards:** net PnL, average BI per session (ROI on the Tournaments tab, the cash/tournament split on All), win rate, average win vs average loss, swing per session, best and worst session, max drawdown and buy-ins per session.
- **Year and month tabs:** Lifetime, then each year. Picking a year reveals a month row underneath. Every view has a shareable link, for example `#2026`, `#2026-04` or `#all/2026`.
- **Venue breakdown:** sessions, money put in, PnL, average BI (ROI for tournament venues) and win rate per venue. Clicking a venue filters the charts, cards and log together.
- **Session log:** every session, newest first, with the result in ₹ and in BI, and totals for the current view at the bottom.

## Why buy-ins instead of ROI

The cash games are ₹50 and ₹100 home games with unlimited rebuys, and I don't track time played, so per-hour or per-100-hands win rates aren't available.

ROI (profit ÷ money put in) is a poor fit for cash games with rebuys, because the denominator depends on my own choices. Losing ₹200 on two buy-ins is −100% ROI. Losing the same ₹200 after four buy-ins and cashing out ₹200 is −50%. The loss is the same but the ROI is not.

So cash results are measured in buy-ins: **BI = PnL ÷ that session's buy-in**. A +₹946 night at the ₹100 game is +9.5 BI, and ₹50 and ₹100 games sit on one scale. ROI is still used for tournaments, where the buy-in is a fixed entry fee.

## How it works

It is a single static page with no framework, build step, backend or login.

1. `data.md` holds the raw results as a Markdown table.
2. When the page loads it fetches `data.md`, parses the rows in the browser and computes every statistic on the spot.
3. Charts are drawn as inline SVG.

Visitors can only read. Nothing on the page can edit the data, so the numbers change only when `data.md` is committed to the repo. Because the repo is public, `data.md` is readable by anyone.

```
Poker-Stats/
├── index.html   # the whole app: layout, styles, parser, stats, charts
├── data.md      # the results (the only file that changes)
└── README.md
```

## Data format

Each session is one row of the table in `data.md`:

```
| Buyin | Count | PnL  | Notes          | Date     | Type |
| ----- | ----- | ---- | -------------- | -------- | ---- |
| 100   | 2     | -200 | ISI Tournament | Apr 2026 | mtt  |
| 100   | 1     | -100 | hostel         |          |      |
```

| Column | Meaning |
| --- | --- |
| `Buyin` | Amount of one buy-in |
| `Count` | Number of buy-ins in that session (rebuys included). For a tournament, the number of entries |
| `PnL` | Net result of the session. `+11`, `-100`, `1,200` and `₹500` all work |
| `Notes` | Venue name. Rows with the same name (ignoring capitalisation) are grouped together |
| `Date` | Optional month, such as `Apr 2026`, `2026-04` or `2026-04-14` |
| `Type` | Optional. `mtt` marks a tournament. Blank or `cash` means a cash game, and cash rows can leave the cell off |

New sessions go at the bottom. Rows are numbered in file order, and that order is also the order of the charts.

**Dates carry downward.** A row with a date dates itself and every row below it, until the next row that has a date. So if row 1 is `2026-04` and row 10 is `2026-05`, rows 1 to 9 are April and row 10 onwards is May. Rows above the first dated row appear under an **Undated** tab. A heading such as `## 2026-04` above a batch of rows works the same way.

## How the numbers are defined

| Stat | Definition |
| --- | --- |
| Put in | `Buyin × Count` |
| BI | `PnL ÷ Buyin` for one session: the result in buy-ins of that game |
| Net PnL | Sum of `PnL` |
| Avg BI / session | Mean of the per-session BI values |
| 95% CI | Avg BI ± t × (standard deviation ÷ √n), with t from Student's t-distribution with n − 1 degrees of freedom. Shown from 10 sessions. It assumes sessions are independent and the win rate stays the same, so read it as a rough guide |
| Win rate | Share of sessions with PnL above zero. Break-even sessions are counted separately. On the Tournaments tab it is shown as "in profit" |
| Avg win / avg loss | Mean BI of winning sessions and of losing sessions, and the ratio between them |
| Swing per session | Standard deviation of the per-session BI values |
| Best / worst | Highest and lowest single-session PnL |
| Max drawdown | Largest peak-to-trough fall of the cumulative ₹ curve in the current view, starting from zero. The card also shows where it started and ended, and the BI lost over that stretch |
| Buy-ins / session | Mean of `Count` |
| ROI (tournaments) | Net PnL ÷ total put in × 100 |
| Avg ROI / entry | Plain mean of each entry's own ROI |

All stats follow the current filter, so a month view shows that month's numbers, not the lifetime ones. On the All tab, cards marked "(cash)" leave tournaments out, because a few tournament results would swamp the cash averages.

## Run locally

Opening `index.html` directly will not work, because browsers block reading local files with `fetch`. Serve the folder instead:

```
python -m http.server
```

Then open http://localhost:8000.

## Settings

The `CONFIG` block at the top of the script in `index.html` controls:

| Setting | Effect |
| --- | --- |
| `dataFile` | Name of the data file |
| `siteUrl` | Where the name in the header and footer links to |
| `currency`, `locale` | Currency symbol and number grouping (`₹`, lakh/crore style) |
| `pageSize` | Rows shown in the session log before "Show all" |
| `defaultType` | Game-type tab the page opens on: `cash` (default), `all` or `mtt` |
| `minCI` | Sessions needed before the confidence interval is shown (default 10) |
| `redDownLine` | `true` colours the cumulative line red where it falls and green where it rises. `false` (default) draws one colour |

## Built with

Plain HTML, CSS and JavaScript. No dependencies.

---

Made by [Supratik Biswas](https://heyitssupro.github.io)
