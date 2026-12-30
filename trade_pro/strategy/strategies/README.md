# Strategy Backtest Results

## ⚠️ These results supersede the previous version of this file

This version is a **third re-run** after a second round of engine fixes on
top of the previously corrected code. Additional bugs fixed:

1. **Drawdown peak not anchored at `initial_balance`** — the running peak
   started at the first trade's equity value, so a loss on trade 1 showed
   0% drawdown. Peak is now clipped to `initial_balance` as a floor.
2. **Short-side PnL was wrong** — `Trade.close_trade` always computed
   `exit - entry`, giving shorts a negative PnL on winning trades. Fixed to
   branch on `trade.side`.
3. **Intracandle SL/TP priority ignored trade direction** — bearish candles
   were assumed to visit the high before the low even for short trades (where
   SL is *above* entry). Priority is now side-aware.
4. **Open trade at backtest end not closed** — a trade still open at the last
   candle was silently excluded from results. It is now closed at the final
   candle's close price.
5. **`TradeSide` added as `StrEnum`** — `LONG`/`SHORT` are now type-safe
   enum values. `trade_side` is a per-config parameter (set in the JSON
   config file), not hardcoded in strategy code.
6. **Pagination advance was wrong for multi-unit timeframes** — `4h` and `1d`
   timeframes were advancing by 1000 minutes instead of 4000 hours / 1000
   days per batch, causing duplicate fetches.
7. **`wait_for_next_candle` used local time instead of UTC** — live trading
   candle boundaries are now computed against UTC.

Market data was also **refreshed to 2026-12-30** for all symbols and
timeframes. All numbers below are from that fresh run.

## Testing Environment

- **Test period**: full available history per symbol (~2017/2018 →
  2026-12-30), hourly or daily candles depending on the strategy
- **Data source**: Binance historical data, fetched via
  `python trade_pro/main.py fetch` (public endpoint — no API key required)
- **Costs**: each config's own commission/slippage settings (typically
  0.04–0.1% commission, 0.05–0.1% slippage per side)
- **Engine**: Trade Pro backtesting engine, post-fix (see git history)

## ⚠️ Read this before trusting the ranking

- **Return % is not fully comparable across strategies.** Most of these
  configs don't set `use_risk_management`/`position_size_pct`, so they
  compound at 100% of the account on every trade — a strategy with 300
  trades will show a wildly larger `return_pct` than an equally-good
  strategy with 40 trades purely from compounding *more often*, not from a
  better per-trade edge. Treat `return_pct` as descriptive, not as the
  ranking criterion.
- **Statistical significance matters.** Several configs traded fewer than 20
  times over 7–8 years of history. A 41x profit factor on 13 trades is not
  evidence of an edge — it's a small sample that hasn't been contradicted
  yet. These are listed separately, not ranked alongside the rest.
- **This is still a backtest**, with a same-candle-close fill assumption
  for strategies that don't set `use_next_candle_open: true`, and no
  liquidity/market-impact modeling for large compounded position sizes.
  Nothing here should be read as "this will make money live."
- **Numbers moved compared to the previous run.** `volume_mas_strategy_btcusdt_2`
  crossed the 20-trade threshold (18 → 20 trades) and now ranks #1 overall
  with PF 3.15. `mas_strategy_btcusdt_6` flipped to unprofitable.
  `macd_slope_strategy_solusdt` dropped further (was #2 last run, now score
  0.627). Engine fixes — especially the short-side PnL and drawdown anchor —
  are the main driver of changes for strategies with short trades or early
  losses.

### Ranking methodology

Strategies with **≥ 20 closed trades** are ranked by a composite score that
rewards profit factor and win-rate quality while penalizing drawdown and
discounting strategies that haven't traded enough to be confident in:

```
score = min(1, trades / 30)                      # statistical-significance discount
      × min(profit_factor, 10)                   # capped so one outlier PF doesn't dominate
      × (win_rate_weighted / 100)                 # value-weighted win rate
      ÷ (1 + max_drawdown_pct / 100)              # drawdown penalty
```

Strategies with **< 20 trades** are listed separately under "Insufficient
sample size" regardless of how good their numbers look.

## 🏆 Ranking by strategy type

Which underlying **strategy** tends to perform best across its configs
(best-qualifying-config average score; a class with no qualifying config is
marked unreliable):

