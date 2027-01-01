---
exchange: gateio
source_url: https://www.gate.com/docs/developers/crossex/ws/en
api_type: WebSocket
updated_at: 2027-01-01 19:00:54.261835
---

# CrossEx WebSocket v1.0.0

* Python 
  * Shell 

v1.0.0 · Stable


CrossEx provides a simple and powerful Websocket API to integrate trading status into your business or application.

##  Server URL

  * Production: 
    * Public Market: wss://api.gateio.ws/ws/crossex/public
    * Private Push: wss://api.gateio.ws/ws/crossex
    * Prediction Market Private Push: wss://crossex-fund-api.gateio.ws/ws
  * Heartbeat: Clients should send a protocol-level Ping frame at least once every 30 seconds. Public connections also accept a text frame containing `ping` and reply with a `pong` text frame. Private connections also support an application-level heartbeat.
  * Private connection limit: Up to 20 connections per UID and channel.
  * Public connection limits are configured on the server. By default, each IP can open up to 100 connections and perform up to 60 operations per minute. Each connection can subscribe to up to 1,000 trading pairs per channel.

##  Changelog

**Dec 23 2026**

  1. Added WebSocket updates for prediction market orders, trades, positions, and assets, as well as support for placing and canceling orders.

**Oct 12 2026**

  1. CrossEx adds market data, order, and security position updates for stocks and ETFs in the US, Hong Kong, South Korean, and Japanese markets
  2. Added the security position subscription channel (`security_position`)

**Sep 15 2026**

  1. CrossEx adds support for LIGHTER exchange

**Aug 27 2026**

  1. Error responses now include the `label` field, consistent with REST API responses

**Aug 11 2026**

  1. Added Hyperliquid isolated margin support to CrossEx, including changing the margin mode and adding or reducing isolated margin
  2. CrossEx Convert now supports USDC on Hyperliquid and can also be used to repay liabilities

**Jul 15 2026**

  1. Added the batch order cancellation API channel (`batch_cancel_orders`)

**Jul 9 2026**

  1. Added the ADL rank subscription channel (`adl_rank`), providing both the native exchange ADL rank and the CrossEx ADL rank

**Jul 2 2026**

  1. CrossEx adds support for DERIBIT exchange

**Jun 9 2026**

  1. CrossEx adds support for HYPERLIQUID exchange

**May 19 2026**

  1. CrossEx adds support for KRAKEN exchange

**Mar 24 2026**

  1. Added Ticker subscription channel (ticker) for spot/futures ticker updates from major exchanges
  2. Added Public Trade subscription channel (trade) for tick-by-tick trade updates from major exchanges
  3. Added Kline subscription channel (kline_x) supporting multiple intervals: 1m/5m/15m/30m/1h/4h/1d
  4. Added Futures Funding Rate subscription channel (funding_rate) for futures funding rate updates
  5. Added Futures Open Interest subscription channel (open_interest) for futures open interest updates (excluding BINANCE)

**Mar 12 2026**

  1. CrossEx adds support for BYBIT exchange

**Feb 27 2026**

  1. Added public market data push, including last trade price, index price, mark price
  2. Added incremental order book depth and full order book depth subscriptions

**Jan 21 2026**

  1. Added channel for complete position closing
  2. Added connection limit description
  3. Added rate limit descriptions for all APIs

**Jan 19 2026**

  1. Added margin position subscription/unsubscription
  2. Added margin interest subscription/unsubscription
  3. Added modify spot margin leverage

##  Websocket API Overview

###  Events

Authenticate before using the private prediction market connection. Subscribe to `prediction_order` for orders, `prediction_trades` for trades, `prediction_position` for positions, and `asset` for balances. Use the `api` event to place or cancel orders.

Each common channel (e.g., order, asset, etc.) supports 2 different event messages:

  1. **`subscribe`** (**Recommended**)

Subscribe to receive new data pushes from the server.

  2. **`unsubscribe`**

If unsubscribed, the server will not send new data pushes.

###  Request Parameters

Public connections subscribe to and unsubscribe from market data. The `payload` is an array of trading pairs. Private connections also support login, trading requests, and application-level heartbeats.

Use the full `symbol` returned by the REST trading pair lookup. Aster futures use `ASTER_FUTURE_{Base}_{Counter}`. Hyperliquid HIP-3 symbols may include a DEX prefix, for example `HYPERLIQUID_FUTURE_xyz:XYZ100_USDC`.

Request ParametersName | Type | Required | Description  
---|---|---|---  
`time` | Integer | See each channel | Request timestamp in seconds. Required on private connections.  
`channel` | String | See each channel | Request channel. May be omitted for login.  
`event` | String | Required | Request event. See each channel for supported values.  
`payload` | Array/Object/String | See each channel | Subscription, authentication, or trading parameters.  
`request_id` | String | Optional | Optional request ID for private connections, up to 128 characters. See each channel for requests that echo it.  
  
###  Push Parameters

`time` and `time_ms` are timestamps in seconds and milliseconds, respectively. The fields to read depend on the connection type and event.

Push ParametersMessage | `event` | Data and outcome  
---|---|---  
Public market data subscription or unsubscription acknowledgment | `subscribe` / `unsubscribe` | `result.status` is `success` or `failed`. See `error.code` and `error.message` for failure details.  
Public market data update | `update` | Market data is in `result`. If initial data is available after a successful subscription, it is also sent as an `update` event.  
Private request acknowledgment | Matches the request event | `result.code` is a string. `"100000"` indicates success. See `result.message` and, when available, `result.label` for failure details. Response data for the specific request is in `payload`.  
Private data push | `subscribe` | Business data such as orders, trades, and positions is in `payload`.  
  
###  Errors

The following values are private WebSocket `result.code` values. For public market data errors, see Public Market Data Error Codes.

ErrorsCode | Message  
---|---  
`100001` | `Parameter missing or invalid`  
`100002` | `Not logged in`  
`100003` | `Connection limit reached`  
`100004` | `Timeout`  
`100005` | `Operation failed`  
`100006` | `Login failed`  
`100007` | `Network error, please try again later`  
  
##  Authentication

WARNING

Note: The GateAPIv4 key pair you use must have at least CrossEx read permissions enabled. If IP whitelisting is enabled for the key, your outbound IP address must be in the key's IP whitelist.

If the channel is private, for example, the client request needs to carry authentication information. For example: the `order` channel to retrieve user order updates.

Authentication is sent through the `payload` field in the request body, formatted as follows:

Name | Type | Description  
---|---|---  
`method` | String | Authentication method: `api_key`  
`api_key` | String | apiKey value  
`sign` | String | Signature result  
  
WebSocket authentication uses the same signature calculation method as Gate APIv4 API, i.e. `HexEncode(HMAC_SHA512(secret, signature_string))`, but with the following differences:

  1. Signature string concatenation method: `channel=<channel>&event=<event>&time=<time>`, where `<channel>`, `<event>`, `<time>` correspond to the request information
  2. Authentication information is sent in the `payload` field of the request body.

You can log in to your account to obtain the api_key and secret for your CrossEx account.
    
    
    # example WebSocket signature calculation implementation in Python
    import hmac, hashlib, json, time
    
    
    def gen_sign(channel, event, timestamp):
        # GateAPIv4 key pair
        api_key = 'YOUR_API_KEY'
        api_secret = 'YOUR_API_SECRET'
    
        s = 'channel=%s&event=%s&time=%d' % (channel, event, timestamp)
        sign = hmac.new(api_secret.encode('utf-8'), s.encode('utf-8'), hashlib.sha512).hexdigest()
        return {'method': 'api_key', 'api_key': api_key, 'sign': sign}
    
    
    request = {
        'time': int(time.time()),
        'event': 'login',
        'payload': {
            'method': 'api_key',
            'api_key': 'YOUR_API_KEY',
            'sign': gen_sign('', 'login', int(time.time()))['sign']
        }
    }
    print(json.dumps(request))
    

#  Authentication

**» event** : login

**» method** : api_key

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event login  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» method | body | string | Required | Authentication method  
»» api_key | body | string | Required | api key  
»» sign | body | string | Required | Signature  
  
##  Response Data Structure

Response Data StructureName | Type | Required | Constraint | Description  
---|---|---|---|---  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» conn_id | string | Required | none | Connection ID  
» result | object | Required | none | Login result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "login",
      "request_id": "request-1",
      "payload": {
        "method": "api_key",
        "api_key": "0d5245a5d8be8ac0e96ed8aaa47386cf",
        "sign": "568e694ebf998fc0e9a26ab26c8cb962d8649fd61fbfc61f068251ae8169f00066b3205bb2491c1625e111f18c4bf1e6bcf8d3fd519eaea8b7335edea960eee2"
      }
    }
    

