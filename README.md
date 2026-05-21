# fincharts

A self-hosted, locally deployed charting platform for financial markets — built as a personal alternative to TradingView. Supports Indian (NSE/BSE) and global equities with premium indicators including Order Flow, Fair Value Gaps, Order Blocks, and full Point & Figure charting across all timeframes.

---

## Features

### Chart Types
- **Candlestick** — standard OHLCV candlestick charts across all timeframes (1m, 5m, 15m, 1h, 4h, 1d, 1w)
- **Point & Figure (P&F)** — custom-built P&F engine supporting:
  - 1-Minute and Daily (primary focus) and all other timeframes
  - Traditional, ATR-based, and percentage box sizing
  - 1×, 2×, 3× reversal
  - P&F price objectives (vertical and horizontal count)
  - Classic P&F patterns: Double/Triple Top/Bottom, Catapult, Spread Triple Top/Bottom

### Premium Indicators (Smart Money Concepts)
- **Fair Value Gap (FVG)** — bullish/bearish gap detection with mitigation tracking
- **Order Blocks** — last directional candle before significant move
- **Breaker Blocks** — invalidated order blocks that flip bias
- **Liquidity Sweeps** — equal highs/lows sweep detection
- **Displacement / Imbalance** — large candle body identification
- **ICT Kill Zones** — time-based session highlights (London, New York, Asia)

### Order Flow Suite
- **Volume Profile (VPVR)** — volume at price distribution overlay
- **VWAP + bands** — session and multi-session VWAP
- **Volume Delta** — estimated buy vs. sell pressure per bar
- **Market Profile (TPO)** — time-price opportunity distribution

### Standard Indicators
- Moving Averages (SMA, EMA, VWMA, Hull)
- RSI, MACD, Stochastic, ATR, Bollinger Bands
- Supertrend, Ichimoku

### Data Coverage
| Market | Exchange | Data Source |
|--------|----------|-------------|
| India — Equities | NSE, BSE | yfinance (delayed) / Zerodha Kite / Dhan / Upstox (real-time) |
| India — Futures/Options | NSE F&O | Zerodha Kite / Dhan |
| US Equities | NYSE, NASDAQ | yfinance (delayed) / Polygon.io / Alpaca (real-time) |
| European Equities | LSE, XETRA, Euronext | yfinance |
| Asian Equities | TSE, HKEX, SGX | yfinance |

### Workspace
- Multi-pane layout (main chart + indicator sub-panes)
- Split-screen multi-chart grid (2×1, 2×2, 3×1)
- Drawing tools: trendlines, rectangles, Fibonacci, pitchfork, horizontal ray
- Watchlist sidebar with sparklines
- Saved layouts and chart templates
- Price alerts (local desktop notification)
- Dark / light theme

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   Browser UI                    │
│         React + TypeScript + Vite               │
│   TradingView Lightweight Charts (OSS) + P&F    │
└─────────────────────┬───────────────────────────┘
                      │ REST / WebSocket
