# Sports Copytrade — paper made $13,942, real money lost $228

A Polymarket copytrading bot for sports and esports markets, built and run by one person. It looked great on paper
and lost on real money. This repository is the honest write-up: the design, the paper numbers, the live numbers and
why they split. No source code.

**Status: stopped.** Paper from 2026-05-31 to 2026-08-27, real money from 2026-08-30 to 2026-11-01.

![Paper vs real money](./paper-vs-real-money.png)

## What it did

It wasn't a plain copy bot. It followed sports bettors, from tennis to CS2: about 80 wallets at first, 23 hand-picked
by the last version.

- **Votes, not stakes.** When several tracked wallets bet the same market, each counted as one vote, whatever its
  stake. A tie meant no bet.
- **Timing.** Before a match it decided 5 minutes ahead of kickoff; in live, 2 minutes after the first signal.
- **Each wallet judged where it plays well.** Scored separately before the match and live, and in three entry-price
  bands (20–35, 35–50 and 50–60 cents), with a Strong / Weak status. A wallet that's sharp in live at 30 cents can be
  bad at 55.
- **Exits.** Later versions picked take-profits per wallet every week from last week's shadow trades.

## Paper vs real money

| | Paper | Real money |
|---|---:|---:|
| Period | 2026-05-31 … 08-27 | 2026-08-30 … 11-01 |
| Trades / positions | 35,147 | 1,643, about $2 a bet |
| Result | +$13,942 | −$228, including $98 in fees |

Real money by mode, fees included:

| Mode | Positions | Result |
|---|---:|---:|
| One wallet | 769 | −$103 |
| Two wallets agree | 162 | −$44 |
| Three or more agree | 492 | −$49 |
| One wallet, exits tuned per wallet | 220 | −$31 |

Different periods and setups, so this is not a ranking. Every mode lost.

## Why paper was too kind

1. **It bought at the midpoint.** Real money pays the ask: in 736 of 1,161 entries the bot paid more than the wallet
   it copied.
2. **Every take-profit filled at once, in full**, the moment the price touched it. A real exit needs a buyer on the
   other side.
3. **No fees.** Live fees came to $98, almost half the loss.

Underneath it all: 908 take-profits made $1,213, and 635 positions held to resolution lost $1,260. Small wins, big
losses.

The per-wallet exits were fitted to last week's shadow trades. That fits last week; it doesn't predict the next one.

## What I'd measure from day one

For every signal: the leader's price and time, the ask I could actually buy at, whether the order filled, and the bid
I could actually sell at, fees and no-fills included. On the same events, then checked on a later period.

## How it was built

Python and SQLite on a Linux server; built mostly with GPT. About 42,000 lines of code and about 41,000 lines of
tests. Two independent processes: a collector that stores the tracked wallets' activity and market data, and a
decision worker that builds the vote, applies filters for liquidity, spread, price drift and timing, sizes the
position and records the fill. A live dashboard shows balance, PnL, open and closed trades, exposure and per-wallet
views.

The paper dashboard after about six weeks, when the paper results still looked convincing:

![The paper dashboard](./sports-copytrade-overview.png)

## What came next

It was my first trading bot, and I didn't yet know how kind a simulation can be. The next one trades short crypto
markets on Polymarket, and its paper mode counts fees and simulates real fills, not the midpoint.

The full story on X: https://x.com/augustus_forge/status/2116937822343159848
