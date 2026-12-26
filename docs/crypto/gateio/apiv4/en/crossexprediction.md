---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/en/crossexprediction
api_type: Trading
updated_at: 2026-12-26 19:00:18.993048
---

# CrossExPrediction

Prediction markets are quoted in USDC. Check the trading rules first. Use symbol to select the market, outcome to select the outcome, and side to buy or sell. For example, buying NO purchases shares in no_outcome. Selling YES sells shares you already own in yes_outcome.

##  List prediction market trading rules🔒 Authenticated

GET`/crossex/prediction/rule/symbols`

GET `/crossex/prediction/rule/symbols`

_List prediction market trading rules_

Returns the market question, outcome names, asset IDs, trading increments, and minimum order requirements. Use the full symbol returned here when placing an order. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbols | query | string | Optional | Comma-separated list of market symbols. Omit this parameter to return all markets.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionSymbolInfo]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionSymbolInfo

Type | Constraints  
---|---  
CrossexPredictionSymbolInfo |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
symbol | string | Optional |  | Market symbol  
exchange_type | string | Optional |  | Exchange  
market_id | string | Optional |  | Market ID  
title | string | Optional |  | Event title  
question | string | Optional |  | Market question  
slug | string | Optional |  | Market slug  
yes_outcome | string | Optional |  | Outcome name for YES  
no_outcome | string | Optional |  | Outcome name for NO  
yes_asset_id | string | Optional |  | Asset ID for YES  
no_asset_id | string | Optional |  | Asset ID for NO  
state | string | Optional |  | Market Status  
min_size | string | Optional |  | Minimum order size in shares  
min_notional | string | Optional |  | Minimum order value in USDC  
lot_size | string | Optional |  | Quantity Step  
tick_size | string | Optional |  | Price Step  
taker_rate | string | Optional |  | Taker fee  
maker_rate | string | Optional |  | Maker rebate rate  
fee_type | string | Optional |  | Fee type  
start_time | integer(int64) | Optional |  | Market start time in milliseconds  
end_time | integer(int64) | Optional |  | Market end time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/rule/symbols'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/rule/symbols"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "symbol": "POLYMARKET_123456",
        "exchange_type": "POLYMARKET",
        "market_id": "123456",
        "title": "Bitcoin price prediction",
        "question": "Will Bitcoin exceed $100,000 before the specified date?",
        "slug": "btc-above-100000",
        "yes_outcome": "Yes",
        "no_outcome": "No",
        "yes_asset_id": "12345678901",
        "no_asset_id": "12345678902",
        "state": "live",
        "min_size": "5",
        "min_notional": "1",
        "lot_size": "0.01",
        "tick_size": "0.01",
        "taker_rate": "0.03",
        "maker_rate": "0",
        "fee_type": "crypto",
        "start_time": 1796083200000,
        "end_time": 1798761600000
      }
    ]
    

##  Get prediction market account balances🔒 Authenticated

GET`/crossex/fund_accounts`

GET `/crossex/fund_accounts`

_Get prediction market account balances_

Returns the total and available balances for each currency in the current account. Rate limit: 200 requests per 10 seconds.

### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | CrossexFundAccount  
  
### Response Schema

Status Code **200**

CrossexFundAccount

Type | Constraints  
---|---  
CrossexFundAccount |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
assets | array | Optional |  |   
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
**assets**

Type | Constraints  
---|---  
array |   
  
**assets / items**

CrossexFundAsset

Type | Constraints  
---|---  
CrossexFundAsset |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
coin | string | Optional |  | Currency  
available_balance | string | Optional |  | Available Balance  
balance | string | Optional |  | Total balance  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/fund_accounts'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/fund_accounts"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "user_id": 10001,
      "assets": [
        {
          "user_id": 10001,
          "coin": "USDC",
          "available_balance": "94.8",
          "balance": "94.8"
        }
      ],
      "create_time": 1797292800000,
      "update_time": 1797292801000
    }
    

##  Place a prediction market order🔒 Authenticated

POST`/crossex/prediction/orders`

POST `/crossex/prediction/orders`

_Place a prediction market order_

