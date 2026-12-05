---
name: transaction-costs
description: Real-world Indian market transaction costs - 4-segment fee model (Intraday, Delivery, Futures, Options). Mirrors vectorbt-backtesting-skills.
---

# Transaction Costs (Indian Market)

The cost model matches the conventions in `vectorbt-backtesting-skills/indian-market-costs.md`. Centralized in `core/cost_model.py`.

## Segment fee table

| Segment | `fees` | `fixed_fees` | `slippage` |
|---|---|---|---|
| Intraday Equity (MIS) | 0.00017723 | Rs 23.60 | 0.0005 |
| Delivery Equity (CNC) | 0.00111223 | Rs 0 | 0.0003 |
| F&O Futures (NRML) | 0.00013259 | Rs 23.60 | 0.0002 |
| F&O Options (NRML) | 0.00093525 | Rs 23.60 | 0.0010 |

`fees` = decimal applied to turnover per side. `fixed_fees` = Rs per order (brokerage). `slippage` = decimal added by VectorBT and tracked live.

`fees` carries the **statutory charges only** — STT, exchange transaction, SEBI turnover, stamp duty, and the GST on the exchange charge. Every one is a percentage, so these constants are **independent of position size**.

`fixed_fees` carries **brokerage** plus the 18% GST that applies to it: Rs 20 x 1.18 = Rs 23.60 per order. Delivery is Rs 0 because discount brokers charge nothing for it.

Keep the two separate. Brokerage folded into `fees` is only correct at the single turnover it was computed for, and is then billed a second time by `fixed_fees`.

Equity brokerage is `min(Rs 20, 0.03%)`, so the Rs 20 cap binds only above Rs 66,667 per order. Below that the flat `fixed_fees` overstates it; use `fees=0.00053123, fixed_fees=0` instead. F&O brokerage is flat Rs 20 with no taper, so `fixed_fees` is correct there at every size.

**Override these constants** for your specific broker if you have lower brokerage.

## Auto-resolution by product + exchange

```python
from core.cost_model import lookup as cost_lookup

# In the strategy file:
COSTS = cost_lookup(PRODUCT, EXCHANGE)
# PRODUCT="MIS", EXCHANGE="NSE"  -> INTRADAY_EQ
# PRODUCT="CNC", EXCHANGE="NSE"  -> DELIVERY_EQ
# PRODUCT="NRML", EXCHANGE="NFO" -> FUT_NRML by default
# PRODUCT="NRML", EXCHANGE="NFO", instrument_type="OPT" -> OPT_NRML
```

For options strategies (`short_straddle`, `iron_condor`), import `OPT_NRML` directly:

```python
from core.cost_model import OPT_NRML
COSTS = OPT_NRML
```

## Backtest application

```python
import vectorbt as vbt

pf = vbt.Portfolio.from_signals(
    close, entries, exits,
    fees=COSTS.fees,
    fixed_fees=COSTS.fixed_fees,
    slippage=COSTS.slippage,
    init_cash=INIT_CASH, ...,
)
```

VectorBT applies `fees` as a percentage to each side's turnover, `fixed_fees` per order (entry + exit), and `slippage` shifts the fill price unfavorably.

## Live application

In live mode, the broker takes fees from your funds - no parameter needed. But the strategy:

1. **Reports the assumption** before placing orders:
   ```python
   log.info("\n%s", format_cost_report(COSTS, INIT_CASH))
   ```
2. **Uses `COSTS.slippage` as a LIMIT-with-offset cap** when `EXECUTION_TYPE="limit"` (see `slippage-handling.md`)
3. **Tracks measured slippage** via `SlippageTracker` and prints a drift report at end of session

```python
from core.cost_model import SlippageTracker
slip = SlippageTracker(assumed_pct=COSTS.slippage)

# After each fill:
slip.record(decision_price=ltp, fill_price=fill, qty=qty, side="BUY")

# At end of run:
log.info("\n%s", slip.report())
```

## Customizing for your broker

Edit `core/cost_model.py` or override per-strategy:

```python
from core.cost_model import CostBlock

CUSTOM_COSTS = CostBlock(
    fees=0.00013259,        # 0.013259% statutory (F&O futures)
    fixed_fees=11.80,       # Rs 10/order + 18% GST (cheaper broker)
    slippage=0.0002,        # 2 bps
    label="My broker - F&O",
)

# Then in run_backtest():
fees=CUSTOM_COSTS.fees, fixed_fees=CUSTOM_COSTS.fixed_fees, slippage=CUSTOM_COSTS.slippage
```

## Cost breakdown printout

Backtest mode prints this at the start so the user sees what's assumed:

```
=== Cost Model: F&O Futures (NRML) ===
  Statutory + Exchange:  0.0133% per side
  Brokerage:             Rs 23.60 per order
  Slippage:              0.0200% per side
  On Rs 1,000,000 turnover:
    statutory  = Rs 132.59 (per side)
    slippage   = Rs 200.00 (per side)
    brokerage  = Rs 23.60 (per order)
    charges    = Rs 312.38 (round trip, no slippage)
    round-trip = Rs 712.38 (all-in, incl. slippage)
```

`charges` is what the broker and the government bill you. `round-trip` adds the assumed slippage on both legs, and is the number your edge has to clear.

Use this to sanity-check that your strategy's edge is larger than its costs. If your average win is 0.5% and round-trip is 0.4%, the edge is razor-thin.

## Don't backtest with zero costs

The most common backtest fantasy is `fees=0, slippage=0`. The result is unreliable - real PnL will be far worse. The templates always pass cost values from the cost model.

If you want to simulate "what would this strategy look like at a different fee tier?", change the constant explicitly so you see what assumption you made.

## Cross-reference

- US/Crypto market costs: not implemented in this pack (focus is OpenAlgo + Indian markets). Refer to `vectorbt-backtesting-skills/us-market-costs.md` and `crypto-market-costs.md` for templates.
- Slippage measurement and drift reporting: see `slippage-handling.md`.
