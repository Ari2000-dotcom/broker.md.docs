# Angel One SmartAPI

Official docs: https://smartapi.angelone.in/docs (needs a normal browser)

> **Where this comes from:** the official docs could not be read automatically. Endpoints, fields and limits below come from
> working code in the `executor` project. The IP rules come from Angel One's notices. Check a limit in the docs before relying on it.

## Base URLs

| URL | Network |
|---|---|
| `https://apiconnect.angelone.in` | IPv4 |
| `https://apiconnect-v2.angelone.in` | Has an IPv6 address (checked in DNS on 24 Dec 2026) |

Paths are the same on both.

## Headers

```
Content-Type: application/json
Accept: application/json
X-UserType: USER
X-SourceID: WEB
X-ClientLocalIP: <local ip>
X-ClientPublicIP: <public ip>
X-MACAddress: <mac>
X-PrivateKey: <api key>
Authorization: Bearer <jwtToken>      (after login)
```

## Login

`POST /rest/auth/angelbroking/user/v1/loginByPassword`

```json
{"clientcode": "A123456", "password": "<PIN>", "totp": "123456"}
```

`data` returns `jwtToken`, `refreshToken` and `feedToken` (for the price WebSocket).

- Renew: `POST /rest/auth/angelbroking/jwt/v1/generateTokens` with `{"refreshToken": "..."}`
- Log out: `POST /rest/secure/angelbroking/user/v1/logout` with `{"clientcode": "..."}`
- Everyone is logged out at midnight.

## Static IP

- Needed for place, modify and cancel, and for GTT create, modify and cancel.
- Primary IP, plus an optional secondary IP as backup.
- Can be changed once per calendar week.
- One IP belongs to one client. Family sharing needs a written request to Angel One.

### Is IPv6 accepted?

**Unclear. Test it on your own API key before buying an IPv6 address.**

- The `v2` host has an IPv6 address.
- An Angel One forum admin wrote that IPv6 is in beta and would be rolled out to everyone (no date shown).
- An earlier admin notice, and third-party guides from late 2026, say only IPv4 can be registered.

## Orders

| Action | Call |
|---|---|
| Place | `POST /rest/secure/angelbroking/order/v1/placeOrder` |
| Modify | `POST /rest/secure/angelbroking/order/v1/modifyOrder` |
| Cancel | `POST /rest/secure/angelbroking/order/v1/cancelOrder` |
| Order book | `GET /rest/secure/angelbroking/order/v1/getOrderBook` |
| Trade book | `GET /rest/secure/angelbroking/order/v1/getTradeBook` |
| One order | `GET /rest/secure/angelbroking/order/v1/details/<uniqueorderid>` |

Place:

```json
{
  "variety": "NORMAL",
  "tradingsymbol": "SBIN-EQ",
  "symboltoken": "3045",
  "transactiontype": "BUY",
  "exchange": "NSE",
  "ordertype": "LIMIT",
  "producttype": "INTRADAY",
  "duration": "DAY",
  "price": "500.00",
  "squareoff": "0",
  "stoploss": "0",
  "quantity": "1",
  "ordertag": "myapp001"
}
```

| Field | Values |
|---|---|
| `variety` | `NORMAL`, `STOPLOSS`, `AMO`, `ROBO` |
| `exchange` | `NSE`, `BSE`, `NFO`, `BFO`, `MCX`, `NCO` |
| `ordertype` | `MARKET`, `LIMIT`, `STOPLOSS_LIMIT`, `STOPLOSS_MARKET` |
| `producttype` | `INTRADAY`, `DELIVERY`, `CARRYFORWARD`, `MARGIN`, `BO` |
| `duration` | `DAY`, `IOC` |

- Stop loss orders use variety `STOPLOSS` and need `triggerprice`.
- Market orders need `price` 0.
- `ordertag` must be under 20 characters.
- For F&O, `quantity` is lots x lot size.
- Angel One's 2026 notice says market and IOC orders are not allowed for algo trading. A forum reply says market orders become limit orders with price protection. Use `LIMIT`.
- Modify sends the same fields plus `orderid`. Cancel sends `{"variety": "...", "orderid": "..."}`, using the variety shown in the order book.

Success gives `status: true` with `data.orderid` and `data.uniqueorderid`.

## Account and market data

