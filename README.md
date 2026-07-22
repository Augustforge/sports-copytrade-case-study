# Sports Copytrade — System Design Case Study

A private automated trading system for Polymarket sports and esports markets. This repository is
a **design overview**: it shows the architecture and the results, without the source code. The
core decision logic is proprietary and is intentionally not published.

> **Mode: paper trading. Live trading is disabled by design.** Every number below comes from paper
> fills against live market data, tracked in real time.

## Results

![Sports Copytrade dashboard](./sports-copytrade-overview.png)

Paper performance since 2026-06-03 (about six weeks), on a $1,500 bankroll:

| Metric | Value |
|---|---:|
| Paper ROI | +368% |
| Realized PnL | $5,631 |
| Closed trades | 14,654 |
| Win rate | 49.5% |
| Max drawdown | -$1,285 |
| Signals processed | ~1.5M |

Win rate near 50% with a strongly positive ROI is the point: edge comes from position sizing and
selection, not from being right more often.

## What it does

The system follows on-chain trades from a set of tracked wallets and takes positions when enough
independent, credible wallets converge on the same outcome. It is not a naive copy bot: most raw
signals are filtered out, and size is a function of consensus strength.

## Architecture

About 9,600 lines of Python, standard-library first. Two independent processes:

- **Collector.** Ingests wallet activity and market data continuously, normalizes it, and stores a
  full event history (~1.5M signals processed) in SQLite.
- **Decision worker.** Evaluates candidate outcomes on a schedule: builds consensus across
  independent wallets, applies filters for liquidity, spread, price drift, and timing, sizes the
  position, and records the paper fill.

Supporting pieces:

- **Backend & dashboard.** An `http.server` + SQLite backend serving a live control dashboard:
  balance curve, PnL, open and closed trades, exposure, per-wallet and consensus views. State
  survives restarts.
- **Safety.** Paper mode by design, risk caps on exposure, and defensive handling of transient
  data and database contention.

## Engineering rigor

- A single test file of about **6,400 lines** covers consensus logic, deduplication, filtering,
  and edge cases.
- Clean separation of collection and decision-making, so the two can fail and recover
  independently.

## What is not here

The specific consensus scoring, wallet-credibility weighting, and filter thresholds are the core
of the edge and are deliberately omitted. This write-up covers the *what* and the *how it is
structured*, not the exact decision formula.

## What it demonstrates

I can design, build, test, and operate a non-trivial autonomous system end to end, and produce a
measurable result, on my own. The trading domain is the vehicle; the transferable skill is the
systems engineering.
