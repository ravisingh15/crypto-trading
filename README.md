# Binance Live Crypto Analysis & Screener

> A high-performance, real-time Cryptocurrency Market Screener and Technical Analysis platform powered by the Binance REST API. Features parallel multi-factor pair screening, vectorized technical indicators, signal scoring, an interactive web dashboard, and dedicated Jupyter notebooks for exploratory data analysis.

---

## Key Features

1. **Secure Credential Management**:
   - Strictly git-ignored `.env` file for private `API_KEY` and `SECRET_KEY`.
   - `.env.example` template for public repository deployment without secret leaks.

2. **Real-Time Technical Analysis Engine**:
   - **RSI (14)**: Relative Strength Index oversold (<30) and overbought (>70) detection.
   - **MACD (12, 26, 9)**: Bullish & Bearish signal line crossover tracking.
   - **EMA Stack (9, 21, 50, 200)**: Trend direction stack & Golden Cross identification.
   - **Bollinger Bands (20, 2)**: Bandwidth percentage calculation and volatility compression.
   - **RVOL (Relative Volume)**: Volume spike detection vs 20-period moving average.
   - **ATR (14)**: Average True Range calculation for dynamic Stop Loss & Take Profit targets.

3. **Multi-Factor Crypto Screener**:
   - Parallel multi-threaded scanning across Binance USDT pairs.
   - Composite Signal Scoring model (-100 to +100) categorizing pairs into **STRONG BUY**, **BUY**, **NEUTRAL**, **SELL**, or **STRONG SELL**.
   - Sector/Category filters (Layer 1, AI / Data, DeFi, Meme, Layer 2).

4. **Multi-Timeframe (MTF) Trend Confluence & Strategy Alpha Tiers**:
   - **Higher-Timeframe Alignment**: Live signal generation cross-references higher timeframes (15m → 1h, 1h → 4h, 4h → 1d) via EMA 21/50 slope and price structure.
   - **Empirical Alpha Tiers**: Strategy registry enriched with verified 6-month backtests on both 1H and 4H candles, with timeframe-aware ratings (**Tier A+** ≥ 1.50 PF, **A** ≥ 1.30, **B+** ≥ 1.15, **B** ≥ 1.00, **C** < 1.00). The terminal defaults to **4H** for swing trading; 4H/1D scans display 4H stats and tiers, while intraday scans display 1H stats.
   - **Confluence Scoring**: +12 confidence points awarded for trend-aligned signals; counter-trend setups receive confidence penalties.

5. **Autonomous Trading Bot & Advanced Risk Guardrails**:
   - **Dynamic Breakeven Stop Ratchet**: When an open position reaches $\ge 1.0R$ profit, the bot automatically moves the Stop-Loss to entry + fee buffer to lock in a risk-free trade.
   - **MTF Trend Filter**: Autonomous cycle skips counter-trend entries against higher-timeframe biases, preventing chop bleed.
   - **Dynamic Position Sizing**: Supports Fixed USDT, Percent of Capital, and Kelly/Risk % sizing models with leverage and emergency square-off.

6. **Interactive Web Dashboard & Pro High-Definition Chart Engine**:
   - "Ledger / Terminal" dark trading UI built with vanilla HTML/CSS/JS: warm carbon surfaces, hairline-bordered graphite panels, signal-orange accent, self-hosted Geist + Geist Mono typography, and a crisp inline-SVG icon sprite (no icon fonts, no image assets).
   - **Pro HD Multi-Pane Charting**: DPI-aware canvas chart with Price Candlesticks, Volume, and an integrated RSI (14) sub-pane (70/50/30 zones).
   - **Dynamic Overlays**: EMA 9, 21, 50, Bollinger Bands envelopes/clouds, and trade setup target zones (Entry, SL, TP).
   - **Trade Signals Terminal**: Real-time coin/strategy search, MTF filter, Alpha Tier filter, and 1-click execution or chart visualization.
   - **Live Wallet & Bot Monitor**: Real-time open positions, trailing SL tracker, PnL analytics, and audit journal.
   
   ![Market Screener Dashboard](assets/screenshots/screener_dashboard.png)
   
   ![Trade Signals Terminal](assets/screenshots/trade_signals_dashboard.png)
   
   ![Wallet Dashboard](assets/screenshots/wallet_panel.png)
   
   ![Trade Confirmation Modal](assets/screenshots/trade_modal.png)