┌─────────────────────▼───────────────────────────┐
│                 FastAPI Backend                 │
│   Indicator Engine │ P&F Engine │ Data Fetcher  │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────┐
│               DuckDB (local)                    │
│   OHLCV (1m→1d) │ Tick Data │ Instruments      │
└─────────────────────────────────────────────────┘
```

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Zustand, React Query |
| Charts | TradingView Lightweight Charts (open source) |
| P&F Renderer | Custom React SVG/Canvas component |
| Backend | Python 3.12, FastAPI, Uvicorn |
| Database | DuckDB |
| Data (free) | yfinance |
| Data (real-time India) | Zerodha Kite Connect / Dhan HQ API |
| Data (real-time US) | Polygon.io / Alpaca |
| Packaging | Docker Compose |

---

## Storage Requirements

| Data Tier | Coverage | Estimated Size |
|-----------|----------|----------------|
| Daily OHLCV — NSE full universe (5,000 stocks, 10 years) | India daily | ~3–5 GB |
| Daily OHLCV — Global (5,000 stocks, 10 years) | US/EU/Asia daily | ~3–5 GB |
| 1-min OHLCV — Active watchlist (500 stocks, 2 years) | Intraday | ~30 GB |
| 1-min OHLCV — Broader universe (2,000 stocks, 2 years) | Intraday | ~120 GB |
| Tick data — 100 stocks, 1 year (optional) | Order flow | ~50–200 GB |
| Code + Docker images | | ~4–6 GB |
| **Recommended minimum** | Daily + 500-stock 1-min | **~50 GB** |
| **Comfortable setup** | Daily + 2,000-stock 1-min | **~150 GB** |

---

## Roadmap

### Phase 1 — Foundation
- [ ] Docker Compose project scaffold (frontend + backend + DuckDB)
- [ ] DuckDB schema: instruments, OHLCV (all timeframes), metadata
- [ ] `yfinance` data fetcher with daily scheduler
- [ ] NSE symbol list integration
- [ ] FastAPI: `/candles`, `/instruments/search`, `/instruments/list`
- [ ] Lightweight Charts candlestick rendering
- [ ] Symbol search + timeframe switcher UI

### Phase 2 — Point & Figure Engine
- [ ] Pure Python P&F algorithm (traditional, ATR, percentage box sizing)
- [ ] P&F from 1-minute data
- [ ] P&F from daily data
- [ ] Custom React SVG/Canvas P&F renderer
- [ ] P&F pattern detection (Double/Triple Top/Bottom, Catapult)
- [ ] P&F price objectives (vertical + horizontal count)

### Phase 3 — Order Flow Suite
- [ ] Volume Profile (VPVR) overlay
- [ ] VWAP + standard deviation bands
- [ ] Volume Delta per bar
- [ ] Market Profile / TPO chart

### Phase 4 — Premium Indicators
- [ ] Fair Value Gap detection and rendering
- [ ] Order Block detection
- [ ] Breaker Blocks
- [ ] Liquidity Sweep detection
- [ ] ICT Kill Zones (London, NY, Asia session highlights)
- [ ] Displacement / Imbalance detection

### Phase 5 — UI/UX & Multi-Chart
- [ ] Multi-pane layout with sub-indicators
- [ ] Split-screen multi-chart grid
- [ ] Drawing tools (trendlines, Fibonacci, rectangles, pitchfork)
- [ ] Watchlist sidebar with sparklines
- [ ] Saved layouts and templates
- [ ] Local price alerts + desktop notifications
- [ ] Dark / light theme

### Phase 6 — Real-Time Data
- [ ] WebSocket feed integration (Zerodha Kite / Dhan for India)
- [ ] Polygon.io / Alpaca for US real-time
- [ ] Live chart updates without refresh
- [ ] Real-time FVG and Order Block detection
- [ ] Market session status display

### Phase 7 — Advanced (Stretch)
- [ ] Stock screener (scan for FVG, OB, P&F breakouts)
- [ ] Multi-timeframe analysis panel (Daily + 1h + 15m, same stock)
- [ ] Backtesting engine integration
- [ ] Heatmap / correlation matrix view
- [ ] Export charts to PNG, data to CSV

---

## Getting Started

> Prerequisites: Docker Desktop, Git

```bash
# Clone the repo
git clone https://github.com/srkulkarni2412/fincharts.git
cd fincharts

# Start all services
docker compose up --build

# Open in browser
open http://localhost:3000
```

Configuration for broker API keys (Zerodha, Dhan, Polygon) is done via `.env` file — see `.env.example`.

---

## Data Sources Setup

### Free (No Account Required)
- `yfinance` is configured automatically — covers NSE, BSE, NYSE, NASDAQ, LSE, and more with 15–20 min delay.

### Real-Time India
- **Zerodha Kite Connect:** Requires a Zerodha trading account + Kite Connect subscription (~₹2,000/month)
- **Dhan HQ API:** Requires a Dhan trading account (free API access for account holders)
- **Upstox API:** Requires an Upstox trading account (free API access)

### Real-Time US/Global
- **Polygon.io:** Free tier available (15-min delay), paid plans from $29/month for real-time
- **Alpaca:** Free tier with market data for US equities

---

## Project Structure

```
fincharts/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI route handlers
│   │   ├── core/         # Config, database, scheduler
│   │   ├── data/         # yfinance, broker API fetchers
│   │   ├── indicators/   # FVG, OB, Order Flow engines
│   │   └── pnf/          # Point & Figure algorithm
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/   # Chart, Watchlist, Toolbar
│   │   ├── charts/       # Lightweight Charts wrappers + P&F renderer
│   │   ├── hooks/        # Data fetching hooks
│   │   └── store/        # Zustand state
│   ├── Dockerfile
│   └── package.json
├── data/                 # DuckDB database files (gitignored)
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## License

MIT — personal use and modification encouraged.