| What | Call |
|---|---|
| Profile | `GET /rest/secure/angelbroking/user/v1/getProfile` |
| Funds | `GET /rest/secure/angelbroking/user/v1/getRMS` |
| Positions | `GET /rest/secure/angelbroking/order/v1/getPosition` |
| Holdings | `GET /rest/secure/angelbroking/portfolio/v1/getAllHolding` |
| Convert position | `POST /rest/secure/angelbroking/order/v1/convertPosition` |
| Last price | `POST /rest/secure/angelbroking/order/v1/getLtpData` |
| Quotes and depth | `POST /rest/secure/angelbroking/market/v1/quote` (50 instruments a call) |
| Margin | `POST /rest/secure/angelbroking/margin/v1/batch` |

Quote body: `{"mode": "FULL", "exchangeTokens": {"NSE": ["3045"]}}`

Instrument list: https://margincalculator.angelone.in/OpenAPI_File/files/OpenAPIScripMaster.json

## GTT

`POST /rest/secure/angelbroking/gtt/v1/` + `createRule`, `modifyRule`, `cancelRule`, `ruleDetails` or `ruleList`

```json
{
  "tradingsymbol": "SBIN-EQ", "symboltoken": "3045", "exchange": "NSE",
  "transactiontype": "BUY", "producttype": "DELIVERY",
  "price": 500, "triggerprice": 501, "qty": 1, "disclosedqty": 0, "timeperiod": 365
}
```

- The official docs promise GTT only for NSE and BSE with Delivery or Margin.
- OCO adds `gttType: "OCO"`, `stoplossprice` and `stoplosstriggerprice`. These came from a forum reply, so read the rule back after creating it.

## WebSockets

### Prices: `wss://smartapisocket.angelone.in/smart-stream`

Headers: `Authorization`, `x-api-key`, `x-client-code`, `x-feed-token`

```json
{"correlationID": "abc1234567", "action": 1,
 "params": {"mode": 1, "tokenList": [{"exchangeType": 1, "tokens": ["3045"]}]}}
```

- `action`: 1 subscribe, 0 unsubscribe. `mode` 1 is last price only.
- `exchangeType`: 1 NSE, 2 NFO, 3 BSE, 4 BFO, 5 MCX, 7 CDS.
- Send the text `ping` at least every 30 seconds.
- Limits: 3 connections per client code, 1000 tokens.
- Binary, little endian: byte 0 mode, byte 1 exchange type, bytes 2-26 token (null ended), bytes 43-46 last price in paise.

### Order updates: `wss://tns.angelone.in/smart-order-update`

Header: `Authorization: Bearer <jwtToken>`. Ping every 10 seconds. 3 connections per client code.

| `order-status` | Meaning | | `order-status` | Meaning |
|---|---|---|---|---|
| AB00 | Connected | | AB06 | AMO received |
| AB01 | Open | | AB07 | AMO cancelled |
| AB02 | Cancelled | | AB08 | AMO change received |
| AB03 | Rejected | | AB09 | Pending |
| AB04 | Modified | | AB10 | Waiting for trigger |
| AB05 | Completed | | AB11 | Change pending |

## Limits

| Calls | Limit |
|---|---|
| Place + modify + cancel | 9 a second, 500 a minute, 1000 an hour |
| Order book, trade book, positions, holdings | about 1 a second each |

## Common errors

| Code | Meaning | Do this |
|---|---|---|
| AG8001, AG8002, AG8003 | Login invalid, expired or missing | Renew the token or log in |
| AG8004 | API key not accepted | Check the key |
| AG7002 | IP not registered | Check the outgoing IP |
| AB1000 | Wrong client code or PIN | Stop retrying, the account can lock |
| AB1010 | Session expired | Log in |
| AB1004, AB2001 | Fault at Angel One | **Check the order book before resending** |
| AB1009, AB1018 | Instrument not found | Refresh the instrument list |
| AB1012 | Product not allowed | Change the product |
| AB1013 | Order not found | Refresh the order book |
| AB4008 | Tag too long | Keep it under 20 characters |

## Sources

- https://www.angelone.in/news/market-updates/what-s-changing-in-angel-one-s-smartapi-access-from-april-1-2026
- https://smartapi.angelone.in/smartapi/forum/topic/5352/static-ip-based-api-keys-now-live-old-flow-still-supported-temporarily
- https://smartapi.angelone.in/smartapi/forum/user/admin/posts
