---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#overview
anchor_id: overview
api_type: API
updated_at: 2026-12-10 19:03:26.053518
---

# Overview

Welcome to our API documentation. OKX provides REST and WebSocket APIs to suit your trading needs.  

**Important - OKX API Agreement: continued use constitutes acceptance**  
  
We encourage you to review the [OKX API Agreement](https://www.okx.com/help/okx-api-agreement) in full before continuing to use the API Services. Your continued use of any OKX API Services following the date of this notice constitutes your acceptance of the Agreement in full.   
If you do not agree to the Agreement, you must immediately cease all use of the OKX API Services, including disconnecting any active API integrations, Agent Trade Kit connections, and automated systems that access OKX via APIs.  **Important - Regional API Domain Requirement**  
  
Depending on where you registered, you **must** use the correct domain for both API calls and documentation.   
Using `openapi.okx.com` will not work for the regions below.  
  
**US & AU users** (registered on [app.okx.com](https://app.okx.com)): Use `us.okx.com` as your API domain. See the [US & AU API documentation](https://app.okx.com/docs-v5/en/).  
**EU users** (registered on [my.okx.com](https://my.okx.com)): Use `eea.okx.com` as your API domain. See the [EU API documentation](https://my.okx.com/docs-v5/en/).  

## API Resources and Support

### Tutorials

  * Learn how to trade with API: [Best practice to OKX’s API](/docs-v5/trick_en/#instrument-configuration)
  * Learn python spot trading step by step: [Python Spot Trading Tutorial](/help/how-can-i-do-spot-trading-with-the-jupyter-notebook)
  * Learn python derivatives trading step by step: [Python Derivatives Trading Tutorial](/help/how-can-i-do-derivatives-trading-with-the-jupyter-notebook)

  

### Python libraries

  * Use Python SDK for easier integration: [Python SDK](https://pypi.org/project/python-okx/)
  * Get access to our market maker python sample code [Python market maker sample](https://github.com/okxapi/okx-sample-market-maker)

  

### Customer service

  * Please take 1 minute to help us improve: [API Satisfaction Survey](https://forms.gle/Ehou2xFv5GE1xUGr9)
  * If you have any API-related inquiries, you can reach out to us by scanning the code below via the OKX APP.

![API Technical Support QR Code](images/APISupport-117c8d03.jpeg)

## API key Creation

Please refer to [my api page](/account/my-api) regarding API Key creation.

### Generating an API key

Create an API key on the website before signing any requests. After creating an API key, keep the following information safe:

  * API key
  * Secret key
  * Passphrase

The system returns randomly-generated API keys and SecretKeys. You will need to provide the Passphrase to access the API. We store the salted hash of your Passphrase for authentication. We cannot recover the Passphrase if you have lost it. You will need to create a new set of API key.  
  

### API key permissions

There are three permissions below that can be associated with an API key. One or more permission can be assigned to any key.  

  * `Read` : Can request and view account info such as bills and order history which need read permission
  * `Trade` : Can place and cancel orders, funding transfer, make settings which need write permission
  * `Withdraw` : Can make withdrawals

### API key security

To improve security, we strongly recommend clients linked the API key to IP addresses  

  * Each API key can bind up to 20 IP addresses, which support IPv4/IPv6 and network segment formats.   

API keys that are not linked to an IP address and have `trade` or `withdraw` permissions will expire after 14 days of inactivity. (The API key of demo trading will not expire)   

  * Only when the user calls an API that requires API key authentication will it be considered as the API key is used.
  * Calling an API that does not require API key authentication will not be considered used even if API key information is passed in.
  * For websocket, only operation of logging in will be considered to have used the API key. Any operation though the connection after logging in (such as subscribing/placing an order) will not be considered to have used the API key. Please pay attention.

Users can get the usage records of the API key with `trade` or `withdraw` permissions but unlinked to any IP address though [Security Center](/account/security).

## REST Authentication

### Making Requests

All private REST requests must contain the following headers:

  * `OK-ACCESS-KEY` The API key as a String.

  * `OK-ACCESS-SIGN` The Base64-encoded signature (see Signing Messages subsection for details).

  * `OK-ACCESS-TIMESTAMP` Request timestamp in ISO 8601 UTC format with millisecond precision, e.g. `2020-12-08T09:08:57.715Z`. The server rejects requests where this differs from server time by more than 30 seconds (error 50102). Always use UTC — local timezone offset is the most common cause of error 50102. Synchronise with GET /api/v5/public/time before placing orders.

  * `OK-ACCESS-PASSPHRASE` The passphrase you specified when creating the API key.

Request bodies should have content type `application/json` and be in valid JSON format.

### Signature

> Signing Messages

The `OK-ACCESS-SIGN` header is generated as follows:

  * Create a pre-hash string of timestamp + method + requestPath + body (where + represents String concatenation).
  * Prepare the SecretKey.
  * Sign the pre-hash string with the SecretKey using the HMAC SHA256.
  * Encode the signature in the Base64 format.

Example: `sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp + 'GET' + '/api/v5/account/balance?ccy=BTC', SecretKey))`

The `timestamp` value is the same as the `OK-ACCESS-TIMESTAMP` header with millisecond ISO format, e.g. `2020-12-08T09:08:57.715Z`.

The request method should be in UPPERCASE: e.g. `GET` and `POST`.

The `requestPath` is the path of requesting an endpoint.

Example: `/api/v5/account/balance`

The `body` refers to the String of the request body. It can be omitted if there is no request body (frequently the case for `GET` requests).

Example: `{"instId":"BTC-USDT","lever":"5","mgnMode":"isolated"}`

`GET` request parameters are counted as requestpath, not body 

The SecretKey is generated when you create an API key.

Example: `22582BD0CFF14C41EDBF1AB98506286D`

## WebSocket

### Overview

WebSocket is a new HTML5 protocol that achieves full-duplex data transmission between the client and server, allowing data to be transferred effectively in both directions. A connection between the client and server can be established with just one handshake. The server will then be able to push data to the client according to preset rules. Its advantages include:

  * The WebSocket request header size for data transmission between client and server is only 2 bytes.
  * Either the client or server can initiate data transmission.
  * There's no need to repeatedly create and delete TCP connections, saving resources on bandwidth and server.

We recommend developers use WebSocket API to retrieve market data and order book depth. 

### Connect

**Connection limit** : 3 requests per second (based on IP)

When subscribing to a public channel, use the address of the public service. When subscribing to a private channel, use the address of the private service

**Request limit** : 

The total number of 'subscribe'/'unsubscribe'/'login' requests per connection is limited to 480 times per hour.

If there’s a network problem, the system will automatically disable the connection. 

The connection will break automatically if the subscription is not established or data has not been pushed for more than 30 seconds. 

To keep the connection stable: 

1\. Set a timer of N seconds whenever a response message is received, where N is less than 30. 

2\. If the timer is triggered, which means that no new message is received within N seconds, send the String 'ping'. 

3\. Expect a 'pong' as a response. If the response message is not received within N seconds, please raise an error or reconnect. 

### Connection count limit

The limit will be set at 30 WebSocket connections per specific WebSocket channel per sub-account. Each WebSocket connection is identified by the unique `connId`.

  

The WebSocket channels subject to this limitation are as follows:

  1. [Orders channel](/docs-v5/en/#order-book-trading-trade-ws-order-channel)
  2. [Account channel](/docs-v5/en/#trading-account-websocket-account-channel)
  3. [Positions channel](/docs-v5/en/#trading-account-websocket-positions-channel)
  4. [Balance and positions channel](/docs-v5/en/#trading-account-websocket-balance-and-position-channel)
  5. [Position risk warning channel](/docs-v5/en/#trading-account-websocket-position-risk-warning)
  6. [Account greeks channel](/docs-v5/en/#trading-account-websocket-account-greeks-channel)

If users subscribe to the same channel through the same WebSocket connection through multiple arguments, for example, by using `{"channel": "orders", "instType": "ANY"}` and `{"channel": "orders", "instType": "SWAP"}`, it will be counted once only. If users subscribe to the listed channels (such as orders and accounts) using either the same or different connections, it will not affect the counting, as these are considered as two different channels. The system calculates the number of WebSocket connections per channel.

  

The platform will send the number of active connections to clients through the `channel-conn-count` event message **to new channel subscriptions**.

> Connection count update
    
    
    {
        "event":"channel-conn-count",
        "channel":"orders",
        "connCount": "2",
        "connId":"abcd1234"
    }
    
    

  

When the limit is breached, generally the latest connection that sends the subscription request will be rejected. Client will receive the usual subscription acknowledgement followed by the `channel-conn-count-error` from the connection that the subscription has been terminated. In exceptional circumstances the platform may unsubscribe existing connections.

> Connection limit error
    
    
    {
        "event": "channel-conn-count-error",
        "channel": "orders",
        "connCount": "30",
        "connId":"a4d3ae55"
    }
    
    

  

Order operations through WebSocket, including place, amend and cancel orders, are not impacted through this change.

### Login

> Request Example
    
    
    {
      "op": "login",
      "args": [
        {
          "apiKey": "******",
          "passphrase": "******",
          "timestamp": "1538054050",
          "sign": "7L+zFQ+CEgGu5rzCj4+BdV2/uUHGqddA9pI6ztsRRPs="
        }
      ]
    }
    

#### Request Parameters

Parameter | Type | Required | Description  
---|---|---|---  
op | String | Yes | Operation  
`login`  
args | Array of objects | Yes | List of account to login  
> apiKey | String | Yes | API Key  
> passphrase | String | Yes | API Key password  
> timestamp | String | Yes | Unix Epoch time, the unit is seconds  
> sign | String | Yes | Signature string  
  
> Successful Response Example
    
    
    {
      "event": "login",
      "code": "0",
      "msg": "",
      "connId": "a4d3ae55"
    }
    

> Failure Response Example
    
    
    {
      "event": "error",
      "code": "60009",
      "msg": "Login failed.",
      "connId": "a4d3ae55"
    }
    

#### Response parameters

Parameter | Type | Required | Description  
---|---|---|---  
event | String | Yes | Operation  
`login`  
`error`  
code | String | No | Error code  
msg | String | No | Error message  
connId | String | Yes | WebSocket connection ID  
  
**apiKey** : Unique identification for invoking API. Requires user to apply one manually.

**passphrase** : API Key password

**timestamp** : the Unix Epoch time, the unit is seconds, e.g. 1704876947

**sign** : signature string, the signature algorithm is as follows:

First concatenate `timestamp`, `method`, `requestPath`, strings, then use HMAC SHA256 method to encrypt the concatenated string with SecretKey, and then perform Base64 encoding.

**secretKey** : The security key generated when the user applies for API key, e.g. `22582BD0CFF14C41EDBF1AB98506286D`

**Example of timestamp** : const timestamp = '' + Date.now() / 1,000

**Among sign example** : sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp +'GET'+'/users/self/verify', secretKey))

**method** : always 'GET'.

**requestPath** : always '/users/self/verify'

The request will expire 30 seconds after the timestamp. If your server time differs from the API server time, we recommended using the REST API to query the API server time and then set the timestamp. 

### Subscribe

**Subscription Instructions**

> Request format description
    
    
    {
      "id": "1512",
      "op": "subscribe",
      "args": ["<SubscriptionTopic>"]
    }
    

WebSocket channels are divided into two categories: `public` and `private` channels.

`Public channels` \-- No authentication is required, include tickers channel, K-Line channel, limit price channel, order book channel, and mark price channel etc.

`Private channels` \-- including account channel, order channel, and position channel, etc -- require log in.

Users can choose to subscribe to one or more channels, and the total length of multiple channels cannot exceed 64 KB.

Below is an example of subscription parameters. The requirement of subscription parameters for each channel is different. For details please refer to the specification of each channels.

> Request Example
    
    
    {
        "id": "1512",
        "op":"subscribe",
        "args":[
            {
                "channel":"tickers",
                "instId":"BTC-USDT"
            }
        ]
    }
    

**Request parameters**

Parameter | Type | Required | Description  
---|---|---|---  
id | String | No | Unique identifier of the message   
Provided by client. It will be returned in response message for identifying the corresponding request.   
A combination of case-sensitive alphanumerics, all numbers, or all letters of up to 32 characters.  
op | String | Yes | Operation  
`subscribe`  
args | Array of objects | Yes | List of subscribed channels  
> channel | String | Yes | Channel name  
> instType | String | No | Instrument type  
`SPOT`  
`MARGIN`  
`SWAP`  
`FUTURES`  
`OPTION`  
`ANY`  
> instFamily | String | No | Instrument family  
Applicable to `FUTURES`/`SWAP`/`OPTION`  
> instId | String | No | Instrument ID  
  
> Response Example
    
    
    {
        "id": "1512",
        "event": "subscribe",
        "arg": {
            "channel": "tickers",
            "instId": "BTC-USDT"
        },
        "connId": "accb8e21"
    }
    

**Return parameters**

Parameter | Type | Required | Description  
---|---|---|---  
id | String | No | Unique identifier of the message  
event | String | Yes | Event  
`subscribe`  
`error`  
arg | Object | No | Subscribed channel  
> channel | String | Yes | Channel name  
> instType | String | No | Instrument type  
`SPOT`  
`MARGIN`  
`SWAP`  
`FUTURES`  
`OPTION`  
`ANY`  
> instFamily | String | No | Instrument family  
Applicable to `FUTURES`/`SWAP`/`OPTION`  
> instId | String | No | Instrument ID  
code | String | No | Error code  
msg | String | No | Error message  
connId | String | Yes | WebSocket connection ID  
  
### Unsubscribe

Unsubscribe from one or more channels.

> Request format description
    
    
    {
      "op": "unsubscribe",
      "args": ["< SubscriptionTopic> "]
    }
    

> Request Example
    
    
    {
      "op": "unsubscribe",
      "args": [
        {
          "channel": "tickers",
          "instId": "BTC-USDT"
        }
      ]
    }
    

**Request parameters**

Parameter | Type | Required | Description  
---|---|---|---  
op | String | Yes | Operation  
`unsubscribe`  
args | Array of objects | Yes | List of channels to unsubscribe from  
> channel | String | Yes | Channel name  
> instType | String | No | Instrument type  
`SPOT`  
`MARGIN`  
`SWAP`  
`FUTURES`  
`OPTION`  
`ANY`  
> instFamily | String | No | Instrument family  
Applicable to `FUTURES`/`SWAP`/`OPTION`  
> instId | String | No | Instrument ID  
  
> Response Example
    
    
    {
        "event": "unsubscribe",
        "arg": {
            "channel": "tickers",
            "instId": "BTC-USDT"
        },
        "connId": "d0b44253"
    }
    

**Response parameters**

Parameter | Type | Required | Description  
---|---|---|---  
event | String | Yes | Event  
`unsubscribe`  
`error`  
arg | Object | No | Unsubscribed channel  
> channel | String | Yes | Channel name  
> instType | String | No | Instrument type  
`SPOT`  
`MARGIN`  
`SWAP`  
`FUTURES`  
`OPTION`  
> instFamily | String | No | Instrument family  
Applicable to `FUTURES`/`SWAP`/`OPTION`  
> instId | String | No | Instrument ID  
code | String | No | Error code  
msg | String | No | Error message  
  
### Notification

WebSocket has introduced a new message type (event = `notice`).   
  

Client will receive the information in the following scenarios:

  * Websocket disconnect for service upgrade  

60 seconds prior to the upgrade of the WebSocket service, the notification message will be sent to users indicating that the connection will soon be disconnected. Users are encouraged to establish a new connection to prevent any disruptions caused by disconnection.

> Response Example
    
    
    {
        "event": "notice",
        "code": "64008",
        "msg": "The connection will soon be closed for a service upgrade. Please reconnect.",
        "connId": "a4d3ae55"
    }
    

  * WebSocket port 8443 retirement  

When a connection is established on port 8443, the notification message will be sent once after the handshake succeeds, indicating that port 8443 will soon be retired. The connection stays open. Users are encouraged to migrate to port 443.

> Response Example
    
    
    {
        "event": "notice",
        "code": "64010",
        "msg": "WebSocket port 8443 will be retired soon. Please migrate to port 443.",
        "connId": "d7d6f1f5"
    }
    

  
  
The `notice` message type is supported by all WebSocket endpoints (/ws/v5/public, /ws/v5/private, /ws/v5/business, and /ws/v5/public-sbe).

## Account mode

To facilitate your trading experience, please set the appropriate account mode before starting trading.

In the trading account trading system, 4 account modes are supported: `Spot mode`, `Futures mode`, `Multi-currency margin mode`, and `Portfolio margin mode`.

You need to set on the Web/App for the first set of every account mode.

## Production Trading Services

The Production Trading URL: 

  * REST: `https://openapi.okx.com`  

  * Public WebSocket: `wss://ws.okx.com/ws/v5/public`  

  * Private WebSocket: `wss://ws.okx.com/ws/v5/private`
  * Business WebSocket: `wss://ws.okx.com/ws/v5/business`

## Demo Trading Services

Currently, the API works for Demo Trading, but some functions are not supported, such as `withdraw`,`deposit`,`purchase/redemption`, etc.

The Demo Trading URL: 

  * REST: `https://openapi.okx.com`  

  * Public WebSocket: `wss://wspap.okx.com/ws/v5/public`  

  * Private WebSocket: `wss://wspap.okx.com/ws/v5/private`  

  * Business WebSocket: `wss://wspap.okx.com/ws/v5/business`

OKX account can be used for login on Demo Trading. If you already have an OKX account, you can log in directly.

Start API Demo Trading by the following steps:  
Login OKX —> Trade —> Demo Trading —> Personal Center —> Demo Trading API -> Create Demo Trading API Key —> Start your Demo Trading

Note: `x-simulated-trading: 1` needs to be added to the header of the Demo Trading request. 

> Http Header Example 
    
    
    Content-Type: application/json
    
    OK-ACCESS-KEY: 37c541a1-****-****-****-10fe7a038418
    
    OK-ACCESS-SIGN: leaVRETrtaoEQ3yI9qEtI1CZ82ikZ4xSG5Kj8gnl3uw=
    
    OK-ACCESS-PASSPHRASE: 1****6
    
    OK-ACCESS-TIMESTAMP: 2020-03-28T12:21:41.274Z
    
    x-simulated-trading: 1
    

## General Info

**The rules for placing orders at the exchange level are as follows:**

  * The maximum number of pending orders (including post only orders, limit orders and taker orders that are being processed): 4,000 
  * The maximum number of pending orders per trading symbol is 500, the limit of 500 pending orders applies to the following **order types** : 

    * Limit
    * Market
    * Post only
    * Fill or Kill (FOK)
    * Immediate or Cancel (IOC)
    * Market order with Immediate-or-Cancel order (optimal limit IOC)
    * Take Profit / Stop Loss (TP/SL)
    * Limit and market orders triggered under the order types below: 
      * Take Profit / Stop Loss (TP/SL)
      * Trigger
      * Trailing stop
      * Arbitrage
      * Iceberg
      * TWAP
      * Recurring buy
  * The maximum number of pending spread orders: 500 across all spreads

  * The maximum number of pending algo orders: 

    * TP/SL order: 100 per instrument
    * Trigger order: 500
    * Trailing order: 50
    * Iceberg order: 100
    * TWAP order: 20
  * The maximum number of grid trading

    * Spot grid: 100
    * Contract grid: 100

  

**The rules for trading are as follows:**

  * When the number of maker orders matched with a taker order exceeds the maximum number limit of 1000, the taker order will be canceled. 
    * The limit orders will only be executed with a portion corresponding to 1000 maker orders and the remainder will be canceled.
    * Fill or Kill (FOK) orders will be canceled directly.

  

**The rules for the returning data are as follows:**

  * `code` and `msg` represent the request result or error reason when the return data has `code`, and has not `sCode`;

  * It is `sCode` and `sMsg` that represent the request result or error reason when the return data has `sCode` rather than `code` and `msg`.

  

**`instFamily` and `uly` parameter explanation:**

  * The following explanation is based on the `BTC` contract, other contracts are similar.
  * `uly` is the index, like "BTC-USD", and there is a one-to-many relationship with the settlement and margin currency (`settleCcy`).
  * `instFamily` is the trading instrument family, like `BTC-USD_UM`, and there is a one-to-one relationship with the settlement and margin currency (`settleCcy`).
  * The following table shows the corresponding relationship of `uly`, `instFamily`, `settleCcy` and `instId`.

**Contract Type** | **uly** | **instFamily** | **settleCcy** | **Delivery contract instId** | **Swap contract instId**  
---|---|---|---|---|---  
USDT-margined contract | BTC-USDT | BTC-USDT | USDT | BTC-USDT-250808 | BTC-USDT-SWAP  
USDC-margined contract | BTC-USDC | BTC-USDC | USDC | BTC-USDC-250808 | BTC-USDC-SWAP  
USD-margined contract | BTC-USD | **BTC-USD_UM** | **USDⓈ** | **BTC-USD_UM-250808** | **BTC-USD_UM-SWAP**  
Coin-margined contract | BTC-USD | **BTC-USD** | **BTC** | **BTC-USD-250808** | **BTC-USD-SWAP**  
  
Note:  
1\. USDⓈ represents USD and multiple USD stable coins, like USDC, USDG.  
2\. The settlement and margin currency refers to the `settleCcy` field returned by the [Get instruments](/docs-v5/en/#trading-account-rest-api-get-instruments) endpoint.

## Transaction Timeouts

Orders may not be processed in time due to network delay or busy OKX servers. You can configure the expiry time of the request using `expTime` if you want the order request to be discarded after a specific time.

If `expTime` is specified in the requests for Place (multiple) orders or Amend (multiple) orders, the request will not be processed if the current system time of the server is after the `expTime`.

### REST API

Set the following parameters in the request header

Parameter | Type | Required | Description  
---|---|---|---  
expTime | String | No | Request effective deadline. Unix timestamp format in milliseconds, e.g. `1597026383085`  
  
The following endpoints are supported:

  * [Place order](/docs-v5/en/#order-book-trading-trade-post-place-order)
  * [Place multiple orders](/docs-v5/en/#order-book-trading-trade-post-place-multiple-orders)
  * [Amend order](/docs-v5/en/#order-book-trading-trade-post-amend-order)
  * [Amend multiple orders](/docs-v5/en/#order-book-trading-trade-post-amend-multiple-orders)
  * [POST / Place sub order](/docs-v5/en/#order-book-trading-signal-bot-trading-post-place-sub-order) under signal bot trading

> Request Example
    
    
    curl -X 'POST' \
      'https://openapi.okx.com/api/v5/trade/order' \
      -H 'accept: application/json' \
      -H 'Content-Type: application/json' \
      -H 'OK-ACCESS-KEY: *****' \
      -H 'OK-ACCESS-SIGN: *****'' \
      -H 'OK-ACCESS-TIMESTAMP: *****'' \
      -H 'OK-ACCESS-PASSPHRASE: *****'' \
      -H 'expTime: 1597026383085' \   // request effective deadline
      -d '{
      "instId": "BTC-USDT",
      "tdMode": "cash",
      "side": "buy",
      "ordType": "limit",
      "px": "1000",
      "sz": "0.01"
    }'
    

### WebSocket

The following parameters are set in the request

Parameter | Type | Required | Description  
---|---|---|---  
expTime | String | No | Request effective deadline. Unix timestamp format in milliseconds, e.g. `1597026383085`  
  
The following endpoints are supported:

  * [Place order](/docs-v5/en/#order-book-trading-trade-ws-place-order)
  * [Place multiple orders](/docs-v5/en/#order-book-trading-trade-ws-place-multiple-orders)
  * [Amend order](/docs-v5/en/#order-book-trading-trade-ws-amend-order)
  * [Amend multiple orders](/docs-v5/en/#order-book-trading-trade-ws-amend-multiple-orders)

> Request Example
    
    
    {
        "id": "1512",
        "op": "order",
        "expTime":"1597026383085",  // request effective deadline
        "args": [{
            "side": "buy",
            "instId": "BTC-USDT",
            "tdMode": "isolated",
            "ordType": "market",
            "sz": "100"
        }]
    }
    

## Rate Limits

Our REST and WebSocket APIs use rate limits to protect our APIs against malicious usage so our trading platform can operate reliably and fairly.  
When a request is rejected by our system due to rate limits, the system returns error code 50011 (Rate limit reached. Please refer to API documentation and throttle requests accordingly).  
The rate limit is different for each endpoint. You can find the limit for each endpoint from the endpoint details. Rate limit definitions are detailed below:

  * WebSocket login and subscription rate limits are based on connection.

  * Public unauthenticated REST rate limits are based on IP address.

  * Private REST rate limits are based on User ID (sub-accounts have individual User IDs).

  * WebSocket order management rate limits are based on User ID (sub-accounts have individual User IDs).

### Trading-related APIs

For Trading-related APIs (place order, cancel order, and amend order) the following conditions apply:

  * Rate limits are shared across the REST and WebSocket channels. 

  * Rate limits for placing orders, amending orders, and cancelling orders are independent from each other. 

  * Rate limits are defined on the Instrument ID level (except Options)

  * Rate limits for Options are defined based on the Instrument Family level. Refer to the [Get instruments](/docs-v5/en/#public-data-rest-api-get-instruments) endpoint to view Instrument Family information.

  * Rate limits for a multiple order endpoint and a single order endpoint are also independent, with the exception being when there is only one order sent to a multiple order endpoint, the order will be counted as a single order and adopt the single order rate limit.

  * An order can have at most 3 amend requests in progress at the same time. A further amend request submitted while 3 are still in progress is rejected with error code 51513.

### Sub-account rate limit

At the sub-account level, we allow a maximum of 1000 order requests per 2 seconds. Only new order requests and amendment order requests will be counted towards this limit. The limit encompasses all requests from the endpoints below. For batch order requests consisting of multiple orders, each order will be counted individually. Error code 50061 is returned when the sub-account rate limit is exceeded. The existing rate limit rule per instrument ID remains unchanged and the existing rate limit and sub-account rate limit will operate in parallel. If clients require a higher rate limit, clients can trade via multiple sub-accounts.

  * [POST / Place order](/docs-v5/en/#order-book-trading-trade-post-place-order)
  * [POST / Place multiple orders](/docs-v5/en/#order-book-trading-trade-post-place-multiple-orders)
  * [POST / Amend order](/docs-v5/en/#order-book-trading-trade-post-amend-order)
  * [POST / Amend multiple orders](/docs-v5/en/#order-book-trading-trade-post-amend-multiple-orders)

  * [WS / Place order](/docs-v5/en/#order-book-trading-trade-ws-place-order)

  * [WS / Place multiple orders](/docs-v5/en/#order-book-trading-trade-ws-place-multiple-orders)

  * [WS / Amend order](/docs-v5/en/#order-book-trading-trade-ws-amend-order)

  * [WS / Amend multiple orders](/docs-v5/en/#order-book-trading-trade-ws-amend-multiple-orders)   

### Fill ratio based sub-account rate limit

This is only applicable to >= VIP5 customers.   
As an incentive for more efficient trading, the exchange will offer a higher sub-account rate limit to clients with a high trade fill ratio.   
  
The exchange calculates two ratios based on the transaction data from the past 7 days at 00:00 UTC.

  1. Sub-account fill ratio: This ratio is determined by dividing (the trade volume in USDT of the sub-account) by (sum of (new and amendment request count per symbol * symbol multiplier) of the sub-account). Note that the master trading account itself is also considered as a sub-account in this context.
  2. Master account aggregated fill ratio: This ratio is calculated by dividing (the trade volume in USDT on the master account level) by (the sum (new and amendment count per symbol * symbol multiplier] of all sub-accounts).

  

The symbol multiplier allows for fine-tuning the weight of each symbol. A smaller symbol multiplier (<1) is used for smaller pairs that require more updates per trading volume. All instruments have a default symbol multiplier, and some instruments will have overridden symbol multipliers.

InstType | Override rule | Overridden symbol multiplier | Default symbol multiplier  
---|---|---|---  
Perpetual Futures | Per instrument ID | `1`   
Instrument ID:   
BTC-USDT-SWAP   
BTC-USD-SWAP   
ETH-USDT-SWAP   
ETH-USD-SWAP | `0.2`  
Expiry Futures | Per instrument Family | `0.3`   
Instrument Family:   
BTC-USDT   
BTC-USD   
ETH-USDT   
ETH-USD | `0.1`  
Spot | Per instrument ID | `0.5`   
Instrument ID:   
BTC-USDT   
ETH-USDT | `0.1`  
Options | Per instrument Family |  | `0.1`  
  
The fill ratio computation excludes block trading, spread trading, MMP and fiat orders for order count; and excludes block trading, spread trading for trade volume. Only successful order requests (sCode=0) are considered.

  
  

At 08:00 UTC, the system will use the maximum value between the sub-account fill ratio and the master account aggregated fill ratio based on the data snapshot at 00:00 UTC to determine the sub-account rate limit based on the table below. For broker (non-disclosed) clients, the system considers the sub-account fill ratio only.

| Fill ratio[x<=ratio<y) | Sub-account rate limit per 2 seconds(new and amendment)  
---|---|---  
Tier 1 | [0,1) | 1,000  
Tier 2 | [1,2) | 1,250  
Tier 3 | [2,3) | 1,500  
Tier 4 | [3,5) | 1,750  
Tier 5 | [5,10) | 2,000  
Tier 6 | [10,20) | 2,500  
Tier 7 | [20,50) | 3,000  
Tier 8 | >= 50 | 10,000  
  
If there is an improvement in the fill ratio and rate limit to be uplifted, the uplift will take effect immediately at 08:00 UTC. However, if the fill ratio decreases and the rate limit needs to be lowered, a one-day grace period will be granted, and the lowered rate limit will only be implemented on T+1 at 08:00 UTC. On T+1, if the fill ratio improves, the higher rate limit will be applied accordingly. In the event of client demotion to VIP4, their rate limit will be downgraded to Tier 1, accompanied by a one-day grace period.

  

If the 7-day trading volume of a sub-account is less than 1,000,000 USDT, the fill ratio of the master account will be applied to it.

  

For newly created sub-accounts, the Tier 1 rate limit will be applied at creation until T+1 8am UTC, at which the normal rules will be applied.

  

Block trading, spread trading, MMP and spot/margin orders are exempted from the sub-account rate limit.

  

The exchange offers [GET / Account rate limit](/docs-v5/en/#order-book-trading-trade-get-account-rate-limit) endpoint that provides ratio and rate limit data, which will be updated daily at 8am UTC. It will return the sub-account fill ratio, the master account aggregated fill ratio, current sub-account rate limit and sub-account rate limit on T+1 (applicable if the rate limit is going to be demoted).   
  
The fill ratio and rate limit calculation example is shown below. Client has 3 accounts, symbol multiplier for BTC-USDT-SWAP = 1 and XRP-USDT = 0.1.

  1. Account A (master account): 
     1. BTC-USDT-SWAP trade volume = 100 USDT, order count = 10;
     2. XRP-USDT trade volume = 20 USDT, order count = 15;
     3. Sub-account ratio = (100+20) / (10 * 1 + 15 * 0.1) = 10.4
  2. Account B (sub-account): 
     1. BTC-USDT-SWAP trade volume = 200 USDT, order count = 100;
     2. XRP-USDT trade volume = 20 USDT, order count = 30;
     3. Sub-account ratio = (200+20) / (100 * 1 + 30 * 0.1) = 2.13
  3. Account C (sub-account): 
     1. BTC-USDT-SWAP trade volume = 300 USDT, order count = 1000;
     2. XRP-USDT trade volume = 20 USDT, order count = 45;
     3. Sub-account ratio = (300+20) / (100 * 1 + 45 * 0.1) = 3.06
  4. Master account aggregated fill ratio = (100+20+200+20+300+20) / (10 * 1 + 15 * 0.1 + 100 * 1 + 30 * 0.1 + 100 * 1 + 45 * 0.1) = 3.01
  5. Rate limit of accounts 
     1. Account A = max(10.4, 3.01) = 10.4 -> 2500 order requests/2s
     2. Account B = max(2.13, 3.01) = 3.01 -> 1750 order requests/2s
     3. Account C = max(3.06, 3.01) = 3.06 -> 1750 order requests/2s

### Best practices

If you require a higher request rate than our rate limit, you can set up different sub-accounts to batch request rate limits. We recommend this method for throttling or spacing out requests in order to maximize each accounts' rate limit and avoid disconnections or rejections. 

## Global Liquidity Program

### Introduction

The OKX Global Liquidity Program (GLP) offers fee benefits to eligible market makers based on trading or quoting performance.

  * **GLP-A** : Type A (top) pairs. Assessed weekly on unadjusted trading market share, separately for Maker and Taker. Benefit: VIP 9 + Colo.
  * **GLP-B** : Type B pairs (most other pairs). Assessed weekly on adjusted trading market share, separately for Maker and Taker. Benefit: VIP 6–9, with Colo at VIP 9. Expiry Futures & Nitro Spreads are assessed across all pairs on unadjusted share.
  * **GLP-C** : Liquidity-incentive pairs (Spot and Perpetuals). Assessed hourly on bilateral weighted quoting share. Benefit: VIP 6–9 Maker fees from the next hour.

Participants must meet AUM and organic VIP tier requirements; see the [OKX Liquidity Program page](https://www.okx.com/fees/liquidity-program) for details. Where more than one program applies, the most favorable fee applies. Program participants are not eligible for other VIP-related or volume-related promotions or rebates.

Only enrolled accounts can access the user endpoints in this section. A sub-account API key returns the master account's data.

[Program details](https://www.okx.com/help/introducing-the-okx-global-liquidity-program) · [GLP Workspace](https://www.okx.com/glp-workspace) · To apply, contact your Relationship Manager or email `institutional@okx.com`.

**Common error codes**

Error code | HTTP status code | Error message  
---|---|---  
50001 | 503 | Service temporarily unavailable. Please try again later.  
50014 | 200 | Parameter {param0} can not be empty  
50016 | 200 | Parameter {param0} does not match parameter {param1}  
50026 | 500 | System error. Try again later  
50030 | 200 | You don't have permission to use this API endpoint  
51000 | 200 | Parameter error  
  
### GLP-A / GLP-B

#### Get GLP instrument types

Retrieve the GLP-A / GLP-B classification of SPOT and SWAP instruments. Use this endpoint to check which program and pool an instrument is assessed under. Expiry Futures & Nitro Spreads are not classified by pair type; all pairs are assessed together. GLP-C instruments are listed by Get GLP-C eligible instruments. Classifications and volume weights are for reference only; the OKX website and the program brochure prevail.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: IP

##### HTTP Request

`GET /api/v5/public/mm-instrument-types`

> Request Example
    
    
    GET /api/v5/public/mm-instrument-types?instType=SWAP
    
    
    
    import okx.PublicData as PublicData
    
    flag = "0"  # Production trading: 0, Demo trading: 1
    
    publicDataAPI = PublicData.PublicAPI(flag=flag)
    
    # Retrieve the list of GLP-A / GLP-B instrument classifications
    result = publicDataAPI.get_mm_instrument_types(
        instType="SWAP"
    )
    print(result)
    

##### Request Parameters

Parameter | Type | Required | Description  
---|---|---|---  
instType | String | No | Instrument type.  
`SPOT`  
`SWAP`  
When not specified, returns all types.  
instId | String | No | Instrument ID, e.g. `BTC-USDT`, `BTC-USDT-SWAP`.  
When specified, returns at most one record.  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instId": "BTC-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "A"
            },
            {
                "instId": "ETH-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "A"
            },
            {
                "instId": "XAU-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "B-TradFi"
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
instId | String | Instrument ID, e.g. `BTC-USDT-SWAP`  
instType | String | Instrument type.  
`SPOT`  
`SWAP`  
pairType | String | GLP-A / GLP-B classification.  
`A`: Type A pair. Assessed under GLP-A (unadjusted share)  
`B-Crypto`: Type B crypto pair. Assessed under GLP-B; volume weight 1×  
`B-TradFi`: Type B TradFi pair (Spot and Perpetuals). Assessed under GLP-B; volume weight 2×  
`Type Special`: GLP Special Pair. Assessed under GLP-B; volume weight 4×  
  
#### Get GLP v2 overview

Retrieve active GLP-A / GLP-B enrollments, current tiers, estimated next tiers, tier requirements, and week-to-date performance for the authenticated account. A sub-account API key retrieves the master account's data.

Weekly assessment: upgrades take effect on Tuesday 00:00 (UTC+8) and downgrades on Wednesday 00:00 (UTC+8). `gracePeriodEndTime` is the earliest time a downgrade can take effect.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/overview`

> Request Example
    
    
    GET /api/v5/users/glp/v2/overview
    

##### Request Parameters

No request parameters.

> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "programs": [
                    {
                        "bizId": "16",
                        "program": "GLP_B",
                        "side": "MAKER",
                        "instrument": "PERP",
                        "currentTier": "Tier 2",
                        "estNextTier": "Tier 2",
                        "estNextStatus": "qualify",
                        "gracePeriodEndTime": "",
                        "requirement": [
                            {
                                "tier": "Tier 1",
                                "share": "0.005"
                            },
                            {
                                "tier": "Tier 2",
                                "share": "0.003"
                            }
                        ],
                        "performance": [
                            {
                                "date": "1726531200000",
                                "assessPeriod": "PREVIOUS",
                                "share": "0.0035",
                                "vol": "140000"
                            },
                            {
                                "date": "1726876800000",
                                "assessPeriod": "CURRENT",
                                "share": "0.004",
                                "vol": "200"
                            }
                        ]
                    }
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
programs | Array of objects | Active GLP enrollments. Empty array when none available.  
> bizId | String | Product and trading-side identifier.  
`14`: SPOT MAKER  
`15`: FUT_NTO MAKER  
`16`: PERP MAKER  
`17`: SPOT TAKER  
`18`: FUT_NTO TAKER  
`19`: PERP TAKER  
> program | String | GLP program name.  
`GLP_A`  
`GLP_B`  
> side | String | Trading side.  
`MAKER`  
`TAKER`  
> instrument | String | GLP product category.  
`SPOT`: Spot trading  
`PERP`: Perpetuals  
`FUT_NTO`: Expiry Futures and Nitro  
> currentTier | String | GLP tier currently in effect. Empty string when unavailable.  
> estNextTier | String | Estimated GLP tier based on latest assessment. Empty string when unavailable.  
> estNextStatus | String | Estimated tier outcome.  
`disqualify`  
`downgrade`  
`qualify`  
`upgrade`  
Empty string when unavailable.  
> gracePeriodEndTime | String | Earliest date on which a downgrade can take effect. Unix timestamp in milliseconds. Empty string when not applicable.  
> requirement | Array of objects | Market-share thresholds for GLP tiers.  
>> tier | String | GLP tier name.  
>> share | String | Required market share as a decimal fraction. GLP-A thresholds are unadjusted share; GLP-B Spot / Perpetual thresholds are adjusted share. `"0.007"` = 0.7%. `null` when unavailable.  
> performance | Array of objects | Week-to-date performance by trading date.  
>> date | String | Trading date. Unix timestamp in milliseconds.  
>> assessPeriod | String | Assessment period containing this trading date.  
`PREVIOUS`  
`CURRENT`  
>> share | String | Week-to-date market share as a decimal fraction. `null` when unavailable.  
>> vol | String | Week-to-date trading volume. `null` when unavailable.  
  
#### Get GLP v2 assessment details

Retrieve daily and week-to-date GLP-A / GLP-B performance for the selected product and trading side within the current assessment week. A sub-account API key retrieves the master account's data.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/details`

> Request Example
    
    
    GET /api/v5/users/glp/v2/details?bizId=16
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
bizId | String | Yes | Product and trading-side identifier.  
`14`: SPOT MAKER  
`15`: FUT_NTO MAKER  
`16`: PERP MAKER  
`17`: SPOT TAKER  
`18`: FUT_NTO TAKER  
`19`: PERP TAKER  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "assessStartTime": "1726790400000",
                "assessEndTime": "1727308800000",
                "performance": [
                    {
                        "date": "1726790400000",
                        "origVol": "100",
                        "origShare": "0.004",
                        "adjVol": "200",
                        "adjShare": "0.004",
                        "accOrigVol": "100",
                        "accOrigShare": "0.004",
                        "accAdjVol": "200",
                        "accAdjShare": "0.004"
                    },
                    {
                        "date": "1726876800000",
                        "origVol": "200",
                        "origShare": "0.004",
                        "adjVol": "400",
                        "adjShare": "0.004",
                        "accOrigVol": "300",
                        "accOrigShare": "0.004",
                        "accAdjVol": "600",
                        "accAdjShare": "0.004"
                    }
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
assessStartTime | String | Start of the assessment period. Unix timestamp in milliseconds.  
assessEndTime | String | End of the assessment period. Unix timestamp in milliseconds.  
performance | Array of objects | Daily and week-to-date performance. Empty array when no data available.  
> date | String | Trading date. Unix timestamp in milliseconds.  
> origVol | String | Daily unadjusted trading volume. Used for GLP-A and for Expiry Futures & Nitro. `null` when unavailable.  
> origShare | String | Daily unadjusted market share as a decimal fraction. Used for GLP-A and for Expiry Futures & Nitro. `null` when unavailable.  
> adjVol | String | Daily weighted Type B trading volume. Used for GLP-B Spot / Perpetuals. `null` when unavailable.  
> adjShare | String | Daily adjusted share as a decimal fraction. Used for GLP-B Spot / Perpetuals. Adjusted share = weighted Type B volume ÷ (platform Type B pool volume − GLP-A Tier 1 participants' volume in that pool). `null` when unavailable.  
> accOrigVol | String | Week-to-date trading volume before weighting. `null` when unavailable.  
> accOrigShare | String | Week-to-date market share as a decimal fraction. `null` when unavailable.  
> accAdjVol | String | Adjusted week-to-date trading volume. `null` when unavailable.  
> accAdjShare | String | Adjusted week-to-date market share as a decimal fraction. `null` when unavailable.  
  
#### Get GLP v2 performance history

Retrieve weekly GLP-A / GLP-B assessment results, tier outcomes and performance for the selected product and trading side. A sub-account API key retrieves the master account's data.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/history/performance`

> Request Example
    
    
    GET /api/v5/users/glp/v2/history/performance?bizId=16
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
bizId | String | Yes | Product and trading-side identifier.  
`14`: SPOT MAKER  
`15`: FUT_NTO MAKER  
`16`: PERP MAKER  
`17`: SPOT TAKER  
`18`: FUT_NTO TAKER  
`19`: PERP TAKER  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "performance": [
                    {
                        "assessStartTime": "1726185600000",
                        "assessEndTime": "1726704000000",
                        "tier": "Tier 3",
                        "nextTier": "Tier 2",
                        "accOrigVol": "100000",
                        "accOrigShare": "0.004",
                        "accAdjVol": "200000",
                        "accAdjShare": "0.004",
                        "assessResult": "upgrade"
                    }
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
performance | Array of objects | Weekly assessment results. Empty array when no history available.  
> assessStartTime | String | Start of the assessment period. Unix timestamp in milliseconds.  
> assessEndTime | String | End of the assessment period. Unix timestamp in milliseconds.  
> tier | String | GLP tier used for this assessment.  
> nextTier | String | Tier determined by this assessment. Empty string when unavailable.  
> accOrigVol | String | Trading volume for the assessment period before weighting. `null` when unavailable.  
> accOrigShare | String | Market share for the assessment period as a decimal fraction. `null` when unavailable.  
> accAdjVol | String | Adjusted trading volume for the assessment period. `null` when unavailable.  
> accAdjShare | String | Adjusted market share for the assessment period as a decimal fraction. `null` when unavailable.  
> assessResult | String | Tier outcome.  
`disqualify`  
`downgrade`  
`qualify`  
`upgrade`  
Empty string when unavailable.  
  
### GLP-C

#### GLP-C API

GLP-C (Global Liquidity Program - C) APIs let eligible market makers discover and enroll instruments, and query their quote assessment results.

**Category** | **Endpoint**  
---|---  
Enrollment | Get eligible instruments · Enroll instruments · Get enrollment statistics  
Quote assessment | Get minute assessment · Get hourly instrument assessment · Get hourly assessment summary  
  
**Program rules**

Instruments are grouped into G1 / G2 / G3 with required bilateral weighted quoting share of 5% / 10% / 15%. Top 3 price levels are weighted 2 / 1 / 0.5. An instrument qualifies for an hour when it qualifies in at least 70% of minutes. Spot and Perpetuals are assessed separately. The tier is based directly on the number of qualified instruments, without a multiplier: Tier 1 ≥ 40 → VIP 9 Maker; Tier 2 30–39 → VIP 8; Tier 3 20–29 → VIP 7; Tier 4 10–19 → VIP 6. Taker fees follow the organic VIP tier.

During the public beta (24 Nov – 1 Dec 2026), the hourly uptime requirement is 50%, and `requiredUptime` / `requiredHourlyUptime` return `"0.5"`. From 1 Dec 2026, the requirement is 70% (`"0.7"`).

**General notes**

  * In requests, use `PERP` for perpetuals (including X-Perp). The hourly assessment summary returns `SWAP` for the same category.

  * Only accounts whitelisted for GLP-C can call these endpoints. Results are returned for the participant of the authenticated account. No user ID parameter is accepted.

  * An instrument is identified by `instType` \+ `instId`. The same `instId` can exist under different `instType`.

  * Timestamps use Unix timestamp format in milliseconds (UTC), e.g. `1795154400000`. Query ranges are inclusive. Assessment data is available for the last 72 hours.

  * Quote assessment endpoints return all values as strings. Unavailable values are returned as `""`. Empty results are returned as `[]`.

##### Assessment reason codes

**Reason code** | **Description**  
---|---  
QUALIFIED | The minute meets the qualification requirements  
BELOW_THRESHOLD | Share is below the threshold  
NO_CUSTOMER_QUOTE | No quotes from the account in this minute  
MARKET_DENOMINATOR_ZERO | No market quotes in this minute  
SOURCE_DATA_MISSING | Market snapshot is missing  
SOURCE_DATA_INVALID | Market snapshot is unusable  
  
#### Get GLP-C eligible instruments

Retrieve GLP-C instruments eligible for the current account, with registration counts and qualification requirements.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/instruments`

> Request Example
    
    
    GET /api/v5/users/glp-c/instruments?instType=SPOT&page=1&pageSize=10&filterType=1
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instType | String | Yes | Instrument type  
`SPOT`: Spot  
`PERP`: Perpetual  
page | Integer | Yes | Page number, starting from `1`  
pageSize | Integer | Yes | Number of results per page. The maximum is `100`  
filterType | Integer | Yes | `1`: All eligible instruments  
`2`: Registered  
`3`: Open for registration  
instId | String | No | Instrument ID, e.g. `BTC-USDT`  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "page": 1,
            "pageSize": 10,
            "total": 1,
            "startIndex": 0,
            "hasNextPage": false,
            "rows": [
                {
                    "instType": "SPOT",
                    "instId": "BTC-USDT",
                    "instGroup": "G1",
                    "registeredClientCount": 0,
                    "dailyAvgPlatTv7d": "0",
                    "b3PriceLevel": "5",
                    "b3PriceQuoteSize": "25",
                    "requiredMarketShare": "0.05",
                    "requiredUptime": "0.7"
                }
            ]
        }
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
page | Integer | Current page number  
pageSize | Integer | Number of results per page  
total | Integer | Total number of results before pagination  
startIndex | Integer | Zero-based offset of the current page: (page − 1) × pageSize  
hasNextPage | Boolean | Whether there is a next page  
rows | Array of objects | Instrument list. `[]` if there are no results  
> instType | String | Instrument type  
> instId | String | Instrument ID  
> instGroup | String | Instrument group  
`G1`  
`G2`  
`G3`  
> registeredClientCount | Integer | Number of clients registered for the instrument  
> dailyAvgPlatTv7d | String | 7-day daily average platform trading volume  
> b3PriceLevel | String | Average spread between the third-best ask and bid over the past 7 days, calculated as (ask₃ − bid₃) ÷ their midpoint × 10,000, in bp. Lower values indicate a tighter order book.  
> b3PriceQuoteSize | String | Average combined bid and ask quote size across order book levels 1–3 over the past 7 days, in USD. For example, `25` means 25 USD.  
> requiredMarketShare | String | Required minute market share. e.g. `0.05` means 5%.  
> requiredUptime | String | Required hourly uptime. e.g. `0.7` means 70%  
Only instruments tradable by the current account are returned. 

#### POST / Enroll GLP-C instruments

Enroll one or more instruments in GLP-C. Enrollment applies to the whole participant and is assessed from the current minute.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Trade

##### HTTP Request

`POST /api/v5/users/glp-c/enroll-instruments`

> Request Example
    
    
    POST /api/v5/users/glp-c/enroll-instruments
    body
    {
        "instsToEnroll": [
            {"instType": "SPOT", "instId": "BTC-USDT"},
            {"instType": "PERP", "instId": "BTC-USDT"}
        ]
    }
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instsToEnroll | Array of objects | Yes | Instruments to enroll  
> instType | String | Yes | Instrument type  
`SPOT`  
`PERP`  
> instId | String | Yes | Instrument ID, e.g. `BTC-USDT`  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "enrolledInsts": [
                {"instType": "SPOT", "instId": "BTC-USDT"}
            ],
            "failedInsts": [
                {"instType": "PERP", "instId": "BTC-USDT"}
            ]
        }
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
enrolledInsts | Array of objects | Instruments enrolled successfully  
> instType | String | Instrument type  
> instId | String | Instrument ID  
failedInsts | Array of objects | Instruments that failed to enroll, because they are invalid or not eligible for the account  
> instType | String | Instrument type  
> instId | String | Instrument ID  
Enrolling an instrument that is already enrolled returns it in `enrolledInsts`. Withdrawal is not supported in this phase. 

#### Get GLP-C enrollment statistics

Retrieve the total, registered and open-for-registration instrument counts.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/enroll/stats`

> Request Example
    
    
    GET /api/v5/users/glp-c/enroll/stats?instType=SPOT
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instType | String | Yes | Instrument type  
`SPOT`  
`PERP`  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "totalInstCount": 500,
            "registeredInstCount": 40,
            "availableInstCount": 460
        }
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
totalInstCount | Integer | Total number of instruments  
registeredInstCount | Integer | Number of registered instruments  
availableInstCount | Integer | Number of instruments open for registration  
`availableInstCount` is not necessarily equal to `totalInstCount` − `registeredInstCount`. 

#### Get GLP-C minute assessment

Retrieve minute-level assessment results of one instrument, including the share against the threshold and quote sizes by price level.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/minute`

> Request Example
    
    
    GET /api/v5/users/glp-c/quote-assessment/minute?instType=PERP&instIdCode=10459&beginTs=1795154460000&endTs=1795154519999
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instType | String | No | Instrument type  
`SPOT`  
`PERP` (including X-Perp)  
instId | String | Conditional | Instrument ID, e.g. `BTC-USDT-SWAP`. Either `instId` or `instIdCode` is required  
instIdCode | String | Conditional | Instrument ID code, e.g. `10459`. If both are passed, `instIdCode` is used  
beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours  
endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instIdCode": "10459",
                "instType": "PERP",
                "instId": "BTC-USDT-SWAP",
                "minuteTs": "1795154460000",
                "bilateralWeightedShare": "0.0600000000",
                "threshold": "0.05",
                "minuteStatus": "QUALIFIED",
                "reasonCode": "QUALIFIED",
                "participantBidOriginalQuoteSizeUsd": "2300",
                "participantAskOriginalQuoteSizeUsd": "2300",
                "participantBidWeightedQuoteSizeUsd": "3050",
                "participantAskWeightedQuoteSizeUsd": "3250",
                "levels": [
                    {"level": "1", "multiplier": "2", "bidQuoteSizeUsd": "1000", "askQuoteSizeUsd": "1200", "bidMultipliedSizeUsd": "2000", "askMultipliedSizeUsd": "2400"},
                    {"level": "2", "multiplier": "1", "bidQuoteSizeUsd": "800", "askQuoteSizeUsd": "600", "bidMultipliedSizeUsd": "800", "askMultipliedSizeUsd": "600"},
                    {"level": "3", "multiplier": "0.5", "bidQuoteSizeUsd": "500", "askQuoteSizeUsd": "500", "bidMultipliedSizeUsd": "250", "askMultipliedSizeUsd": "250"}
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
instIdCode | String | Instrument ID code  
instType | String | Instrument type  
instId | String | Instrument ID  
minuteTs | String | Start of the minute, Unix timestamp in milliseconds  
bilateralWeightedShare | String | Bilateral weighted share, 10 decimal places. e.g. `0.0600000000` means 6%  
threshold | String | Share threshold for this minute  
minuteStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
reasonCode | String | Assessment reason. See Assessment reason codes in GLP-C API  
participantBidOriginalQuoteSizeUsd | String | Total bid quote size, in USD  
participantAskOriginalQuoteSizeUsd | String | Total ask quote size, in USD  
participantBidWeightedQuoteSizeUsd | String | Total weighted bid quote size, in USD  
participantAskWeightedQuoteSizeUsd | String | Total weighted ask quote size, in USD  
levels | Array of objects | Details by price level. `[]` if there are no details  
> level | String | Price level, starting from `1`  
> multiplier | String | Weight of the price level  
> bidQuoteSizeUsd | String | Bid quote size, in USD  
> askQuoteSizeUsd | String | Ask quote size, in USD  
> bidMultipliedSizeUsd | String | bidQuoteSizeUsd × multiplier, in USD  
> askMultipliedSizeUsd | String | askQuoteSizeUsd × multiplier, in USD  
Results are sorted by `minuteTs` in ascending order. Minutes without results are not filled in. 

#### Get GLP-C hourly instrument assessment

Retrieve hourly qualification results of one instrument for ended hours.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/instrument`

> Request Example
    
    
    GET /api/v5/users/glp-c/quote-assessment/hour/instrument?instType=PERP&instIdCode=10459&beginTs=1795154400000&endTs=1795157999999
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instType | String | No | Instrument type  
`SPOT`  
`PERP` (including X-Perp)  
instId | String | Conditional | Instrument ID, e.g. `BTC-USDT-SWAP`. Either `instId` or `instIdCode` is required  
instIdCode | String | Conditional | Instrument ID code, e.g. `10459`. If both are passed, `instIdCode` is used  
beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours  
endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instIdCode": "10459",
                "instType": "PERP",
                "instId": "BTC-USDT-SWAP",
                "assessmentHour": "1795154400000",
                "instGroup": "G1",
                "threshold": "0.05",
                "requiredHourlyUptime": "0.7",
                "qualifiedMinutes": "1",
                "notQualifiedMinutes": "1",
                "hourlyUptime": "0.0166666667",
                "hourStatus": "DELAYED",
                "intendedEffectiveHour": "1795158000000",
                "finalizedAt": "",
                "minuteStatusDetail": [
                    {"minuteTs": "1795154400000", "minuteStatus": "NOT_QUALIFIED", "reasonCode": "BELOW_THRESHOLD"},
                    {"minuteTs": "1795154460000", "minuteStatus": "QUALIFIED", "reasonCode": "QUALIFIED"}
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
instIdCode | String | Instrument ID code  
instType | String | Instrument type  
instId | String | Instrument ID  
assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds  
instGroup | String | Instrument group for this hour  
threshold | String | Minute share threshold for this hour  
requiredHourlyUptime | String | Required hourly uptime. e.g. `0.7` means 70%  
qualifiedMinutes | String | Number of qualified minutes  
notQualifiedMinutes | String | Number of not-qualified minutes  
hourlyUptime | String | qualifiedMinutes ÷ 60, 10 decimal places  
hourStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
`DELAYED`: the hour has ended but is not finalized  
intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds  
finalizedAt | String | Finalization time, Unix timestamp in milliseconds. `""` if `DELAYED`  
minuteStatusDetail | Array of objects | Result of each minute  
> minuteTs | String | Start of the minute, Unix timestamp in milliseconds  
> minuteStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
> reasonCode | String | Assessment reason  
An hour is qualified when `qualifiedMinutes` ≥ ceil(`requiredHourlyUptime` × 60). For example, 70% requires at least 42 qualified minutes. The current hour is not returned. 

#### Get GLP-C hourly assessment summary

Retrieve hourly qualified instrument counts and the calculated GLP-C tier.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/summary`

> Request Example
    
    
    GET /api/v5/users/glp-c/quote-assessment/hour/summary?instType=PERP&beginTs=1795150800000&endTs=1795158000000
    

##### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
instType | String | No | Instrument type  
`SPOT`  
`PERP` (including X-Perp)  
If not passed, both are returned  
beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours  
endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time. The current hour can be included  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "assessmentHour": "1795150800000",
                "instType": "SWAP",
                "state": "finalized",
                "registeredInstCount": "47",
                "qualifiedInstCount": "23",
                "qualifiedInstRatio": "0.4893617021",
                "tier": "3",
                "intendedEffectiveHour": "1795154400000"
            },
            {
                "assessmentHour": "1795158000000",
                "instType": "SWAP",
                "state": "in_progress",
                "registeredInstCount": "47",
                "qualifiedInstCount": "0",
                "qualifiedInstRatio": "0.0000000000",
                "tier": "",
                "intendedEffectiveHour": "1795161600000"
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds  
instType | String | Instrument type  
`SPOT`  
`SWAP` (including X-Perp)  
state | String | `in_progress`: current hour, provisional  
`finalized`  
`delayed`: ended but not finalized  
registeredInstCount | String | Number of registered instruments assessed in this hour  
qualifiedInstCount | String | Number of qualified instruments  
qualifiedInstRatio | String | qualifiedInstCount ÷ registeredInstCount, 10 decimal places  
tier | String | Calculated GLP-C tier, based directly on the number of qualified instruments in the hour. `1`: ≥ 40 (VIP 9 Maker); `2`: 30–39 (VIP 8); `3`: 20–29 (VIP 7); `4`: 10–19 (VIP 6). `""` if fewer than 10 or unknown. For the current hour, this is the estimated tier for the next hour.  
intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds  
Results are sorted by `assessmentHour` in ascending order, with `SPOT` before `SWAP` in the same hour. `tier` and `intendedEffectiveHour` do not confirm the fee tier actually applied. 

### Deprecated

#### Get GLP today performance

**Deprecated.** This endpoint returns results of the previous monthly GLP assessment and is no longer maintained. Data covers assessments before September 2026 only. Use Get GLP v2 overview / assessment details / performance history for current GLP-A / GLP-B weekly assessment results.

Retrieve the current day and month-to-date (MTD) GLP performance snapshot for the authenticated account, covering all enrolled programs (Spot / Perp / Expiry & Nitro). No request parameters; the account is resolved from the API key. Only enrolled GLP market maker accounts can access this endpoint; sub-accounts resolve to their master account.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### HTTP Request

`GET /api/v5/users/glp/todayperformance`

> Request Example
    
    
    GET /api/v5/users/glp/todayperformance
    

##### Request Parameters

None. The account is resolved from the authenticated session.

> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "dataReady": true,
                "dataDate": "2026-07-13",
                "account": {
                    "masterAccountId": "832545488879789797",
                    "combinedAccountIds": ["832545488879789798"]
                },
                "programs": [
                    {
                        "program": "SPOT",
                        "marketMakerBusinessId": "1",
                        "enrollmentStatus": "ENROLLED",
                        "marketMakerLevelId": "42",
                        "enrolledTierDisplay": "Tier 1 Class A",
                        "qualifyingPool": "TYPE_A",
                        "qualifyingRows": ["TOTAL"],
                        "daily": {
                            "volume": {
                                "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
                                "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
                                "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
                                "total": {"maker": "2000000.00", "taker": "2000000.00"}
                            },
                            "share": {
                                "typeA": {"maker": "0.0000", "taker": "0.0000"},
                                "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
                                "total": {"maker": "0.0000", "taker": "0.0000"}
                            }
                        },
                        "mtd": {
                            "volume": {
                                "typeA": {"maker": "30000000.00", "taker": "30000000.00"},
                                "typeBTotal": {"maker": "30000000.00", "taker": "30000000.00"},
                                "tradfiX2": {"maker": "30000000.00", "taker": "30000000.00"},
                                "total": {"maker": "60000000.00", "taker": "60000000.00"}
                            },
                            "share": {
                                "typeA": {"maker": "0.0000", "taker": "0.0000"},
                                "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
                                "total": {"maker": "0.0000", "taker": "0.0000"}
                            },
                            "mtdStatus": "QUALIFIED",
                            "qualifyingShare": {"maker": "0.0000", "taker": "0.0000"}
                        }
                    }
                ]
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
dataReady | Boolean | Whether data is available for the `dataDate`. When `false`, `programs` is an empty array  
dataDate | String | Data snapshot date in `yyyy-MM-dd` format (UTC+8). Typically T-1; falls back to T-2 when T-1 computation is incomplete  
account | Object | Account identity block  
> masterAccountId | String | Master account ID  
> combinedAccountIds | Array of strings | Sibling account IDs in the same institutional group (excludes self). Empty array if no group  
programs | Array of objects | Performance data for each enrolled GLP program. Empty when `dataReady` is `false`  
> program | String | GLP business line identifier.  
`SPOT`  
`PERP`  
`FUT_NTO`: Expiry & Nitro  
> marketMakerBusinessId | String | Market maker business ID for this program  
> enrollmentStatus | String | Enrollment status. Currently always `ENROLLED`  
> marketMakerLevelId | String | Current tier level ID  
> enrolledTierDisplay | String | Current tier display name, e.g. `Tier 1 Class A`  
> qualifyingPool | String | Pool that determines current tier.  
`TYPE_A`  
`TYPE_B_ADJ`  
`TYPE_A_AND_B`  
> qualifyingRows | Array of strings | Keys of qualifying rows for UI highlighting, e.g. `["TOTAL"]`  
> daily | Object | Today's performance metrics. Contains `volume` and `share` (see structure below)  
> mtd | Object | Month-to-date performance metrics. Contains `volume`, `share` (same structure as `daily`), plus the additional fields below  
>> mtdStatus | String | MTD qualification status.  
`QUALIFIED`  
`UPGRADE`  
`DOWNGRADE`  
>> qualifyingShare | Object | Share in the qualifying pool. Contains `maker` (String) and `taker` (String)  
  
**Volume and share structure**

Both `daily` and `mtd` contain a `volume` Object and a `share` Object. Each Object holds category keys, and each category is itself an Object with `maker` (String) and `taker` (String) fields.

**Category** | **In`volume`** | **In`share`** | **Description**  
---|---|---|---  
typeA | Yes | Yes | Type A. `null` for `FUT_NTO`  
typeBTotal | Yes | No | Type B total. `null` for `FUT_NTO`  
typeBAdj | No | Yes | Type B adjusted. `null` for `FUT_NTO`  
tradfiX2 | Yes | No | TradFi volume doubled. `null` for `FUT_NTO`  
total | Yes | Yes | Total across all types. Always present  
  
  * **`volume`** values: USD notional as String with 2 decimal places (e.g. `"1000000.00"`)
  * **`share`** values: decimal string with 4 decimal places, no `%` suffix (e.g. `"0.0012"`)

#### Get GLP historical performance

**Deprecated.** This endpoint returns results of the previous monthly GLP assessment and is no longer maintained. Data covers assessments before September 2026 only. Use Get GLP v2 overview / assessment details / performance history for current GLP-A / GLP-B weekly assessment results.

Retrieve daily GLP performance history for a single program. Results are sorted newest-first (descending by date). Only enrolled GLP market maker accounts can access this endpoint; sub-accounts resolve to their master account.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### HTTP Request

`GET /api/v5/users/glp/historicalperformance`

> Request Example
    
    
    GET /api/v5/users/glp/historicalperformance?program=SPOT
    GET /api/v5/users/glp/historicalperformance?program=SPOT&begin=1751299200000&end=1753804800000&limit=31
    

##### Request Parameters

Parameter | Type | Required | Description  
---|---|---|---  
program | String | Yes | GLP business line identifier.  
`SPOT`  
`PERP`  
`FUT_NTO`  
begin | String | No | Begin date filter (inclusive). Unix ms String, e.g. `"1751299200000"`. Default: first day of current month (UTC+8)  
end | String | No | End date filter (inclusive). Unix ms String. Default: today (UTC+8)  
limit | String | No | Max records per page. Default `"31"`, max `"100"`  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "date": "2026-07-13",
                "volume": {
                    "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
                    "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
                    "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
                    "total": {"maker": "2000000.00", "taker": "2000000.00"}
                },
                "share": {
                    "typeA": {"maker": "0.0012", "taker": "0.0010"},
                    "typeBAdj": {"maker": "0.0008", "taker": "0.0007"},
                    "total": {"maker": "0.0010", "taker": "0.0009"}
                }
            },
            {
                "date": "2026-07-12",
                "volume": {
                    "typeA": {"maker": "950000.00", "taker": "980000.00"},
                    "typeBTotal": {"maker": "850000.00", "taker": "900000.00"},
                    "tradfiX2": {"maker": "800000.00", "taker": "820000.00"},
                    "total": {"maker": "1800000.00", "taker": "1880000.00"}
                },
                "share": {
                    "typeA": {"maker": "0.0011", "taker": "0.0009"},
                    "typeBAdj": {"maker": "0.0007", "taker": "0.0006"},
                    "total": {"maker": "0.0009", "taker": "0.0008"}
                }
            }
        ]
    }
    

##### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
date | String | Date in `yyyy-MM-dd` format (UTC+8)  
volume | Object | Trading volume by pool type (USD notional, 2 decimal places). Same structure as the today performance endpoint's `daily.volume`  
share | Object | Market share by pool type (decimal string, 4 decimal places, no `%` suffix). Same structure as the today performance endpoint's `daily.share`  
  
## Broker Program

If your business platform offers cryptocurrency services, you can apply to join the OKX Broker Program, become our partner broker, enjoy exclusive broker services, and earn high rebates through trading fees generated by OKX users.  
The Broker Program includes, and is not limited to, integrated trading platforms, trading bots, copy trading platforms, trading bot providers, quantitative strategy institutions, asset management platforms etc.  

  * [Click to apply](/broker/home)
  * [Broker rules](/help/introduction-of-rules-on-okx-brokers)
  * If you have any questions, feel free to contact our customer support.

Relevant information for specific Broker Program documentation and product services will be provided following successful applications.

---

# 概览

欢迎查看 API 文档。我们提供完整的REST和WebSocket API以满足您的交易需求。  

**【重要】欧易 API 协议：继续使用即视为接受**  
  
我们建议您在使用 API 服务前完整阅读[《欧易 API 协议》](https://www.okx.com/help/okx-api-agreement)，继续使用任何欧易 API 服务即视为您完全接受本协议。  
若您不同意本协议，您必须立即停止使用所有欧易 API 服务，包括：断开所有活跃的 API 集成；断开 Agent Trade Kit 连接；关闭通过 API 访问欧易的自动化系统。  **【重要】区域 API 域名要求**  
  
根据您的注册地区，进行 API 调用和查阅文档时**必须** 使用对应的域名。  
以下地区用户使用 `openapi.okx.com` 将无法正常访问。  
  
**美国及澳大利亚用户** （在 [app.okx.com](https://app.okx.com) 完成注册）：请使用 `us.okx.com` 作为 API 域名。请参阅 [美国及澳大利亚 API 文档](https://app.okx.com/docs-v5/en/)。  
**欧盟用户** （在 [my.okx.com](https://my.okx.com) 完成注册）：请使用 `eea.okx.com` 作为 API 域名。请参阅 [欧盟 API 文档](https://my.okx.com/docs-v5/en/)。  

## API学习资源与技术支持 

### 教程 

  * 学习使用 API 交易: [API 使用指南](/docs-v5/trick_zh/#instrument-configuration)
  * 学习使用Python交易现货: [Python 现货交易教程](/help/how-can-i-do-spot-trading-with-the-jupyter-notebook)
  * 学习使用Python交易衍生品: [Python 衍生品交易教程](/help/how-can-i-do-derivatives-trading-with-the-jupyter-notebook)

  

### Python包 

  * 使用Python SDK更简单地上手: [Python SDK](https://pypi.org/project/python-okx/)
  * 轻松上手Python做市商代码 [Python 做市商代码示例](https://github.com/okxapi/okx-sample-market-maker)   

### 客户服务 

  * 如有问题,您可以通过欧易 App 扫码进群与技术专员联系。  
打开 App，点击左上角全功能图标，再点击右上角扫码图标，扫描右侧二维码即可。

![API 技术支持二维码](images/APISupport-117c8d03.jpeg)

## 创建我的APIKey 

点击跳转至官网创建V5APIKey的页面 [创建我的APIKey](/account/my-api)  

### 生成APIKey 

在对任何请求进行签名之前，您必须通过交易网站创建一个APIKey。创建APIKey后，您将获得3个必须记住的信息：

  * APIKey
  * SecretKey
  * Passphrase

APIKey和SecretKey将由平台随机生成和提供，Passphrase将由您提供以确保API访问的安全性。平台将存储Passphrase加密后的哈希值进行验证，但如果您忘记Passphrase，则无法恢复，请您通过交易网站重新生成新的APIKey。  
  

### APIKey 权限 

APIKey 有如下3种权限，一个 APIKey 可以有一个或多个权限。

  * 读取 ：查询账单和历史记录等 读权限
  * 提现 ：可以进行提币
  * 交易 ：可以下单和撤单，转账，调整配置 等写权限

### APIKey 安全性 

为了提高安全性，我们建议您将 APIKey 绑定 IP  

  * 每个APIKey最多可绑定20个IP地址，IP地址支持IPv4/IPv6和网段的格式。   

未绑定IP且拥有交易或提币权限的APIKey，将在闲置14天之后自动删除。(模拟盘的 API key 不会被删除)  

  * 用户调用了需要 APIKey 鉴权的接口，才会被视为 APIKey 被使用。
  * 调用了不需要 APIKey 鉴权的接口，即使传入了 APIKey的信息，也不会被视为使用过。
  * Websocket 只有在登陆的时候，才会被视为 APIKey 被使用过。在登陆后的连接中做任何操作（如 订阅/下单），也不会被认为 APIKey 被使用，这点需要注意。

用户可以在 [安全中心](/zh-hans/account/security) 中看到未绑定IP且拥有交易/提现权限的 APIKey 最近使用记录。

## REST 请求验证 

### 发起请求 

所有REST私有请求头都必须包含以下内容：

  * `OK-ACCESS-KEY`字符串类型的APIKey。

  * `OK-ACCESS-SIGN`使用HMAC SHA256哈希函数获得哈希值，再使用Base-64编码（请参阅签名）。

  * `OK-ACCESS-TIMESTAMP` 请求时间戳，ISO 8601 UTC格式，精确到毫秒，如：`2020-12-08T09:08:57.715Z`。服务器将拒绝与服务器时间相差超过30秒的请求（错误码50102）。请务必使用UTC时间——时区偏差是导致50102错误最常见的原因。建议在下单前通过 GET /api/v5/public/time 与服务器时间同步。

  * `OK-ACCESS-PASSPHRASE`您在创建API密钥时指定的Passphrase。

所有请求都应该含有application/json类型内容，并且是有效的JSON。

### 签名 

> 生成签名

`OK-ACCESS-SIGN`的请求头是对`timestamp + method + requestPath + body`字符串（+表示字符串连接），以及SecretKey，使用HMAC SHA256方法加密，通过Base-64编码输出而得到的。

如：`sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp + 'GET' + '/api/v5/account/balance?ccy=BTC', SecretKey))`

其中，`timestamp`的值与`OK-ACCESS-TIMESTAMP`请求头相同，为ISO格式，如`2020-12-08T09:08:57.715Z`。

method是请求方法，字母全部大写：`GET/POST`。

requestPath是请求接口路径。如：`/api/v5/account/balance`

body是指请求主体的字符串，如果请求没有主体（通常为GET请求）则body可省略。如：`{"instId":"BTC-USDT","lever":"5","mgnMode":"isolated"}`

GET请求参数是算作requestPath，不算body 

SecretKey为用户申请APIKey时所生成。如：`22582BD0CFF14C41EDBF1AB98506286D`

## WebSocket 

### 概述 

WebSocket是HTML5一种新的协议（Protocol）。它实现了用户端与服务器全双工通信， 使得数据可以快速地双向传播。通过一次简单的握手就可以建立用户端和服务器连接， 服务器根据业务规则可以主动推送信息给用户端。其优点如下：

  * 用户端和服务器进行数据传输时，请求头信息比较小，大概2个字节。
  * 用户端和服务器皆可以主动地发送数据给对方。
  * 不需要多次创建TCP请求和销毁，节约宽带和服务器的资源。

强烈建议开发者使用WebSocket API获取市场行情和买卖深度等信息。 

### 连接 

**连接限制** ：3 次/秒 (基于IP)

当订阅公有频道时，使用公有服务的地址；当订阅私有频道时，使用私有服务的地址

**请求限制** ：

每个连接 对于 `订阅`/`取消订阅`/`登录` 请求的总次数限制为 480 次/小时

如果出现网络问题，系统会自动断开连接

如果连接成功后30s未订阅或订阅后30s内服务器未向用户推送数据，系统会自动断开连接

为了保持连接有效且稳定，建议您进行以下操作：

1\. 每次接收到消息后，用户设置一个定时器，定时N秒，N 小于30。

2\. 如果定时器被触发（N 秒内没有收到新消息），发送字符串 'ping'。

3\. 期待一个文字字符串'pong'作为回应。如果在 N秒内未收到，请发出错误或重新连接。

### 连接限制 

子账户维度，订阅每个 WebSocket 频道的最大连接数为 30 个。每个 WebSocket 连接都由唯一的 connId 标识。

  

受此限制的 WebSocket 频道如下：

  1. [订单频道](/docs-v5/zh/#order-book-trading-trade-ws-order-channel)
  2. [账户频道](/docs-v5/zh/#trading-account-websocket-account-channel)
  3. [持仓频道](/docs-v5/zh/#trading-account-websocket-positions-channel)
  4. [账户余额和持仓频道](/docs-v5/zh/#trading-account-websocket-balance-and-position-channel)
  5. [爆仓风险预警推送频道](/docs-v5/zh/#trading-account-websocket-position-risk-warning)
  6. [账户greeks频道](/docs-v5/zh/#trading-account-websocket-account-greeks-channel)

若用户通过不同的请求参数在同一个 WebSocket 连接下订阅同一个频道，如使用 `{"channel": "orders", "instType": "ANY"}` 和 `{"channel": "orders", "instType": "SWAP"}`，只算为一次连接。若用户使用相同或不同的 WebSocket 连接订阅上述频道，如订单频道和账户频道。在该两个频道之间，计数不会累计，因为它们被视作不同的频道。简言之，系统计算每个频道对应的 WebSocket 连接数量。

  

新链接订阅频道时，平台将对该订阅返回`channel-conn-count`的消息同步链接数量。

> 链接数量更新
    
    
    {
        "event":"channel-conn-count",
        "channel":"orders",
        "connCount": "2",
        "connId":"abcd1234"
    }
    
    

  

当超出限制时，一般最新订阅的链接会收到拒绝。用户会先收到平时的订阅成功信息然后收到`channel-conn-count-error`消息，代表平台终止了这个链接的订阅。在异常场景下平台会终止已订阅的现有链接。

> 链接数量限制报错
    
    
    {
        "event": "channel-conn-count-error",
        "channel": "orders",
        "connCount": "30",
        "connId":"a4d3ae55"
    }
    
    

  

通过 WebSocket 进行的订单操作，例如下单、修改和取消订单，不会受到此改动影响。

### 登录 

> 请求示例
    
    
    {
     "op": "login",
     "args":
      [
         {
           "apiKey": "******",
           "passphrase": "******",
           "timestamp": "1538054050",
           "sign": "7L+zFQ+CEgGu5rzCj4+BdV2/uUHGqddA9pI6ztsRRPs=" 
          }
       ]
    }
    

#### 请求参数

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
op | String | 是 | 操作，`login`  
args | Array of objectss | 是 | 账户列表  
> apiKey | String | 是 | APIKey  
> passphrase | String | 是 | APIKey 的密码  
> timestamp | String | 是 | 时间戳，Unix Epoch时间，单位是秒  
> sign | String | 是 | 签名字符串  
  
> 全部成功返回示例
    
    
    {
      "event": "login",
      "code": "0",
      "msg": "",
      "connId": "a4d3ae55"
    }
    

> 全部失败返回示例
    
    
    {
      "event": "error",
      "code": "60009",
      "msg": "Login failed.",
      "connId": "a4d3ae55"
    }
    

#### 返回参数

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
event | String | 是 | 操作，`login` `error`  
code | String | 否 | 错误码  
msg | String | 否 | 错误消息  
connId | String | 是 | WebSocket连接ID  
  
**apiKey** :调用API的唯一标识。需要用户手动设置一个 **passphrase** :APIKey的密码 **timestamp** :Unix Epoch 时间戳，单位为秒，如 1704876947 **sign** :签名字符串，签名算法如下：

先将`timestamp` 、 `method` 、`requestPath` 进行字符串拼接，再使用HMAC SHA256方法将拼接后的字符串和SecretKey加密，然后进行Base64编码

**SecretKey:** 用户申请APIKey时所生成的安全密钥，如：22582BD0CFF14C41EDBF1AB98506286D

**其中 timestamp 示例** :const timestamp = '' + Date.now() / 1,000

**其中 sign 示例** : sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp +'GET'+ '/users/self/verify', secret))

**method** 总是 'GET'

**requestPath** 总是 '/users/self/verify'

请求在时间戳之后30秒会失效，如果您的服务器时间和API服务器时间有偏差，推荐使用 REST API查询API服务器的时间，然后设置时间戳 

### 订阅 

**订阅说明**

> 请求格式说明
    
    
    {
        "op": "subscribe",
        "args": ["<SubscriptionTopic>"]
    }
    

WebSocket 频道分成两类： `公共频道` 和 `私有频道`

`公共频道`无需登录，包括行情频道，K线频道，交易数据频道，资金费率频道，限价范围频道，深度数据频道，标记价格频道等。

`私有频道`需登录，包括用户账户频道，用户交易频道，用户持仓频道等。

用户可以选择订阅一个或者多个频道，多个频道总长度不能超过 64 KB。

以下是一个请求参数的例子。每一个频道的请求参数的要求都不一样。请根据每一个频道的需求来订阅频道。

> 请求示例
    
    
    {
        "op":"subscribe",
        "args":[
            {
                "channel":"tickers",
                "instId":"BTC-USDT"
            }
        ]
    }
    
    

**请求参数**

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
op | String | 是 | 操作，`subscribe`  
args | Array of objects | 是 | 请求订阅的频道列表  
> channel | String | 是 | 频道名  
> instType | String | 否 | 产品类型  
`SPOT`：币币   
`MARGIN`：币币杠杆  
`SWAP`：永续  
`FUTURES`：交割  
`OPTION`：期权  
`ANY`：全部  
> instFamily | String | 否 | 交易品种  
适用于`交割`/`永续`/`期权`  
> instId | String | 否 | 产品ID  
  
> 返回示例 
    
    
    {
        "event": "subscribe",
        "arg": {
            "channel": "tickers",
            "instId": "BTC-USDT"
        },
        "connId": "accb8e21"
    }
    

**返回参数**

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
event | String | 是 | 事件，`subscribe` `error`  
arg | Object | 否 | 订阅的频道  
> channel | String | 是 | 频道名  
> instType | String | 否 | 产品类型  
`SPOT`：币币  
`MARGIN`：币币杠杆  
`SWAP`：永续  
`FUTURES`：交割  
`OPTION`：期权  
`ANY`：全部  
> instFamily | String | 否 | 交易品种  
适用于`交割`/`永续`/`期权`  
> instId | String | 否 | 产品ID  
code | String | 否 | 错误码  
msg | String | 否 | 错误消息  
connId | String | 是 | WebSocket连接ID  
  
### 取消订阅 

可以取消一个或者多个频道

> 请求格式说明
    
    
    {
        "op": "unsubscribe",
        "args": ["< SubscriptionTopic > "]
    }
    

> 请求示例
    
    
    {
      "op": "unsubscribe",
      "args": [
        {
          "channel": "tickers",
          "instId": "BTC-USDT"
        }
      ]
    }
    

**请求参数**

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
op | String | 是 | 操作，`unsubscribe`  
args | Array of objects | 是 | 取消订阅的频道列表  
> channel | String | 是 | 频道名  
> instType | String | 否 | 产品类型  
`SPOT`：币币  
`MARGIN`：币币杠杆  
`SWAP`：永续合约  
`FUTURES`：交割合约  
`OPTION`：期权  
`ANY`：全部  
> instFamily | String | 否 | 交易品种  
适用于`交割`/`永续`/`期权`  
> instId | String | 否 | 产品ID  
  
> 返回示例
    
    
    {
        "event": "unsubscribe",
        "arg": {
            "channel": "tickers",
            "instId": "BTC-USDT"
        },
        "connId": "d0b44253"
    }
    

**返回参数**

参数 | 类型 | 是否必须 | 描述  
---|---|---|---  
event | String | 是 | 事件，`unsubscribe` `error`  
arg | Object | 否 | 取消订阅的频道  
> channel | String | 是 | 频道名  
> instType | String | 否 | 产品类型  
`SPOT`：币币  
`MARGIN`：币币杠杆  
`SWAP`：永续合约  
`FUTURES`：交割合约  
`OPTION`：期权  
`ANY`：全部  
> instFamily | String | 否 | 交易品种  
适用于`交割`/`永续`/`期权`  
> instId | String | 否 | 产品ID  
code | String | 否 | 错误码  
msg | String | 否 | 错误消息  
connId | String | 是 | WebSocket连接ID  
  
### 通知 

WebSocket有一种消息类型(event=`notice`)。   
  

用户会在如下场景收到此类信息：

  * Websocket服务升级断线

在推送服务升级前60秒会推送信息，告知用户WebSocket服务即将升级。用户可以重新建立新的连接避免由于断线造成的影响。

> 返回示例
    
    
    {
        "event": "notice",
        "code": "64008",
        "msg": "The connection will soon be closed for a service upgrade. Please reconnect.",
        "connId": "a4d3ae55"
    }
    

  * WebSocket 8443 端口下线

通过 8443 端口建立连接时，握手成功后会推送一次信息，告知用户 8443 端口即将下线。连接不会断开。用户需尽快迁移至 443 端口。

> 返回示例
    
    
    {
        "event": "notice",
        "code": "64010",
        "msg": "WebSocket port 8443 will be retired soon. Please migrate to port 443.",
        "connId": "d7d6f1f5"
    }
    

  
  
`notice` 消息类型目前支持所有WebSocket端点（/ws/v5/public、/ws/v5/private、/ws/v5/business和/ws/v5/public-sbe）。

## 账户模式 

为了方便您的交易体验，请在开始交易前设置适当的账户模式。

交易账户交易系统提供四个账户模式，分别为`现货模式`、`合约模式`、`跨币种保证金模式`以及`组合保证金模式`。

账户模式的首次设置，需要在网页或手机app上进行。

## 实盘交易 

实盘API交易地址如下： 

  * REST：`https://openapi.okx.com`  

  * WebSocket公共频道：`wss://ws.okx.com/ws/v5/public`  

  * WebSocket私有频道：`wss://ws.okx.com/ws/v5/private`
  * WebSocket业务频道：`wss://ws.okx.com/ws/v5/business`

## 模拟盘交易 

目前可以进行 API 的模拟盘交易，部分功能不支持如`提币`、`充值`、`申购赎回`等。

模拟盘API交易地址如下： 

  * REST：`https://openapi.okx.com`
  * WebSocket公共频道：`wss://wspap.okx.com/ws/v5/public`  

  * WebSocket私有频道：`wss://wspap.okx.com/ws/v5/private`
  * WebSocket业务频道：`wss://wspap.okx.com/ws/v5/business`

模拟盘的账户与欧易的账户是互通的，如果您已经有欧易账户，可以直接登录。

模拟盘API交易需要在模拟盘上创建APIKey：

登录欧易账户—>交易—>模拟交易—>个人中心—>创建模拟盘APIKey—>开始模拟交易

注意：模拟盘的请求的header里面需要添加 "x-simulated-trading: 1"。 

> 请求头示例
    
    
    Content-Type: application/json
    
    OK-ACCESS-KEY: 37c541a1-****-****-****-10fe7a038418
    
    OK-ACCESS-SIGN: leaVRETrtaoEQ3yI9qEtI1CZ82ikZ4xSG5Kj8gnl3uw=
    
    OK-ACCESS-PASSPHRASE: 1****6
    
    OK-ACCESS-TIMESTAMP: 2020-03-28T12:21:41.274Z
    
    x-simulated-trading: 1
    

## 基本信息 

**交易所层面的下单规则如下：**

  * 未成交订单（包括 post only，limit和处理中的taker单）的最大挂单数：4,000个
  * 单个交易产品未成交订单的最大挂单数为500个，被计入到 500 笔挂单数量限制的**订单类型** 包括： 

    * 限价委托 (Limit)
    * 市价委托 (Market)
    * 只挂单 (Post only)
    * 全部成交或立即取消 (FOK)
    * 立即成交并取消剩余 (IOC)
    * 市价委托立即成交并取消剩余 (optimal limit IOC)
    * 止盈止损 (TP/SL)
    * 以下类型的订单触发的限价和市价委托： 
      * 止盈止损 (TP/SL)
      * 计划委托 (Trigger)
      * 移动止盈止损 (Trailing stop)
      * 套利下单 (Arbitrage)
      * 冰山策略 (Iceberg)
      * 时间加权策略 (TWAP)
      * 定投 (Recurring buy)
  * 价差订单最大挂单数：所有价差订单挂单合计500个

  * 策略委托订单最大挂单数： 

    * 止盈止损：100个 每个Instrument ID
    * 计划委托：500个  

    * 移动止盈止损：50个  

    * 冰山委托：100个  

    * 时间加权委托：20个  

  * 网格策略最大个数： 

    * 现货网格：100个
    * 合约网格：100个  

  

**交易限制规则如下：**

  * 当taker订单匹配的maker订单数量超过最大限制1000笔时，taker订单将被取消 
    * 限价单仅成交与1000笔maker订单相对应的部分，并取消剩余；
    * 全部成交或立即取消（FOK）订单将直接被取消。

  

**返回数据规则如下：**

  * 当返回数据中，有`code`，且没有`sCode`字段时，`code`和`msg`代表请求结果或者报错原因；

  * 当返回中有`sCode`字段时，代表请求结果或者报错原因的是`sCode`和`sMsg`，而不是`code`和`msg`。

  

**`instFamily` 和 `uly` 参数说明：**

  * 以下说明以 `BTC` 合约为例，其他币种的合约同理。
  * `uly` 是指数，如："BTC-USD"，与盈亏结算和保证金币种 (`settleCcy`) 会存在一对多的关系。
  * `instFamily` 是交易品种，如：`BTC-USD_UM`，与盈亏结算和保证金币种 (`settleCcy`) 一一对应。
  * 以下表格详细展示了 `uly`, `instFamily`，`settleCcy` 和 `instId` 的对应关系。

**合约类型** | **uly** | **instFamily** | **settleCcy** | **交割合约 instId** | **永续合约 instId**  
---|---|---|---|---|---  
USDT 本位合约 | BTC-USDT | BTC-USDT | USDT | BTC-USDT-250808 | BTC-USDT-SWAP  
USDC 本位合约 | BTC-USDC | BTC-USDC | USDC | BTC-USDC-250808 | BTC-USDC-SWAP  
USD 本位合约 | BTC-USD | **BTC-USD_UM** | **USDⓈ** | **BTC-USD_UM-250808** | **BTC-USD_UM-SWAP**  
币本位合约 | BTC-USD | **BTC-USD** | **BTC** | **BTC-USD-250808** | **BTC-USD-SWAP**  
  
注意：  
1\. USDⓈ 代表 USD 以及多种 USD 稳定币，如：USD, USDC, USDG。  
2\. 盈亏结算和保证金币种指的[获取交易产品基础信息（私有）](/docs-v5/zh/#trading-account-rest-api-get-instruments)接口返回的 `settleCcy` 字段。

## 交易时效性 

由于网络延时或者OKX服务器繁忙会导致订单无法及时处理。如果您对交易时效性有较高的要求，可以灵活设置请求有效截止时间`expTime`以达到你的要求。

（批量）下单，（批量）改单接口请求中如果包含`expTime`，如果服务器当前系统时间超过`expTime`，则该请求不会被服务器处理。

### REST API 

请求头中设置如下参数

参数名 | 类型 | 是否必须 | 描述  
---|---|---|---  
expTime | String | 否 | 请求有效截止时间。Unix时间戳的毫秒数格式，如 `1597026383085`  
  
目前支持如下接口： 

  * [下单](/docs-v5/zh/#order-book-trading-trade-post-place-order)
  * [批量下单](/docs-v5/zh/#order-book-trading-trade-post-place-multiple-orders)
  * [修改订单](/docs-v5/zh/#order-book-trading-trade-post-amend-order)
  * [批量修改订单](/docs-v5/zh/#order-book-trading-trade-post-amend-multiple-orders)
  * 信号交易的 [POST / 下单](/docs-v5/zh/#order-book-trading-signal-bot-trading-post-place-sub-order)

> 请求示例
    
    
    curl -X 'POST' \
      'https://openapi.okx.com/api/v5/trade/order' \
      -H 'accept: application/json' \
      -H 'Content-Type: application/json' \
      -H 'OK-ACCESS-KEY: *****' \
      -H 'OK-ACCESS-SIGN: *****'' \
      -H 'OK-ACCESS-TIMESTAMP: *****'' \
      -H 'OK-ACCESS-PASSPHRASE: *****'' \
      -H 'expTime: 1597026383085' \   // 有效截止时间
      -d '{
      "instId": "BTC-USDT",
      "tdMode": "cash",
      "side": "buy",
      "ordType": "limit",
      "px": "1000",
      "sz": "0.01"
    }'
    

### WebSocket 

请求中设置如下参数

参数名 | 类型 | 是否必须 | 描述  
---|---|---|---  
expTime | String | 否 | 请求有效截止时间。Unix时间戳的毫秒数格式，如 `1597026383085`  
  
目前支持如下接口： 

  * [下单](/docs-v5/zh/#order-book-trading-trade-ws-place-order)
  * [批量下单](/docs-v5/zh/#order-book-trading-trade-ws-place-multiple-orders)
  * [修改订单](/docs-v5/zh/#order-book-trading-trade-ws-amend-order)
  * [批量修改订单](/docs-v5/zh/#order-book-trading-trade-ws-amend-multiple-orders)

> 请求示例
    
    
    {
        "id": "1512",
        "op": "order",
        "expTime":"1597026383085",  // 有效截止时间
        "args": [{
            "side": "buy",
            "instId": "BTC-USDT",
            "tdMode": "isolated",
            "ordType": "market",
            "sz": "100"
        }]
    }
    

## 限速 

我们的 REST 和 WebSocket API 使用限速来保护我们的 API 免受恶意使用，因此我们的交易平台可以可靠和公平地运行。  
当请求因限速而被我们的系统拒绝时，系统会返回错误代码 50011（用户请求频率过快，超过该接口允许的限额。请参考 API 文档并限制请求）。  
每个接口的限速都不同。 您可以从接口详细信息中找到每个接口的限制。 限速定义详述如下：

  * WebSocket 登录和订阅限速基于连接。

  * 公共未经身份验证的 REST 限速基于 IP 地址。

  * 私有 REST 限速基于 User ID（子帐户具有单独的 User ID）。

  * WebSocket 订单管理限速基于 User ID（子账户具有单独的 User ID）。

### 交易相关API 

对于与交易相关的 API（下订单、取消订单和修改订单），以下条件适用：

  * 限速在 REST 和 WebSocket 通道之间共享。

  * 下单、修改订单、取消订单的限速相互独立。

  * 限速在 Instrument ID 级别定义（期权除外）

  * 期权的限速是根据 Instrument Family 级别定义的。 请参阅 [获取交易产品基础信息](/docs-v5/zh/#public-data-rest-api-get-instruments) 接口以查看交易品种信息。

  * 批量订单接口和单订单接口的限速也是独立的，除了只有一个订单发送到批量订单接口时，该订单将被视为一个订单并采用单订单限速。

  * 同一订单同时处于处理中的改单请求最多为 3 笔。当已有 3 笔改单请求处理中时，再次提交的改单请求将被拒绝，返回错误码 51513。

### 子账户限速 

子账户维度，每2秒最多允许1000个订单相关请求。仅有新订单及修改订单请求会被计入此限制。此限制涵盖以下所列的所有接口。对于包含多个订单的批量请求，每个订单将被单独计数。如果请求频率超过限制，系统会返回50061错误码。产品ID维度的限速规则保持不变，现有的限速规则与新增的子账户维度限速将并行运行。若用户需要更高的速率限制，可以通过多个子账户进行交易。

  * [POST / 下单](/docs-v5/zh/#order-book-trading-trade-post-place-order)
  * [POST / 批量下单](/docs-v5/zh/#order-book-trading-trade-post-place-multiple-orders)
  * [POST / 修改订单](/docs-v5/zh/#order-book-trading-trade-post-amend-order)
  * [POST / 批量修改订单](/docs-v5/zh/#order-book-trading-trade-post-amend-multiple-orders)

  * [WS / 下单](/docs-v5/zh/#order-book-trading-trade-ws-place-order)

  * [WS / 批量下单](/docs-v5/zh/#order-book-trading-trade-ws-place-multiple-orders)

  * [WS / 改单](/docs-v5/zh/#order-book-trading-trade-ws-amend-order)

  * [WS / 批量改单](/docs-v5/zh/#order-book-trading-trade-ws-amend-multiple-orders)

### 基于成交比率的子账户限速 

仅适用于用户等级 >= VIP5的用户。   
为了激励更高效的交易，交易所将为交易成交比率高的用户提供更高的子账户限速。

交易所将在每天 00:00 UTC，根据过去七天的交易数据计算两个比率。

  1. 子账户成交比率：该比率为（子账户的USDT对应交易量）/（每个交易产品的新增和修改请求数 * 交易产品乘数之和）。请注意，在这种情况下，母账户自身也被视为一个“子账户”。
  2. 母账户合计成交比率：该比率为（母账户层面的USDT对应交易量）/（所有子账户各个交易产品的新增和修改请求数 * 交易产品乘数之和）。

交易产品乘数允许我们微调每个交易产品对成交比率的影响权重。较小的交易产品乘数（<1）适用于小币对及合约，在交易这些币对、合约时，为达到相同交易量往往需要更多的订单。所有的交易产品都有默认乘数，部分交易产品有独立的乘数。详情请见下表。

业务线 | 覆盖规则 | 独立乘数 | 默认乘数  
---|---|---|---  
永续 | 产品ID | `1`   
产品ID：   
BTC-USDT-SWAP   
BTC-USD-SWAP   
ETH-USDT-SWAP   
ETH-USD-SWAP | `0.2`  
交割 | 交易品种 | `0.3`   
交易品种：   
BTC-USDT   
BTC-USD   
ETH-USDT   
ETH-USD | `0.1`  
币币 | 产品ID | `0.5`   
产品ID：   
BTC-USDT   
ETH-USDT | `0.1`  
期权 | 交易品种 |  | `0.1`  
  
成交比率计算不包括大宗交易，价差交易，做市商保护（MMP），以及法币类型订单对应的订单数量；并且不包括大宗交易，价差交易对应的交易量。仅考虑 `sCode = 0` 的成功请求。  

每日 08:00 UTC，系统将根据UTC时间 00:00 的数据快照，选取子账户成交比率及母账户合计成交比率中的较大值决定子账户的未来限速。详情请见下表。对于独立经纪商，系统只会取子账户的成交比率。

| 成交比率[x<=比率<y) | 子账户每2秒限速(新订单及修改订单请求)  
---|---|---  
Tier 1 | [0,1) | 1,000  
Tier 2 | [1,2) | 1,250  
Tier 3 | [2,3) | 1,500  
Tier 4 | [3,5) | 1,750  
Tier 5 | [5,10) | 2,000  
Tier 6 | [10,20) | 2,500  
Tier 7 | [20,50) | 3,000  
Tier 8 | >= 50 | 10,000  
  
若成交比率和预期限速有所改善，则提升将于 08:00 (UTC) 立即生效。但若成交比率下降，需要降低未来限速，系统将给予一天的宽限期，降低后的速率限制将在 T+1 08:00 (UTC) 实施。在 T+1 时，若成交比率提高，则将立即授予更高的限速。若用户的交易手续费等级降级为 VIP4，其限速将降低为最低档位，并有一天的宽限期。

  

若子账户7日交易量低于1,000,000 USDT，则按照母账户的合计成交比率实施限速。

  

对于新创建的子账户，创建时将应用最低档位限速，在 T+1 08:00 (UTC)时，将开始应用上述限速规则。

  

大宗交易、价差交易、做市商保护（MMP）以及币币、币币杠杆订单不受子账户限速限制。

  

交易所提供 [GET / 获取账户限速](/docs-v5/zh/#order-book-trading-trade-get-account-rate-limit) 接口以便用户查询成交比率以及限速数据，数据将于每天 08:00 (UTC) 更新。该接口将返回子账户成交比率，母账户合计成交比率，子账户当前限速以及 T+1 时的预期子账户限速（适用于限速降级）。

  

成交比率、限速计算样例如下。用户有三个账户，交易产品 BTC-USDT-SWAP 及 XRP-USDT 的乘数分别为1，0.1。

  1. 账户 A（母账户）： 
     1. BTC-USDT-SWAP 交易量为100 USDT，订单数量为10;
     2. XRP-USDT 交易量为20 USDT，订单数量为15;
     3. 子账户成交比率 = (100+20) / (10 * 1 + 15 * 0.1) = 10.4
  2. 账户 B (子账户)： 
     1. BTC-USDT-SWAP 交易量为200 USDT，订单数量为100;
     2. XRP-USDT 交易量为20 USDT，订单数量为30;
     3. 子账户成交比率 = (200+20) / (100 * 1 + 30 * 0.1) = 2.13
  3. 账户 C (子账户)： 
     1. BTC-USDT-SWAP 交易量为300 USDT，订单数量为100;
     2. XRP-USDT 交易量为20 USDT，订单数量为45;
     3. 子账户成交比率 = (300+20) / (100 * 1 + 45 * 0.1) = 3.06
  4. 母账户合计成交比率 = (100+20+200+20+300+20) / (10 * 1 + 15 * 0.1 + 100 * 1 + 30 * 0.1 + 100 * 1 + 45 * 0.1) = 3.01
  5. 账户限速 
     1. 账户 A = max(10.4, 3.01) = 10.4 -> 2500订单请求/2秒
     2. 账户 B = max(2.13, 3.01) = 3.01 -> 1750订单请求/2秒
     3. 账户 C = max(3.06, 3.01) = 3.06 -> 1750订单请求/2秒

### 最佳实践 

如果您需要的请求速率高于我们的限速，您可以设置不同的子账户来批量请求限速。 我们建议使用此方法来限制或间隔请求，以最大化每个帐户的限速并避免断开连接或拒绝请求。

## Global Liquidity Program 

### 介绍 

OKX 全球流动性计划（GLP）根据交易或报价表现，为符合条件的做市商提供费率优惠。

  * **GLP-A** ：Type A（头部）交易对。按未加权的交易市场份额进行周度考核，Maker 和 Taker 分开考核。权益为 VIP 9 + Colo。
  * **GLP-B** ：Type B 交易对（大多数其他交易对）。按调整后的交易市场份额进行周度考核，Maker 和 Taker 分开考核。权益为 VIP 6–9，VIP 9 可享 Colo。交割合约和 Nitro Spreads 不区分交易对类型，所有交易对一起按未加权份额考核。
  * **GLP-C** ：流动性激励交易对（现货和永续合约）。按双边加权报价份额进行小时考核，从下一小时起享受 VIP 6–9 Maker 费率。

参与者须满足 AUM 和原生 VIP 等级要求，详情参见 [OKX 流动性计划页面](https://www.okx.com/fees/liquidity-program)。同时适用多个计划时，采用最优惠的费率。计划参与者不享受其他 VIP 相关或交易量相关的优惠活动或返佣。

本节用户接口仅限已报名账户调用。子账户 API key 返回主账户的数据。

[计划详情](https://www.okx.com/help/introducing-the-okx-global-liquidity-program) · [GLP 工作台](https://www.okx.com/glp-workspace) · 如需申请，请联系客户经理或发送邮件至 `institutional@okx.com`。

**通用错误码**

错误码 | HTTP 状态码 | 错误提示  
---|---|---  
50001 | 503 | 服务暂时不可用，请稍后重试  
50014 | 200 | 参数 {param0} 不能为空  
50016 | 200 | 参数 {param0} 与参数 {param1} 不匹配  
50026 | 500 | 系统错误，请稍后重试  
50030 | 200 | 您无权使用此 API 端点  
51000 | 200 | 参数错误  
  
### GLP-A / GLP-B 

#### 获取 GLP 币对分类类型 

获取 SPOT 和 SWAP 产品的 GLP-A / GLP-B 分类，用于查询产品所属的考核计划及考核池。交割合约和 Nitro Spreads 不区分交易对类型，所有交易对一起考核。GLP-C 产品请参见获取 GLP-C 可参与产品。分类及交易量权重仅供参考，以 OKX 官网和计划手册为准。

##### 限速：每2秒5次请求

##### 限速规则：IP

##### HTTP请求

`GET /api/v5/public/mm-instrument-types`

> 请求示例
    
    
    GET /api/v5/public/mm-instrument-types?instType=SWAP
    
    
    
    import okx.PublicData as PublicData
    
    flag = "0"  # 实盘:0 , 模拟盘：1
    
    publicDataAPI = PublicData.PublicAPI(flag=flag)
    
    # 获取 GLP 币对分类类型
    result = publicDataAPI.get_mm_instrument_types(
        instType="SWAP"
    )
    print(result)
    

##### 请求参数

参数名 | 类型 | 是否必须 | 描述  
---|---|---|---  
instType | String | 否 | 产品类型  
`SPOT`  
`SWAP`  
未指定时返回全部类型  
instId | String | 否 | 产品ID，如 `BTC-USDT`、`BTC-USDT-SWAP`  
指定时返回至多一条记录  
  
> 返回结果
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instId": "BTC-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "A"
            },
            {
                "instId": "ETH-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "A"
            },
            {
                "instId": "XAU-USDT-SWAP",
                "instType": "SWAP",
                "pairType": "B-TradFi"
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
instId | String | 产品ID，如 `BTC-USDT-SWAP`  
instType | String | 产品类型  
`SPOT`  
`SWAP`  
pairType | String | GLP-A / GLP-B 分类类型。  
`A`：Type A 交易对，按 GLP-A 未加权份额考核  
`B-Crypto`：Type B 加密交易对，按 GLP-B 考核，交易量权重 1×  
`B-TradFi`：Type B 传统金融交易对（现货和永续合约），按 GLP-B 考核，交易量权重 2×  
`Type Special`：GLP 特殊交易对，按 GLP-B 考核，交易量权重 4×  
  
#### 获取 GLP v2 概览 

获取当前鉴权账户有效的 GLP-A / GLP-B 报名信息、当前等级、下一期预估等级、等级要求及本周累计表现。子账户 API key 返回主账户的数据。

周度考核：升级于周二 00:00（UTC+8）生效，降级于周三 00:00（UTC+8）生效。`gracePeriodEndTime` 为最早可降级时间。

##### 限速：5次/2s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp/v2/overview`

> 请求示例
    
    
    GET /api/v5/users/glp/v2/overview
    

##### 请求参数

无请求参数。

> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "programs": [
                    {
                        "bizId": "16",
                        "program": "GLP_B",
                        "side": "MAKER",
                        "instrument": "PERP",
                        "currentTier": "Tier 2",
                        "estNextTier": "Tier 2",
                        "estNextStatus": "qualify",
                        "gracePeriodEndTime": "",
                        "requirement": [
                            {
                                "tier": "Tier 1",
                                "share": "0.005"
                            },
                            {
                                "tier": "Tier 2",
                                "share": "0.003"
                            }
                        ],
                        "performance": [
                            {
                                "date": "1726531200000",
                                "assessPeriod": "PREVIOUS",
                                "share": "0.0035",
                                "vol": "140000"
                            },
                            {
                                "date": "1726876800000",
                                "assessPeriod": "CURRENT",
                                "share": "0.004",
                                "vol": "200"
                            }
                        ]
                    }
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
programs | Array of objects | 当前 GLP 注册信息。无可用数据时返回空数组。  
> bizId | String | 产品及交易方向标识。  
`14`：SPOT MAKER  
`15`：FUT_NTO MAKER  
`16`：PERP MAKER  
`17`：SPOT TAKER  
`18`：FUT_NTO TAKER  
`19`：PERP TAKER  
> program | String | GLP 项目名称。  
`GLP_A`  
`GLP_B`  
> side | String | 交易方向。  
`MAKER`  
`TAKER`  
> instrument | String | GLP 产品类别。  
`SPOT`：现货  
`PERP`：永续合约  
`FUT_NTO`：交割合约及 Nitro  
> currentTier | String | 当前生效的 GLP 等级。不可用时返回空字符串。  
> estNextTier | String | 基于最新考核的预估 GLP 等级。不可用时返回空字符串。  
> estNextStatus | String | 预估等级结果。  
`disqualify`  
`downgrade`  
`qualify`  
`upgrade`  
不可用时返回空字符串。  
> gracePeriodEndTime | String | 降级最早生效日期。Unix 毫秒时间戳。不适用时返回空字符串。  
> requirement | Array of objects | GLP 等级的市场份额门槛。  
>> tier | String | GLP 等级名称。  
>> share | String | 所需市场份额，以小数表示。GLP-A 门槛为未加权份额；GLP-B 现货和永续合约门槛为调整后的份额。`"0.007"` = 0.7%。不可用时为 `null`。  
> performance | Array of objects | 按交易日统计的本周绩效。  
>> date | String | 交易日。Unix 毫秒时间戳。  
>> assessPeriod | String | 该交易日所属的考核周期。  
`PREVIOUS`  
`CURRENT`  
>> share | String | 本周市场份额，以小数表示。不可用时为 `null`。  
>> vol | String | 本周交易量。不可用时为 `null`。  
  
#### 获取 GLP v2 考核详情 

获取所选产品及交易方向在当前考核周内的 GLP-A / GLP-B 每日和本周累计表现。子账户 API key 返回主账户的数据。

##### 限速：5次/2s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp/v2/details`

> 请求示例
    
    
    GET /api/v5/users/glp/v2/details?bizId=16
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
bizId | String | 是 | 产品及交易方向标识。  
`14`：SPOT MAKER  
`15`：FUT_NTO MAKER  
`16`：PERP MAKER  
`17`：SPOT TAKER  
`18`：FUT_NTO TAKER  
`19`：PERP TAKER  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "assessStartTime": "1726790400000",
                "assessEndTime": "1727308800000",
                "performance": [
                    {
                        "date": "1726790400000",
                        "origVol": "100",
                        "origShare": "0.004",
                        "adjVol": "200",
                        "adjShare": "0.004",
                        "accOrigVol": "100",
                        "accOrigShare": "0.004",
                        "accAdjVol": "200",
                        "accAdjShare": "0.004"
                    },
                    {
                        "date": "1726876800000",
                        "origVol": "200",
                        "origShare": "0.004",
                        "adjVol": "400",
                        "adjShare": "0.004",
                        "accOrigVol": "300",
                        "accOrigShare": "0.004",
                        "accAdjVol": "600",
                        "accAdjShare": "0.004"
                    }
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
assessStartTime | String | 考核周期开始时间。Unix 毫秒时间戳。  
assessEndTime | String | 考核周期结束时间。Unix 毫秒时间戳。  
performance | Array of objects | 每日及本周绩效。无可用数据时返回空数组。  
> date | String | 交易日。Unix 毫秒时间戳。  
> origVol | String | 每日未加权交易量，用于 GLP-A 以及交割合约和 Nitro。不可用时为 `null`。  
> origShare | String | 每日未加权市场份额，以小数表示，用于 GLP-A 以及交割合约和 Nitro。不可用时为 `null`。  
> adjVol | String | 每日加权 Type B 交易量，用于 GLP-B 现货和永续合约。不可用时为 `null`。  
> adjShare | String | 每日调整后的份额，以小数表示，用于 GLP-B 现货和永续合约。调整后份额 = 加权 Type B 交易量 ÷（平台 Type B 池交易量 − GLP-A Tier 1 参与者在该池的交易量）。不可用时为 `null`。  
> accOrigVol | String | 加权前的本周累计交易量。不可用时为 `null`。  
> accOrigShare | String | 本周累计市场份额，以小数表示。不可用时为 `null`。  
> accAdjVol | String | 调整后的本周累计交易量。不可用时为 `null`。  
> accAdjShare | String | 调整后的本周累计市场份额，以小数表示。不可用时为 `null`。  
  
#### 获取 GLP v2 历史绩效 

获取所选产品及交易方向的 GLP-A / GLP-B 周度考核结果、等级结果和表现。子账户 API key 返回主账户的数据。

##### 限速：5次/2s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp/v2/history/performance`

> 请求示例
    
    
    GET /api/v5/users/glp/v2/history/performance?bizId=16
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
bizId | String | 是 | 产品及交易方向标识。  
`14`：SPOT MAKER  
`15`：FUT_NTO MAKER  
`16`：PERP MAKER  
`17`：SPOT TAKER  
`18`：FUT_NTO TAKER  
`19`：PERP TAKER  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "performance": [
                    {
                        "assessStartTime": "1726185600000",
                        "assessEndTime": "1726704000000",
                        "tier": "Tier 3",
                        "nextTier": "Tier 2",
                        "accOrigVol": "100000",
                        "accOrigShare": "0.004",
                        "accAdjVol": "200000",
                        "accAdjShare": "0.004",
                        "assessResult": "upgrade"
                    }
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
performance | Array of objects | 每周考核结果。无历史数据时返回空数组。  
> assessStartTime | String | 考核周期开始时间。Unix 毫秒时间戳。  
> assessEndTime | String | 考核周期结束时间。Unix 毫秒时间戳。  
> tier | String | 本次考核使用的 GLP 等级。  
> nextTier | String | 本次考核确定的等级。不可用时返回空字符串。  
> accOrigVol | String | 考核周期内加权前的交易量。不可用时为 `null`。  
> accOrigShare | String | 考核周期内市场份额，以小数表示。不可用时为 `null`。  
> accAdjVol | String | 考核周期内调整后的交易量。不可用时为 `null`。  
> accAdjShare | String | 考核周期内调整后的市场份额，以小数表示。不可用时为 `null`。  
> assessResult | String | 等级变更结果。  
`disqualify`  
`downgrade`  
`qualify`  
`upgrade`  
不可用时返回空字符串。  
  
### GLP-C 

#### GLP-C API 

GLP-C（Global Liquidity Program - C）API 供符合条件的做市商查询及注册产品，并查询其报价考核结果。

**类别** | **接口**  
---|---  
注册 | 获取可参与产品 · 注册产品 · 获取注册统计  
报价考核 | 获取分钟考核 · 获取产品小时考核 · 获取小时考核汇总  
  
**计划规则**

产品分为 G1 / G2 / G3，双边加权报价份额门槛分别为 5% / 10% / 15%。前三档价格权重分别为 2 / 1 / 0.5。一个小时内至少 70% 的分钟达标，该产品才在该小时达标。现货和永续合约分开考核。等级直接按达标产品数量计算，不使用 multiplier 加权：Tier 1 ≥ 40 → VIP 9 Maker；Tier 2 为 30–39 → VIP 8；Tier 3 为 20–29 → VIP 7；Tier 4 为 10–19 → VIP 6。Taker 费率按原生 VIP 等级执行。

公测期间（2026 年 11 月 24 日至 12 月 1 日），小时在线率要求为 50%，`requiredUptime` / `requiredHourlyUptime` 返回 `"0.5"`。自 2026 年 12 月 1 日起，要求为 70%（`"0.7"`）。

**通用说明**

  * 请求中使用 `PERP` 表示永续合约（含 X-Perp）；小时考核汇总响应使用 `SWAP` 表示相同类别。

  * 仅 GLP-C 白名单账户可调用这些接口。返回结果为当前鉴权账户所属 participant 的数据。不支持传入用户 ID 参数。

  * 产品由 `instType` \+ `instId` 唯一确定。同一 `instId` 可能存在于不同的 `instType` 下。

  * 时间戳均为 Unix 毫秒时间戳（UTC），如 `1795154400000`。查询时间范围为闭区间。考核数据保留最近 72 小时。

  * 报价考核接口的所有数值均以字符串返回。不可用的值返回 `""`。无结果时返回 `[]`。

##### 考核原因码

**原因码** | **描述**  
---|---  
QUALIFIED | 该分钟满足达标要求  
BELOW_THRESHOLD | 份额低于门槛  
NO_CUSTOMER_QUOTE | 该分钟内账户无报价  
MARKET_DENOMINATOR_ZERO | 该分钟内市场无报价  
SOURCE_DATA_MISSING | 市场快照缺失  
SOURCE_DATA_INVALID | 市场快照不可用  
  
#### 获取 GLP-C 可参与产品 

获取当前账户可参与 GLP-C 的产品，包括注册数量及达标要求。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/instruments`

> 请求示例
    
    
    GET /api/v5/users/glp-c/instruments?instType=SPOT&page=1&pageSize=10&filterType=1
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instType | String | 是 | 产品类型  
`SPOT`：现货  
`PERP`：永续合约  
page | Integer | 是 | 页码，从 `1` 开始  
pageSize | Integer | 是 | 每页返回的结果数量，最大为 `100`  
filterType | Integer | 是 | `1`：全部可参与产品  
`2`：已注册  
`3`：可注册  
instId | String | 否 | 产品 ID，如 `BTC-USDT`  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "page": 1,
            "pageSize": 10,
            "total": 1,
            "startIndex": 0,
            "hasNextPage": false,
            "rows": [
                {
                    "instType": "SPOT",
                    "instId": "BTC-USDT",
                    "instGroup": "G1",
                    "registeredClientCount": 0,
                    "dailyAvgPlatTv7d": "0",
                    "b3PriceLevel": "5",
                    "b3PriceQuoteSize": "25",
                    "requiredMarketShare": "0.05",
                    "requiredUptime": "0.7"
                }
            ]
        }
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
page | Integer | 当前页码  
pageSize | Integer | 每页返回的结果数量  
total | Integer | 分页前的结果总数  
startIndex | Integer | 当前页的起始偏移量（从 0 开始）：(page − 1) × pageSize  
hasNextPage | Boolean | 是否有下一页  
rows | Array of objects | 产品列表。无结果时返回 `[]`  
> instType | String | 产品类型  
> instId | String | 产品 ID  
> instGroup | String | 产品分组  
`G1`  
`G2`  
`G3`  
> registeredClientCount | Integer | 已注册该产品的客户数量  
> dailyAvgPlatTv7d | String | 平台近 7 日日均交易量  
> b3PriceLevel | String | 过去 7 天第三档卖价与买价之间价差的平均值，计算公式为（ask₃ − bid₃）÷ 两者中间价 × 10,000，单位为 bp。数值越低表示订单簿价差越小。  
> b3PriceQuoteSize | String | 过去 7 天订单簿买卖两侧第 1–3 档合计报价量的平均值，单位为 USD。例如，`25` 表示 25 USD。  
> requiredMarketShare | String | 要求的分钟市场份额，如 `0.05` 表示 5%。  
> requiredUptime | String | 要求的小时在线率。如 `0.7` 表示 70%  
仅返回当前账户可交易的产品。 

#### POST / 注册 GLP-C 产品 

为一个或多个产品注册 GLP-C。注册对整个 participant 生效，并从当前分钟起计入考核。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：交易

##### HTTP请求

`POST /api/v5/users/glp-c/enroll-instruments`

> 请求示例
    
    
    POST /api/v5/users/glp-c/enroll-instruments
    body
    {
        "instsToEnroll": [
            {"instType": "SPOT", "instId": "BTC-USDT"},
            {"instType": "PERP", "instId": "BTC-USDT"}
        ]
    }
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instsToEnroll | Array of objects | 是 | 要注册的产品  
> instType | String | 是 | 产品类型  
`SPOT`  
`PERP`  
> instId | String | 是 | 产品 ID，如 `BTC-USDT`  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "enrolledInsts": [
                {"instType": "SPOT", "instId": "BTC-USDT"}
            ],
            "failedInsts": [
                {"instType": "PERP", "instId": "BTC-USDT"}
            ]
        }
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
enrolledInsts | Array of objects | 注册成功的产品  
> instType | String | 产品类型  
> instId | String | 产品 ID  
failedInsts | Array of objects | 注册失败的产品，原因为产品无效或当前账户不可参与  
> instType | String | 产品类型  
> instId | String | 产品 ID  
注册已注册的产品时，该产品会在 `enrolledInsts` 中返回。本期不支持退出注册。 

#### 获取 GLP-C 注册统计 

获取产品总数、已注册产品数及可注册产品数。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/enroll/stats`

> 请求示例
    
    
    GET /api/v5/users/glp-c/enroll/stats?instType=SPOT
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instType | String | 是 | 产品类型  
`SPOT`  
`PERP`  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": {
            "totalInstCount": 500,
            "registeredInstCount": 40,
            "availableInstCount": 460
        }
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
totalInstCount | Integer | 产品总数  
registeredInstCount | Integer | 已注册产品数  
availableInstCount | Integer | 可注册产品数  
`availableInstCount` 不一定等于 `totalInstCount` − `registeredInstCount`。 

#### 获取 GLP-C 分钟考核 

获取单个产品的分钟级考核结果，包括份额与门槛的对比及各价格档位的报价数量。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/quote-assessment/minute`

> 请求示例
    
    
    GET /api/v5/users/glp-c/quote-assessment/minute?instType=PERP&instIdCode=10459&beginTs=1795154460000&endTs=1795154519999
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instType | String | 否 | 产品类型  
`SPOT`  
`PERP`（含 X-Perp）  
instId | String | 可选 | 产品 ID，如 `BTC-USDT-SWAP`。`instId` 和 `instIdCode` 必须传其一  
instIdCode | String | 可选 | 产品唯一标识代码，如 `10459`。若同时传入，以 `instIdCode` 为准  
beginTs | Integer | 是 | 开始时间，Unix 毫秒时间戳。须在最近 72 小时内  
endTs | Integer | 是 | 结束时间，Unix 毫秒时间戳。不晚于请求时间  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instIdCode": "10459",
                "instType": "PERP",
                "instId": "BTC-USDT-SWAP",
                "minuteTs": "1795154460000",
                "bilateralWeightedShare": "0.0600000000",
                "threshold": "0.05",
                "minuteStatus": "QUALIFIED",
                "reasonCode": "QUALIFIED",
                "participantBidOriginalQuoteSizeUsd": "2300",
                "participantAskOriginalQuoteSizeUsd": "2300",
                "participantBidWeightedQuoteSizeUsd": "3050",
                "participantAskWeightedQuoteSizeUsd": "3250",
                "levels": [
                    {"level": "1", "multiplier": "2", "bidQuoteSizeUsd": "1000", "askQuoteSizeUsd": "1200", "bidMultipliedSizeUsd": "2000", "askMultipliedSizeUsd": "2400"},
                    {"level": "2", "multiplier": "1", "bidQuoteSizeUsd": "800", "askQuoteSizeUsd": "600", "bidMultipliedSizeUsd": "800", "askMultipliedSizeUsd": "600"},
                    {"level": "3", "multiplier": "0.5", "bidQuoteSizeUsd": "500", "askQuoteSizeUsd": "500", "bidMultipliedSizeUsd": "250", "askMultipliedSizeUsd": "250"}
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
instIdCode | String | 产品唯一标识代码  
instType | String | 产品类型  
instId | String | 产品 ID  
minuteTs | String | 该分钟的开始时间，Unix 毫秒时间戳  
bilateralWeightedShare | String | 双边加权份额，保留 10 位小数。如 `0.0600000000` 表示 6%  
threshold | String | 该分钟的份额门槛  
minuteStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
reasonCode | String | 考核原因。详见 GLP-C API中的考核原因码  
participantBidOriginalQuoteSizeUsd | String | 买方报价总量，单位为 USD  
participantAskOriginalQuoteSizeUsd | String | 卖方报价总量，单位为 USD  
participantBidWeightedQuoteSizeUsd | String | 买方加权报价总量，单位为 USD  
participantAskWeightedQuoteSizeUsd | String | 卖方加权报价总量，单位为 USD  
levels | Array of objects | 各价格档位详情。无详情时返回 `[]`  
> level | String | 价格档位，从 `1` 开始  
> multiplier | String | 该价格档位的权重  
> bidQuoteSizeUsd | String | 买方报价数量，单位为 USD  
> askQuoteSizeUsd | String | 卖方报价数量，单位为 USD  
> bidMultipliedSizeUsd | String | bidQuoteSizeUsd × multiplier，单位为 USD  
> askMultipliedSizeUsd | String | askQuoteSizeUsd × multiplier，单位为 USD  
结果按 `minuteTs` 升序排列。无结果的分钟不补齐。 

#### 获取 GLP-C 产品小时考核 

获取单个产品已结束小时的小时达标结果。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/quote-assessment/hour/instrument`

> 请求示例
    
    
    GET /api/v5/users/glp-c/quote-assessment/hour/instrument?instType=PERP&instIdCode=10459&beginTs=1795154400000&endTs=1795157999999
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instType | String | 否 | 产品类型  
`SPOT`  
`PERP`（含 X-Perp）  
instId | String | 可选 | 产品 ID，如 `BTC-USDT-SWAP`。`instId` 和 `instIdCode` 必须传其一  
instIdCode | String | 可选 | 产品唯一标识代码，如 `10459`。若同时传入，以 `instIdCode` 为准  
beginTs | Integer | 是 | 开始时间，Unix 毫秒时间戳。须在最近 72 小时内  
endTs | Integer | 是 | 结束时间，Unix 毫秒时间戳。不晚于请求时间  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "instIdCode": "10459",
                "instType": "PERP",
                "instId": "BTC-USDT-SWAP",
                "assessmentHour": "1795154400000",
                "instGroup": "G1",
                "threshold": "0.05",
                "requiredHourlyUptime": "0.7",
                "qualifiedMinutes": "1",
                "notQualifiedMinutes": "1",
                "hourlyUptime": "0.0166666667",
                "hourStatus": "DELAYED",
                "intendedEffectiveHour": "1795158000000",
                "finalizedAt": "",
                "minuteStatusDetail": [
                    {"minuteTs": "1795154400000", "minuteStatus": "NOT_QUALIFIED", "reasonCode": "BELOW_THRESHOLD"},
                    {"minuteTs": "1795154460000", "minuteStatus": "QUALIFIED", "reasonCode": "QUALIFIED"}
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
instIdCode | String | 产品唯一标识代码  
instType | String | 产品类型  
instId | String | 产品 ID  
assessmentHour | String | 考核小时的开始时间，Unix 毫秒时间戳  
instGroup | String | 该小时的产品分组  
threshold | String | 该小时的分钟份额门槛  
requiredHourlyUptime | String | 要求的小时在线率。如 `0.7` 表示 70%  
qualifiedMinutes | String | 达标分钟数  
notQualifiedMinutes | String | 未达标分钟数  
hourlyUptime | String | qualifiedMinutes ÷ 60，保留 10 位小数  
hourStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
`DELAYED`：该小时已结束但尚未最终确定  
intendedEffectiveHour | String | 该结果预计生效的小时，Unix 毫秒时间戳  
finalizedAt | String | 最终确定时间，Unix 毫秒时间戳。`DELAYED` 时返回 `""`  
minuteStatusDetail | Array of objects | 每分钟的结果  
> minuteTs | String | 该分钟的开始时间，Unix 毫秒时间戳  
> minuteStatus | String | `QUALIFIED`  
`NOT_QUALIFIED`  
> reasonCode | String | 考核原因  
当 `qualifiedMinutes` ≥ ceil(`requiredHourlyUptime` × 60) 时，该小时达标。例如，70% 要求至少 42 个达标分钟。不返回当前小时。 

#### 获取 GLP-C 小时考核汇总 

获取每小时的达标产品数量及计算得出的 GLP-C 等级。

##### 限速：5次/s

##### 限速规则：User ID

##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/quote-assessment/hour/summary`

> 请求示例
    
    
    GET /api/v5/users/glp-c/quote-assessment/hour/summary?instType=PERP&beginTs=1795150800000&endTs=1795158000000
    

##### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
instType | String | 否 | 产品类型  
`SPOT`  
`PERP`（含 X-Perp）  
不传时两者均返回  
beginTs | Integer | 是 | 开始时间，Unix 毫秒时间戳。须在最近 72 小时内  
endTs | Integer | 是 | 结束时间，Unix 毫秒时间戳。不晚于请求时间。可包含当前小时  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "assessmentHour": "1795150800000",
                "instType": "SWAP",
                "state": "finalized",
                "registeredInstCount": "47",
                "qualifiedInstCount": "23",
                "qualifiedInstRatio": "0.4893617021",
                "tier": "3",
                "intendedEffectiveHour": "1795154400000"
            },
            {
                "assessmentHour": "1795158000000",
                "instType": "SWAP",
                "state": "in_progress",
                "registeredInstCount": "47",
                "qualifiedInstCount": "0",
                "qualifiedInstRatio": "0.0000000000",
                "tier": "",
                "intendedEffectiveHour": "1795161600000"
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
assessmentHour | String | 考核小时的开始时间，Unix 毫秒时间戳  
instType | String | 产品类型  
`SPOT`  
`SWAP`（含 X-Perp）  
state | String | `in_progress`：当前小时，结果为临时值  
`finalized`  
`delayed`：已结束但尚未最终确定  
registeredInstCount | String | 该小时参与考核的已注册产品数  
qualifiedInstCount | String | 达标产品数  
qualifiedInstRatio | String | qualifiedInstCount ÷ registeredInstCount，保留 10 位小数  
tier | String | GLP-C 等级，直接按该小时的达标产品数量计算。`1`：≥ 40（VIP 9 Maker）；`2`：30–39（VIP 8）；`3`：20–29（VIP 7）；`4`：10–19（VIP 6）。少于 10 个或未知时返回 `""`。对于当前小时，为下一小时的预估等级。  
intendedEffectiveHour | String | 该结果预计生效的小时，Unix 毫秒时间戳  
结果按 `assessmentHour` 升序排列，同一小时内 `SPOT` 排在 `SWAP` 之前。`tier` 和 `intendedEffectiveHour` 不代表实际适用的费率等级。 

### Deprecated 

#### 获取 GLP 当日表现 

**Deprecated（已弃用）。** 本接口返回旧版 GLP 月度考核结果，不再维护。数据仅覆盖 2026 年 9 月之前的考核。当前 GLP-A / GLP-B 周度考核结果请使用获取 GLP v2 概览 / 考核详情 / 历史绩效接口。

获取当前账户在所有已加入 GLP 业务线（Spot / Perp / Expiry & Nitro）的当日和月度累计（MTD）表现快照。无需请求参数，账户由 API key 自动解析。仅已加入且在有效期的 GLP 做市商账户可调用；子账户解析到其 master account。

##### 限速：5次/2s

##### 限速规则：User ID

##### HTTP请求

`GET /api/v5/users/glp/todayperformance`

> 请求示例
    
    
    GET /api/v5/users/glp/todayperformance
    

##### 请求参数

无。账户由登录态自动解析。

> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "dataReady": true,
                "dataDate": "2026-07-13",
                "account": {
                    "masterAccountId": "832545488879789797",
                    "combinedAccountIds": ["832545488879789798"]
                },
                "programs": [
                    {
                        "program": "SPOT",
                        "marketMakerBusinessId": "1",
                        "enrollmentStatus": "ENROLLED",
                        "marketMakerLevelId": "42",
                        "enrolledTierDisplay": "Tier 1 Class A",
                        "qualifyingPool": "TYPE_A",
                        "qualifyingRows": ["TOTAL"],
                        "daily": {
                            "volume": {
                                "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
                                "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
                                "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
                                "total": {"maker": "2000000.00", "taker": "2000000.00"}
                            },
                            "share": {
                                "typeA": {"maker": "0.0000", "taker": "0.0000"},
                                "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
                                "total": {"maker": "0.0000", "taker": "0.0000"}
                            }
                        },
                        "mtd": {
                            "volume": {
                                "typeA": {"maker": "30000000.00", "taker": "30000000.00"},
                                "typeBTotal": {"maker": "30000000.00", "taker": "30000000.00"},
                                "tradfiX2": {"maker": "30000000.00", "taker": "30000000.00"},
                                "total": {"maker": "60000000.00", "taker": "60000000.00"}
                            },
                            "share": {
                                "typeA": {"maker": "0.0000", "taker": "0.0000"},
                                "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
                                "total": {"maker": "0.0000", "taker": "0.0000"}
                            },
                            "mtdStatus": "QUALIFIED",
                            "qualifyingShare": {"maker": "0.0000", "taker": "0.0000"}
                        }
                    }
                ]
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
dataReady | Boolean | 该 `dataDate` 是否已有数据。为 `false` 时 `programs` 为空数组  
dataDate | String | 数据快照日期，`yyyy-MM-dd` 格式（UTC+8）。通常为 T-1；T-1 计算未完成时回退 T-2  
account | Object | 账户身份信息  
> masterAccountId | String | master account ID  
> combinedAccountIds | Array of strings | 同机构组的兄弟账户 ID（不含自己）。无组则为空数组  
programs | Array of objects | 各已加入 GLP 业务线的表现数据。`dataReady` 为 `false` 时为空数组  
> program | String | GLP 业务线标识。  
`SPOT`：现货  
`PERP`：永续合约  
`FUT_NTO`：交割合约 & Nitro  
> marketMakerBusinessId | String | 该业务线的做市商 business ID  
> enrollmentStatus | String | 加入状态。当前恒为 `ENROLLED`  
> marketMakerLevelId | String | 当前档位 ID  
> enrolledTierDisplay | String | 当前档位展示名，如 `Tier 1 Class A`  
> qualifyingPool | String | 决定当前档位的池。  
`TYPE_A`  
`TYPE_B_ADJ`  
`TYPE_A_AND_B`  
> qualifyingRows | Array of strings | 合格行 key，如 `["TOTAL"]`  
> daily | Object | 当日表现快照。包含 `volume` 和 `share`（结构见下方说明）  
> mtd | Object | 月度累计表现。包含 `volume`、`share`（同 `daily` 结构），以及以下额外字段  
>> mtdStatus | String | MTD 档位状态。  
`QUALIFIED`：达标  
`UPGRADE`：升档  
`DOWNGRADE`：降档  
>> qualifyingShare | Object | 决定档位的池的份额。包含 `maker`（String）和 `taker`（String）  
  
**交易量和份额结构**

`daily` 和 `mtd` 均包含 `volume`（交易量）和 `share`（份额）两个 Object。每个 Object 下含分类 key，每个分类为包含 `maker`（String）和 `taker`（String）字段的 Object。

**分类** | **在`volume` 中** | **在`share` 中** | **描述**  
---|---|---|---  
typeA | 是 | 是 | Type A。`FUT_NTO` 时为 `null`  
typeBTotal | 是 | 否 | Type B 合计。`FUT_NTO` 时为 `null`  
typeBAdj | 否 | 是 | Type B 调整后。`FUT_NTO` 时为 `null`  
tradfiX2 | 是 | 否 | TradFi 量（已 ×2）。`FUT_NTO` 时为 `null`  
total | 是 | 是 | 各类型合计。始终存在  
  
  * **`volume`** 值：美元名义量，String，保留 2 位小数（如 `"1000000.00"`）
  * **`share`** 值：小数字符串，4 位小数，无 `%` 后缀（如 `"0.0012"`）

#### 获取 GLP 历史表现 

**Deprecated（已弃用）。** 本接口返回旧版 GLP 月度考核结果，不再维护。数据仅覆盖 2026 年 9 月之前的考核。当前 GLP-A / GLP-B 周度考核结果请使用获取 GLP v2 概览 / 考核详情 / 历史绩效接口。

获取单个 GLP 业务线的逐日表现记录，按日期降序排列（最新日期在前）。仅已加入且在有效期的 GLP 做市商账户可调用；子账户解析到其 master account。

##### 限速：5次/2s

##### 限速规则：User ID

##### HTTP请求

`GET /api/v5/users/glp/historicalperformance`

> 请求示例
    
    
    GET /api/v5/users/glp/historicalperformance?program=SPOT
    GET /api/v5/users/glp/historicalperformance?program=SPOT&begin=1751299200000&end=1753804800000&limit=31
    

##### 请求参数

参数名 | 类型 | 是否必须 | 描述  
---|---|---|---  
program | String | 是 | GLP 业务线标识。  
`SPOT`  
`PERP`  
`FUT_NTO`  
begin | String | 否 | 开始日期过滤（含）。Unix 毫秒字符串，如 `"1751299200000"`。默认：当月 1 号（UTC+8）  
end | String | 否 | 结束日期过滤（含）。Unix 毫秒字符串。默认：今天（UTC+8）  
limit | String | 否 | 每页最大记录数。默认 `"31"`，最大 `"100"`  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "date": "2026-07-13",
                "volume": {
                    "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
                    "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
                    "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
                    "total": {"maker": "2000000.00", "taker": "2000000.00"}
                },
                "share": {
                    "typeA": {"maker": "0.0012", "taker": "0.0010"},
                    "typeBAdj": {"maker": "0.0008", "taker": "0.0007"},
                    "total": {"maker": "0.0010", "taker": "0.0009"}
                }
            },
            {
                "date": "2026-07-12",
                "volume": {
                    "typeA": {"maker": "950000.00", "taker": "980000.00"},
                    "typeBTotal": {"maker": "850000.00", "taker": "900000.00"},
                    "tradfiX2": {"maker": "800000.00", "taker": "820000.00"},
                    "total": {"maker": "1800000.00", "taker": "1880000.00"}
                },
                "share": {
                    "typeA": {"maker": "0.0011", "taker": "0.0009"},
                    "typeBAdj": {"maker": "0.0007", "taker": "0.0006"},
                    "total": {"maker": "0.0009", "taker": "0.0008"}
                }
            }
        ]
    }
    

##### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
date | String | 日期，`yyyy-MM-dd` 格式（UTC+8）  
volume | Object | 各池类型的交易量（美元名义，2 位小数）。结构同当日表现接口的 `daily.volume`  
share | Object | 各池类型的市场份额（小数字符串，4 位小数，无 `%` 后缀）。结构同当日表现接口的 `daily.share`  
  
## 经纪商申请 

如果您的业务平台提供数字货币服务，您就可以申请加入欧易经纪商项目，成为欧易的经纪商合作伙伴，享受专属的经纪商服务，并通过用户在欧易产生的交易手续费赚取高额返佣。  
经纪商业务包含且不限：聚合交易平台、交易机器人、跟单平台、交易策略提供方、量化策略机构、资管平台等。  

  * [点击申请](/cn/broker/home)
  * [经纪商规则介绍](/cn/help/introduction-of-rules-on-okx-brokers)
  * 如有问题请咨询线上客服

具体经纪商业务文档及产品服务在申请成功后提供相关资料。