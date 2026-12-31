# trade_pro Roadmap — Opportunity Detection & Notification Platform

> **Objective:** continuously monitor markets, identify trading setups, predict
> entry/exit zones, calculate SL/TP levels, and notify via Telegram.
> Live mode identifies opportunities only — no order execution.

---

## Phase 0 · Reliability (1–2 weeks)

**Goal:** a scanner that runs without crashing, tells you when it's alive,
and alerts you when something goes wrong.

### Design (confirmed November 2026)

Replace the 24 `nohup` processes with two long-running commands backed by a
central MongoDB candle store:

```
python main.py fetch    ← one-off historical seed: date range → upsert candles to MongoDB
python main.py collect  ← always-running: wakes at each UTC candle boundary,
                           fetches latest 50 candles per (symbol, timeframe), upserts
python main.py scan     ← always-running: wakes at each UTC 1h boundary,
                           reads latest N candles from MongoDB per strategy,
                           runs indicators on a copy, processes signals, alerts via Telegram
python main.py run      ← unchanged: single strategy, used for backtesting and debugging
```

`strategy_runner.sh` is replaced by two lines:
```bash
nohup python trade_pro/main.py collect > collect.log 2>&1 &
nohup python trade_pro/main.py scan    > scan.log    2>&1 &
```

**MongoDB collections added in this phase:**

| Collection | Key fields | Purpose |
|------------|-----------|---------|
| `candles` | `symbol, timeframe, timestamp` (unique index) | Single source of truth for all OHLCV data; used by both live scan and backtest |

Strategy configs remain as JSON files in `strategy/config/` (version-controlled,
no benefit to moving them to MongoDB at this stage).

Strategy state (`position`, `entry_price`, etc.) remains in-memory per scan cycle.
On restart the scanner may re-evaluate the most recent candle and resend one alert per
strategy — acceptable in Phase 0. Phase 1's deduplication ledger eliminates this.

**No pub/sub or change streams needed.** Both `collect` and `scan` use independent
UTC-aligned sleep loops. The collector wakes first (the existing `+2 s` buffer in
`wait_for_next_candle` guarantees this), upserts, goes back to sleep. The scanner
wakes, reads what is there, evaluates, goes back to sleep. MongoDB is the shared
state; no notification protocol is required.

Multi-timeframe strategies (MASStrategy uses `["1h", "1d"]`): the scan loop runs
every 1h boundary. Per strategy, it checks whether the latest candle timestamp in
MongoDB is newer than `strategy.last_processed` for each required timeframe before
running — 1d strategies simply skip cycles where no new daily candle has closed.

`compute_indicators` mutates the input DataFrame (confirmed in `mas_strategy.py:101`).
The scan loop must pass `{tf: df.copy() for tf in strategy.timeframes}` — not a
direct reference to the shared MongoDB-sourced buffer.

### Detailed findings

| # | File | Issue | Fix |
|---|------|-------|-----|
| P0-1 | `strategy_runner.sh` | 24 independent fetch loops; BTC 1h/1d fetched ~12× per cycle simultaneously; `sleep(10)` before every fetch | Replace with `collect` + `scan` commands; MongoDB candle store; ccxt `enableRateLimit=True`; remove `sleep(10)` |
| P0-2 | `utils.py:53` | `datetime.now()` returns local time — wrong candle alignment on non-UTC hosts | `datetime.now(datetime.timezone.utc)` |
| P0-3 | `base.py:343–345` | `os.environ.get(...)` returns `None` silently; Telegram token misconfiguration is invisible until first send fails | Use `os.environ[...]` to raise `KeyError` at startup |
| P0-4 | `base.py:358–369` | Bare `while True`, no `try/except` — any exception silently kills the process | Wrap loop body; Telegram alert on error; re-raise after N consecutive failures |
| P0-5 | `mas_strategy.py:101` | `compute_indicators` mutates the passed DataFrame | Scan loop passes `df.copy()` per strategy per cycle |
| P0-6 | `docker-compose.yml`, `Dockerfile`, `trade_pro.ini` | Mongo port 27017 exposed publicly, no auth; mongo-express `admin/admin`; container runs as root; entrypoint has no subcommand (exits immediately); Postgres credentials plaintext in ini (vestigial — `Database` dataclass is never registered or read) | Add Mongo auth; remove exposed ports; remove mongo-express; add non-root user; fix entrypoint; delete `[database]` section from ini |
| P0-7 | `pyproject.toml` | `ruff`, `pytest`, `pre-commit` in runtime `dependencies` | Move to `[project.optional-dependencies] dev` |
| P0-8 | `stochastic_strategy.py:122–128` | OR condition allows RSI-only entry without stochastic cross, contradicting the documented AND requirement | Won't fix — OR behavior is intentional; update docstring to match |
| P0-9 | `vwap_strategy.py:68–70` | VWAP cumulated over entire dataset history — after ~100 candles it barely moves, not an intraday VWAP | Group cumsum by UTC day (`groupby(day).cumsum()`) |

