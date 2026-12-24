# Zerodha Kite Connect v3

Official docs: https://kite.trade/docs/connect/v3/

Base URL: `https://api.kite.trade`

```
X-Kite-Version: 3
Authorization: token <api_key>:<access_token>
```

## Login

There is no PIN or TOTP call. The user signs in on Zerodha's page.

1. Open `https://kite.zerodha.com/connect/login?v=3&api_key=<api_key>`
2. Zerodha sends the browser to your redirect URL with a `request_token`. It works once and lasts a few minutes.
3. `checksum` = SHA-256 of `api_key + request_token + api_secret`, in hex.
4. `POST /session/token` with form fields `api_key`, `request_token`, `checksum`.
5. Keep `access_token`. It ends at 6 AM the next day.

- To know which account came back, add `&redirect_params=` with a URL-encoded value such as `account%3Dmain`.
- Log out: `DELETE /session/token?api_key=...&access_token=...`
- Keep `api_secret` on the server only.

## Static IP

- Needed to place, modify and cancel orders since 1 April 2026.
- One IP is required and a second is optional. Set them in the Kite Connect developer console.
- Can be changed once per calendar week.
- IPv6 is allowed, according to Zerodha's replies on its developer forum.
- An IP can be linked to one developer account only. For immediate family, make separate apps under that one account and add each client ID.
- Order book, positions and the WebSocket work from any IP.

## Orders

| Action | Call |
|---|---|
| Place | `POST /orders/{variety}` |
| Modify | `PUT /orders/{variety}/{order_id}` |
| Cancel | `DELETE /orders/{variety}/{order_id}` |
| Order book | `GET /orders` |
| Order history | `GET /orders/{order_id}` |
| Trades | `GET /trades` |
| Trades of one order | `GET /orders/{order_id}/trades` |

Place and modify take **form fields**, not JSON:

```bash
curl -X POST https://api.kite.trade/orders/regular \
  -H "X-Kite-Version: 3" \
  -H "Authorization: token $API_KEY:$ACCESS_TOKEN" \
  -d tradingsymbol=SBIN -d exchange=NSE -d transaction_type=BUY \
  -d order_type=LIMIT -d quantity=1 -d product=MIS \
  -d validity=DAY -d price=500 -d tag=myapp001
```

| Field | Values |
|---|---|
| `variety` | `regular`, `amo`, `co`, `iceberg`, `auction` |
| `exchange` | `NSE`, `BSE`, `NFO`, `BFO`, `CDS`, `BCD`, `MCX` |
| `order_type` | `MARKET`, `LIMIT`, `SL`, `SL-M` |
| `product` | `CNC`, `NRML`, `MIS`, `MTF` |
| `validity` | `DAY`, `IOC`, `TTL` (with `validity_ttl` in minutes) |
| `trigger_price` | For `SL` and `SL-M` |
| `market_protection` | For `MARKET` and `SL-M`: a percent up to 100, or `-1` for automatic |
| `autoslice` | `true` splits a quantity above the freeze limit, at most 10 slices |
| `iceberg_legs` | 2 to 50, with `iceberg_quantity` |
| `tag` | Letters and digits, at most 20 |

- Equity symbols have no `-EQ`: use `SBIN`, not `SBIN-EQ`.
- Send `market_protection=-1` with market orders.
- With `autoslice`, some slices can fail while others go through. Check each one.

Statuses: `COMPLETE`, `REJECTED`, `CANCELLED`, `OPEN`. On the way: `VALIDATION PENDING`, `OPEN PENDING`, `TRIGGER PENDING`, `MODIFY PENDING`, `CANCEL PENDING`, `AMO REQ RECEIVED`.

## Account and market data

| What | Call |
|---|---|
| Profile | `GET /user/profile` |
| Funds | `GET /user/margins` |
| Positions | `GET /portfolio/positions` |
| Convert position | `PUT /portfolio/positions` |
| Holdings | `GET /portfolio/holdings` |
| Order margin | `POST /margins/orders` (JSON array) |
| Basket margin | `POST /margins/basket` (JSON array) |
| Charges | `POST /charges/orders` |
| Full quote | `GET /quote?i=NSE:SBIN` (up to 500) |
| OHLC | `GET /quote/ohlc?i=...` (up to 1000) |
| Last price | `GET /quote/ltp?i=...` (up to 1000) |
| Candles | `GET /instruments/historical/{instrument_token}/{interval}` |
| Instruments | `GET /instruments` or `/instruments/{exchange}` (CSV) |