For a limit order, specify qty and price. The order value must be at least min_notional. For a market buy, specify the USDC amount in quote_qty. For a market sell, specify the number of shares in qty. After receiving the order ID, query the order to check its fill status. Rate limit: 100 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | CrossexPredictionOrderRequest | Required | none  
symbol | body | string | Required | Market symbol returned by the prediction market trading rules endpoint.  
outcome | body | string | Required | Outcome. YES and NO correspond to yes_outcome and no_outcome in the trading rules, respectively.  
side | body | string | Required | Order side. BUY to buy or SELL to sell.  
type | body | string | Optional | Order type. LIMIT for a limit order or MARKET for a market order.  
time_in_force | body | string | Required | Limit orders support GTC (good till canceled) and POC (post only). Market orders support IOC (immediate or cancel) and FOK (fill or kill).  
qty | body | string | Optional | Number of shares. Required for limit orders and market sells. Must be greater than 0, at most 1,000,000, and comply with min_size and lot_size. Ignored for market buys.  
quote_qty | body | string | Optional | USDC amount required for market buys. Must not exceed 1,000,000 and must remain positive after truncation to one decimal place.  
price | body | string | Optional | Limit price per share. Required for limit orders. Must be greater than 0, less than 1, and a multiple of tick_size. Ignored for market orders.  
text | body | string | Optional | Client order ID. Use only ASCII letters, digits, underscores, and hyphens. Leave blank to use the system order ID.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
outcome | YES  
outcome | NO  
side | BUY  
side | SELL  
type | LIMIT  
type | MARKET  
time_in_force | GTC  
time_in_force | POC  
time_in_force | IOC  
time_in_force | FOK  
  
####  Request Body Schema

CrossexPredictionOrderRequest

Request Body SchemaType | Constraints  
---|---  
CrossexPredictionOrderRequest | required: ["symbol","outcome","side","time_in_force"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
symbol | string | Required |  | Market symbol returned by the prediction market trading rules endpoint.  
outcome | string | Required | enum: ["YES","NO"] | Outcome. YES and NO correspond to yes_outcome and no_outcome in the trading rules, respectively.  
side | string | Required | enum: ["BUY","SELL"] | Order side. BUY to buy or SELL to sell.  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | Order type. LIMIT for a limit order or MARKET for a market order.  
time_in_force | string | Required | enum: ["GTC","POC","IOC","FOK"] | Limit orders support GTC (good till canceled) and POC (post only). Market orders support IOC (immediate or cancel) and FOK (fill or kill).  
qty | string | Optional |  | Number of shares. Required for limit orders and market sells. Must be greater than 0, at most 1,000,000, and comply with min_size and lot_size. Ignored for market buys.  
quote_qty | string | Optional |  | USDC amount required for market buys. Must not exceed 1,000,000 and must remain positive after truncation to one decimal place.  
price | string | Optional |  | Limit price per share. Required for limit orders. Must be greater than 0, less than 1, and a multiple of tick_size. Ignored for market orders.  
text | string | Optional | maxLength: 64  
pattern: "^[a-zA-Z0-9_-]*$" | Client order ID. Use only ASCII letters, digits, underscores, and hyphens. Leave blank to use the system order ID.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Request accepted | CrossexOrderActionResponse  
  
### Response Schema

Status Code **200**

CrossexOrderActionResponse

Type | Constraints  
---|---  
CrossexOrderActionResponse | required: ["order_id","text"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
text | string | Required |  | User-defined Order ID  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/orders'
    query_param = ''
    body='{"symbol":"POLYMARKET_123456","outcome":"YES","side":"BUY","type":"LIMIT","time_in_force":"GTC","qty":"10","price":"0.52","text":"prediction-001"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/crossex/prediction/orders"
    query_param=""
    body_param='{"symbol":"POLYMARKET_123456","outcome":"YES","side":"BUY","type":"LIMIT","time_in_force":"GTC","qty":"10","price":"0.52","text":"prediction-001"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "symbol": "POLYMARKET_123456",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "time_in_force": "GTC",
      "qty": "10",
      "price": "0.52",
      "text": "prediction-001"
    }
    

> Example responses

> 200 Response
    
    
    {
      "order_id": "123456789",
      "text": "prediction-001"
    }
    

##  Get a prediction market order🔒 Authenticated

GET`/crossex/prediction/orders/{order_id}`

GET `/crossex/prediction/orders/{order_id}`

_Get a prediction market order_

Look up an open or historical order by system or client order ID. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
order_id | path | string | Required | System order ID or client order ID (text)  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | CrossexPredictionOrder  
  
### Response Schema

Status Code **200**

CrossexPredictionOrder

Type | Constraints  
---|---  
CrossexPredictionOrder |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome (YES or NO)  
side | string | Optional |  | Order side (BUY or SELL)  
type | string | Optional |  | Order type (LIMIT or MARKET)  
attribute | string | Optional |  | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order)  
qty | string | Optional |  | Number of shares ordered  
quote_qty | string | Optional |  | Market buy amount  
price | string | Optional |  | Order price  
executed_qty | string | Optional |  | Total shares filled  
executed_avg_price | string | Optional |  | Average fill price  
executed_amount | string | Optional |  | Total value of fills  
time_in_force | string | Optional |  | Time in force  
state | string | Optional |  | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL)  
reason | string | Optional |  | Reason for the order status  
last_executed_qty | string | Optional |  | Shares in the most recent fill  
last_executed_price | string | Optional |  | Price of the most recent fill  
last_executed_amount | string | Optional |  | Value of the most recent fill  
fee | string | Optional |  | Fee  
fee_coin | string | Optional |  | Fee currency  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/orders/string'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/orders/string"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "user_id": 10001,
      "order_id": 123456789,
      "text": "prediction-001",
      "symbol": "POLYMARKET_123456",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "attribute": "COMMON",
      "qty": "10",
      "quote_qty": "0",
      "price": "0.52",
      "executed_qty": "10",
      "executed_avg_price": "0.52",
      "executed_amount": "5.2",
      "time_in_force": "GTC",
      "state": "FILLED",
      "reason": "",
      "last_executed_qty": "10",
      "last_executed_price": "0.52",
      "last_executed_amount": "5.2",
      "fee": "0",
      "fee_coin": "USDC",
      "create_time": 1797292800000,
      "update_time": 1797292801000
    }
    