Response example
    
    
    {
      "event": "login",
      "request_id": "request-1",
      "payload": {
        "conn_id": "644ff57f-add4-407a-97aa-b654c4ede839"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168928
    }
    

#  Private Connection Heartbeat

The private WebSocket supports an application-level heartbeat. Send `event=ping`, `channel=crossex.ping`, and the current timestamp in seconds. You can send this heartbeat before authentication and omit `payload`. This request refreshes the connection's activity timestamp.

Request example
    
    
    {
      "time": 1795392000,
      "event": "ping",
      "channel": "crossex.ping"
    }
    

Response example
    
    
    {
      "time": 1795392000,
      "time_ms": 1795392000000,
      "event": "ping",
      "channel": "crossex.pong",
      "result": {
        "code": "100000",
        "message": "success"
      }
    }
    

#  Last Price Subscription

`last_price`

The last price channel provides real-time last trade price updates from major exchanges for spot/margin and futures trading pairs.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscribe all not supported  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : last_price

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "last_price",
      "payload": [
        "BINANCE_SPOT_BTC_USDT",
        "OKX_FUTURE_BTC_USDT",
        "GATE_FUTURE_ETH_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Note  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» lp | string | Required | none | Last price | LastPrice  
  
Push example
    
    
    {
      "time": 1771988975,
      "channel": "last_price",
      "event": "update",
      "result": {
        "s": "BINANCE_SPOT_BTC_USDT",
        "lp": "65873.49000000"
      },
      "time_ms": 1771988975033
    }
    

#  Index Price Subscription

`index_price`

The index price channel provides real-time index price updates from major exchanges for spot margin trading pairs.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscribe all not supported  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : index_price

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "index_price",
      "payload": [
        "BINANCE_MARGIN_BTC_USDT",
        "OKX_MARGIN_BTC_USDT",
        "GATE_MARGIN_ETH_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Note  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» ip | string | Required | none | Index price | IndexPrice  
  
Push example
    
    
    {
      "time": 1771990104,
      "channel": "index_price",
      "event": "update",
      "result": {
        "s": "BINANCE_MARGIN_BTC_USDT",
        "ip": "65590.40739130"
      },
      "time_ms": 1771990104116
    }
    

#  Mark Price Subscription

`mark_price`

The mark price channel provides real-time mark price updates from major exchanges for spot margin trading pairs.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscribe all not supported  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : mark_price

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "mark_price",
      "payload": [
        "BINANCE_FUTURE_BTC_USDT",
        "OKX_FUTURE_BTC_USDT",
        "GATE_FUTURE_ETH_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Note  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» mp | string | Required | none | Mark price | MarkPrice  
  
Push example
    
    
    {
      "time": 1771990349,
      "channel": "mark_price",
      "event": "update",
      "result": {
        "s": "BINANCE_FUTURE_BTC_USDT",
        "mp": "65566.30000000"
      },
      "time_ms": 1771990349113
    }
    

#  Full Limited-Level Order Book Subscription

`order_book_x`

Where `x` indicates the order book snapshot depth level. The depth levels supported by each exchange are as follows:

  * BINANCE: [5, 10, 20]
  * OKX: [1, 5]
  * GATE: 
    * SPOT: [5, 10, 20, 30, 50, 100]
    * FUTURE: [1, 5, 10, 20, 50, 100]
  * BYBIT: [1]
  * KRAKEN: `order_book_x` snapshot depth levels are not supported, please use `order_book_update`
  * HYPERLIQUID: [1, 5, 10, 20]
  * DERIBIT: [1, 5, 10, 20]
  * LIGHTER: [1, 5, 10, 20, 30, 50, 100, 400]
  * ASTER: [1, 5, 10, 20]
  * Stocks and ETFs: [1, 5, 10, 20, 30, 50, 100, 400]

The full limited-level order book channel provides full limited-level order book depth push from major exchanges for spot/futures trading pairs. Stocks and ETFs are also supported. Stock and ETF order book prices use the native currency of the listing market (USD/HKD/KRW/JPY).

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscribe all not supported  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : order_book_x

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "order_book_5",
      "payload": [
        "BINANCE_SPOT_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Note  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» ts | long | Required | none | Millisecond timestamp | Timestamp  
»» s | string | Required | none | Trading pair | Symbol  
»» a | array | Required | none | Ask depth | [Price,Qty]  
»» b | array | Required | none | Bid depth | [Price,Qty]  
  
Push example
    
    
    {
      "time": 1771990690,
      "channel": "order_book_5",
      "event": "update",
      "result": {
        "ts": 1771990690844,
        "s": "BINANCE_SPOT_BTC_USDT",
        "a": [
          [
            "65485.33000000",
            "2.25708000"
          ],
          [
            "65485.34000000",
            "0.00025000"
          ],
          [
            "65485.38000000",
            "0.15432000"
          ],
          [
            "65485.39000000",
            "0.50423000"
          ],
          [
            "65486.26000000",
            "0.00208000"
          ]
        ],
        "b": [
          [
            "65485.32000000",
            "0.04107000"
          ],
          [
            "65485.31000000",
            "0.00097000"
          ],
          [
            "65485.20000000",
            "0.00008000"
          ],
          [
            "65485.10000000",
            "0.00018000"
          ],
          [
            "65484.99000000",
            "0.00045000"
          ]
        ]
      },
      "time_ms": 1771990690844
    }
    

#  Incremental Order Book Subscription

`order_book_update`

The incremental order book channel provides real-time depth updates for spot and futures pairs from major exchanges. Stocks and ETFs support only limited-level order book snapshots. Subscribing to `order_book_update` for a stock or ETF returns error code `1000119`.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscribe all not supported  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : order_book_update

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "order_book_update",
      "payload": [
        "BINANCE_FUTURE_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Note  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» snapshot | boolean | Required | none | Whether it is a snapshot (yes for full override, otherwise incremental update) | Snapshot  
»» ts | long | Required | none | Millisecond timestamp | Timestamp  
»» s | string | Required | none | Trading pair | Symbol  
»» U | string | Required | none | Start sequence number | StartIndex  
»» u | string | Required | none | End sequence number | EndIndex  
»» a | array | Required | none | Ask depth | [Price,Qty]  
»» b | array | Required | none | Bid depth | [Price,Qty]  
  
Push example
    
    
    {
      "time": 1771991193,
      "channel": "order_book_update",
      "event": "update",
      "result": {
        "snapshot": false,
        "ts": 1771991193314,
        "s": "BINANCE_FUTURE_BTC_USDT",
        "U": 88686516370,
        "u": 88686516769,
        "a": [
          [
            "65475.36000000",
            "0.00000000"
          ],
          [
            "65475.37000000",
            "0.00000000"
          ]
        ],
        "b": [
          [
            "65479.75000000",
            "0.96961000"
          ],
          [
            "65478.71000000",
            "0.03395000"
          ]
        ]
      },
      "time_ms": 1771991193344
    }
    

#  Ticker Subscription

`ticker`

The ticker channel provides ticker updates for spot/futures markets from major exchanges and supports stocks and ETFs. Stock and ETF prices use the native currency of the listing market (USD, HKD, KRW, or JPY). Order book and volume fields may be unavailable for stock tickers. Subscribe to the limited-level order book for the best bid and ask prices.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscription to all is not supported yet  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : ticker

Format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "event": "subscribe",
      "channel": "ticker",
      "payload": [
        "BINANCE_FUTURE_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Remarks  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» lp | string | Required | none | Latest trade price | LastPrice  
»» bp | string | Optional | none | Best bid price | Included when available from the data source  
»» bs | string | Optional | none | Best bid size | Included when available from the data source  
»» ap | string | Optional | none | Best ask price | Included when available from the data source  
»» as | string | Optional | none | Best ask size | Included when available from the data source  
»» o | string | Optional | none | 24-hour open price, or the current day's open price for stocks and ETFs | Included when available from the data source  
»» h | string | Optional | none | 24-hour high price | Included when available from the data source  
»» l | string | Optional | none | 24-hour low price | Included when available from the data source  
»» v | string | Optional | none | 24-hour base currency volume | Included when available from the data source  
»» q | string | Optional | none | 24h volume (quote) | QuoteVolume24h  
»» ts | long | Required | none | Exchange timestamp (milliseconds) | Timestamp  
  
Push example
    
    
    {
      "time": 1770709567,
      "channel": "ticker",
      "event": "update",
      "result": {
        "s": "BINANCE_FUTURE_BTC_USDT",
        "lp": "67280.50",
        "bp": "67280.20",
        "bs": "35",
        "ap": "67280.70",
        "as": "28",
        "o": "69100.00",
        "h": "69100.00",
        "l": "66000.00",
        "v": "825432",
        "q": "5523487123.55",
        "ts": 1710001234567
      },
      "time_ms": 1770709567032
    }
    

Stock update example (prices in HKD)
    
    
    {
      "time": 1795392000,
      "time_ms": 1795392000000,
      "channel": "ticker",
      "event": "update",
      "result": {
        "s": "HK_STOCK_00700_USDT",
        "lp": "424.8",
        "o": "428",
        "h": "430",
        "l": "423",
        "ts": 1795392000000
      }
    }
    

#  Market List Subscription

`market_list`

This public market data channel requires no authentication. To subscribe or unsubscribe, send `event=subscribe` or `event=unsubscribe` with an array of trading pairs in `payload`. The available spot, futures, stock, and ETF trading pairs are the same as for `ticker`.

Subscription request
    
    
    {
      "time": 1795392000,
      "event": "subscribe",
      "channel": "market_list",
      "payload": ["BINANCE_FUTURE_BTC_USDT"]
    }
    

Subscription acknowledgment
    
    
    {
      "time": 1795392000,
      "time_ms": 1795392000000,
      "event": "subscribe",
      "channel": "market_list",
      "payload": ["BINANCE_FUTURE_BTC_USDT"],
      "result": {"status": "success"}
    }
    

##  Market List Updates

`result` field | Type | Required | Description  
---|---|---|---  
`symbol` | string | Yes | Trading pair  
`last_price` | string | No | Latest price. Hyperliquid returns the mid-price on this channel. Stocks and ETFs use their native currency.  
`change_rate_24h` | string | No | 24-hour percentage change. For example, `"6.78"` represents an increase of 6.78%.  
`quote_volume_24h` | string | No | 24-hour traded value in the quote currency.  
  
Updates omit optional fields when the data source has no value for them.

Market data update
    
    
    {
      "time": 1795392000,
      "time_ms": 1795392000000,
      "event": "update",
      "channel": "market_list",
      "result": {
        "symbol": "BINANCE_FUTURE_BTC_USDT",
        "last_price": "67280.50",
        "change_rate_24h": "6.78",
        "quote_volume_24h": "5523487123.55"
      }
    }
    

#  Public Trade Subscription

`trade`

The trade channel provides tick-by-tick public trade updates for spot/futures markets from major exchanges

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscription to all is not supported yet  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : trade

Format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "event": "subscribe",
      "channel": "trade",
      "payload": [
        "BINANCE_FUTURE_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Remarks  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» i | string | Required | none | Trade ID (exchange raw format) | TradeId  
»» p | string | Required | none | Trade price | Price  
»» q | string | Required | none | Trade quantity (base) | Quantity  
»» S | string | Required | none | Side | BUY/SELL  
»» ts | long | Required | none | Exchange timestamp (milliseconds) | Timestamp  
  
Push example
    
    
    {
      "time": 1770709567,
      "channel": "trade",
      "event": "update",
      "result": {
        "s": "BTCUSDT",
        "i": "18473628192",
        "p": "67250.12",
        "q": "0.015",
        "S": "BUY",
        "ts": 1710001234567,
        "m": false
      },
      "time_ms": 1770709567032
    }
    

#  Kline Subscription

`kline_x`

  * kline_1m,kline_5m,kline_15m,kline_30m,kline_1h,kline_4h,kline_1d;

The kline channel provides kline updates for spot/futures markets from major exchanges and supports stocks and ETFs. Stock and ETF candlestick prices use the native currency of the listing market (USD/HKD/KRW/JPY).

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscription to all is not supported yet  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : kline

Format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "channel": "kline_1m",
      "event": "subscribe",
      "payload": [
        "BYBIT_FUTURE_BTC_USDT",
        "BINANCE_FUTURE_ETH_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Remarks  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» o | string | Required | none | Open price | OpenPrice  
»» h | string | Required | none | High price | HighPrice  
»» l | string | Required | none | Low price | LowPrice  
»» c | string | Required | none | Close price | ClosePrice  
»» v | string | Required | none | Volume | Volume  
»» t | long | Required | none | Kline start time (milliseconds) | StartTime  
»» T | long | Required | none | Kline end time (milliseconds) | EndTime  
»» x | boolean | Required | none | Is kline closed (0: in progress, 1: closed) | Confirm  
  
Push example
    
    
    {
      "channel": "kline_1m",
      "event": "update",
      "result": {
        "s": "BYBIT_FUTURE_BTC_USDT",
        "o": "95000",
        "h": "95100",
        "l": "94900",
        "c": "95050",
        "v": "1234.5",
        "t": 1710000000000,
        "T": 1710000059999,
        "x": true
      }
    }
    

#  Futures Funding Rate Subscription

`funding_rate`

The funding_rate channel provides funding rate updates for futures markets from major exchanges

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscription to all is not supported yet  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : funding_rate

Format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "event": "subscribe",
      "channel": "funding_rate",
      "payload": [
        "BINANCE_FUTURE_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Remarks  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» r | string | Required | none | Current funding rate | FundingRate  
»» T | long | Required | none | Next funding time (milliseconds) | NextFundingTime  
  
Push example
    
    
    {
      "time": 1773382659,
      "channel": "funding_rate",
      "event": "update",
      "result": {
        "s": "BINANCE_FUTURE_BTC_USDT",
        "r": "0.00002534",
        "T": 1773388800000
      },
      "time_ms": 1773382659999
    }
    

#  Futures Open Interest Subscription

`open_interest`

`open_interest` provides futures open interest updates. CrossEx does not offer this WebSocket channel for Binance or Aster futures. A subscription for Binance futures returns error code `1000104`. A subscription for Aster futures returns `1000115`.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs, subscription to all is not supported yet  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : open_interest

Format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

No authentication required

Request example
    
    
    {
      "event": "subscribe",
      "channel": "open_interest",
      "payload": [
        "OKX_FUTURE_BTC_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description | Remarks  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» result | object | Required | none | Result | none  
»» s | string | Required | none | Trading pair | Symbol  
»» oi | string | Required | none | Open interest | OpenInterest  
»» oiV | string | Optional | none | Open interest value | OpenInterestValue  
  
Push example
    
    
    {
      "time": 1773384822,
      "channel": "open_interest",
      "event": "update",
      "result": {
        "s": "OKX_FUTURE_BTC_USDT",
        "oi": "2929823.88000001813",
        "oiV": "29298.2388000001813"
      },
      "time_ms": 1773384822164
    }
    

#  Order Subscription/Unsubscription

`order`

The order channel provides a way to receive user order updates, including stock and ETF orders. For stocks and ETFs, `exchange_type` is `US/HK/KR/JP`, `business_type` is `STOCK/ETF`, and prices and executed amounts use the native currency of the listing market.

When CrossEx rebases a futures position, it sends two system-generated order updates, one for the order that closed the original position and one for the order that opened the rebased position. Both orders have `state=FILLED` and `attribute=REBASE`. The trade channel pushes the corresponding trades.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | Subscribe/Unsubscribe trading pairs !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : order

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "order",
      "request_id": "request-1",
      "payload": [
        "GATE_FUTURE_ETH_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Required | none | User ID  
»» order_id | string | Required | none | Order ID  
»» text | string | Required | none | Customer order ID  
»» state | string | Required | none | Order state  
»» symbol | string | Required | none | Trading pair  
»» side | string | Required | none | Direction  
»» type | string | Required | none | Type  
»» attribute | string | Required | none | Order attribute  
`COMMON` regular order, `LIQ` liquidation takeover, `REDUCE` liquidation position reduction, `ADL` auto-deleveraging, `SETTLEMENT` delisting settlement, `REBASE` Rebase system order  
»» exchange_type | string | Required | none | Exchange or listing market  
`BINANCE`, `OKX`, `GATE`, `BYBIT`, `KRAKEN`, `HYPERLIQUID`, `DERIBIT`, `LIGHTER`, `ASTER`. Stocks and ETFs return `US`, `HK`, `KR`, or `JP`.  
»» business_type | string | Required | none | Business type  
`SPOT`, `FUTURE`, `MARGIN`, `CONVERT`, `STOCK`, `ETF`  
»» qty | string | Required | none | Base currency quantity  
»» quote_qty | string | Required | none | Quote currency quantity  
»» price | string | Required | none | Order price  
Stocks and ETFs use the native currency of the listing market.  
»» time_in_force | string | Required | none | Time in force strategy  
»» executed_qty | string | Required | none | Executed quantity  
»» executed_amount | string | Required | none | Executed amount  
Stocks and ETFs use the native currency of the listing market.  
»» executed_avg_price | string | Required | none | Average execution price  
Stocks and ETFs use the native currency of the listing market.  
»» fee_coin | string | Required | none | Fee coin  
»» fee | string | Required | none | Fee  
»» reduce_only | string | Required | none | Reduce only  
»» leverage | string | Required | none | Leverage  
»» reason | string | Required | none | Order reason  
Reason for rejection or cancellation. Rebase system orders return `POSITION_REBASE_RATIO=<ratio>`.  
»» last_executed_qty | string | Required | none | Last executed quantity  
»» last_executed_price | string | Required | none | Last execution price  
Stocks and ETFs use the native currency of the listing market.  
»» last_executed_amount | string | Required | none | Last execution amount  
Stocks and ETFs use the native currency of the listing market.  
»» position_side | string | Required | none | Position side  
»» create_time | string | Required | none | Create time  
»» update_time | string | Required | none | Update time  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Push example
    
    
    {
      "channel": "order",
      "event": "subscribe",
      "payload": {
        "attribute": "COMMON",
        "business_type": "FUTURE",
        "create_time": "1756434169096",
        "exchange_type": "OKX",
        "executed_amount": "0",
        "executed_avg_price": "0",
        "executed_qty": "0",
        "fee": "0",
        "fee_coin": "",
        "last_executed_amount": "0",
        "last_executed_price": "0",
        "last_executed_qty": "0",
        "leverage": "3",
        "order_id": "2072652940337152",
        "position_side": "NONE",
        "price": "0.8499",
        "qty": "10",
        "quote_qty": "0",
        "reason": "{\"label\":\"TRADE_INSUFFICIENT_AVAILABLE_MARGIN_ERROR\",\"message\":\"Insufficient availableMargin\"}",
        "reduce_only": "false",
        "side": "BUY",
        "state": "FAIL",
        "symbol": "OKX_FUTURE_ADA_USDT",
        "text": "2072652940337152",
        "time_in_force": "GTC",
        "type": "MARKET",
        "update_time": "1756434169098",
        "user_id": "2124485957"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168968
    }
    

#  Asset Subscription/Unsubscription

`asset`

The asset channel provides a way to receive user asset updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | Subscribe/Unsubscribe coin set !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : asset

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Coin list  
  
You can subscribe/unsubscribe multiple times. Coins subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "asset",
      "request_id": "request-1",
      "payload": [
        "USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Optional | none | User ID  
»» coin | string | Optional | none | Coin  
»» exchange_type | string | Optional | none | Exchange type  
»» price | string | Optional | none | Coin price  
»» balance | string | Optional | none | Balance  
»» upnl | string | Optional | none | Unrealized P&L  
»» equity | string | Optional | none | Equity  
»» futures_initial_margin | string | Optional | none | Futures initial margin  
»» futures_maintenance_margin | string | Optional | none | Futures maintenance margin  
»» borrowing_initial_margin | string | Optional | none | Borrowing initial margin for the coin  
»» borrowing_maintenance_margin | string | Optional | none | Borrowing maintenance margin for the coin  
»» available_balance | string | Optional | none | Available balance  
»» liability | string | Optional | none | Liability  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Push example
    
    
    {
      "channel": "asset",
      "event": "subscribe",
      "payload": {
        "user_id": "2124492766",
        "coin": "USDT",
        "exchange_type": "CROSSEX",
        "price": "1",
        "balance": "9967.013209",
        "upnl": "0",
        "equity": "9967.013209",
        "futures_initial_margin": "1.236",
        "futures_maintenance_margin": "0",
        "borrowing_initial_margin": "0",
        "borrowing_maintenance_margin": "0",
        "available_balance": "9940.013209",
        "liability": "0"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756465636,
      "time_ms": 1756465636463
    }
    

#  Trade Subscription/Unsubscription

`usertrades`

The trade channel provides a way to receive user trade updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | Subscribe/Unsubscribe coin set !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : usertrades

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name   
usertrades  
» event | string | Required | none | Event  
subscribe  
unsubscribe  
» payload | [string] | Required | none | Subscribe/Unsubscribe trading pair set  
» result | object | Required | none | Subscription/Unsubscription result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Payload format:

Response ResultName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "usertrades",
      "request_id": "request-1",
      "payload": [
        "GATE_FUTURE_ETH_USDT"
      ]
    }
    

Response example
    
    
    {
      "channel": "usertrades",
      "event": "subscribe",
      "payload": [
        "OKX_FUTURE_ADA_USDT"
      ],
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168928
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Optional | none | User ID  
»» transaction_id | string | Optional | none | Trade record ID  
»» order_id | string | Optional | none | Order ID  
»» text | string | Optional | none | User order ID  
»» symbol | string | Optional | none | Trading pair  
»» exchange_type | string | Optional | none | Exchange or listing market  
Stocks and ETFs return `US`, `HK`, `KR`, or `JP`.  
»» business_type | string | Optional | none | Business type  
Stocks and ETFs return `STOCK` and `ETF`, respectively.  
»» side | string | Optional | none | Buy/Sell direction  
»» qty | string | Optional | none | Trade quantity  
»» price | string | Optional | none | Trade price  
Stocks and ETFs use the native currency of the listing market (USD, HKD, KRW, or JPY).  
»» fx_rate | string | Optional | none | Settlement exchange rate for this trade  
USDT per unit of the native currency. An empty string (`""`) indicates that the rate is unavailable.  
»» fee | string | Optional | none | Fee  
»» fee_coin | string | Optional | none | Fee coin  
»» fee_rate | string | Optional | none | Fee rate  
»» match_role | string | Optional | none | Trade role  
»» rpnl | string | Optional | none | Realized P&L  
»» position_mode | string | Optional | none | Position mode  
»» position_side | string | Optional | none | Position side  
»» create_time | string | Optional | none | Create time  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
The trade value in this example is 25.4 USDT, excluding fees, calculated as `qty × price × fx_rate`. The fee is reported separately in `fee` and `fee_coin`.

Push example
    
    
    {
      "channel": "usertrades",
      "event": "subscribe",
      "payload": {
        "user_id": "2124492766",
        "transaction_id": "2072784922594048",
        "order_id": "2072784922592768",
        "text": "2072784922592768",
        "symbol": "GATE_SPOT_ADA_USDT",
        "exchange_type": "GATE",
        "business_type": "SPOT",
        "side": "BUY",
        "qty": "13.36",
        "price": "0.8228",
        "fx_rate": "",
        "fee": "0.004008000000000000",
        "fee_coin": "ADA",
        "fee_rate": "0.0003",
        "match_role": "TAKER",
        "rpnl": "0",
        "position_mode": "SINGLE",
        "position_side": "",
        "create_time": "1756465636528"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168984
    }
    

Stock trade update example
    
    
    {
      "time": 1795392000,
      "time_ms": 1795392000000,
      "channel": "usertrades",
      "event": "subscribe",
      "payload": {
        "user_id": "59138103",
        "transaction_id": "2072784922594048",
        "order_id": "2072784922592768",
        "text": "stock-buy-1",
        "symbol": "HK_STOCK_00700_USDT",
        "exchange_type": "HK",
        "business_type": "STOCK",
        "side": "BUY",
        "qty": "2",
        "price": "100",
        "fx_rate": "0.127",
        "fee": "0.0254",
        "fee_coin": "USDT",
        "fee_rate": "0.001",
        "match_role": "TAKER",
        "rpnl": "0",
        "position_mode": "SINGLE",
        "position_side": "NONE",
        "create_time": "1795392000000"
      },
      "result": {
        "code": "100000",
        "message": "success"
      }
    }
    

#  Position Subscription/Unsubscription

`position`

Once a futures contract enters Rebase, the system suspends recalculation of position metrics such as mark price, market value, and unrealized PnL. These metrics may retain their last calculated values.

The position channel provides a way to receive user position updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : position

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
position  
» event | string | Required | none | Event  
subscribe  
unsubscribe  
» payload | [string] | Required | none | Subscribe/Unsubscribe trading pair set  
» result | object | Required | none | Subscription/Unsubscription result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Payload format:

Response ResultName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list, `!all` means subscribe to all trading pairs  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed to.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "position",
      "request_id": "request-1",
      "payload": [
        "GATE_FUTURE_ETH_USDT"
      ]
    }
    

Response example
    
    
    {
      "channel": "position",
      "event": "subscribe",
      "payload": [
        "OKX_FUTURE_ADA_USDT"
      ],
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168929
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Optional | none | User ID  
»» position_id | string | Optional | none | Position ID  
»» symbol | string | Optional | none | Trading pair  
»» position_side | string | Optional | none | Position side  
»» initial_margin | string | Optional | none | Initial margin  
»» isolated_margin | string | Optional | none | Isolated margin. Returns `0` in cross margin mode; applicable only in isolated margin mode  
»» margin_mode | string | Optional | none | Margin mode (`CROSS` or `ISOLATED`)  
»» maintenance_margin | string | Optional | none | Maintenance margin  
»» position_qty | string | Optional | none | Position quantity  
»» position_value | string | Optional | none | Position value  
»» upnl | string | Optional | none | Unrealized P&L  
»» upnl_rate | string | Optional | none | Unrealized P&L rate  
»» entry_price | string | Optional | none | Position entry average price  
»» liq_price | string | Optional | none | Liquidation price. Returns `0` in cross margin mode; applicable only in isolated margin mode. In isolated margin mode, `0` indicates that the position has no liquidation price  
»» mark_price | string | Optional | none | Mark price  
»» leverage | string | Optional | none | Position leverage  
»» max_leverage | string | Optional | none | Maximum leverage  
»» risk_limit | string | Optional | none | Risk limit  
»» fee | string | Optional | none | Position fee  
»» funding_fee | string | Optional | none | Position funding fee  
»» funding_time | string | Optional | none | Position funding fee collection time  
»» create_time | string | Optional | none | Position create time  
»» update_time | string | Optional | none | Position update time  
»» closed_pnl | string | Optional | none | Realized P&L  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Push example
    
    
    {
      "channel": "position",
      "event": "subscribe",
      "payload": {
        "create_time": "1756434169096",
        "entry_price": "0",
        "fee": "0",
        "funding_fee": "0",
        "funding_time": "0",
        "initial_margin": "0",
        "isolated_margin": "0",
        "margin_mode": "CROSS",
        "leverage": "3",
        "maintenance_margin": "0",
        "liq_price": "0",
        "mark_price": "0.8499",
        "max_leverage": "20",
        "position_id": "20087051449819136",
        "position_qty": "0",
        "position_side": "NONE",
        "position_value": "0",
        "risk_limit": "1",
        "symbol": "OKX_FUTURE_ADA_USDT",
        "update_time": "1756434169098",
        "upnl": "0",
        "upnl_rate": "0",
        "user_id": "2124485957",
        "closed_pnl": "12"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168984
    }
    

#  Security Position Subscription/Unsubscription

`security_position`

The security position channel provides stock and ETF position updates. Prices, position values, and unrealized PnL are denominated in the native currency of the listing market (USD/HKD/KRW/JPY).

**Push type** : `continuous`

**Update frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | subscribe, unsubscribe  
» channel | body | string | Required | security_position  
» request_id | body | string | Optional | Request ID echoed by the server to help identify the response  
» payload | body | [string] | Required | List of stock or ETF trading pairs; `!all` means all pairs  
  
You can subscribe or unsubscribe multiple times. Previously subscribed trading pairs will not be overwritten unless explicitly unsubscribed.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1791777600,
      "event": "subscribe",
      "channel": "security_position",
      "request_id": "request-1",
      "payload": [
        "HK_STOCK_00700_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Description  
---|---|---|---  
» channel | string | Required | Channel name  
» event | string | Required | Event  
» payload | object | Required | Security position data  
»» user_id | string | Optional | User ID  
»» symbol | string | Optional | Stock or ETF trading pair  
»» price | string | Optional | Latest price in the native currency of the listing market  
»» entry_price | string | Optional | Position cost price in the native currency of the listing market  
»» diluted_cost_price | string | Optional | Diluted cost price in the native currency of the listing market  
»» upnl | string | Optional | Unrealized PnL in the native currency of the listing market  
»» position_qty | string | Optional | Position quantity  
»» position_value | string | Optional | Position value in the native currency of the listing market  
» result | object | Required | Subscription response  
»» code | string | Required | Return code  
» time | integer | Required | Timestamp (seconds)  
» time_ms | integer | Required | Timestamp (milliseconds)  
  
Push example
    
    
    {
      "channel": "security_position",
      "event": "subscribe",
      "payload": {
        "user_id": "59138103",
        "symbol": "HK_STOCK_00700_USDT",
        "price": "424.8",
        "entry_price": "428",
        "diluted_cost_price": "428",
        "upnl": "-0.032",
        "position_qty": "0.01",
        "position_value": "4.248"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1791777600,
      "time_ms": 1791777600000
    }
    

#  Margin Position Subscription/Unsubscription

`margin_position`

The margin position channel provides a way to receive user margin position updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : margin_position

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
position  
» event | string | Required | none | Event  
subscribe  
unsubscribe  
» payload | [string] | Required | none | Subscribe/Unsubscribe trading pair set  
» result | object | Required | none | Subscription/Unsubscription result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
##  Push Message Response

Push Message ResponseName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Optional | none | User ID  
»» position_id | string | Optional | none | Position ID  
»» symbol | string | Optional | none | Trading pair EXCHANGE_MARGIN_BASE_COUNTER  
»» position_side | string | Optional | none | Position side  
»» initial_margin | string | Optional | none | Position initial margin  
»» maintenance_margin | string | Optional | none | Position maintenance margin  
»» asset_qty | string | Optional | none | Position asset quantity  
»» asset_coin | string | Optional | none | Position asset coin  
»» position_value | string | Optional | none | Position value  
»» liability | string | Optional | none | Liability quantity  
»» liability_coin | string | Optional | none | Liability coin  
»» interest | string | Optional | none | Deducted interest  
»» max_position_qty | string | Optional | none | Maximum position quantity  
»» entry_price | string | Optional | none | Position cost price (entry average price)  
»» index_price | string | Optional | none | Index price  
»» upnl | string | Optional | none | Unrealized P&L  
»» upnl_rate | string | Optional | none | Unrealized P&L rate  
»» leverage | string | Optional | none | Entry leverage  
»» max_leverage | string | Optional | none | Maximum leverage  
»» create_time | string | Optional | none | Create time  
»» update_time | string | Optional | none | Update time  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "margin_position",
      "request_id": "request-1",
      "payload": [
        "GATE_MARGIN_ETH_USDT"
      ]
    }
    

Response example
    
    
    {
      "channel": "margin_position",
      "event": "subscribe",
      "payload": [
        "GATE_MARGIN_ETH_USDT"
      ],
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168929
    }
    

Push message response example
    
    
    {
      "channel": "margin_position",
      "event": "subscribe",
      "payload": {
        "user_id": "20251115",
        "position_id": "20116122196200192",
        "symbol": "OKX_MARGIN_DOGE_USDT",
        "position_side": "LONG",
        "initial_margin": "3.339831063595188875",
        "maintenance_margin": "0.20743774877",
        "asset_qty": "61.72130605",
        "asset_coin": "DOGE",
        "position_value": "9.9969999409185",
        "liability": "10.00003424116",
        "liability_coin": "USDT",
        "interest": "0.0000343",
        "max_position_qty": "61.72130605",
        "entry_price": "0.162018605585874506",
        "index_price": "0.16197",
        "upnl": "-0.0030343002415",
        "upnl_rate": "-0.000909",
        "leverage": "3",
        "max_leverage": "8",
        "create_time": "1763365175843",
        "update_time": "1763365689548"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168984
    }
    

#  Margin Interest Subscription/Unsubscription

`margin_interest`

The margin interest channel provides a way to receive user margin interest updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | !all means all  
  
###  Details

**» event** : subscribe、unsubscribe

**» channel** : margin_interest

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
position  
» event | string | Required | none | Event  
subscribe  
unsubscribe  
» payload | [string] | Required | none | Subscribe/Unsubscribe trading pair set  
» result | object | Required | none | Subscription/Unsubscription result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
##  Push Message Response

Push Message ResponseName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
» event | string | Required | none | Event  
» payload | object | Required | none | Data set  
»» user_id | string | Optional | none | User ID  
»» symbol | string | Optional | none | Trading pair  
»» exchange_type | string | Optional | none | Exchange associated with the interest charge  
For example, `OKX`.  
»» interest_id | string | Optional | none | Interest deduction ID  
»» liability_id | string | Optional | none | Liability source ID, can be order ID/position ID  
»» liability | string | Optional | none | Liability  
»» liability_coin | string | Optional | none | Coin  
»» interest | string | Optional | none | Interest  
»» interest_rate | string | Optional | none | Interest rate  
»» interest_type | string | Optional | none | Interest deduction type  
»» create_time | string | Optional | none | Position create time  
» result | object | Required | none | Update time  
»» code | string | Required | none | Return code  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
###  Details

**» interest_type** : Interest deduction type PERIODIC_POSITION hourly position interest, PERIODIC_OPEN_ORDER hourly order interest, IMMEDIATE_OPEN_ORDER order interest

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "margin_interest",
      "request_id": "request-1",
      "payload": [
        "GATE_MARGIN_ETH_USDT"
      ]
    }
    

Response example
    
    
    {
      "channel": "margin_interest",
      "event": "subscribe",
      "payload": [
        "GATE_MARGIN_ETH_USDT"
      ],
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168929
    }
    

Push message response example
    
    
    {
      "channel": "margin_interest",
      "event": "subscribe",
      "payload": {
        "user_id": "20251115",
        "symbol": "OKX_MARGIN_DOGE_USDT",
        "exchange_type": "OKX",
        "interest_id": "2101724189861376",
        "liability_id": "2101724189861120",
        "liability": "10",
        "liability_coin": "USDT",
        "interest": "0.0000343",
        "interest_rate": "0.00000343",
        "interest_type": "IMMEDIATE_OPEN_ORDER",
        "create_time": "1763365295219"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168984
    }
    

#  ADL Rank Subscription/Unsubscription

`adl_rank`

The ADL rank channel provides a way to receive user ADL rank updates.

**Push Type** : `continuous`

**Update Frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | [string] | Required | !all means all  
  
###  Details

**» event** : subscribe, unsubscribe

**» channel** : adl_rank

Payload format:

DetailsName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | Trading pair list, `!all` means subscribe to all trading pairs  
  
You can subscribe/unsubscribe multiple times. Trading pairs subscribed earlier will not be overridden unless explicitly unsubscribed from.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1754272114,
      "event": "subscribe",
      "channel": "adl_rank",
      "request_id": "request-1",
      "payload": [
        "BINANCE_FUTURE_ADA_USDT"
      ]
    }
    

##  Server Push

Push parameters:

Name | Type | Required | Constraint | Definition | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | none  
» event | string | Required | none | Event | none  
» payload | object | Required | none | Data set | none  
»» user_id | string | Optional | none | User ID | none  
»» symbol | string | Optional | none | Trading pair | none  
»» crossex_adl_rank | string | Optional | none | CrossEx ADL rank | 1-5; a larger value indicates higher ADL priority  
»» exchange_adl_rank | string | Optional | none | Native exchange ADL rank | Binance: 0-4, larger value indicates higher priority; OKX: 0-5, larger value indicates higher priority; Gate: 1-5, smaller value indicates higher priority; Kraken: 20, 40, 80, 100, smaller value indicates higher priority  
» result | object | Required | none | Update time |   
»» code | string | Required | none | Return code |   
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Push example
    
    
    {
      "channel": "adl_rank",
      "event": "subscribe",
      "payload": {
        "user_id": "20251115",
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "crossex_adl_rank": "1",
        "exchange_adl_rank": "1"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168984
    }
    

#  Prediction Market Order Subscription/Unsubscription

`prediction_order`

Receive updates for your orders over the private prediction market connection, including final updates for filled and canceled orders.

**Push type** : `continuous`

**Update frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Use `subscribe` to subscribe or `unsubscribe` to unsubscribe  
» channel | body | string | Required | `prediction_order`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | [string] | Required | Always pass `["!all"]`  
  
###  Details

Subscriptions cover all markets. You cannot filter by market. To unsubscribe, set `event` to `unsubscribe` and keep the other parameters in the same format. The acknowledgment contains the current subscription list in `payload`. Each update contains a single object in `payload`.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_order",
      "request_id": "request-1",
      "payload": [
        "!all"
      ]
    }
    

##  Server Updates

Update fields

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `prediction_order`  
» event | string | Required | none | Event | subscribe  
» payload | object | Required | none | Data | Returned on success  
»» order_id | string | Optional | none | Order ID |   
»» text | string | Optional | none | Client order ID |   
»» user_id | string | Optional | none | User ID |   
»» symbol | string | Optional | none | Market symbol |   
»» outcome | string | Optional | none | Outcome (`YES` or `NO`) |   
»» side | string | Optional | none | Order side (`BUY` or `SELL`) |   
»» type | string | Optional | none | Order type (`LIMIT` or `MARKET`) |   
»» attribute | string | Optional | none | Order attribute (`COMMON` for a regular order or `PREDICTION_SETTLEMENT` for a settlement order) |   
»» qty | string | Optional | none | Order quantity in shares |   
»» quote_qty | string | Optional | none | Amount for a market buy |   
»» price | string | Optional | none | Order price |   
»» executed_qty | string | Optional | none | Cumulative filled quantity in shares |   
»» executed_avg_price | string | Optional | none | Average fill price |   
»» executed_amount | string | Optional | none | Cumulative filled amount |   
»» time_in_force | string | Optional | none | Time in force |   
»» state | string | Optional | none | Order status (`NEW`, `OPEN`, `PARTIALLY_FILLED`, `FILLED`, `CANCELLED`, `REJECT`, or `FAIL`) |   
»» reason | string | Optional | none | Reason for the order status |   
»» last_executed_qty | string | Optional | none | Shares in the last fill |   
»» last_executed_price | string | Optional | none | Last fill price |   
»» last_executed_amount | string | Optional | none | Last fill amount |   
»» fee | string | Optional | none | Fee |   
»» fee_coin | string | Optional | none | Fee currency |   
»» create_time | string | Optional | none | Creation time (milliseconds) |   
»» update_time | string | Optional | none | Update time (milliseconds) |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Example update
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_order",
      "payload": {
        "order_id": "2300000000000001",
        "text": "prediction_001",
        "user_id": "20251115",
        "symbol": "POLYMARKET_7852678",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "attribute": "COMMON",
        "qty": "5",
        "quote_qty": "0",
        "price": "0.5",
        "executed_qty": "5",
        "executed_avg_price": "0.5",
        "executed_amount": "2.5",
        "time_in_force": "GTC",
        "state": "FILLED",
        "reason": "",
        "last_executed_qty": "5",
        "last_executed_price": "0.5",
        "last_executed_amount": "2.5",
        "fee": "0",
        "fee_coin": "USDC",
        "create_time": "1797471544892",
        "update_time": "1797471544895"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Prediction Market Trade Subscription/Unsubscription

`prediction_trades`

Receive updates for your trades over the private prediction market connection.

**Push type** : `continuous`

**Update frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Use `subscribe` to subscribe or `unsubscribe` to unsubscribe  
» channel | body | string | Required | `prediction_trades`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | [string] | Required | Always pass `["!all"]`  
  
###  Details

Subscriptions cover all markets. You cannot filter by market. To unsubscribe, set `event` to `unsubscribe` and keep the other parameters in the same format. The acknowledgment contains the current subscription list in `payload`. Each update contains a single object in `payload`.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_trades",
      "request_id": "request-1",
      "payload": [
        "!all"
      ]
    }
    

##  Server Updates

Update fields

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `prediction_trades`  
» event | string | Required | none | Event | subscribe  
» payload | object | Required | none | Data | Returned on success  
»» user_id | string | Optional | none | User ID |   
»» transaction_id | string | Optional | none | Trade ID |   
»» order_id | string | Optional | none | Order ID |   
»» outcome | string | Optional | none | Outcome |   
»» text | string | Optional | none | Client order ID |   
»» execution_id | string | Optional | none | Exchange trade ID |   
»» symbol | string | Optional | none | Market symbol |   
»» exchange_type | string | Optional | none | Exchange |   
»» side | string | Optional | none | Order side |   
»» qty | string | Optional | none | Filled quantity in shares |   
»» price | string | Optional | none | Fill price |   
»» fee_coin | string | Optional | none | Fee currency |   
»» fee | string | Optional | none | Fee |   
»» fee_rate | string | Optional | none | Fee rate |   
»» match_role | string | Optional | none | Liquidity role (`MAKER` or `TAKER`) |   
»» rpnl | string | Optional | none | Realized PnL |   
»» create_time | string | Optional | none | Trade time (milliseconds) |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Example update
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_trades",
      "payload": {
        "user_id": "20251115",
        "transaction_id": "2300000000000003",
        "order_id": "2300000000000001",
        "outcome": "YES",
        "text": "prediction_001",
        "execution_id": "0x1234abcd1234abcd1234abcd1234abcd1234abcd1234abcd1234abcd1234abcd",
        "symbol": "POLYMARKET_7852678",
        "exchange_type": "POLYMARKET",
        "side": "BUY",
        "qty": "5",
        "price": "0.5",
        "fee_coin": "USDC",
        "fee": "0",
        "fee_rate": "0",
        "match_role": "TAKER",
        "rpnl": "0",
        "create_time": "1797471544892"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Prediction Market Position Subscription/Unsubscription

`prediction_position`

Receive updates for your positions over the private prediction market connection. When a position closes in full, you receive an update with `position_qty` set to `0`.

**Push type** : `continuous`

**Update frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Use `subscribe` to subscribe or `unsubscribe` to unsubscribe  
» channel | body | string | Required | `prediction_position`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | [string] | Required | Always pass `["!all"]`  
  
###  Details

Subscriptions cover all markets. You cannot filter by market. To unsubscribe, set `event` to `unsubscribe` and keep the other parameters in the same format. The acknowledgment contains the current subscription list in `payload`. Each update contains a single object in `payload`.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_position",
      "request_id": "request-1",
      "payload": [
        "!all"
      ]
    }
    

##  Server Updates

Update fields

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `prediction_position`  
» event | string | Required | none | Event | subscribe  
» payload | object | Required | none | Data | Returned on success  
»» position_id | string | Optional | none | Position ID |   
»» user_id | string | Optional | none | User ID |   
»» symbol | string | Optional | none | Market symbol |   
»» outcome | string | Optional | none | Outcome |   
»» asset_id | string | Optional | none | Outcome asset ID |   
»» position_qty | string | Optional | none | Position size in shares |   
»» position_value | string | Optional | none | Position value |   
»» upnl | string | Optional | none | Unrealized PnL |   
»» upnl_rate | string | Optional | none | Unrealized PnL ratio |   
»» entry_price | string | Optional | none | Average entry price |   
»» fee | string | Optional | none | Fee |   
»» closed_pnl | string | Optional | none | PnL on the closed portion |   
»» closed_pnl_rate | string | Optional | none | PnL ratio on the closed portion |   
»» closed_avg_price | string | Optional | none | Average exit price |   
»» max_position_qty | string | Optional | none | Maximum position size in shares |   
»» closed_qty | string | Optional | none | Number of shares closed |   
»» closed_value | string | Optional | none | Value of the closed portion |   
»» create_time | string | Optional | none | Creation time (milliseconds) |   
»» update_time | string | Optional | none | Update time (milliseconds) |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Example update
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "prediction_position",
      "payload": {
        "position_id": "2300000000000002",
        "user_id": "20251115",
        "symbol": "POLYMARKET_7852678",
        "outcome": "YES",
        "asset_id": "893318024821308318945328312350969126205102369917211043678133632982384115713",
        "position_qty": "5",
        "position_value": "2.5",
        "upnl": "0",
        "upnl_rate": "0",
        "entry_price": "0.5",
        "fee": "0",
        "closed_pnl": "0",
        "closed_pnl_rate": "0",
        "closed_avg_price": "0",
        "max_position_qty": "5",
        "closed_qty": "0",
        "closed_value": "0",
        "create_time": "1797471544892",
        "update_time": "1797471544895"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Prediction Market Asset Subscription/Unsubscription

`asset`

Receive balance updates over the private prediction market connection. This channel has the same name as the standard CrossEx asset channel. On this connection, it reports the currency and balance of your prediction market account.

**Push type** : `continuous`

**Update frequency** : `real-time`

##  Client Subscription

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Use `subscribe` to subscribe or `unsubscribe` to unsubscribe  
» channel | body | string | Required | `asset`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | [string] | Required | Always pass `["!all"]`  
  
###  Details

Subscriptions cover all currencies. You cannot filter by currency. To unsubscribe, set `event` to `unsubscribe` and keep the other parameters in the same format. The acknowledgment contains the current subscription list in `payload`. Each update contains a single object in `payload`.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "asset",
      "request_id": "request-1",
      "payload": [
        "!all"
      ]
    }
    

##  Server Updates

Update fields

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `asset`  
» event | string | Required | none | Event | subscribe  
» payload | object | Required | none | Data | Returned on success  
»» user_id | string | Optional | none | User ID |   
»» coin | string | Optional | none | Currency |   
»» balance | string | Optional | none | Prediction market account balance |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Example update
    
    
    {
      "time": 1797471544,
      "event": "subscribe",
      "channel": "asset",
      "payload": {
        "user_id": "20251115",
        "coin": "USDC",
        "balance": "97.5"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Place a Prediction Market Order

`place_prediction_order`

Place an order over the private prediction market connection.

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | `api`  
» channel | body | string | Required | `place_prediction_order`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | object | Required | Prediction market order parameters  
»» symbol | body | string | Required | Market symbol returned by the prediction market trading rules endpoint  
»» outcome | body | string | Required | Outcome. `YES` corresponds to `yes_outcome` and `NO` to `no_outcome`  
»» side | body | string | Required | `BUY` to buy or `SELL` to sell  
»» type | body | string | Optional | `LIMIT` for a limit order (default) or `MARKET` for a market order  
»» time_in_force | body | string | Optional | Defaults to `GTC`. Limit orders support `GTC` and `POC`. For market orders, specify `IOC` or `FOK`  
»» qty | body | string | Conditional | Quantity in shares. Required for limit orders and market sells. Must meet the `min_size` and `lot_size` requirements  
»» quote_qty | body | string | Conditional | Amount in USDC. Required for market buys. Must be greater than zero after truncation to one decimal place  
»» price | body | string | Conditional | Required for limit orders. Must be greater than 0, less than 1, and an integer multiple of `tick_size`  
»» text | body | string | Optional | Client order ID. Up to 64 characters. Only English letters, digits, underscores, and hyphens are allowed  
»» header | body | object | Optional | Request headers  
»»» X-Gate-Channel-Id | body | string | Optional | Channel ID  
  
###  Details

The notional value of a limit order must be at least `min_notional`. For market buys, specify the amount in `quote_qty`. The server ignores `qty` for these orders. For market sells, specify the number of shares in `qty`. The server ignores `price` for all market orders.

WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "api",
      "channel": "place_prediction_order",
      "request_id": "request-1",
      "payload": {
        "symbol": "POLYMARKET_7852678",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "time_in_force": "GTC",
        "qty": "5",
        "price": "0.5",
        "text": "prediction_001"
      }
    }
    

##  Response

A successful response contains the order ID. Check the `prediction_order` channel for the final order status.

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `place_prediction_order`  
» event | string | Required | none | Event | api  
» request_id | string | Optional | none | Request ID | Returned if provided in the request  
» payload | object | Required | none | Data | Returned on success  
»» order_id | string | Optional | none | System order ID |   
»» text | string | Optional | none | Client order ID |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Response example
    
    
    {
      "time": 1797471544,
      "event": "api",
      "channel": "place_prediction_order",
      "request_id": "request-1",
      "payload": {
        "order_id": "2300000000000001",
        "text": "prediction_001"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Cancel a Prediction Market Order

`cancel_prediction_order`

Cancel an order over the private prediction market connection.

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | `api`  
» channel | body | string | Required | `cancel_prediction_order`  
» request_id | body | string | Optional | Request ID, echoed in the acknowledgment  
» payload | body | string | Required | Pass the system order ID (`order_id`) or client order ID (`text`) directly as a string  
  
WARNING

Authentication required

Request example
    
    
    {
      "time": 1797471544,
      "event": "api",
      "channel": "cancel_prediction_order",
      "request_id": "request-1",
      "payload": "2300000000000001"
    }
    

##  Response

An order can still fill after the cancellation request is accepted. Check the `prediction_order` channel for the final order status.

Name | Type | Required | Constraints | Meaning | Description  
---|---|---|---|---|---  
» channel | string | Required | none | Channel name | `cancel_prediction_order`  
» event | string | Required | none | Event | api  
» request_id | string | Optional | none | Request ID | Returned if provided in the request  
» payload | object | Required | none | Data | Returned on success  
»» order_id | string | Optional | none | System order ID |   
»» text | string | Optional | none | Client order ID |   
» result | object | Required | none | Request result |   
»» code | string | Required | none | Response code | `100000` indicates success  
»» message | string | Required | none | Response message |   
»» label | string | Optional | none | Error label | May be returned on failure  
» time | integer | Required | none | Timestamp (seconds) |   
» time_ms | integer | Required | none | Timestamp (milliseconds) |   
  
Response example
    
    
    {
      "time": 1797471544,
      "event": "api",
      "channel": "cancel_prediction_order",
      "request_id": "request-1",
      "payload": {
        "order_id": "2300000000000001",
        "text": "prediction_001"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time_ms": 1797471544895
    }
    

#  Place Order

`place_order`

Provides a way to place orders via WebSocket.

Rate Limit: 100 requests per 10 seconds (shared with REST order placement). Stocks and ETFs also share a per-user order placement rate limit of 1 request per second.

Stocks and ETFs support only cross-exchange account mode and GTC, require `qty`, and do not support `quote_qty`. Order prices use the native currency of the listing market.

When a stock or ETF buy order is placed, CrossEx holds the purchase amount in USDT. The amount is based on the order price and the market FX rate at order placement. If the FX rate is unavailable or the latest price required for a market order is unavailable, the request fails with `result.label=COMMON_FAIL_ORDER_ERROR`.

Hyperliquid, Lighter, and Aster futures do not support `FOK`.

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | none  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» header | body | object | Optional | Request header information  
»»» X-Gate-Channel-Id | body | string | Optional | Broker rebate channel ID  
»» text | body | string¦null | Optional | User-defined ID  
»» symbol | body | string | Required | Unique identifier: Exchange_Business_Base_Counter  
»» side | body | string | Required | Trading direction  
»» qty | body | string¦null | Optional | Base currency quantity  
»» price | body | string¦null | Optional | Price  
»» type | body | string¦null | Optional | Order type (default LIMIT, supported types: LIMIT, MARKET)  
»» time_in_force | body | string¦null | Optional | Execution method  
»» quote_qty | body | string¦null | Optional | Quote currency quantity  
»» reduce_only | body | boolean¦null | Optional | Reduce only  
»» position_side | body | string¦null | Optional | Position side  
  
###  Details

**» event** : api

**» channel** : place_order

**»» text** : User-defined ID Customer-defined order ID, only supports letters (a-z), numbers (0-9), symbols (-, _)

**»» symbol** : Unique identifier: Exchange_Business_Base_Counter Examples:

  * If you want to place a SPOT order for ADA/USDT on BINANCE exchange, you can use this unique identifier: `BINANCE_SPOT_ADA_USDT`;
  * If you want to place a USDT-M perpetual FUTURE order for ADA/USDT on OKX exchange, you can use this unique identifier: `OKX_FUTURE_ADA_USDT`;
  * If you want to place a spot MARGIN order for ADA/USDT on GATE exchange, you can use this unique identifier: `GATE_MARGIN_ADA_USDT`;
  * If you want to place a SPOT order for ADA/USDT on BYBIT exchange, you can use this unique identifier: `BYBIT_SPOT_ADA_USDT`;
  * If you want to place a FUTURE order for ADA/USD on KRAKEN exchange, you can use this unique identifier: `KRAKEN_FUTURE_ADA_USD`;
  * If you want to place a FUTURE order for ADA/USDC on HYPERLIQUID exchange, you can use this unique identifier: `HYPERLIQUID_FUTURE_ADA_USDC`;
  * If you want to place a FUTURE order for ADA/USDC on DERIBIT exchange, you can use this unique identifier: `DERIBIT_FUTURE_ADA_USDC`;
  * If you want to place a FUTURE order for ADA/USDC on LIGHTER exchange, you can use this unique identifier: `LIGHTER_FUTURE_ADA_USDC`;
  * To trade US stock AAPL, use the unique identifier: `US_STOCK_AAPL_USDT`;
  * To trade Hong Kong stock 00700, use the unique identifier: `HK_STOCK_00700_USDT`;
  * To trade US ETF SPY, use the unique identifier: `US_ETF_SPY_USDT`;
  * Supported order types include SPOT orders, USDT-M perpetual FUTURE orders, spot MARGIN orders, stock orders, and ETF orders. Stocks and ETFs support cross-exchange account mode only

**»» side** : Buy BUY Sell SELL

**»» qty** : Base currency quantity Order quantity (mandatory, except for spot market buy; qty is required for stocks and ETFs)

**»» price** : Price Limit order price (required for limit orders). Stocks and ETFs use the native currency of the listing market (USD/HKD/KRW/JPY)

**»» time_in_force** : Execution method Default GTC, supported types: GTC, IOC, FOK, POC, RPI. Stocks and ETFs support only GTC

**»» quote_qty** : Quote currency quantity Order quote quantity, only used for spot market buy orders; not supported for stocks and ETFs

**»» reduce_only** : Reduce only true、false

**»» position_side** : Position side Not passed for single position. LONG, SHORT Enum values: LONG SHORT NONE

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
place_order  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | Place order request parameters  
»» order_id | string | Required | none | Order ID  
»» text | string | Required | none | Client ID  
» result | object | Required | none | Place order result  
»» code | string | Required | none | none  
»» message | string | Required | none | none  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "place_order",
      "request_id": "request-1",
      "payload": {
        "header": {
          "X-Gate-Channel-Id": "broker-api"
        },
        "text": "test1",
        "symbol": "GATE_FUTURE_ETH_USDT",
        "side": "BUY",
        "qty": "0.01",
        "price": "2800",
        "type": "LIMIT"
      }
    }
    

Response example
    
    
    {
      "channel": "place_order",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "order_id": "2072652940337152",
        "text": "2072652940337152"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Cancel Order

`cancel_order`

Provides a way to cancel orders via WebSocket.

Rate Limit: 100 requests per 10 seconds (shared with REST order placement)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | string | Required | Order ID (supports order ID or text)  
  
###  Details

**» event** : api

**» channel** : cancel_order

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
cancel_order  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» result | object | Required | none | Cancel order result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "cancel_order",
      "request_id": "request-1",
      "payload": "2065058175870464"
    }
    

Response example
    
    
    {
      "channel": "cancel_order",
      "event": "api",
      "request_id": "request-1",
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Batch Cancel Orders

`batch_cancel_orders`

Provides a way to cancel multiple orders via WebSocket. Each order can be canceled using either an order ID or a user-defined ID. If both are provided, the order ID takes precedence.

Rate Limit: 100 requests per 10 seconds (shared with the REST order cancellation rate limit)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | array | Required | List of orders to cancel  
»» order_id | body | string | Optional | Order ID; either this field or text is required  
»» text | body | string | Optional | User-defined ID specified when the order was created; either this field or order_id is required  
  
###  Details

**» event** : api

**» channel** : batch_cancel_orders

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
batch_cancel_orders  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | array | Required | none | Batch order cancellation results  
»» order_id | string | Required | none | Order ID  
»» text | string | Required | none | User-defined ID specified when the order was created  
»» accepted | string | Required | none | Whether the request was accepted, as the string true or false  
»» label | string | Required | none | Error label if the request was not accepted; empty on success  
»» message | string | Required | none | Error message if the request was not accepted; empty on success  
» result | object | Required | none | API call result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "batch_cancel_orders",
      "request_id": "request-1",
      "payload": [
        {
          "order_id": "2065058175870464"
        },
        {
          "text": "crossex-test-1"
        }
      ]
    }
    

Response example
    
    
    {
      "channel": "batch_cancel_orders",
      "event": "api",
      "request_id": "request-1",
      "payload": [
        {
          "order_id": "2065058175870464",
          "text": "crossex-test-1",
          "accepted": "true",
          "label": "",
          "message": ""
        },
        {
          "order_id": "999999",
          "text": "",
          "accepted": "false",
          "label": "TRADE_ORDER_NOT_FOUND_ERROR",
          "message": "The order was not found"
        }
      ],
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Update Order

`update_order`

You can update the quantity or price independently. Omit a field or send `"0"` to keep its current value. Provide at least one new positive value.

Rate Limit: 100 requests per 10 seconds (shared with REST order placement)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» order_id | body | string | Required | Order ID  
»» qty | body | string | Optional | New quantity  
Omit or send `"0"` to keep the current value.  
»» price | body | string | Optional | New price  
Omit or send `"0"` to keep the current value.  
  
###  Details

**» event** : api

**» channel** : update_order

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
update_order  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» order_id | string | Required | none | Order ID  
»» text | string | Required | none | Client ID  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "update_order",
      "request_id": "request-1",
      "payload": {
        "order_id": "2065057827622656",
        "price": "2801"
      }
    }
    

Response example
    
    
    {
      "channel": "update_order",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "order_id": "2072652940337152",
        "text": "2072652940337152"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Set Leverage

`set_leverage`

Provides a way to modify contract leverage via WebSocket.

Rate Limit: 100 requests per 10 seconds (shared with REST order placement)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» symbol | body | string | Required | Trading pair  
»» leverage | body | string | Required | Leverage  
  
##  Details

**» event** : api

**» channel** : set_leverage

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
set_leverage  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» symbol | string | Required | none | Trading pair  
»» leverage | string | Required | none | Leverage  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "set_leverage",
      "request_id": "request-1",
      "payload": {
        "symbol": "GATE_FUTURE_ETH_USDT",
        "leverage": "5"
      }
    }
    

Response example
    
    
    {
      "channel": "set_leverage",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "symbol": "GATE_FUTURE_ETH_USDT",
        "leverage": "10"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Set Margin Leverage

`set_margin_leverage`

Provides a way to modify spot margin leverage via WebSocket.

Rate Limit: 100 requests per 10 seconds (shared with REST order placement)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» symbol | body | string | Required | Trading pair  
»» leverage | body | string | Required | Leverage  
  
##  Details

**» event** : api

**» channel** : set_margin_leverage

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
set_leverage  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» symbol | string | Required | none | Trading pair  
»» leverage | string | Required | none | Leverage  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "set_margin_leverage",
      "request_id": "request-1",
      "payload": {
        "symbol": "OKX_MARGIN_ADA_USDT",
        "leverage": "5"
      }
    }
    

Response example
    
    
    {
      "channel": "set_margin_leverage",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "symbol": "OKX_MARGIN_ADA_USDT",
        "leverage": "5"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Update Accounts

`update_accounts`

Provides a way to change account contract position mode and account mode via WebSocket.

Rate Limit: 100 requests per 60 seconds

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» position_mode | body | string | Optional | Position mode  
»» account_mode | body | string | Optional | Account mode  
»» exchange_type | body | string | Optional | Exchange. Required when changing the futures position mode in isolated-exchange account mode (`ISOLATED_EXCHANGE`). Supported exchanges include `ASTER`.  
  
###  Details

**» event** : api

**» channel** : update_accounts

**»» position_mode** : SINGLE/DUAL

**»» account_mode** : CROSS_EXCHANGE/ISOLATED_EXCHANGE

**»» exchange_type** : BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/CROSSEX, when account mode is ISOLATED_EXCHANGE, exchange must be specified when modifying contract position mode

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
update_accounts  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» position_mode | string | Optional | none | Position mode  
»» account_mode | string | Optional | none | Account mode  
»» exchange_type | string | Optional | none | Exchange  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "update_accounts",
      "request_id": "request-1",
      "payload": {
        "account_mode": "ISOLATED_EXCHANGE",
        "position_mode": "DUAL",
        "exchange_type": "BINANCE"
      }
    }
    

Response example
    
    
    {
      "channel": "update_accounts",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "account_mode": "ISOLATED_EXCHANGE",
        "position_mode": "DUAL",
        "exchange_type": "BINANCE"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Close Position

`close_position`

Provides a way to close positions completely via WebSocket.

Rate Limit: 100 requests per day

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» symbol | body | string | Required | Trading pair  
»» position_side | body | string | Optional | Position side  
  
##  Details

**» event** : api

**» channel** : close_position

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
close_position  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» order_id | string | Required | none | Order ID  
»» text | string | Required | none | Client ID  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "close_position",
      "request_id": "request-1",
      "payload": {
        "symbol": "GATE_MARGIN_ETH_USDT",
        "position_side": "LONG"
      }
    }
    

Response example
    
    
    {
      "channel": "close_position",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "order_id": "2072652940337152",
        "text": "2072652940337152"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Change Futures Position Margin Mode

`set_margin_mode`

Provides a way to change the margin mode for a futures position via WebSocket.

This operation is supported only for Hyperliquid futures trading pairs. The margin mode cannot be changed while there are open orders or open positions.

Rate Limit: 100 requests per 10 seconds (shared with the corresponding REST API rate limit)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» symbol | body | string | Required | Hyperliquid futures trading pair  
»» margin_mode | body | string | Required | Margin mode (`CROSS` or `ISOLATED`)  
  
##  Details

**» event** : api

**» channel** : set_margin_mode

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
set_margin_mode  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» symbol | string | Required | none | Futures trading pair  
»» margin_mode | string | Required | none | Margin mode (`CROSS` or `ISOLATED`)  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "set_margin_mode",
      "request_id": "request-1",
      "payload": {
        "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
        "margin_mode": "ISOLATED"
      }
    }
    

Response example
    
    
    {
      "channel": "set_margin_mode",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
        "margin_mode": "ISOLATED"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Add or Reduce Isolated Margin

`update_isolated_margin`

Provides a way to add or reduce isolated margin via WebSocket.

This operation is supported only for Hyperliquid futures positions in isolated margin mode. A positive amount adds margin, while a negative amount reduces margin.

Rate Limit: 100 requests per 10 seconds (shared with the corresponding REST API rate limit)

##  Client Request

##  Request Parameters

Request ParametersName | Location | Type | Required | Description  
---|---|---|---|---  
» time | body | integer | Required | Timestamp (seconds)  
» event | body | string | Required | Event  
» channel | body | string | Required | Channel name  
» request_id | body | string | Optional | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | body | object | Required | none  
»» symbol | body | string | Required | Hyperliquid futures trading pair  
»» margin | body | string | Required | Margin adjustment amount. A positive value adds margin, while a negative value reduces margin. Values with more than two decimal places are truncated toward zero to two decimal places  
»» position_side | body | string | Optional | Position side (`NONE`, `LONG`, or `SHORT`). In one-way mode, it defaults to `NONE` when omitted  
  
##  Details

**» event** : api

**» channel** : update_isolated_margin

The additional margin, converted to USDT, must be at most 80% of the account's available margin. In hedge mode, set `position_side` to `LONG` or `SHORT`. In one-way mode, the default is `NONE` when this field is omitted.

##  Response Result

Response ResultName | Type | Required | Constraint | Description  
---|---|---|---|---  
» channel | string | Required | none | Channel name  
update_isolated_margin  
» event | string | Required | none | Event  
api  
» request_id | string | Optional | none | Request id which will be sent back by the server to help you identify which request the server responds to  
» payload | object | Required | none | none  
»» symbol | string | Required | none | Futures trading pair  
»» margin | string | Required | none | Isolated margin added or reduced by this request  
»» position_side | string | Required | none | Position side  
» result | object | Required | none | Update result  
»» code | string | Required | none | Response code  
»» message | string | Required | none | Response message  
» time | integer | Required | none | Timestamp (seconds)  
» time_ms | integer | Required | none | Timestamp (milliseconds)  
  
Request example for reducing isolated margin in one-way mode
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "update_isolated_margin",
      "request_id": "request-1",
      "payload": {
        "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
        "margin": "-30",
        "position_side": "NONE"
      }
    }
    

Request example for adding isolated margin to a long position in hedge mode
    
    
    {
      "time": 1754272114,
      "event": "api",
      "channel": "update_isolated_margin",
      "request_id": "request-2",
      "payload": {
        "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
        "margin": "30",
        "position_side": "LONG"
      }
    }
    

Response example
    
    
    {
      "channel": "update_isolated_margin",
      "event": "api",
      "request_id": "request-1",
      "payload": {
        "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
        "margin": "-30",
        "position_side": "NONE"
      },
      "result": {
        "code": "100000",
        "message": "success"
      },
      "time": 1756434168,
      "time_ms": 1756434168948
    }
    

#  Response Codes

##  `code` Description

code DescriptionResponse Code | Description  
---|---  
100000 | Success  
100001 | Parameter missing or invalid  
100002 | Not logged in  
100003 | Connection limit reached  
100004 | Timeout  
100005 | Operation failed  
100006 | Login failed  
100007 | Network error, please try again later  
  
##  `label` Description

For failed private requests, `result.label` has the same meaning as the corresponding [REST error label](/docs/developers/crossex/en/#label-list). Common labels for stock and ETF orders include `SECURITY_ORDER_NOT_SUPPORT` (unsupported account mode), `SECURITY_ORDER_ONLY_SUPPORT_GTC` (only `GTC` is allowed), and `COMMON_FAIL_ORDER_ERROR` (for example, when the market exchange rate is unavailable).

During a futures Rebase, `place_order`, `update_order`, `set_leverage`, `update_isolated_margin`, and `close_position` return `result.label=TRADE_REBASE_TASK_STARTED` for affected trading pairs. Use the REST trading pair lookup to check whether `state` is `rebase`.

Response example with `label`
    
    
    {
      "time": 1787560434,
      "channel": "not_exist",
      "event": "api",
      "result": {
        "code": "100001",
        "label": "COMMON_PARAM_BIND_ERROR",
        "message": "Invalid Parameter, please check api doc"
      },
      "time_ms": 1787560434000,
      "request_id": "xxx"
    }
    

##  Public Market Data Error Codes

When a public subscription or unsubscription fails, `result.status` is `failed`. `error.code` is an integer and `error.message` provides the reason.

`error.code` | Description  
---|---  
`1000000` | At least one trading pair is unsupported. See `error.message` for details.  
`1000001` | Binance limited-level order book supports only 5, 10, and 20 levels.  
`1000002` | OKX limited-level order book supports only 1 and 5 levels.  
`1000003` | Gate futures limited-level order book supports only 1, 5, 10, 20, 50, and 100 levels.  
`1000004` | Gate spot limited-level order book supports only 5, 10, 20, 30, 50, and 100 levels.  
`1000005` | `index_price` supports only `MARGIN` trading pairs.  
`1000006` | The channel is invalid or the `mark_price` request includes a non-futures pair. See `error.message` to distinguish the cases.  
`1000007` | Invalid request event.  
`1000008` | Invalid `payload`.  
`1000100` | Invalid request message format.  
`1000101` | Bybit limited-level order book supports only 1 level.  
`1000102` | The connection has reached the trading-pair subscription limit for this channel.  
`1000103` | The IP has reached its public WebSocket connection limit.  
`1000104` | CrossEx does not offer the `open_interest` channel for Binance futures.  
`1000105` | `funding_rate` and `open_interest` support only futures pairs.  
`1000106` | Kraken does not provide a limited-level order book. Use `order_book_update`.  
`1000107` | Kraken does not support WebSocket Klines.  
`1000108` | The Hyperliquid spot pair is missing a native currency mapping.  
`1000109` | Deribit limited-level order book supports only 1, 5, 10, and 20 levels.  
`1000110` | Deribit Klines support only 1m, 5m, 15m, 30m, 1h, and 1d intervals.  
`1000111` | Hyperliquid limited-level order book supports only 1, 5, 10, and 20 levels.  
`1000112` | The IP has reached its per-minute operation limit.  
`1000113` | The Lighter futures pair is missing a native market ID mapping.  
`1000114` | Aster limited-level order book supports only 1, 5, 10, and 20 levels.  
`1000115` | CrossEx does not offer the `open_interest` channel for Aster futures.  
`1000116` | The connection's send buffer is full.  
`1000117` | The subscription did not complete. Retry later.  
`1000119` | Stocks and ETFs do not support `order_book_update`.  
  
Last Updated: 12/28/2026, 8:09:41 AM