| Rank | Strategy                | Configs | Profitable | Best qualifying config               | Best PF | Best return % |
| ---- | ------------------------ | ------- | ---------- | ------------------------------------- | ------- | -------------- |
| 1    | `VolumeMASStrategy`      | 4       | 4/4        | volume_mas_strategy_btcusdt_2         | 3.15    | 2,906%          |
| 2    | `MASStrategy`            | 8       | 7/8        | mas_strategy_btcusdt_2                | 1.88    | 1,328%          |
| 3    | `MACDSlopeStrategy`      | 5       | 5/5        | macd_slope_strategy_btcusdt           | 1.89    | 8,790%          |
| 4    | `EmaAtrReversalStrategy` | 3       | 3/3        | ema_atr_reversal_strategy_btcusdt_2   | 1.53    | 3,049%          |
| 5    | `EMAStrategy`            | 2       | 2/2        | ema_strategy_ethusdt                  | 1.24    | 1,976%          |
| 6    | `RSIStrategy`            | 2       | 1/2        | rsi_strategy_btcusdt                  | 1.19    | 15%             |
| 7    | `VWAPStrategy`           | 1       | 0/1        | vwap_strategy_btcusdt                 | 0.97    | -2%             |
| 8    | `MultiEmaStrategy`       | 1       | 0/1        | multi_ema_strategy_btcusdt            | 0.90    | -13%            |
| 9    | `BollingerBandsStrategy` | 1       | 0/1        | bollinger_bands_strategy              | 0.39    | -16%            |
| —    | `PiCycleStrategy`        | 1       | 1/1        | pi_cycle_strategy_btcusdt             | —       | 1,014% (2 trades — meaningless) |
| —    | `MACDStrategy`           | 2       | 2/2        | macd_strategy_btcusdt                 | 1.53    | 3% (13 trades — not enough data) |
| —    | `MACrossoverStrategy`    | 1       | 0/1        | ma_crossover_strategy                 | 0.69    | -2% (6 trades — not enough data) |
| —    | `StochasticStrategy`     | 3       | 3/3        | stochastic_strategy_btcusdt           | 1.67    | 3,519% (**15 trades — not enough data to trust**) |

**Reading this**: `VolumeMASStrategy` remains the most consistently solid
strategy type — all 4 configs are profitable, and `volume_mas_strategy_btcusdt_2`
now tops the overall ranking after crossing the 20-trade threshold (PF 3.15,
score 1.407). `MASStrategy` now shows 7/8 profitable after `mas_strategy_btcusdt_6`
flipped to a net loser — still the most configs tested and consistency across
parameter perturbation is a strong robustness signal. `MACDSlopeStrategy`
holds third with all 5 configs profitable. `StochasticStrategy` still has
zero configs above the 20-trade bar despite another year of fresh data
(13 → 15 trades) — it needs more symbols or a looser entry condition.

## 📊 Full config-level ranking

### 🏆 Top tier (score ≥ 1.0)

| Config                              | Score | Trades | PF   | Win% (wtd) | Max DD% | Return % |
| ------------------------------------ | ----: | -----: | ---: | ---------: | ------: | -------: |
| volume_mas_strategy_btcusdt_2         | 1.407 | 20     | 3.15 | 75.9%      | 13.3%   | 81%      |
| volume_mas_strategy_btcusdt           | 1.172 | 123    | 2.00 | 66.7%      | 13.9%   | 589%     |
| volume_mas_strategy_solusdt           | 1.060 | 106    | 1.86 | 65.0%      | 14.0%   | 2,906%   |
| mas_strategy_btcusdt_2                | 1.036 | 130    | 1.88 | 65.2%      | 18.2%   | 485%     |
| macd_slope_strategy_btcusdt           | 1.026 | 89     | 1.89 | 65.4%      | 20.4%   | 2,139%   |
| macd_slope_strategy                   | 1.016 | 109    | 1.75 | 63.6%      | 9.5%    | 97%      |

### ⭐ Solid tier (0.5 ≤ score < 1.0)

| Config                              | Score | Trades | PF   | Win% (wtd) | Max DD% | Return % |
| ------------------------------------ | ----: | -----: | ---: | ---------: | ------: | -------: |
| volume_mas_strategy_ethusdt           | 0.977 | 100    | 1.86 | 65.0%      | 23.5%   | 752%     |
| mas_strategy_btcusdt_4                | 0.894 | 148    | 1.74 | 63.5%      | 23.3%   | 669%     |
| macd_slope_strategy_ethusdt           | 0.780 | 79     | 1.68 | 62.7%      | 34.7%   | 6,635%   |
| mas_strategy_btcusdt                  | 0.733 | 237    | 1.50 | 60.0%      | 22.5%   | 1,328%   |
| ema_atr_reversal_strategy_btcusdt_2   | 0.710 | 145    | 1.53 | 60.4%      | 29.7%   | 3,049%   |
| ema_atr_reversal_strategy_btcusdt_3   | 0.644 | 142    | 1.44 | 59.0%      | 32.3%   | 2,581%   |
| macd_slope_strategy_solusdt           | 0.627 | 54     | 1.54 | 60.6%      | 48.8%   | 8,790%   |
| mas_strategy_btcusdt_3                | 0.589 | 189    | 1.38 | 58.1%      | 36.5%   | 610%     |
| mas_strategy_ethusdt                  | 0.570 | 248    | 1.33 | 57.1%      | 33.7%   | 825%     |
| mas_strategy_ethusdt_2                | 0.563 | 111    | 1.36 | 57.5%      | 38.5%   | 271%     |
| rsi_strategy_btcusdt                  | 0.553 | 49     | 1.19 | 54.3%      | 16.8%   | 15%      |

