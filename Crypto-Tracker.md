# ₿ Crypto Tracker

Live crypto prices from three exchanges, with sparkline charts, portfolio tracking, and price alerts.

![Crypto](images/crypto.png)

## Features

- **Three exchanges** — CoinGecko, Binance, and Coinbase; pick your preferred source.
- **16 coins** — per-exchange coin selection.
- **7-day sparkline charts** — a quick visual of each coin's week.
- **Portfolio P&L** — track your holdings and profit/loss.
- **Price alerts** — per-coin above/below thresholds. Alerts are **one-shot**: a notification fires once when a price first enters an alert zone, then the threshold clears itself so it never rings again unless you re-add it.

## Notes

- The Rust backend caches API responses for 45 seconds and falls back to stale data on network errors, so the widget stays useful even when the network hiccups.
- Alert state is preserved across all exchanges, so switching exchanges never re-fires old alerts.

---

_Back to [[Home]] · See also [[Notifications]]_
