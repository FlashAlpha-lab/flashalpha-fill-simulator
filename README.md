# flashalpha-fill-simulator

Realistic limit-order fill simulator for options credit/debit spreads.

> Realistic fills are where most options backtests lie to you. This simulator is
> calibrated against the **FlashAlpha Historical API** (Growth tier and above) so your
> backtested fills match what actually traded.
> Background: [Fill model is the edge](https://flashalpha.com/articles/vrp-backtest-fill-model-is-the-edge?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-fill-simulator)

**Engine-agnostic. Data-source-agnostic. Zero runtime dependencies.**

Most options-credit-spread backtests fill at mid (or at bid/ask without queueing). Both lie. This library models what actually happens when you post a limit at MM-edge against a 1-min option chain (or any tick stream): you sit on the book until *someone else's* order crosses your price, with stale-quote guards, deterministic tiebreaking, and a patient-then-cross exit. It's the substrate, not a strategy.

```python
from datetime import date, datetime
from fillsim import simulate_fill, Spread, Leg, Config

# A vertical credit spread you've decided to post
spread = Spread(
    short=Leg(strike=440, bid=1.30, ask=1.30),
    long=Leg(strike=435, bid=0.86, ask=0.88),
    limit_credit=0.40,
    width=5.0,
    expiry=date(2026, 5, 15),
)

# The chain at the bar you're checking
chain_at_bar = {
    (date(2026, 5, 15), 440.0): (1.30, 1.30),
    (date(2026, 5, 15), 435.0): (0.86, 0.88),
}

bar = simulate_fill(
    bar_ts=datetime(2026, 4, 15, 10, 5),
    chain=chain_at_bar,
    candidates=[spread],
)
if bar.fill is not None:
    print(f"filled at {bar.fill.fill_price:.2f}, edge_captured={bar.fill.edge_captured:+.2f}")
else:
    print(f"no fill, near_misses={bar.near_misses}")
```

## Why this exists

Pick any "this strategy returned 5,000% in backtest" credit-spread post and check the fill model. It's almost always implicit mid-fills. Returns drop dramatically the moment you model:

- Post-and-wait limits (you don't fill until someone crosses your price)
- Stale-quote crosses (a one-tick blip in `bid` doesn't mean you'd really get filled)
- Random tiebreak when multiple candidates cross the same bar (any EV-aware tiebreak is a forward-looking oracle)
- Exit limits that don't walk down (your stop-loss has to actually fill at a real ask)

This library models all of those. None of the magic numbers are tuned to make a specific strategy look good — they were calibrated against the [`edge_captured`](docs/SPEC.md#diagnostics-emitted) distribution of an early permissive run, then frozen.

## Use it from anywhere

The headline API is a **per-bar primitive** — one stateless function that takes a bar's quotes and a list of open limit candidates, returns whether any fill happened on that bar:

```python
def simulate_fill(
    bar_ts: datetime,
    chain: dict[tuple[date, float], tuple[float, float]],   # (expiry, strike) → (bid, ask)
    candidates: list[Spread],
    config: Config = Config(),
) -> BarResult: ...
```

This makes the simulator embed in:

- **[QuantConnect](https://www.quantconnect.com/)** — call it from your `OnData` handler
- **[Backtrader](https://www.backtrader.com/)** — call it from `next()`
- **Live trading bots** — call it on each market-data update
- **Custom backtesters** — drop-in replacement for naive `if combo_mid <= limit:` fill logic
- **EOD strategies** — works the same way; the simulator doesn't assume any specific bar resolution

For offline backtests with all the data up-front, loop-driving convenience wrappers are also shipped. `right` defaults to `"PUT"` and can be set to `"CALL"` for call-spread chains:

```python
from fillsim import InMemoryChainProvider, simulate_fills

provider = InMemoryChainProvider(quotes=[...])
result = simulate_fills(posted_ts, candidates, provider, right="PUT")
if result.filled:
    print(f"filled in {result.bars_waited} bars; saw {result.near_misses} near-misses")
```

`CSVChainProvider` is available for tidy CSV exports with `ts`, `expiry`, `strike`, `right`, `bid`, and `ask` columns.

## Install

```bash
pip install flashalpha-fill-simulator
```

Zero runtime dependencies. Python 3.10+.

## Data provenance: `data_as_of`

Every FlashAlpha API response carries `data_as_of`, reporting when each upstream feed last
delivered to the node that answered, plus `endpoint_version` identifying the deployment
that produced it.

```json
"endpoint_version": "2026.08.25",
"data_as_of": {
  "node": "fa2",
  "equity_feed": "2026-08-25T18:48:58.204Z",
  "equity_options_feed": "2026-08-25T18:48:57.900Z",
  "index_feed": null,
  "index_options_feed": null,
  "futures_feed": null,
  "futures_options_feed": null,
  "flow_feed": "2026-08-25T18:48:55.100Z",
  "oi_feed": "2026-08-24T20:00:00.000Z",
  "macro_feed": "2026-08-25T18:45:00.000Z"
}
```

Spot and options are reported separately because they arrive over different pipes and fail
independently - an index chain can be current while the index level behind it is not, and
one timestamp cannot express that.

Read each feed against its **own cadence**, not against `as_of`. `oi_feed` at the previous
session's close is correct: settled open interest is published once per session, so on a
Monday the newest figure that exists is Friday's. An options feed an hour behind during
the regular session is not correct. A `null` means that node has not seen that feed, not
that it is broken.

The field evidences that a feed delivered recently. It does not assert that every contract
in a chain is equally current: an illiquid strike may not have quoted for hours while its
feed is healthy.

Full reference: <https://flashalpha.com/docs/lab-api-overview#response-envelope>

## What's modeled

| feature | configurable via |
|---|---|
| post-and-wait limit fills | `Config.fill_max_wait_bars` |
| stale-quote guard at fill | `Config.min_edge_floor` |
| epsilon over limit required to count as a fill | `Config.fill_epsilon` |
| relative-spread quote-quality filter | `Config.fill_max_rel_spread` |
| same-bar tiebreak (deterministic, EV-blind) | seeded by bar timestamp |
| multi-expiry candidate pools | per-candidate `expiry` field |
| patient exit (limit-then-market-out) | `Config.exit_mode = "patient"` |
| simpler exit modes (mid / ask) | `Config.exit_mode = "mid" \| "ask"` |
| exit wait window | `Config.exit_max_wait_bars` |
| at-expiry intrinsic settlement | `expiry_settlement_pnl(...)` |

## What's NOT modeled

These are intentional simplifications. See [docs/SPEC.md §7](docs/SPEC.md#7-what-the-simulator-does-not-model) for the full list.

- Queue position / size impact (works for retail/prop scale, breaks down at institutional size)
- Commissions / fees (caller subtracts them)
- Borrow/financing on cash collateral
- Early assignment risk
- Pin risk at expiry (linear interpolation only)
- Hard exchange halts

## Futures (CME)

FlashAlpha serves the full options-analytics stack for **CME futures** across six complexes - equity index (`ES=F`, `NQ=F`, `RTY=F`, `YM=F`, `MES=F`, `MNQ=F`), metals (`GC=F` gold, `SI=F` silver), energy (`CL=F` crude oil, `NG=F` natural gas), the Treasury curve (`ZT=F`, `ZF=F`, `ZN=F`, `TN=F`, `ZB=F`, `UB=F`), grains (`ZC=F` corn, `ZS=F` soybeans, `ZW=F` wheat) and crypto (`BTC=F` bitcoin). Options-on-futures are priced with **Black-76** (forward-priced) and each root carries its own CME contract multiplier, so notionals and dollar gamma are in real dollars. Note the quote conventions: Treasuries are quoted in points of par and grains in cents, so their multipliers are the contract size divided by 100. Everything that works for an equity works for futures: gamma exposure (GEX), DEX, VEX, CHEX, key levels, max pain, the IV surface, exposure summary, narrative, and live flow.

Pull a futures option chain to feed `simulate_fill(...)` straight from the FlashAlpha API:

```bash
# Option quotes for the E-mini S&P 500 future (note the %3D-encoded '=')
curl -H "X-Api-Key: $FLASHALPHA_API_KEY" \
  "https://lab.flashalpha.com/optionquote/ES%3DF"
```

Use the `=F` suffix - bare `ES`/`NQ` are equities, not futures. In raw REST paths URL-encode the `=` as `%3D` (e.g. `GET /v1/exposure/gex/GC%3DF`); SDK methods take the plain string `"GC=F"`. Futures symbols require the Growth plan or higher. Historical replay for futures is coming; live analytics are available now.

## Documentation

- **[docs/SPEC.md](docs/SPEC.md)** — full behavioural contract. Read this before relying on any number the simulator produces.
- **[docs/examples/](docs/examples/)** — runnable examples, no broker/data feed required.
- **[CHANGELOG.md](CHANGELOG.md)** — version history.

## Tests

```bash
pip install -e ".[test]"
pytest
```

60+ tests, <2s wall time. CI enforces ruff, formatting, coverage, and type checks. The mandatory regression tests cover:

1. **EV-oracle**: same-bar tiebreak never reverts to EV/rank ordering
2. **Stale-quote**: invalid wide/crossed quotes cannot create fills
3. **Exit realism**: patient exit does not walk the limit down
4. **Boundary**: every threshold (`fill_epsilon`, `min_edge_floor`, `exit_max_wait_bars`) has a test asserting the correct boundary semantics

### Real-data integration tests

Beyond the synthetic-chain unit tests, the suite includes 11 integration scenarios driven by **real SPY put-chain data** ([`tests/fixtures/real_data/spy_2024_06_03.json`](tests/fixtures/real_data/spy_2024_06_03.json)). The fixture is checked in so the suite runs offline, but it was pulled minute-by-minute from the [**FlashAlpha Historical Options API**](https://flashalpha.com/api) — the same data product the simulator was originally tuned against:

```bash
FA_API_KEY=... python scripts/fetch_real_data.py
```

If you want to run the simulator against your own quotes, [`historical.flashalpha.com`](https://flashalpha.com/articles/historical-options-chain-api-any-strike-any-minute-since-2018) covers SPY at 1-min resolution since 2017 plus 6,000+ US equities/ETFs, with greeks, IV surfaces, and dealer exposure pre-computed. Free for evaluation; paid plans for production. The fetch script is self-contained — adapt it to any chain provider you prefer.

## Contributing

PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). For behavioral changes, update `docs/SPEC.md` and add a synthetic-chain regression test.

Particularly wanted:

- Additional `ChainProvider` adapters (Polygon, Tradier, IBKR, dxFeed, ...)
- Property-based tests via Hypothesis
- A `quantconnect-fillsim` companion package showing how to wire it into a QC algorithm

## License

MIT. See [LICENSE](LICENSE).

## Simulate sell-window trades

[sell-window](https://flashalpha.com/docs/lab-api-strategies-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-fill-simulator&utm_content=sell-window) answers "should you sell options today?" for SPY, QQQ and IWM, and on a sell it lists the trades with strikes and quotes. Its [backtest](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-fill-simulator&utm_content=sell-window) fills halfway to the bid or ask at $1 a contract. To test those trades under your own fill assumptions, pass the legs and quotes from the response to this simulator.

## Provenance

Extracted from [FlashAlpha](https://flashalpha.com)'s internal SPY VRP-harvest backtester. The simulator was built specifically because every off-the-shelf options backtest framework we evaluated assumed mid-fills, and our strategy returns flipped from "+5,400%" to "ambiguous" the moment we modeled execution honestly. Open-sourcing the substrate so others don't have to relearn that lesson the hard way.

## What the paid tiers unlock

The free tier covers single-expiry GEX on equities, key levels, the BSM Greeks/IV
calculator and stock quotes. Paid tiers add:

- **DEX, VEX (vanna) and CHEX (charm) exposure, plus max pain** — from the **Basic tier**
  ($79/mo), with ETF and index symbols.
- **Full-chain GEX, 0DTE, flow analytics and the last 12 months of historical replay** — from the **Growth tier** ($299/mo).
- **The full point-in-time archive since 2017, SVI vol surfaces, VRP analytics, higher-order Greeks**,
  unlimited — the **Alpha tier** ($1,499/mo). FlashAlpha is one of the only
  public APIs publishing aggregate vanna and charm exposure across the full universe, with
  no look-ahead and no training-serving skew.

Built for quants, prop desks, and vol funds. See the full picture and get a key:
**[flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-fill-simulator)**