7. **Interactive Jupyter Notebooks**:
   - `01_binance_data_exploration.ipynb`: Market summary, 24-hour volume leaders, and candlestick ingestion.
   - `02_indicator_deep_dive.ipynb`: Multi-indicator plotting with Plotly dark themes.
   - `03_screener_backtest.ipynb`: Backtesting technical signal rules against historical klines.
   - `04_strategy_backtest_comparison.ipynb`: 20-strategy comparison with win rate, Sharpe ratio, equity curves, and composite ranking.
   - `05_multi_timeframe_analysis.ipynb`: Multi-timeframe (5m/15m/1h/4h) 20-strategy comparison plus Crypto vs Gold (XAUTUSDT, PAXGUSDT) analysis.
   - `06_atr_risk_management_backtest.ipynb`: Bar-by-bar ATR Stop-Loss & Take-Profit simulator testing 1:1.5, 1:2.0, and 1:3.0 Risk-to-Reward ratios and account equity growth ($1,000 capital, 2% risk/trade).
   - `07_profitable_strategies_backtest.ipynb`: 6-month regime-aware institutional backtest across bull/bear/range markets with 0.21% friction.

---

## Repository Structure

```
crypto-analysis/
├── .env                               # Private API credentials (GIT IGNORED)
├── .env.example                       # Safe environment variable template
├── .gitignore                         # Standard exclusion rules
├── README.md                          # Documentation & project guide
├── requirements.txt                   # Dependencies (FastAPI, Pandas, Jupyter, Plotly)
├── run_backtest.py                    # 6-Month multi-pair institutional backtesting CLI
├── start.bat                          # 1-Click launcher script
├── assets/
│   └── screenshots/                   # UI documentation screenshots
├── notebooks/                         # Jupyter Notebooks for analysis
│   ├── 01_binance_data_exploration.ipynb
│   ├── 02_indicator_deep_dive.ipynb
│   ├── 03_screener_backtest.ipynb
│   ├── 04_strategy_backtest_comparison.ipynb
│   ├── 05_multi_timeframe_analysis.ipynb
│   ├── 06_atr_risk_management_backtest.ipynb
│   └── 07_profitable_strategies_backtest.ipynb
├── backend/
│   ├── config.py                      # Environment configuration loader
│   ├── binance_client.py              # REST API client with failover endpoints
│   ├── indicators.py                  # Vectorized Technical Indicators Engine
│   ├── screener.py                    # Multi-pair Screener & Signal Scoring
│   └── app.py                         # FastAPI Web Server & Static File Host
└── frontend/
    ├── index.html                     # Web Dashboard layout + inline SVG icon sprite
    ├── fonts/                         # Self-hosted Geist & Geist Mono variable fonts
    ├── css/
    │   └── styles.css                 # Layered Ledger/Terminal dark theme (CSS @layer, native nesting, container queries)
    └── js/
        ├── api.js                     # API communications client
        ├── chart.js                   # Canvas candlestick charting renderer
        └── app.js                     # Interactive table UI & position calculator
```

---

## Quick Start Guide

