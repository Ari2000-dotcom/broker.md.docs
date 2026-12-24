# Broker API docs

Short working notes for three Indian broker APIs, written for building a trading terminal.
Last checked: 24 December 2026. These are unofficial; the broker's own docs always win.

| File | Broker | Official docs |
|---|---|---|
| [angel-one.md](angel-one.md) | Angel One SmartAPI | https://smartapi.angelone.in/docs |
| [zerodha-kite.md](zerodha-kite.md) | Zerodha Kite Connect v3 | https://kite.trade/docs/connect/v3/ |
| [kotak-neo.md](kotak-neo.md) | Kotak Neo Trade API | https://github.com/Kotak-Neo/kotak-neo/tree/main/docs |

## Side by side

| | Angel One | Zerodha | Kotak Neo |
|---|---|---|---|
| Login | Client code + PIN + TOTP | Browser login, then token exchange | TOTP, then MPIN |
| Base URL | Fixed | Fixed | Given at login (`baseUrl`) |
| Order body | JSON | Form fields | One form field `jData` holding JSON |
| Session ends | Midnight | 6 AM next day | On token expiry or access token reset |
| Order calls per second | 9 | 10 | 10 (all APIs) |
| Static IP for orders | Yes | Yes | Yes, and log in from the same IP |
| Registered IPs | Primary + secondary | 1 or 2 | Primary + secondary |
| IPv6 static IP | **Unclear, see file** | Yes | Yes |
| GTT in the API | Yes | Yes | None found |
| Order updates | Separate WebSocket | Same WebSocket as prices | Separate WebSocket |

## Same thing, different names

| Meaning | Angel One | Zerodha | Kotak Neo |
|---|---|---|---|
| Intraday | `INTRADAY` | `MIS` | `MIS` |
| Delivery | `DELIVERY` | `CNC` | `CNC` |
| F&O overnight | `CARRYFORWARD` | `NRML` | `NRML` |
| Margin funding | `MARGIN` | `MTF` | `MTF` |
| Limit | `LIMIT` | `LIMIT` | `L` |
| Market | `MARKET` | `MARKET` | `MKT` |
| Stop loss limit | `STOPLOSS_LIMIT` | `SL` | `SL` |
| Stop loss market | `STOPLOSS_MARKET` | `SL-M` | `SL-M` |
| Buy / Sell | `BUY` / `SELL` | `BUY` / `SELL` | `B` / `S` |
| NSE F&O | `NFO` | `NFO` | `nse_fo` |
| BSE F&O | `BFO` | `BFO` | `bse_fo` |

## Rules for every broker

1. **Never resend an order just because the reply was lost.** Read the order book first. Send a unique tag so the order can be found.
2. **An order number is not a fill.** Follow the order book or the order WebSocket.
3. **Static IP covers order calls** (from 1 April 2026). Quotes, books and WebSockets work from any IP.
4. **Prefer limit orders.** Market orders over the API are refused or turned into protected limit orders.
5. **Download the instrument list every trading day.** Tokens can be reused after expiry.
6. **Never commit** API keys, PINs, TOTP secrets or access tokens.