**Done when:** `collect` and `scan` are the only live processes; both backtests and
the live scanner read candles from MongoDB; a missing heartbeat is noticed within
an hour; any process crash sends a Telegram alert.

---

## Phase 1 · Signals and Notifications (2–4 weeks)

**Goal:** every new setup produces exactly one Telegram alert with the
levels; restarting the scanner doesn't resend anything.

| Item | What changes |
|------|-------------|
| `Signal` dataclass | Symbol, timeframe, direction, candle time, entry zone, stop, target, R:R, strategy name, config hash, reason. Live mode emits `Signal`s, never creates a `Trade` |
| `Notifier` protocol | Telegram behind an interface; remove bot construction from `base.run()` and `_log_message`; token loaded from settings at startup; Base knows nothing about Telegram |
| Formatter module | Turns a `Signal` into a human-readable message including strategy's historical hit rate |
| Entry honesty | Entry zone = next candle's open (not signal close); `use_next_candle_open=True` for scanner; phrase alerts as "setup detected" |
| Deduplication ledger | MongoDB `signals` collection with unique index on `(strategy, config_hash, symbol, timeframe, candle_time)`; prevents duplicate alerts after restart |

**Done when:** each setup → exactly one alert; restart → no resends.

---

## Phase 2 · Forward Validation (2–4 weeks)

**Goal:** every signal gets an outcome; you can see live hit rates.

| Item | What changes |
|------|-------------|
| Outcome resolver | Check subsequent candles; mark TP hit / SL hit / timed out; send follow-up Telegram message when resolved |
| Weekly digest | Hit rate, average R, expectancy per config — live vs backtest |
| Parity test | Replay closed candles through the scanner; verify same signals as backtest produces |
| Config pruning | Stop scanning configs with no live edge after enough resolved signals; 35 configs → ~15 expected survivors |

**Done when:** every signal has an outcome; live hit rates visible per config.

---

## Phase 3 · Futures & Order-Flow Context (start recording now, use after Phase 2)

**Goal:** add market microstructure context as filters once enough
forward data exists to validate them.

| Item | What changes |
|------|-------------|
| Recorders | Funding rate, OI, L/S ratio, liquidations from Binance public futures endpoints; order book depth snapshots every few minutes. All written to MongoDB using the same collector pattern established in Phase 0 (`order_flow` collection) |
| Filter integration | Use as filters (e.g. skip long when funding extreme + OI rising), not standalone signals; validate each against forward ledger outcomes |
| Multi-timeframe confluence | 1d trend gate for 1h entries; regime filter |

> **Start recording now.** Binance serves ~30 days OI history; liquidations
> and depth cannot be backfilled at all.

---

## Phase 4 · Signal Quality (after ~200+ resolved signals)

| Item | What changes |
|------|-------------|
| Confluence scoring | Calibrated on forward results, not backtests |
| Learned scoring | Logistic regression on the ledger once enough outcomes exist |
| Walk-forward with holdout | Use existing `optimization.py` train/test machinery; reserve most recent period for final checks only |
| Multiple-testing control | When comparing many configs |

---

## Phase 5 · Operations and Usability

| Item | What changes |
|------|-------------|
| Telegram commands | `/status`, `/today`, `/mute` via `getUpdates` polling |
| Structured logs | Scans per run, alerts sent, data gaps, time to alert |
| Test assertions | Unit tests for scanner, deduplication, notifier (fake transport), outcome resolution; replace two zero-assertion test files; parity test in CI |
| Docs cleanup | README documents commands and config keys that no longer exist |

---

## Out of scope (frozen)

- Order execution, positions, circuit breakers, reconciliation
- Multi-position engine improvements
- Dockerfile dev-dependency cleanup
- Walk-forward naming in backtest mode

---

## Legal note

If alerts stay private, this is a personal analysis tool. If setups are
ever sent to other people, check AMF and MiCA position first — that may
count as investment advice in France.

---

## Open questions

1. Which symbols/timeframes for the scanner? (Candidates: BTC, ETH, SOL · 1h and 1d)
2. Private chat or group for alerts?
3. Alert volume cap per symbol per day?
4. Test suite: `mongomock` (pure Python, no infra) or testcontainers (real MongoDB in CI) for the new MongoDB-dependent tests?