- Repeat `i` for each instrument. An instrument with no data is left out of the reply.
- Download instruments once a day, around 8:30 AM. Store them by exchange + symbol, because tokens can be reused.

## GTT

| Action | Call |
|---|---|
| Create | `POST /gtt/triggers` |
| List | `GET /gtt/triggers` |
| Read, modify, delete | `GET`, `PUT`, `DELETE /gtt/triggers/{id}` |

Form fields; `condition` and `orders` hold JSON text:

```
type=single
condition={"exchange":"NSE","tradingsymbol":"SBIN","trigger_values":[501],"last_price":510}
orders=[{"exchange":"NSE","tradingsymbol":"SBIN","transaction_type":"BUY","quantity":1,"order_type":"LIMIT","product":"CNC","price":500}]
```

- `two-leg` is OCO: two `trigger_values`, lowest first, and two orders in the same order.
- Only `LIMIT` orders.
- Statuses: `active`, `triggered`, `disabled`, `expired`, `cancelled`, `rejected`, `deleted`.

## WebSocket

`wss://ws.kite.trade?api_key=<api_key>&access_token=<access_token>`

Up to 3 connections per API key and 3000 instruments per connection.

```json
{"a": "subscribe", "v": [408065]}
{"a": "mode", "v": ["ltp", [408065]]}
{"a": "unsubscribe", "v": [408065]}
```

| Mode | Packet |
|---|---|
| `ltp` | 8 bytes |
| `quote` | 44 bytes |
| `full` | 184 bytes, with depth |

Binary, **big endian**: 2 bytes packet count, then for each packet 2 bytes length and the packet. A 1 byte message is a heartbeat.

| Bytes | Field | | Bytes | Field |
|---|---|---|---|---|
| 0-4 | Instrument token | | 28-32 | Open |
| 4-8 | Last price | | 32-36 | High |
| 8-12 | Last quantity | | 36-40 | Low |
| 12-16 | Average price | | 40-44 | Close |
| 16-20 | Volume | | 44-48 | Last trade time |
| 20-24 | Total buy quantity | | 48-52 | Open interest |
| 24-28 | Total sell quantity | | 64-184 | Depth: 5 bids, then 5 offers |

- Prices are in paise: divide by 100. Currency (CDS) prices divide by 10,000,000.
- Each depth row is 12 bytes: quantity (4), price (4), orders (2), padding (2).
- Index packets are shorter and use a different layout.
- Order updates arrive on the same connection as text: `{"type": "order", "data": {...}}`.

## Limits

| Calls | Limit |
|---|---|
| Orders | 10 a second, 400 a minute, 5000 a day |
| Changes to one order | 25 |
| Quotes | 1 a second |
| Candles | 3 a second |
| Everything else | 10 a second |

## Errors

Failures carry `error_type` and `message`.

| Type or code | Meaning | Do this |
|---|---|---|
| `TokenException`, 403 | Login ended | Log in again |
| `InputException`, 400 | Bad field | Fix the order |
| `MarginException` | Not enough money | Lower the quantity |
| `HoldingException` | Not enough shares | Check holdings |
| `OrderException` | Order refused | Read the message |
| 429 | Too fast | Wait |
| `NetworkException`, 502, 503, 504 | Order system did not answer | **Check the order book before resending** |

## Sources

- https://kite.trade/docs/connect/v3/orders/
- https://kite.trade/docs/connect/v3/user/
- https://kite.trade/docs/connect/v3/gtt/
- https://kite.trade/docs/connect/v3/websocket/
- https://kite.trade/docs/connect/v3/market-quotes/
- https://kite.trade/docs/connect/v3/exceptions/
- https://support.zerodha.com/category/trading-and-markets/general-kite/kite-api/articles/static-ip
- https://kite.trade/forum/discussion/comment/52136/ (IPv6)
- Holdings, margin and position conversion calls: working code in the `executor` project
