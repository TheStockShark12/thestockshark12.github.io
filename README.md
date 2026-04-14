# thestockshark12.github.io
# StockShark

  Independent trader building personal trading automation and research tools
  for US equity markets.

  ## Focus

  - **Momentum trading** — daily scanner for US common stocks, watchlist
    management, and real-time price alerts.
  - **CEF / BDC research** — closed-end fund and business development company
    discount, coverage, and catalyst analysis.
  - **Automation** — data ingestion pipelines, scheduled scans, and
    alert delivery to Discord.

  ## Current project — Momentum Dashboard

  A personal momentum trading dashboard built on top of an existing daily
  scanner. Displays each day's momentum and base-breakout candidates in a
  sortable browser, lets me flag tickers to a persistent watchlist, shows
  live charts and Benzinga press releases for each flagged symbol, and
  fires Discord price alerts from a background worker.

  The dashboard is single-user, runs locally on my trading workstation, and
  is accessed from my own devices via Tailscale — it is not a public or
  commercial product.

  ### Stack

  - **Frontend:** Next.js 15 (App Router) + TypeScript, deployed locally
  - **Charts:** TradingView Charting Library (pending approval) with a
    custom datafeed adapter
  - **Market data:** Polygon.io real-time US equities (WebSocket + REST)
  - **News:** Benzinga press releases via WebSocket, persisted to PostgreSQL
  - **Persistence:** PostgreSQL (historical bars, scan results, news) +
    local SQLite (watchlist and alert state)
  - **Delivery:** Discord webhooks for alert notifications
  - **Scheduling:** launchd daemons

  ## Contact

  GitHub: [@TheStockShark12](https://github.com/TheStockShark12)
