# 📈 Quant Backtesting Engine

**A Python research tool for anyone who wants to test stock trading ideas against past price data before risking real money.** A backtest replays a strategy on historical prices to see how it would have done.

## 💡 Why it matters

A trading idea can sound great and still lose money. Backtesting shows how a strategy would have behaved in the past, including its wins, losses, and drawdowns (drops from a peak), so you can judge it before going further.

## ✅ What it does

- 📥 **Fetches historical price data** ("candles", the open/high/low/close prices for each time slice) from Alpaca, Yahoo Finance, or Stooq, and caches it locally.
- 🔁 **Runs backtests** with [Backtrader](https://www.backtrader.com/), a Python backtesting library.
- 📊 **Writes reports:** stats, equity curve (account value over time), trade log, a chart, and an HTML tearsheet.
- 🧪 **Includes strategies:** `sma_cross` (moving-average crossover), `rsi_meanrev` (RSI mean reversion), `donchian_breakout`, and a `buy_and_hold` benchmark.
- 🛡️ **Manages risk:** active strategies size positions by risk and use a stop-loss.
- 🔍 **Optimizes and walk-forward tests:** searches parameter ranges, then checks settings on later data they weren't tuned on.

Live trading is intentionally out of scope.

## 🚀 How to try it

Install dependencies with [uv](https://docs.astral.sh/uv/):

```bash
uv sync --extra dev
```

For Alpaca historical bars, set:

```bash
export APCA_API_KEY_ID="..."
export APCA_API_SECRET_KEY="..."
```

Fetch SPY 5-minute bars from Alpaca's free IEX feed:

```bash
uv run quant fetch SPY --from 2024-01-01 --to 2024-12-31 --tf 5Min --provider alpaca
```

Run a backtest:

```bash
uv run quant backtest --strategy sma_cross --symbol SPY --from 2024-01-01 --cash 10000
```

Optimize SMA parameters:

```bash
uv run quant optimize --strategy sma_cross --symbol SPY --from 2024-01-01 --params fast=5..50,slow=20..200
```

Walk-forward test:

```bash
uv run quant walkforward --strategy sma_cross --symbol SPY --from 2022-01-01 --to 2024-12-31 --train 180d --test 30d --params fast=5..30:5,slow=40..120:20
```

## 🔧 For developers

### Outputs

Backtests write one run folder under `results/` with:

- `stats.json`
- `equity_curve.csv`
- `trade_log.csv`
- `equity_curve.png`
- `tearsheet.html`

Optimization and walk-forward commands write CSV/JSON summaries and plots under `results/` as well.

### Strategies

Implemented core research strategies:

- `sma_cross`
- `rsi_meanrev`
- `donchian_breakout`
- `buy_and_hold` benchmark

All active strategies use risk-based sizing and a stop-loss. The benchmark is the only stop-free strategy.

### Data sources

- `alpaca`: default for intraday. Uses `APCA_API_KEY_ID`, `APCA_API_SECRET_KEY`, feed `iex`.
- `yfinance`: free Yahoo fallback.
- `stooq`: free daily fallback through pandas-datareader.

Downloaded data is cached as parquet under `data/` using provider, symbol, timeframe, range, feed, and adjustment.

### Quality

```bash
uv run ruff check .
uv run black --check .
uv run mypy src tests
uv run pytest
```

CI runs the same checks. Tests are offline by default; live data checks are marked `integration` and skipped unless credentials are present.

---

🏷️ **Keywords:** quantitative finance, quant, backtesting, algorithmic trading, trading strategies, Python, Backtrader, stock market, intraday trading, walk-forward optimization, risk management