##  Cancel a prediction market order🔒 Authenticated

DELETE`/crossex/prediction/orders/{order_id}`

DELETE `/crossex/prediction/orders/{order_id}`

_Cancel a prediction market order_

Cancel an order that has not reached a final state. After the cancellation request is accepted, query the order to confirm its final status. Rate limit: 100 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
order_id | path | string | Required | System order ID or client order ID (text)  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Request accepted | CrossexOrderActionResponse  
  
### Response Schema

Status Code **200**

CrossexOrderActionResponse

Type | Constraints  
---|---  
CrossexOrderActionResponse | required: ["order_id","text"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
text | string | Required |  | User-defined Order ID  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/orders/string'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('DELETE', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('DELETE', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="DELETE"
    url="/crossex/prediction/orders/string"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "order_id": "123456789",
      "text": "prediction-001"
    }
    

##  List open prediction market orders🔒 Authenticated

GET`/crossex/prediction/open_orders`

GET `/crossex/prediction/open_orders`

_List open prediction market orders_

Returns orders that have not reached a final state. Filter by market or exchange. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbol | query | string | Optional | Market symbol, such as POLYMARKET_123456  
exchange_type | query | string | Optional | Exchange, such as POLYMARKET  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionOrder]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionOrder

Type | Constraints  
---|---  
CrossexPredictionOrder |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome (YES or NO)  
side | string | Optional |  | Order side (BUY or SELL)  
type | string | Optional |  | Order type (LIMIT or MARKET)  
attribute | string | Optional |  | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order)  
qty | string | Optional |  | Number of shares ordered  
quote_qty | string | Optional |  | Market buy amount  
price | string | Optional |  | Order price  
executed_qty | string | Optional |  | Total shares filled  
executed_avg_price | string | Optional |  | Average fill price  
executed_amount | string | Optional |  | Total value of fills  
time_in_force | string | Optional |  | Time in force  
state | string | Optional |  | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL)  
reason | string | Optional |  | Reason for the order status  
last_executed_qty | string | Optional |  | Shares in the most recent fill  
last_executed_price | string | Optional |  | Price of the most recent fill  
last_executed_amount | string | Optional |  | Value of the most recent fill  
fee | string | Optional |  | Fee  
fee_coin | string | Optional |  | Fee currency  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/open_orders'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/open_orders"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "user_id": 10001,
        "order_id": 123456789,
        "text": "prediction-001",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "attribute": "COMMON",
        "qty": "10",
        "quote_qty": "0",
        "price": "0.52",
        "executed_qty": "0",
        "executed_avg_price": "0",
        "executed_amount": "0",
        "time_in_force": "GTC",
        "state": "OPEN",
        "reason": "",
        "last_executed_qty": "0",
        "last_executed_price": "0",
        "last_executed_amount": "0",
        "fee": "0",
        "fee_coin": "USDC",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  List current prediction market positions🔒 Authenticated

