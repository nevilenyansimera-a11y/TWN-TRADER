# TWN TRADER — Phase 1 public market monitor

## What this build does
- Responsive dashboard for phone and desktop.
- Connects to Deriv's public Options WebSocket endpoint.
- Requests `active_symbols` and attempts to match the five selected Volatility Index display names.
- Subscribes to live ticks for symbols successfully discovered.
- Displays latest quotes and feed status.
- Includes planning controls for timeframe and stake mode.

## What it does NOT do
- No Deriv login, OAuth, token handling, account balance access, proposals, purchases, or trade execution.
- No AI predictions or strategy signals yet.
- No guarantee all five names are returned exactly as expected by the current API; the UI reports a mismatch rather than guessing a symbol.

## Run
Serve this directory over HTTPS or localhost for best browser compatibility. Opening `index.html` directly may be restricted by browser security policy.

## Official references
- API overview: https://developers.deriv.com/docs/intro/api-overview/
- Public WebSocket: https://developers.deriv.com/docs/options/ws-public/
- Active symbols: https://developers.deriv.com/docs/data/active-symbols/
- Tick stream: https://developers.deriv.com/docs/data/ticks/
- Tick history and candle granularity: https://developers.deriv.com/docs/data/ticks-history/

## Next
Verify active symbol mapping, fetch historical tick/candle data, implement deterministic indicator calculations, and build backtesting. Demo authentication and order placement must be added only after separate review and explicit user authorization. OAuth tokens must never be exposed in frontend source code.