### 🚀 1-Click Launch (Windows)
Simply **double-click** [`start.bat`](file:///c:/Users/rvsdc/crypto-analysis/start.bat) in the project folder!
- It automatically verifies Python, installs missing dependencies if needed, starts the FastAPI server, and opens **`http://127.0.0.1:8000`** in your default web browser.

---

### Manual Launch

#### 1. Prerequisites
- Ensure you have **Python 3.10+** installed.
- A **Binance Account** is required to generate API keys for live data and trading. If you don't have one, you can [sign up here using this referral link](https://www.binance.com/referral/earn-together/refer2earn-usdc/claim?hl=en-IN&ref=GRO_28502_VRJ5Y&utm_source=referral_entrance) to claim a sign-up bonus.

#### 2. Configure Environment Variables
Copy `.env.example` to `.env` and enter your Binance API Key and Secret:
```bash
cp .env.example .env
```
*(Your `.env` file is protected by `.gitignore` and will never be committed to Git.)*

#### 3. Install Dependencies
Install required packages using `pip`:
```bash
pip install -r requirements.txt
```

#### 4. Run the Screener Server & Web Dashboard
Launch the FastAPI server:
```bash
python -m backend.app
# OR
python -m uvicorn backend.app:app --host 127.0.0.1 --port 8000 --reload
```
Open your browser and navigate directly to:
👉 **`http://127.0.0.1:8000`** (or `/index`, `/dashboard`)


---

## Using Jupyter Notebooks

Launch Jupyter Notebook to perform custom research and backtesting:
```bash
jupyter notebook
```
Navigate to the `notebooks/` directory and open any of the notebooks:
- **`01_binance_data_exploration.ipynb`**: Fetch 24-hour market metrics & ticker statistics.
- **`02_indicator_deep_dive.ipynb`**: Plot RSI, MACD, and EMA charts interactively.
- **`03_screener_backtest.ipynb`**: Test technical signal win-rates against historical candles.
- **`04_strategy_backtest_comparison.ipynb`**: Full 20-strategy backtest comparison with performance metrics, heatmaps, and equity curves.
- **`05_multi_timeframe_analysis.ipynb`**: Multi-timeframe (5m/15m/1h/4h) analysis and Crypto vs Gold comparison.
- **`06_atr_risk_management_backtest.ipynb`**: Dynamic ATR Stop-Loss / Take-Profit backtester with account equity growth simulation.
- **`07_profitable_strategies_backtest.ipynb`**: 6-month regime-aware institutional backtest evaluating multi-factor confluence across 8 crypto pairs.

---

## 📊 Backtest Engine & Empirical Strategy Performance

The platform includes a CLI backtest runner ([`run_backtest.py`](file:///C:/Users/rvsdc/crypto-analysis/run_backtest.py)) and institutional simulation engine ([`backend/backtester.py`](file:///C:/Users/rvsdc/crypto-analysis/backend/backtester.py)). The 22 confluence strategies have been backtested over **6 months of 1H and 4H candles** across 8 high-volume pairs (`BTCUSDT`, `ETHUSDT`, `SOLUSDT`, `BNBUSDT`, `XRPUSDT`, `AVAXUSDT`, `NEARUSDT`, `DOGEUSDT`).

### Realistic Institutional Constraints
* **Friction & Fees**: 0.075% Binance taker fee + 0.03% slippage per side (**0.21% roundtrip friction**).
* **Dynamic ATR Risk Controls**: Stop Loss set to `2.0x ATR` (noise-immune breathing room), Take Profit set to `3.5x ATR` (1:1.75 true reward-to-risk ratio).
* **Position Mutex**: Non-overlapping entries matching live bot execution.
* **Alpha Tier Rubric (Profit Factor on the selected timeframe)**: A+ ≥ 1.50, A ≥ 1.30, B+ ≥ 1.15, B ≥ 1.00, C < 1.00. The signal terminal uses 1H stats for 5m/15m/1H scans and 4H stats for 4H/1D scans, so tier badges always match the timeframe being traded.

### Benchmark Results — 1H Candles (Sorted by Profit Factor, 48-bar max hold)

| Strategy | Direction | Trades | Win Rate (%) | Avg Trade (%) | Net Profit Factor | Portfolio Return (%) | Max Drawdown (%) | Alpha Tier |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Failed Breakdown (Long)** | LONG | 73 | 50.7% | +0.76% | **1.78** | -0.6% | -12.5% | Tier A+ |
| **RSI Divergence (Long)** | LONG | 45 | 62.2% | +0.71% | **1.73** | +17.9% | -4.3% | Tier A+ |
| **Mean Reversion (Long)** | LONG | 42 | 52.4% | +0.56% | **1.60** | +3.2% | -7.1% | Tier A+ |
| **RSI Divergence (Short)** | SHORT | 28 | 46.4% | +0.47% | **1.60** | +3.1% | -6.1% | Tier A+ |
| **Squeeze Breakout (Long)** | LONG | 134 | 44.8% | +0.40% | **1.45** | +15.9% | -7.5% | Tier A |
| **Trend Pullback (Long)** | LONG | 95 | 44.2% | +0.38% | **1.40** | +2.5% | -12.2% | Tier A |
| **VWAP Reversion (Long)** | LONG | 82 | 50.0% | +0.39% | **1.38** | +6.8% | -7.5% | Tier A |
| **Breakout Retest (Long)** | LONG | 278 | 43.5% | +0.31% | **1.32** | +11.2% | -15.9% | Tier A |
| **EMA Golden Cross (Long)** | LONG | 183 | 41.5% | +0.28% | **1.26** | +1.1% | -16.6% | Tier B+ |
| **Breakout Retest (Short)** | SHORT | 103 | 37.9% | +0.23% | **1.19** | -11.5% | -15.3% | Tier B+ |
| **Taker Pressure (Long)** | LONG | 250 | 51.2% | +0.16% | **1.17** | +16.6% | -20.4% | Tier B+ |
| **Mean Reversion (Short)** | SHORT | 251 | 42.6% | +0.15% | **1.14** | -4.8% | -17.8% | Tier B |
| **Volume Breakout (Long)** | LONG | 189 | 40.2% | +0.14% | **1.12** | -7.1% | -14.6% | Tier B |
| **Supertrend Regime (Long)** | LONG | 141 | 41.8% | +0.03% | **1.03** | -0.4% | -11.8% | Tier B |
| Oversold Dip Bounce (Long) | LONG | 318 | 39.3% | -0.06% | 0.96 | -8.4% | -27.6% | Tier C |
| VWAP Reversion (Short) | SHORT | 573 | 40.5% | -0.15% | 0.88 | -20.0% | -31.4% | Tier C |
| Taker Pressure (Short) | SHORT | 375 | 37.9% | -0.12% | 0.88 | -26.1% | -27.7% | Tier C |
| Momentum Continuation (Long) | LONG | 275 | 36.0% | -0.20% | 0.86 | -21.6% | -27.4% | Tier C |
| Squeeze Breakout (Short) | SHORT | 133 | 33.1% | -0.17% | 0.83 | -16.4% | -16.9% | Tier C |
| Momentum Continuation (Short) | SHORT | 116 | 34.5% | -0.33% | 0.74 | -17.1% | -20.1% | Tier C |
| Supertrend Regime (Short) | SHORT | 102 | 27.4% | -0.44% | 0.60 | -10.6% | -12.0% | Tier C |
| Trend Pullback (Short) | SHORT | 68 | 35.3% | -0.60% | 0.48 | -17.2% | -16.7% | Tier C |

### 4H Swing Benchmark (24-bar max hold, sorted by Profit Factor)

The UI defaults to this timeframe for swing trading. Trade counts below 30 are marked with `*` and should be treated as directional evidence only.

| Strategy | Direction | Trades | Win Rate (%) | Net Profit Factor | Alpha Tier |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Mean Reversion (Long)** | LONG | 11* | 72.7% | **7.15** | Tier A+ |
| **RSI Divergence (Long)** | LONG | 9* | 77.8% | **7.12** | Tier A+ |
| **VWAP Reversion (Long)** | LONG | 18* | 55.6% | **2.71** | Tier A+ |
| **RSI Divergence (Short)** | SHORT | 4* | 50.0% | **2.61** | Tier A+ |
| **Momentum Continuation (Long)** | LONG | 83 | 50.6% | **1.62** | Tier A+ |
| **Oversold Dip Bounce (Long)** | LONG | 95 | 51.6% | **1.60** | Tier A+ |
| **EMA Golden Cross (Long)** | LONG | 59 | 49.1% | **1.56** | Tier A+ |
| **Volume Breakout (Long)** | LONG | 59 | 45.8% | **1.48** | Tier A |
| **Supertrend Regime (Long)** | LONG | 33 | 42.4% | **1.46** | Tier A |
| **Taker Pressure (Short)** | SHORT | 47 | 53.2% | **1.32** | Tier A |
| **Failed Breakdown (Long)** | LONG | 18* | 44.4% | **1.22** | Tier B+ |
| **Squeeze Breakout (Short)** | SHORT | 33 | 45.5% | **1.21** | Tier B+ |
| **Mean Reversion (Short)** | SHORT | 57 | 40.4% | **1.01** | Tier B |
| Supertrend Regime (Short) | SHORT | 26* | 50.0% | 0.99 | Tier C |
| Trend Pullback (Short) | SHORT | 15* | 46.7% | 0.97 | Tier C |
| Trend Pullback (Long) | LONG | 22* | 45.5% | 0.87 | Tier C |
| VWAP Reversion (Short) | SHORT | 170 | 38.8% | 0.83 | Tier C |
| Squeeze Breakout (Long) | LONG | 24* | 37.5% | 0.62 | Tier C |
| Breakout Retest (Long) | LONG | 60 | 26.7% | 0.57 | Tier C |
| Momentum Continuation (Short) | SHORT | 25* | 32.0% | 0.55 | Tier C |
| Breakout Retest (Short) | SHORT | 18* | 44.4% | 0.43 | Tier C |
| Taker Pressure (Long) | LONG | 27* | 25.9% | 0.40 | Tier C |

### 1H Cross-Check (48-bar max hold)

Several strategies are materially stronger on 1H: **Failed Breakdown (Long)** 1.78 PF (n=73), **RSI Divergence (Long)** 1.73 PF (n=45), **Mean Reversion (Long)** 1.60 PF (n=42), **RSI Divergence (Short)** 1.60 PF (n=28), **Squeeze Breakout (Long)** 1.45 PF (n=134), and **Breakout Retest (Long)** 1.32 PF (n=278). Conversely, Momentum Continuation (Long) 0.86 PF, Oversold Dip Bounce (Long) 0.96 PF, and Taker Pressure (Short) 0.88 PF are weak on 1H; Mean Reversion (Long) is strong on both timeframes but has only 11 trades on 4H. Use the timeframe that matches the holding period.

> **Methodology & Caveats**: Results use cached enriched Binance candles for 8 pairs from 2026-04-07 to 2026-10-04, non-overlapping entries (`allow_overlap=False`), and no funding drag. The 1H run uses a 48-bar max hold; the 4H run uses 24 bars. The final third of the sample (Aug–Oct 2026) was strongly bullish, which inflates long-side Profit Factors in out-of-sample splits; the first two-thirds were choppier. Small-sample leaders (Failed Breakdown, RSI Divergence Short, Mean Reversion Long, RSI Divergence Long) need forward validation before live sizing; 4H trade counts below 30 are especially noisy.

### Run the Backtest Locally
```bash
python run_backtest.py
```

## Security Best Practices

- **Never hardcode API Keys**: Always read credentials from `.env` via `backend/config.py`.
- **Binance API Key Permissions**: For read-only screening, enable **only Read Info / Market Data** permissions on Binance. Disable Withdrawal permissions on your API key.
- **Git Verification**: Run `git status` before committing to confirm `.env` is un-tracked.

---

## License
This project is open source and available under the [MIT License](LICENSE).