GET`/crossex/prediction/positions`

GET `/crossex/prediction/positions`

_List current prediction market positions_

Returns only positions with a positive share balance, newest first by creation time. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbol | query | string | Optional | Market symbol, such as POLYMARKET_123456  
exchange_type | query | string | Optional | Exchange, such as POLYMARKET  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionPosition]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionPosition

Type | Constraints  
---|---  
CrossexPredictionPosition |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
position_id | integer(int64) | Optional |  | Position ID  
user_id | integer(int64) | Optional |  | User ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
asset_id | string | Optional |  | Outcome asset ID  
position_qty | string | Optional |  | Number of shares held  
position_value | string | Optional |  | Position value  
upnl | string | Optional |  | Unrealized PNL  
upnl_rate | string | Optional |  | Unrealized PnL ratio  
entry_price | string | Optional |  | Average Opening Price  
last_price | string | Optional |  | Latest price  
fee | string | Optional |  | Fee  
closed_pnl | string | Optional |  | PnL on closed shares  
closed_pnl_rate | string | Optional |  | PnL ratio on closed shares  
closed_avg_price | string | Optional |  | Average Close Price  
max_position_qty | string | Optional |  | Maximum number of shares held  
closed_qty | string | Optional |  | Number of shares closed  
closed_value | string | Optional |  | Value of closed shares  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/positions'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/positions"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "position_id": 234567890,
        "user_id": 10001,
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "asset_id": "12345678901",
        "position_qty": "10",
        "position_value": "5.2",
        "upnl": "0",
        "upnl_rate": "0",
        "entry_price": "0.52",
        "last_price": "0.52",
        "fee": "0",
        "closed_pnl": "0",
        "closed_pnl_rate": "0",
        "closed_avg_price": "0",
        "max_position_qty": "10",
        "closed_qty": "0",
        "closed_value": "0",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  List historical prediction market orders🔒 Authenticated

GET`/crossex/prediction/history_orders`

GET `/crossex/prediction/history_orders`

_List historical prediction market orders_

All supplied filters apply together. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbol | query | string | Optional | Market symbol, such as POLYMARKET_123456  
order_id | query | integer(int64) | Optional | System order ID  
text | query | string | Optional | User-defined Order ID  
attributes | query | string | Optional | Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order.  
from | query | integer(int64) | Optional | Start timestamp in milliseconds, inclusive  
to | query | integer(int64) | Optional | End timestamp in milliseconds, inclusive  
page | query | integer | Optional | Page number, starting from 1  
limit | query | integer | Optional | Records per page  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionOrder]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionOrder

Type | Constraints  
---|---  
CrossexPredictionOrder |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome (YES or NO)  
side | string | Optional |  | Order side (BUY or SELL)  
type | string | Optional |  | Order type (LIMIT or MARKET)  
attribute | string | Optional |  | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order)  
qty | string | Optional |  | Number of shares ordered  
quote_qty | string | Optional |  | Market buy amount  
price | string | Optional |  | Order price  
executed_qty | string | Optional |  | Total shares filled  
executed_avg_price | string | Optional |  | Average fill price  
executed_amount | string | Optional |  | Total value of fills  
time_in_force | string | Optional |  | Time in force  
state | string | Optional |  | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL)  
reason | string | Optional |  | Reason for the order status  
last_executed_qty | string | Optional |  | Shares in the most recent fill  
last_executed_price | string | Optional |  | Price of the most recent fill  
last_executed_amount | string | Optional |  | Value of the most recent fill  
fee | string | Optional |  | Fee  
fee_coin | string | Optional |  | Fee currency  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/history_orders'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/history_orders"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "user_id": 10001,
        "order_id": 123456789,
        "text": "prediction-001",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "attribute": "COMMON",
        "qty": "10",
        "quote_qty": "0",
        "price": "0.52",
        "executed_qty": "10",
        "executed_avg_price": "0.52",
        "executed_amount": "5.2",
        "time_in_force": "GTC",
        "state": "FILLED",
        "reason": "",
        "last_executed_qty": "10",
        "last_executed_price": "0.52",
        "last_executed_amount": "5.2",
        "fee": "0",
        "fee_coin": "USDC",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  List prediction market trades🔒 Authenticated