### ⚠️ Marginal (barely profitable, score < 0.5)

| Config                              | Score | Trades | PF   | Win% (wtd) | Max DD% | Return % |
| ------------------------------------ | ----: | -----: | ---: | ---------: | ------: | -------: |
| ema_atr_reversal_strategy_btcusdt     | 0.483 | 48     | 1.31 | 56.7%      | 53.7%   | 1,320%   |
| macd_slope_strategy_linkusdt          | 0.464 | 147    | 1.24 | 55.4%      | 47.9%   | 1,344%   |
| mas_strategy_btcusdt_5                | 0.462 | 403    | 1.17 | 53.9%      | 36.5%   | 373%     |
| ema_strategy_ethusdt                  | 0.451 | 396    | 1.24 | 55.3%      | 51.4%   | 1,976%   |
| ema_strategy_btcusdt                  | 0.423 | 923    | 1.14 | 53.4%      | 44.4%   | 832%     |

### ❌ Losing (profit factor < 1)

| Config                     | Trades | PF   | Win% (wtd) | Max DD% | Return % |
| --------------------------- | -----: | ---: | ---------: | ------: | -------: |
| vwap_strategy_btcusdt        | 60     | 0.97 | 49.1%      | 16.4%   | -2%      |
| multi_ema_strategy_btcusdt   | 747    | 0.90 | 47.2%      | 18.6%   | -13%     |
| mas_strategy_btcusdt_6       | 345    | 0.99 | 49.7%      | 41.0%   | -4%      |
| bollinger_bands_strategy     | 27     | 0.39 | 27.9%      | 15.8%   | -16%     |

### 🔍 Insufficient sample size (< 20 trades — not ranked)

| Config                        | Trades | PF   | Return % | Note |
| ------------------------------ | -----: | ---: | -------: | ---- |
| pi_cycle_strategy_btcusdt       | 2      | —    | 1,014%   | Two trades is not a backtest |
| stochastic_strategy_btcusdt     | 15     | 1.67 | 3,519%   | Duplicate of the config below |
| stochastic_strategy_btcusdt_2   | 15     | 1.67 | 3,519%   | Duplicate of the config above |
| macd_strategy_btcusdt           | 13     | 1.53 | 3%       |      |
| stochastic_strategy_ethusdt     | 15     | 1.15 | 79%      |      |
| macd_strategy_ethusdt           | 9      | 1.54 | 4%       |      |
| rsi_strategy                    | 14     | 0.57 | -9%      |      |
| ma_crossover_strategy           | 6      | 0.69 | -2%      |      |

## Key findings

1. **Best strategy type**: `VolumeMASStrategy` — all 4 configs profitable,
   and `volume_mas_strategy_btcusdt_2` is now the #1 overall config after
   crossing the 20-trade bar (PF 3.15, score 1.407). All top-3 entries in
   the ranking belong to this strategy type.
2. **Most robust across variants**: `MASStrategy` — 8 parameter sets tested,
   7/8 profitable (only `mas_strategy_btcusdt_6` is a net loser). Consistency
   across parameter perturbation is a better robustness signal than any
   single config's headline number.
3. **New loser this run**: `mas_strategy_btcusdt_6` flipped from marginal to
   net-losing (PF 0.99, -4% return) with fresh data and engine fixes. The
   engine fix for drawdown anchor and open-trade close contributed to this.
4. **Still needs more data**: `StochasticStrategy` — 13 → 15 trades after
   another year of data refresh. The numbers remain inflated (PF 1.67) but
   the sample is still too thin to trust. Needs more symbols or a looser
   entry condition.
5. **Currently losing money**: `BollingerBandsStrategy`, `MultiEmaStrategy`,
   `VWAPStrategy`, and now also `mas_strategy_btcusdt_6` — all PF < 1 on
   real history.
6. **Return % is not a ranking signal** — see the caveats section above.
   Profit factor, win rate, and drawdown are what's worth comparing.

## Recommended next steps

- Run `use_risk_management` + a sane `position_size_pct` for the top-tier
  configs — all numbers above assume 100%-of-balance compounding per trade,
  which no real account can sustain.
- Optimize `BollingerBandsStrategy`, `VWAPStrategy`, and `MultiEmaStrategy`
  — their `optimization.variables` ranges exist in config files but haven't
  been run through `run_optimization`. Their losses may be parameter problems
  rather than fundamental strategy failures.
- Run `StochasticStrategy` on more symbols/timeframes or loosen entry
  conditions — three data refreshes in a row have left it below the 20-trade
  significance bar on every config.
- Re-run the full ranking after the next data refresh and diff against this
  version — configs that move a lot between runs signal thin samples, as
  `macd_slope_strategy_solusdt` has demonstrated across all three runs.
