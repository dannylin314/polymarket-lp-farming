# Polymarket Liquidity-Rewards Market-Making Simulator

Project dates: August to September 2026. It was first published here on 9 October 2026 as a single snapshot, so the commit history does not show the working period.

A simulator and order manager for studying Polymarket's liquidity-rewards programme. The
strategy is to rest two-sided limit orders near the midpoint of incentivised markets, earn
a share of the daily reward pool, and manage the inventory that builds up when orders fill.

The main result is negative. Liquidity rewards are real and measurable, but on a
retail-sized account they are matched, and usually beaten, by adverse selection: the cost
of being filled on one side when a market is moving. A backtest that values fills at the
mid price shows a large profit. Once fills are valued at the price two hours later, less
the cost of exiting, the profit falls to roughly break-even or below.

Most of the work in this repository went into making the simulator accurate enough to
support that conclusion.

> Educational / research project. It places real orders with real funds when run live.
> Not financial advice. Use at your own risk.

## How the reward program works

- Rest limit orders within a market's `rewardsMaxSpread` of the midpoint.
- Every minute a random book snapshot scores your orders by size × closeness-to-mid
  (a quadratic weight, `((v − k) / v)²`).
- Rewards are paid daily at 00:00 UTC, pro-rata: `pool × your_score / total_score`.
- A day only pays if your earnings reach $1. Below that it pays nothing and does not
  roll over. Markets with mid < 0.10 must be quoted two-sided.

Rewards accrue only while orders rest unfilled inside the spread band. A filled order
becomes inventory that earns nothing. The strategy therefore has two aims: stay in the
band, and avoid being filled by traders who know more than you do.

## Architecture

```
          ┌─────────────┐   incentivised markets, pools, spreads, order books
          │   scan.py    │   (Polymarket Gamma + CLOB, stdlib urllib only)
          └──────┬───────┘
                 │ market universe
      ┌──────────┼───────────────────────────────┐
      ▼          ▼                                ▼
┌──────────┐ ┌──────────┐                   ┌──────────┐
│analyze.py│ │  sim.py   │  net P&L          │ farm.py  │  order manager
│ market    │ │ leak-free │  = rewards        │ quote →  │  (two-sided, hedge-guarded)
│ profiling │ │ simulator │  − adverse fills  │ fill →   │  + active management:
└──────────┘ └──────────┘                    │ merge /  │    auto-merge complete sets
                                              │ hedge /  │    auto-hedge naked legs
             ┌──────────┐                     │ flatten  │    auto-flatten toxic legs
             │flowtox.py│  flow-toxicity      └────┬─────┘
             │ filter    │  diagnostics             │
             └──────────┘                           ▼
                                      ┌───────────────────────────┐
                                      │ docker compose, always-on  │
                                      │ restart-on-failure          │
                                      └───────────────────────────┘
                                                   │
                                            kill.py  (cancel-all kill switch)
```

## Components

| File | Role |
|------|------|
| `lp/scan.py` | Pulls all incentivised markets and their order books; ranks them by estimated reward yield on capital. Competition is measured as the size resting near the mid, not as notional value. Standard library only. |
| `lp/analyze.py` | Characterises the whole incentivised universe by type / pool / spread / min-size / mid / liquidity / horizon so that the filters are chosen from data. |
| `lp/sim.py` | The simulator, and the centre of the project. Rewards are weighted by closeness to the mid and by time in the book. Fills come from real trade prints and are valued at a forward markout (the median price two hours later) less exit slippage, so informed flow appears as a loss. It also models the $1/day floor, minimum order sizes and a capped accrual window. |
| `lp/farm.py` | The order manager. Selects long-dated markets with large reward pools and no toxicity flag, and quotes both sides near the mid. Each cycle it cancels, merges complete sets, hedges or sells unhedged legs, and quotes again. A hedge guard caps one-sided exposure, and a blocklist keeps it out of markets with informed flow. |
| `lp/flowtox.py` | Flow-toxicity diagnostics (recent trade range / drift / imbalance) used to test whether adverse selection is predictable from public flow. |
| `lp/dormant.py`, `lp/extreme.py` | Tests of two variants: uncontested "dormant" pools, and quoting extreme markets (95/5), which needs little capital. |
| `lp/kill.py` | Kill switch: cancel every resting order on the account (or only the ones the farm placed). |
| `Dockerfile.farm`, `docker-compose.yml` | Always-on deployment of the farm as a restart-on-failure container, with credentials read from `.env`. |

## What the code does

The simulator is built to avoid leaks. The first version showed a large paper profit, and
each correction reduced it: valuing fills at a forward markout instead of the mid, charging
exit slippage, enforcing the $1/day reward floor, applying each market's minimum order
size, and fixing a bug that credited rewards for periods with no orders resting. After
these corrections the net result was close to zero.

The order manager manages positions actively. Rewards stop when an order fills, so idle
inventory costs money. It merges complete sets back into collateral, completes the hedge
on legs in markets it judges safe, and sells out of legs in markets it judges toxic.

Against adverse selection, a hedge guard limits one-sided exposure. A keyword filter
excludes markets where informed traders are common (sports, esports, weather, AI release
dates, crypto price levels). Market selection favours long-dated markets whose probability
changes slowly.

For deployment there is a Docker container that restarts on failure, complete-set merges
through a Builder API key, a daily loss stop that cancels all orders and halts until the
next UTC day, and a tested cancel-all kill switch.

## What the research concluded

- Rewards are real and grow with the capital deployed. Adverse selection grows with it
  too, and on a retail account the two roughly cancel.
- The $1/day floor penalises a thin or single-market book. Below $1 for the day you earn
  nothing, so quoting many markets matters as much as quoting close to the mid.
- A naive backtest and an accurate one differed by about a factor of ten here. The whole
  difference came from how fills were valued.
- Every conclusion above rests on the simulator.
- What carries over to other work is the method: valuing fills honestly, managing
  inventory actively, and filtering out toxic markets.

## Setup

```bash
git clone https://github.com/dannylin314/polymarket-lp-farming.git
cd polymarket-lp-farming
cp .env.example .env         # fill in your own credentials
pip install -r requirements.txt
```

### Analyse the market universe (read-only, no credentials needed)
```bash
python lp/analyze.py
python lp/scan.py
```

### Run the simulator (no credentials, no orders)
```bash
python lp/sim.py poll        # accrue a window
python lp/sim.py report      # rewards against fills valued at the forward markout
```

### Run live (places real orders; requires credentials)
```bash
# bare-metal:
./run_pilot.ps1              # or: LP_AUTOEXEC=1 python lp/farm.py --loop
./kill_pilot.ps1             # cancel-all kill switch

# or always-on via Docker:
docker compose up -d farm
docker compose logs -f farm
docker compose run --rm farm python kill.py   # kill switch
```

## Tech stack

Python 3.11 · Polymarket CLOB (`polymarket-client` SDK) · SQLite for local state ·
Docker · standard-library HTTP and JSON for the research tools.

## Repository layout

```
.
├── lp/
│   ├── scan.py        market + order-book scanner
│   ├── analyze.py     universe characterisation
│   ├── sim.py         simulator (rewards − adverse fills)
│   ├── farm.py        order manager + active position management
│   ├── flowtox.py     flow-toxicity diagnostics
│   ├── dormant.py     uncontested-pool probe
│   ├── extreme.py     extreme-market (95/5) probe
│   └── kill.py        cancel-all kill switch
├── Dockerfile.farm
├── docker-compose.yml  always-on farm container
├── run_pilot.ps1 / kill_pilot.ps1
├── requirements.txt
└── .env.example
```