GET`/crossex/prediction/history_trades`

GET `/crossex/prediction/history_trades`

_List prediction market trades_

Returns the price, number of shares, fee, and realized PnL for each fill. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbol | query | string | Optional | Market symbol, such as POLYMARKET_123456  
order_id | query | integer(int64) | Optional | System order ID  
from | query | integer(int64) | Optional | Start timestamp in milliseconds, inclusive  
to | query | integer(int64) | Optional | End timestamp in milliseconds, inclusive  
page | query | integer | Optional | Page number, starting from 1  
limit | query | integer | Optional | Records per page  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionTransaction]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionTransaction

Type | Constraints  
---|---  
CrossexPredictionTransaction |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
transaction_id | integer(int64) | Optional |  | Trade ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
exchange_type | string | Optional |  | Exchange  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
side | string | Optional |  | Buy/Sell Direction  
qty | string | Optional |  | Number of shares filled  
price | string | Optional |  | Fill Price  
fee_coin | string | Optional |  | Fee currency  
fee | string | Optional |  | Fee  
fee_rate | string | Optional |  | Fee Rate  
match_role | string | Optional |  | Liquidity role (MAKER or TAKER)  
rpnl | string | Optional |  | Realized PnL  
create_time | integer(int64) | Optional |  | Trade time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/history_trades'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/history_trades"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "user_id": 10001,
        "transaction_id": 345678901,
        "order_id": 123456789,
        "text": "prediction-001",
        "exchange_type": "POLYMARKET",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "qty": "10",
        "price": "0.52",
        "fee_coin": "USDC",
        "fee": "0",
        "fee_rate": "0",
        "match_role": "MAKER",
        "rpnl": "0",
        "create_time": 1797292800000
      }
    ]
    

##  List historical prediction market positions🔒 Authenticated

GET`/crossex/prediction/history_positions`

GET `/crossex/prediction/history_positions`

_List historical prediction market positions_

Returns records of partial and full position closures. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
symbol | query | string | Optional | Market symbol, such as POLYMARKET_123456  
from | query | integer(int64) | Optional | Start timestamp in milliseconds, inclusive  
to | query | integer(int64) | Optional | End timestamp in milliseconds, inclusive  
page | query | integer | Optional | Page number, starting from 1  
limit | query | integer | Optional | Records per page  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexPredictionPositionHistory]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexPredictionPositionHistory

Type | Constraints  
---|---  
CrossexPredictionPositionHistory |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
position_id | integer(int64) | Optional |  | Position ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
closed_type | string | Optional |  | Closure type (PARTIAL_CLOSED for a partial close or COMPLETE_CLOSED for a full close)  
closed_pnl | string | Optional |  | PnL on closed shares  
closed_pnl_rate | string | Optional |  | PnL ratio on closed shares  
open_avg_price | string | Optional |  | Average Opening Price  
closed_avg_price | string | Optional |  | Average Close Price  
max_position_qty | string | Optional |  | Maximum number of shares held  
closed_qty | string | Optional |  | Number of shares closed in this transaction  
fee | string | Optional |  | Fee  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
closed_value | string | Optional |  | Value of shares closed in this transaction  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/prediction/history_positions'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/prediction/history_positions"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "user_id": 10001,
        "position_id": 234567890,
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "closed_type": "COMPLETE_CLOSED",
        "closed_pnl": "0",
        "closed_pnl_rate": "0",
        "open_avg_price": "0.52",
        "closed_avg_price": "0.52",
        "max_position_qty": "10",
        "closed_qty": "10",
        "fee": "0",
        "create_time": 1797292800000,
        "update_time": 1797292801000,
        "closed_value": "5.2"
      }
    ]
    

##  List prediction market account entries🔒 Authenticated

GET`/crossex/fund_account_book`

