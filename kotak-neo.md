# Kotak Neo Trade API

Official docs: https://github.com/Kotak-Neo/kotak-neo/tree/main/docs

## The three credentials

| Name | From | Used for |
|---|---|---|
| Access token | Neo app: More > Trade API > your application | Login, quotes, instrument files |
| Session token (`Auth`) | Second login call | Orders, reports, portfolio |
| Session id (`Sid`) | Second login call | Same calls as `Auth` |

Send the access token as it is, **without** `Bearer`. Resetting it ends every session at once.

## Login

Register TOTP once in the API dashboard. Both calls go to `https://mis.kotaksecurities.com` with these headers:

```
Authorization: <access token>
neo-fin-key: neotradeapi
Content-Type: application/json
```

**1. TOTP** - `POST /login/1.0/tradeApiLogin`

```json
{"mobileNumber": "+919999999999", "ucc": "<client code>", "totp": "123456"}
```

Returns a view `token` and `sid`.

**2. MPIN** - `POST /login/1.0/tradeApiValidate`, adding headers `sid` and `Auth` from step 1

```json
{"mpin": "<6 digit MPIN>"}
```

Returns `token`, `sid`, `baseUrl`, `feedUrl` and `rtUrl`. **Every later call goes to `baseUrl`.** Do not hard-code it.

## Static IP

- Checked on place, modify and cancel only.
- **Log in from the same IP that sends the orders.** The session is tied to it, so with a proxy, send the login through the proxy too.
- Primary and secondary IP. IPv4 and IPv6 both work.
- Can be changed once every 7 days. Log in again after a change.
- Up to 10 family members can share one IP.

| `stCode` | Meaning |
|---|---|
| 100008 | IP not registered |
| 1037 | Logged in from a different IP |

## Orders

Headers for orders, reports and portfolio:

```
Auth: <session token>
Sid: <session sid>
neo-fin-key: neotradeapi
Content-Type: application/x-www-form-urlencoded
```

| Action | Call |
|---|---|
| Place | `POST /quick/order/rule/ms/place` |
| Modify | `POST /quick/order/vr/modify` |
| Cancel | `POST /quick/order/cancel` |
| Order book | `GET /quick/user/orders` |
| One order | `GET /quick/user/orders/<order no>` |
| Order history | `POST /quick/order/history` with `{"nOrdNo": "..."}` |
| Trades | `GET /quick/user/trades` |

The body is one form field, `jData`, holding JSON text:

```bash
curl -X POST "$BASE_URL/quick/order/rule/ms/place" \
  -H "Auth: $AUTH" -H "Sid: $SID" -H "neo-fin-key: neotradeapi" \
  --data-urlencode 'jData={"am":"NO","dq":"0","es":"nse_cm","mp":"0","pc":"MIS","pf":"N","pr":"500","pt":"L","qt":"1","rt":"DAY","tp":"0","ts":"SBIN-EQ","tt":"B"}'
```

| Field | Meaning | Values |
|---|---|---|
| `am` | After market order | `YES`, `NO` |
| `dq` | Disclosed quantity | `0` for none |
| `es` | Segment | `nse_cm`, `bse_cm`, `nse_fo`, `bse_fo`, `mcx_fo`, `cde_fo`, `nse_com` |
| `mp` | Market protection | `0` |
| `pc` | Product | `NRML`, `CNC`, `MIS`, `MTF` |
| `pf` | Portfolio flag | `N` |
| `pr` | Price | `0` for market |
| `pt` | Order type | `L`, `MKT`, `SL`, `SL-M` |
| `qt` | Quantity | Multiple of the lot size |
| `rt` | Validity | `DAY`, `IOC` |
| `tp` | Trigger price | `0` if unused |
| `ts` | Trading symbol | `pTrdSymbol` in the instrument file |
| `tt` | Side | `B`, `S` |
| `ig` | Your own tag | Used by the `executor` code, not in the official table |

- All values are strings.
- Modify uses the same fields plus `no` (order number), `tk` (token) and `dd` (`NA`). Validity is `vd` instead of `rt`.
- Cancel is `{"on": "<order no>", "am": "NO"}`. For an AMO send `"am": "YES"` and add `ts`.
- Bracket and cover orders ended on 1 April 2026.
- Market orders become limit orders a set distance from the last price. Options with no last price are rejected.