GET `/crossex/fund_account_book`

_List prediction market account entries_

Returns the balance change and resulting balance for each entry. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
coin | query | string | Optional | Currency, such as USDC  
statement_type | query | string | Optional | Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries.  
from | query | integer(int64) | Optional | Start timestamp in milliseconds, inclusive  
to | query | integer(int64) | Optional | End timestamp in milliseconds, inclusive  
page | query | integer | Optional | Page number, starting from 1  
limit | query | integer | Optional | Records per page  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | [CrossexFundAccountBook]  
  
### Response Schema

Status Code **200**

Type | Constraints  
---|---  
array |   
  
**items**

CrossexFundAccountBook

Type | Constraints  
---|---  
CrossexFundAccountBook |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
id | string | Optional |  | Account entry ID  
business_id | string | Optional |  | Related business ID  
coin | string | Optional |  | Currency  
symbol | string | Optional |  | Market symbol  
statement_type | string | Optional |  | Transaction type  
exchange_type | string | Optional |  | Exchange  
balance | string | Optional |  | Balance after change  
change | string | Optional |  | Balance change  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/fund_account_book'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/crossex/fund_account_book"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    [
      {
        "user_id": 10001,
        "id": "456789012",
        "business_id": "345678901",
        "coin": "USDC",
        "symbol": "POLYMARKET_123456",
        "statement_type": "TRANSACTION",
        "exchange_type": "POLYMARKET",
        "balance": "94.8",
        "change": "-5.2",
        "create_time": 1797292800000
      }
    ]
    

#  Schemas

##  CrossexFundAccountBook

CrossexFundAccountBook

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
id | string | Optional |  | Account entry ID  
business_id | string | Optional |  | Related business ID  
coin | string | Optional |  | Currency  
symbol | string | Optional |  | Market symbol  
statement_type | string | Optional |  | Transaction type  
exchange_type | string | Optional |  | Exchange  
balance | string | Optional |  | Balance after change  
change | string | Optional |  | Balance change  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
      
    
    {
      "user_id": 0,
      "id": "string",
      "business_id": "string",
      "coin": "string",
      "symbol": "string",
      "statement_type": "string",
      "exchange_type": "string",
      "balance": "string",
      "change": "string",
      "create_time": 0
    }
    
    

##  CrossexFundAccount

CrossexFundAccount

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
assets | array | Optional |  |   
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
  
**assets**

Type | Constraints  
---|---  
array |   
  
**assets / items**

CrossexFundAsset

Type | Constraints  
---|---  
CrossexFundAsset |   
      
    
    {
      "user_id": 0,
      "assets": [
        {
          "user_id": 0,
          "coin": "string",
          "available_balance": "string",
          "balance": "string"
        }
      ],
      "create_time": 0,
      "update_time": 0
    }
    
    

##  CrossexPredictionOrderRequest

CrossexPredictionOrderRequest

Type | Constraints  
---|---  
object | required: ["symbol","outcome","side","time_in_force"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
symbol | string | Required |  | Market symbol returned by the prediction market trading rules endpoint.  
outcome | string | Required | enum: ["YES","NO"] | Outcome. YES and NO correspond to yes_outcome and no_outcome in the trading rules, respectively.  
side | string | Required | enum: ["BUY","SELL"] | Order side. BUY to buy or SELL to sell.  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | Order type. LIMIT for a limit order or MARKET for a market order.  
time_in_force | string | Required | enum: ["GTC","POC","IOC","FOK"] | Limit orders support GTC (good till canceled) and POC (post only). Market orders support IOC (immediate or cancel) and FOK (fill or kill).  
qty | string | Optional |  | Number of shares. Required for limit orders and market sells. Must be greater than 0, at most 1,000,000, and comply with min_size and lot_size. Ignored for market buys.  
quote_qty | string | Optional |  | USDC amount required for market buys. Must not exceed 1,000,000 and must remain positive after truncation to one decimal place.  
price | string | Optional |  | Limit price per share. Required for limit orders. Must be greater than 0, less than 1, and a multiple of tick_size. Ignored for market orders.  
text | string | Optional | maxLength: 64  
pattern: "^[a-zA-Z0-9_-]*$" | Client order ID. Use only ASCII letters, digits, underscores, and hyphens. Leave blank to use the system order ID.  
      
    
    {
      "symbol": "string",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "time_in_force": "GTC",
      "qty": "string",
      "quote_qty": "string",
      "price": "string",
      "text": "string"
    }
    
    

##  CrossexPredictionPosition

CrossexPredictionPosition

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
position_id | integer(int64) | Optional |  | Position ID  
user_id | integer(int64) | Optional |  | User ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
asset_id | string | Optional |  | Outcome asset ID  
position_qty | string | Optional |  | Number of shares held  
position_value | string | Optional |  | Position value  
upnl | string | Optional |  | Unrealized PNL  
upnl_rate | string | Optional |  | Unrealized PnL ratio  
entry_price | string | Optional |  | Average Opening Price  
last_price | string | Optional |  | Latest price  
fee | string | Optional |  | Fee  
closed_pnl | string | Optional |  | PnL on closed shares  
closed_pnl_rate | string | Optional |  | PnL ratio on closed shares  
closed_avg_price | string | Optional |  | Average Close Price  
max_position_qty | string | Optional |  | Maximum number of shares held  
closed_qty | string | Optional |  | Number of shares closed  
closed_value | string | Optional |  | Value of closed shares  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
      
    
    {
      "position_id": 0,
      "user_id": 0,
      "symbol": "string",
      "outcome": "string",
      "asset_id": "string",
      "position_qty": "string",
      "position_value": "string",
      "upnl": "string",
      "upnl_rate": "string",
      "entry_price": "string",
      "last_price": "string",
      "fee": "string",
      "closed_pnl": "string",
      "closed_pnl_rate": "string",
      "closed_avg_price": "string",
      "max_position_qty": "string",
      "closed_qty": "string",
      "closed_value": "string",
      "create_time": 0,
      "update_time": 0
    }
    
    

##  CrossexPredictionPositionHistory

CrossexPredictionPositionHistory

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
position_id | integer(int64) | Optional |  | Position ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
closed_type | string | Optional |  | Closure type (PARTIAL_CLOSED for a partial close or COMPLETE_CLOSED for a full close)  
closed_pnl | string | Optional |  | PnL on closed shares  
closed_pnl_rate | string | Optional |  | PnL ratio on closed shares  
open_avg_price | string | Optional |  | Average Opening Price  
closed_avg_price | string | Optional |  | Average Close Price  
max_position_qty | string | Optional |  | Maximum number of shares held  
closed_qty | string | Optional |  | Number of shares closed in this transaction  
fee | string | Optional |  | Fee  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
closed_value | string | Optional |  | Value of shares closed in this transaction  
      
    
    {
      "user_id": 0,
      "position_id": 0,
      "symbol": "string",
      "outcome": "string",
      "closed_type": "string",
      "closed_pnl": "string",
      "closed_pnl_rate": "string",
      "open_avg_price": "string",
      "closed_avg_price": "string",
      "max_position_qty": "string",
      "closed_qty": "string",
      "fee": "string",
      "create_time": 0,
      "update_time": 0,
      "closed_value": "string"
    }
    
    

##  CrossexPredictionOrder

CrossexPredictionOrder

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome (YES or NO)  
side | string | Optional |  | Order side (BUY or SELL)  
type | string | Optional |  | Order type (LIMIT or MARKET)  
attribute | string | Optional |  | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order)  
qty | string | Optional |  | Number of shares ordered  
quote_qty | string | Optional |  | Market buy amount  
price | string | Optional |  | Order price  
executed_qty | string | Optional |  | Total shares filled  
executed_avg_price | string | Optional |  | Average fill price  
executed_amount | string | Optional |  | Total value of fills  
time_in_force | string | Optional |  | Time in force  
state | string | Optional |  | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL)  
reason | string | Optional |  | Reason for the order status  
last_executed_qty | string | Optional |  | Shares in the most recent fill  
last_executed_price | string | Optional |  | Price of the most recent fill  
last_executed_amount | string | Optional |  | Value of the most recent fill  
fee | string | Optional |  | Fee  
fee_coin | string | Optional |  | Fee currency  
create_time | integer(int64) | Optional |  | Creation time in milliseconds  
update_time | integer(int64) | Optional |  | Last update time in milliseconds  
      
    
    {
      "user_id": 0,
      "order_id": 0,
      "text": "string",
      "symbol": "string",
      "outcome": "string",
      "side": "string",
      "type": "string",
      "attribute": "string",
      "qty": "string",
      "quote_qty": "string",
      "price": "string",
      "executed_qty": "string",
      "executed_avg_price": "string",
      "executed_amount": "string",
      "time_in_force": "string",
      "state": "string",
      "reason": "string",
      "last_executed_qty": "string",
      "last_executed_price": "string",
      "last_executed_amount": "string",
      "fee": "string",
      "fee_coin": "string",
      "create_time": 0,
      "update_time": 0
    }
    
    