Success: `{"nOrdNo": "...", "stat": "Ok", "stCode": 200}`. Failure: `stat` is `Not_Ok`, with the reason in `emsg` or `errMsg`.

**Check `stat`, not only the HTTP status.** An empty book can also come back as a "no data" error.

## Account

| What | Call |
|---|---|
| Positions | `GET /quick/user/positions` |
| Holdings | `GET /portfolio/v1/holdings` |
| Funds | `POST /quick/user/limits` with `{"seg":"ALL","exch":"ALL","prod":"ALL"}` |
| Margin for an order | `POST /quick/user/check-margin` |

Net quantity = `cfBuyQty + flBuyQty - cfSellQty - flSellQty` (`cf` is carried forward, `fl` is today).

## Market data

These need only `Authorization: <access token>`.

| What | Call |
|---|---|
| Quotes | `GET /script-details/1.0/quotes/neosymbol/nse_cm\|11536/ltp` |
| Instrument files | `GET /script-details/1.0/masterscrip/file-paths` |
| Expiries | `GET /market-data/1.0/watchlist/expiries?underlying=NIFTY&exchange=nse_fo` |
| Option chain | `GET /market-data/1.0/watchlist/option-chain?underlying=NIFTY&exchange=nse_fo` |
| Candles | `GET /market-data/1.0/historical/details?neosymbol=...&fromdate=...&todate=...&interval=5min` |

- Quote filters: `all`, `ltp`, `ohlc`, `depth`, `oi`, `52W`, `circuit_limits`, `scrip_details`. Separate instruments with commas.
- Index names are case sensitive: `nse_cm|Nifty 50`.
- Instrument file columns: `pSymbol` is the token, `pTrdSymbol` the order symbol, `lLotSize` the lot size, `lExpiryDate` the expiry.
- **Expiry dates:** for `nse_fo` and `cde_fo` add 315511200 to `lExpiryDate` to get a normal epoch time. For `mcx_fo` and `bse_fo` use it as it is.

| Candle | Longest range per call |
|---|---|
| `1min`, `3min`, `5min` | 30 days |
| `10min`, `15min` | 60 days |
| `30min`, `60min` | 90 days |
| `D`, `W` | 180 days |

## WebSockets

### Order and position updates: `wss://<baseUrl host>/realtime`

Send this first. It is plain text, **not JSON**:

```
{type:cn,Authorization:<session token>,Sid:<session sid>,src:WEB}
```

Messages then have `type` `order` or `position`.

### Prices: `feedUrl` from login, with `https` changed to `wss`

Send first:

```json
{"user": "<client code>", "auth": "<session sid>", "format": "native_batch",
 "source": "NEOTRADEAPI", "sdk_version": 1.1, "sdk_date": "<date>"}
```

`message_code` 1117 means logged in, 1120 means refused. Save the price `divider` of each exchange from the reply.

```json
{"event": "subscribeScrips", "inputtoken": "nse_cm|11536,nse_fo|49081"}
```

| Data | Subscribe event |
|---|---|
| Last price | `subscribeScripsLite` |
| Best bid and ask | `subscribeScrips` |
| Depth | `subscribeDepth` |
| Index | `subscribeIndices` |

- At most 3000 instruments at once.
- Binary, little endian. One frame holds several packets; the first 2 bytes of each are its full length.
- Real price = raw value / divider (usually 100).
- After a reconnect, log in and subscribe again.
- Full packet layout: https://github.com/Kotak-Neo/kotak-neo/blob/main/docs/market-data-apis/websocket.md

## Limits

10 requests a second across the APIs.

## Common errors

| Code | Meaning | Do this |
|---|---|---|
| 401, 1003 | Session invalid or ended | Log in again |
| 1005 | Internal error | **Check the order book before resending** |
| 1006 | Wrong segment | Check `es` |
| 1007 | Symbol not found | Refresh the instrument file |
| 1009 | Wrong quantity | Use whole lots |
| 424 | Kotak backend problem | Wait. For orders, check the book first |
| 429 | Too fast | Wait |

Kotak's own examples also show 1006 with other messages, so read `emsg` as well.

## Not found in Kotak's docs

GTT orders and position conversion. Use the Neo app for these.