##  CrossexFundAsset

CrossexFundAsset

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
coin | string | Optional |  | Currency  
available_balance | string | Optional |  | Available Balance  
balance | string | Optional |  | Total balance  
      
    
    {
      "user_id": 0,
      "coin": "string",
      "available_balance": "string",
      "balance": "string"
    }
    
    

##  CrossexPredictionSymbolInfo

CrossexPredictionSymbolInfo

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
symbol | string | Optional |  | Market symbol  
exchange_type | string | Optional |  | Exchange  
market_id | string | Optional |  | Market ID  
title | string | Optional |  | Event title  
question | string | Optional |  | Market question  
slug | string | Optional |  | Market slug  
yes_outcome | string | Optional |  | Outcome name for YES  
no_outcome | string | Optional |  | Outcome name for NO  
yes_asset_id | string | Optional |  | Asset ID for YES  
no_asset_id | string | Optional |  | Asset ID for NO  
state | string | Optional |  | Market Status  
min_size | string | Optional |  | Minimum order size in shares  
min_notional | string | Optional |  | Minimum order value in USDC  
lot_size | string | Optional |  | Quantity Step  
tick_size | string | Optional |  | Price Step  
taker_rate | string | Optional |  | Taker fee  
maker_rate | string | Optional |  | Maker rebate rate  
fee_type | string | Optional |  | Fee type  
start_time | integer(int64) | Optional |  | Market start time in milliseconds  
end_time | integer(int64) | Optional |  | Market end time in milliseconds  
      
    
    {
      "symbol": "string",
      "exchange_type": "string",
      "market_id": "string",
      "title": "string",
      "question": "string",
      "slug": "string",
      "yes_outcome": "string",
      "no_outcome": "string",
      "yes_asset_id": "string",
      "no_asset_id": "string",
      "state": "string",
      "min_size": "string",
      "min_notional": "string",
      "lot_size": "string",
      "tick_size": "string",
      "taker_rate": "string",
      "maker_rate": "string",
      "fee_type": "string",
      "start_time": 0,
      "end_time": 0
    }
    
    

##  CrossexOrderActionResponse

CrossexOrderActionResponse

Type | Constraints  
---|---  
object | required: ["order_id","text"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
text | string | Required |  | User-defined Order ID  
      
    
    {
      "order_id": "string",
      "text": "string"
    }
    
    

##  CrossexPredictionTransaction

CrossexPredictionTransaction

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | User ID  
transaction_id | integer(int64) | Optional |  | Trade ID  
order_id | integer(int64) | Optional |  | Order ID  
text | string | Optional |  | User-defined Order ID  
exchange_type | string | Optional |  | Exchange  
symbol | string | Optional |  | Market symbol  
outcome | string | Optional |  | Outcome  
side | string | Optional |  | Buy/Sell Direction  
qty | string | Optional |  | Number of shares filled  
price | string | Optional |  | Fill Price  
fee_coin | string | Optional |  | Fee currency  
fee | string | Optional |  | Fee  
fee_rate | string | Optional |  | Fee Rate  
match_role | string | Optional |  | Liquidity role (MAKER or TAKER)  
rpnl | string | Optional |  | Realized PnL  
create_time | integer(int64) | Optional |  | Trade time in milliseconds  
      
    
    {
      "user_id": 0,
      "transaction_id": 0,
      "order_id": 0,
      "text": "string",
      "exchange_type": "string",
      "symbol": "string",
      "outcome": "string",
      "side": "string",
      "qty": "string",
      "price": "string",
      "fee_coin": "string",
      "fee": "string",
      "fee_rate": "string",
      "match_role": "string",
      "rpnl": "string",
      "create_time": 0
    }