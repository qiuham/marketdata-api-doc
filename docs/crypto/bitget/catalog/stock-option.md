---
exchange: bitget
source_url: https://www.bitget.com/docs/catalog/stock-option
api_type: REST
updated_at: 2026-12-30 19:07:39.826085
---

# Stock Options

Query stock option chains and quotes, manage orders and exercise instructions, and transfer assets in your unified account.

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/option/market/expiry-date` — Get Option Expiration Dates
- `GET /api/v3/option/market/chain-info` — Get Option Chain
- `GET /api/v3/option/market/instruments` — Get Option Contract Details
- `GET /api/v3/option/market/tickers` — Get Option Tickers
- `POST /api/v3/trade/place-order` — Place Option Order
- `POST /api/v3/trade/cancel-order` — Cancel Option Order
- `POST /api/v3/option/trade/do-not-exercise` — Set Do Not Exercise
- `GET /api/v3/trade/unfilled-orders` — Get Open Option Orders
- `GET /api/v3/trade/history-orders` — Get Option Order History
- `GET /api/v3/trade/fills` — Get Option Fills
- `GET /api/v3/option/account/assets` — Get Option Account Assets
- `GET /api/v3/position/current-position` — Get Current Option Positions
- `GET /api/v3/option/account/financial-records` — Get Option Account Bills
- `POST /api/v3/option/account/transfer` — Transfer Option Account Assets
- `GET /api/v3/option/account/transferable` — Get Transferable Option Assets

## Get Option Expiration Dates

`GET /api/v3/option/market/expiry-date`

Rate limit: 1/sec/IP<br/>Permission: Public. No authentication required.<br/><br/>Look up expiration dates for an underlying stock. Pass an `expirationDate` from the list to `chain-info`.

Operation ID: `stockOptionGetOptionExpirationDates`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| ticker | query | string | 是 | Underlying stock ticker. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  | Available expiration dates. |
| data.list[].expirationDate | string |  | Expiration date as a Unix timestamp in milliseconds. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "expirationDate": "1800046800000"
      }
    ]
  }
}
```

## Get Option Chain

`GET /api/v3/option/market/chain-info`

Rate limit: 1/sec/IP<br/>Permission: Public. No authentication required.<br/><br/>Get the call and put symbols for each strike on the specified expiration date. Use the symbols to query quotes or place an order.

Operation ID: `stockOptionGetOptionChain`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| ticker | query | string | 是 | Underlying stock ticker. |
| expirationDate | query | string | 是 | Expiration date as a Unix timestamp in milliseconds. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].strikePrice | string |  | Strike price in USD. |
| data.list[].callSymbol | string |  | Call option contract symbol. |
| data.list[].putSymbol | string |  | Put option contract symbol. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "strikePrice": "250.000",
        "callSymbol": "AAPL-270115C00250000",
        "putSymbol": "AAPL-270115P00250000"
      }
    ]
  }
}
```

## Get Option Contract Details

`GET /api/v3/option/market/instruments`

Rate limit: 1/sec/IP<br/>Permission: Public. No authentication required.<br/><br/>Check the multiplier, order size limits and trading status before placing an order.<br/><br/>In `AAPL-270115C00250000`, `AAPL` is the underlying ticker (up to six characters), `270115` is the expiration date (YYMMDD), `C` means call (`P` means put), and `00250000` is the strike price in USD multiplied by 1,000 and padded to eight digits. The strike is 250 USD.

Operation ID: `stockOptionGetOptionContractDetails`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| symbol | query | string | 是 | Option contract symbol from `chain-info`. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.symbol | string |  | Option contract symbol from `chain-info`. |
| data.ticker | string |  | Underlying stock ticker. |
| data.optionType | string |  | `call` for a call option or `put` for a put option.<br>枚举: `call`, `put` |
| data.strikePrice | string |  | Strike price in USD. |
| data.expirationDate | string |  | Expiration date as a Unix timestamp in milliseconds. |
| data.multiplier | string |  | Contract multiplier. |
| data.isStandard | string |  | `yes` for standard options. Nonstandard options (`no`) can only be closed.<br>枚举: `yes`, `no` |
| data.status | string |  | `normal`: trading normally. `close_only`: only closing orders are allowed.<br>枚举: `normal`, `close_only` |
| data.buyOpenStatus | string |  | Whether buying to open is enabled.<br>枚举: `enabled`, `disabled` |
| data.sellCloseStatus | string |  | Whether selling to close is enabled.<br>枚举: `enabled`, `disabled` |
| data.minQty | string |  | Minimum contracts per order: `1`. |
| data.maxQty | string |  | Maximum contracts per order. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "symbol": "AAPL-270115C00250000",
    "ticker": "AAPL",
    "optionType": "call",
    "strikePrice": "250.000",
    "expirationDate": "1800046800000",
    "multiplier": "100",
    "isStandard": "yes",
    "status": "normal",
    "buyOpenStatus": "enabled",
    "sellCloseStatus": "enabled",
    "minQty": "1",
    "maxQty": ""
  }
}
```

## Get Option Tickers

`GET /api/v3/option/market/tickers`

Rate limit: 10/sec/IP<br/>Permission: Delayed quotes are public. Real-time quotes require V3 authentication and rToken allowlist access.<br/><br/>All contracts in a request use the same market data entitlement. Authenticated users outside the allowlist receive delayed quotes. Invalid credentials cause an authentication error, not a delayed response.<br/><br/>If a side has no quote, both its price and quantity are empty strings. If there have been no trades today, `lastPrice` is an empty string.

Operation ID: `stockOptionGetOptionTickers`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| symbol | query | string | 是 | Up to 20 comma-separated option contract symbols. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].symbol | string |  | Option contract symbol from `chain-info`. |
| data[].ticker | string |  | Underlying stock ticker. |
| data[].bidPrice | string |  | Best bid in USD. |
| data[].bidQty | string |  | Best bid size in contracts. |
| data[].askPrice | string |  | Best ask in USD. |
| data[].askQty | string |  | Best ask size in contracts. |
| data[].lastPrice | string |  | Last traded price in USD. |
| data[].volume | string |  | Trading volume today in contracts. |
| data[].prevClosePrice | string |  | Previous closing price in USD. |
| data[].ts | string |  | Snapshot time in Unix milliseconds, not the request time. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": [
    {
      "symbol": "AAPL-270115C00250000",
      "ticker": "AAPL",
      "bidPrice": "12.35",
      "bidQty": "20",
      "askPrice": "12.50",
      "askQty": "15",
      "lastPrice": "12.40",
      "volume": "3560",
      "prevClosePrice": "11.80",
      "ts": "1798557300000"
    }
  ]
}
```

## Place Option Order

`POST /api/v3/trade/place-order`

Rate limit: 10/sec/UID<br/>Permission: UTA trade (read and write)<br/><br/>Set `category=STOCK-OPTION`. Buy to open or sell to close a long position. Market orders can only close a position and are rejected if there is no bid. An accepted order is not necessarily filled. Check its status in open orders or order history.<br/><br/>For a buy, the estimated order value and fees are transferred from the UTA in USDT and frozen. Unused funds return to the UTA when the order closes. Sell proceeds return to the UTA after execution. If estimated fees exceed estimated proceeds, the difference is transferred in advance.<br/><br/>During UTA liquidation, automatic transfers stop. Buys and sells requiring extra funds fail (`45020`). Proceeds from other sells stay in the isolated options account.<br/><br/>Options ignore `posSide`, `reduceOnly`, `marginMode`, `stpMode`, `autoBorrow`, `pxAmendType` and take-profit/stop-loss parameters.

Operation ID: `stockOptionPlaceOptionOrder`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| category | string | 是 | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| symbol | string | 是 | Option contract symbol from `chain-info`. |
| qty | string | 是 | Number of contracts. Must be a positive integer. |
| side | string | 是 | `buy` to open a long position, `sell` to close it.<br>枚举: `buy`, `sell` |
| orderType | string | 是 | `limit` to open or close. `market` only to sell to close.<br>枚举: `limit`, `market` |
| price | string |  | Limit price in USD. Required for limit orders and must be a multiple of the tick size for that price band. Ignored for market orders. |
| timeInForce | string |  | Good for the day. Only `gtd` is supported and it is the default.<br>枚举: `gtd` |
| clientOid | string |  | Client order ID. |

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "qty": "2",
  "side": "buy",
  "orderType": "limit",
  "price": "12.40",
  "timeInForce": "gtd",
  "clientOid": "opt-001"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | Order ID. |
| data.clientOid | string |  | Client order ID. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "orderId": "1234567890123456789",
    "clientOid": "opt-001"
  }
}
```

## Cancel Option Order

`POST /api/v3/trade/cancel-order`

Rate limit: 10/sec/UID<br/>Permission: UTA trade (read and write)<br/><br/>Cancel a `live` or `partially_filled` order. Provide `orderId` or `clientOid`. If both are provided, `orderId` takes precedence. Success means the request was accepted. Query the order to confirm cancellation.<br/><br/>After cancellation, frozen funds are released. Only unused USDT for the unfilled portion is returned to the UTA.

Operation ID: `stockOptionCancelOptionOrder`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| category | string | 是 | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| orderId | string |  | Order ID. |
| clientOid | string |  | Client order ID. |

```json
{
  "category": "STOCK-OPTION",
  "orderId": "1234567890123456789",
  "clientOid": "opt-001"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | Order ID. |
| data.clientOid | string |  | Client order ID. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "orderId": "1234567890123456789",
    "clientOid": "opt-001"
  }
}
```

## Set Do Not Exercise

`POST /api/v3/option/trade/do-not-exercise`

Rate limit: 1/sec/UID<br/>Permission: UTA trade (read and write)<br/><br/>Submit or revoke a Do Not Exercise (DNE) instruction before market close on the expiration date. It applies to the entire long position, not individual contracts.<br/><br/>By default, in-the-money options are exercised automatically and delivery assets are frozen after the close. With DNE, the contracts expire without exercise and no delivery assets are frozen. Out-of-the-money options expire without exercise either way.

Operation ID: `stockOptionSetDoNotExercise`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| symbol | string | 是 | Contract expiring today. |
| doNotExercise | string | 是 | `yes`: do not exercise. `no`: revoke the instruction and restore the default exercise rules.<br>枚举: `yes`, `no` |
| clientOid | string |  | Client request ID. Reusing an ID under the same UID returns an error. |

```json
{
  "symbol": "AAPL-261229C00250000",
  "doNotExercise": "yes",
  "clientOid": "opt-dne-001"
}
```

### 响应 200：Successful response. No business data is returned.

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0
}
```

## Get Open Option Orders

`GET /api/v3/trade/unfilled-orders`

Rate limit: 20/sec/UID<br/>Permission: UTA (read)<br/><br/>Use `category=STOCK-OPTION` to return only open option orders. Omitting `category` also includes options. Filtering by `symbol` is not supported for options.<br/><br/>For unfilled orders, `feeDetail` is an empty string. `amount`, `posSide`, `holdMode`, `marginMode`, `stpMode`, `reduceOnly` and TP/SL fields are `null` for options.

Operation ID: `stockOptionGetOpenOptionOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| startTime | query | string |  | Start time in Unix milliseconds. |
| endTime | query | string |  | End time in Unix milliseconds. |
| limit | query | string |  | Page size. Default and maximum: `100`. |
| cursor | query | string |  | Omit on the first request. Pass the previous response’s `cursor` for the next page. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].orderId | string |  | Order ID. |
| data.list[].clientOid | string |  | Client order ID. |
| data.list[].category | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | Option contract symbol from `chain-info`. |
| data.list[].orderType | string |  | `limit` to open or close. `market` only to sell to close.<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` to open a long position, `sell` to close it.<br>枚举: `buy`, `sell` |
| data.list[].price | string |  | Order price in USD. Empty for market orders. |
| data.list[].qty | string |  | Number of contracts. Must be a positive integer. |
| data.list[].cumExecQty | string |  | Filled contracts. |
| data.list[].cumExecValue | string |  | Total in USD. Each fill contributes price × multiplier × contracts. |
| data.list[].avgPrice | string |  | Average fill price in USD. |
| data.list[].timeInForce | string |  | Good for the day. Only `gtd` is supported and it is the default.<br>枚举: `gtd` |
| data.list[].orderStatus | string |  | `new` or `partially_filled`. |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | Fee currency: `USDT`. |
| data.list[].feeDetail[].fee | string |  | Total platform and third-party fees in USDT. |
| data.list[].stockSymbol | string |  | Underlying stock ticker. |
| data.list[].optionSymbol | string |  | Option underlying, not the full contract symbol. |
| data.list[].optionType | string |  | `call` for a call option or `put` for a put option.<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | Strike price in USD. |
| data.list[].expirationDate | string |  | Expiration date as a Unix timestamp in milliseconds. |
| data.list[].multiplier | string |  | Contract multiplier at order placement. Later changes do not affect this order. |
| data.list[].spotSymbol | string |  | Spot pair for the underlying stock. |
| data.list[].usdToUsdtRate | string |  | USD to USDT settlement rate at order placement. Multiply the USD amount by this rate to get USDT. |
| data.list[].createdTime | string |  | Creation time in Unix milliseconds. |
| data.list[].updatedTime | string |  | Last update time in Unix milliseconds. |
| data.cursor | string |  | Pass this cursor to retrieve the next page. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "price": "12.40",
        "qty": "2",
        "cumExecQty": "1",
        "cumExecValue": "1240",
        "avgPrice": "12.40",
        "timeInForce": "gtd",
        "orderStatus": "partially_filled",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "stockSymbol": "AAPL",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "multiplier": "100",
        "spotSymbol": "rAAPLUSDT",
        "usdToUsdtRate": "1.0000",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## Get Option Order History

`GET /api/v3/trade/history-orders`

Rate limit: 20/sec/UID<br/>Permission: UTA (read)<br/><br/>Get filled or cancelled orders, including day orders cancelled at the close. Query the last 90 days, up to 30 days per request.<br/><br/>For unfilled orders, `feeDetail` is an empty string. `amount`, `posSide`, `holdMode`, `marginMode`, `stpMode`, `reduceOnly` and TP/SL fields are `null` for options.

Operation ID: `stockOptionGetOptionOrderHistory`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string | 是 | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| symbol | query | string |  | Pass a contract symbol to get orders for all options on the same underlying stock. |
| startTime | query | string |  | Start time in Unix milliseconds. |
| endTime | query | string |  | End time in Unix milliseconds. |
| limit | query | string |  | Page size. Default and maximum: `100`. |
| cursor | query | string |  | Omit on the first request. Pass the previous response’s `cursor` for the next page. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].orderId | string |  | Order ID. |
| data.list[].clientOid | string |  | Client order ID. |
| data.list[].category | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | Option contract symbol from `chain-info`. |
| data.list[].orderType | string |  | `limit` to open or close. `market` only to sell to close.<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` to open a long position, `sell` to close it.<br>枚举: `buy`, `sell` |
| data.list[].price | string |  | Order price in USD. Empty for market orders. |
| data.list[].qty | string |  | Number of contracts. Must be a positive integer. |
| data.list[].cumExecQty | string |  | Filled contracts. |
| data.list[].cumExecValue | string |  | Total in USD. Each fill contributes price × multiplier × contracts. |
| data.list[].avgPrice | string |  | Average fill price in USD. |
| data.list[].timeInForce | string |  | Good for the day. Only `gtd` is supported and it is the default.<br>枚举: `gtd` |
| data.list[].orderStatus | string |  | `filled` or `cancelled`. |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | Fee currency: `USDT`. |
| data.list[].feeDetail[].fee | string |  | Total platform and third-party fees in USDT. |
| data.list[].cancelReason | string |  | Cancellation reason. |
| data.list[].execType | string |  | Execution type: `normal`. |
| data.list[].stockSymbol | string |  | Underlying stock ticker. |
| data.list[].optionSymbol | string |  | Option underlying, not the full contract symbol. |
| data.list[].optionType | string |  | `call` for a call option or `put` for a put option.<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | Strike price in USD. |
| data.list[].expirationDate | string |  | Expiration date as a Unix timestamp in milliseconds. |
| data.list[].multiplier | string |  | Contract multiplier at order placement. Later changes do not affect this order. |
| data.list[].spotSymbol | string |  | Spot pair for the underlying stock. |
| data.list[].usdToUsdtRate | string |  | USD to USDT settlement rate at order placement. Multiply the USD amount by this rate to get USDT. |
| data.list[].createdTime | string |  | Creation time in Unix milliseconds. |
| data.list[].updatedTime | string |  | Last update time in Unix milliseconds. |
| data.cursor | string |  | Pass this cursor to retrieve the next page. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "price": "12.40",
        "qty": "2",
        "cumExecQty": "2",
        "cumExecValue": "2480",
        "avgPrice": "12.40",
        "timeInForce": "gtd",
        "orderStatus": "filled",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "cancelReason": "",
        "execType": "normal",
        "stockSymbol": "AAPL",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "multiplier": "100",
        "spotSymbol": "rAAPLUSDT",
        "usdToUsdtRate": "1.0000",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## Get Option Fills

`GET /api/v3/trade/fills`

Rate limit: 20/sec/UID<br/>Permission: UTA (read)<br/><br/>Set `category=STOCK-OPTION` for individual option fills. Query the last 90 days, up to 30 days per request.<br/><br/>Platform and third-party fees are calculated per contract in USD and deducted in USDT.

Operation ID: `stockOptionGetOptionFills`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| orderId | query | string |  | Order ID. |
| startTime | query | string |  | Start time in Unix milliseconds. |
| endTime | query | string |  | End time in Unix milliseconds. |
| limit | query | string |  | Page size. Default and maximum: `100`. |
| cursor | query | string |  | Omit on the first request. Pass the previous response’s `cursor` for the next page. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].execId | string |  | Fill ID. |
| data.list[].orderId | string |  | Order ID. |
| data.list[].clientOid | string |  | Client order ID. |
| data.list[].category | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | Option contract symbol from `chain-info`. |
| data.list[].orderType | string |  | `limit` to open or close. `market` only to sell to close.<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` to open a long position, `sell` to close it.<br>枚举: `buy`, `sell` |
| data.list[].tradeSide | string |  | `open` for buys, `close` for sells. |
| data.list[].execPrice | string |  | Fill price in USD. |
| data.list[].execQty | string |  | Contracts filled. |
| data.list[].execValue | string |  | Fill value in USD: price × multiplier × contracts. |
| data.list[].execPnl | string |  | Realized PnL on closing. `0` for opening fills. |
| data.list[].tradeScope | string |  | Liquidity role: `taker` or `maker`. |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | Fee currency: `USDT`. |
| data.list[].feeDetail[].fee | string |  | Total platform and third-party fees in USDT. |
| data.list[].isRPI | string |  | Always `no` for options. |
| data.list[].createdTime | string |  | Creation time in Unix milliseconds. |
| data.list[].updatedTime | string |  | Last update time in Unix milliseconds. |
| data.cursor | string |  | Pass this cursor to retrieve the next page. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "execId": "9876543210987654321",
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "tradeSide": "open",
        "execPrice": "12.40",
        "execQty": "1",
        "execValue": "1240",
        "execPnl": "0",
        "tradeScope": "taker",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "isRPI": "no",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## Get Option Account Assets

`GET /api/v3/option/account/assets`

Rate limit: 10/sec/UID<br/>Permission: UTA (read)<br/><br/>Get balances in the isolated options account. During UTA liquidation, automatic transfers pause (`autoTransferStatus=paused`) and buy orders or sell orders requiring additional funds fail with `45020`.

Operation ID: `stockOptionGetOptionAccountAssets`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.coinList | object[] |  | Assets by coin. |
| data.coinList[].coin | string |  | Asset symbol. |
| data.coinList[].qty | string |  | Total quantity: available plus frozen. |
| data.coinList[].availableQty | string |  | Available quantity. |
| data.coinList[].frozenQty | string |  | Quantity frozen for orders and exercise. |
| data.coinList[].mkvUsd | string |  | Asset value in USD. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "coinList": [
      {
        "coin": "USDT",
        "qty": "3000.00",
        "availableQty": "2000.00",
        "frozenQty": "1000.00",
        "mkvUsd": "3000.00"
      }
    ]
  }
}
```

## Get Current Option Positions

`GET /api/v3/position/current-position`

Rate limit: 20/sec/UID<br/>Permission: UTA (read)<br/><br/>Set `category=STOCK-OPTION`. Only long positions are supported. The list is empty when there are no positions. Omit `symbol` to query all option positions.<br/><br/>For options, `positionBalance`, `leverage`, `marginMode`, `holdMode`, `liquidationPrice`, `mmr`, `breakEvenPrice`, `totalFunding` and `cashDividend` are empty strings.

Operation ID: `stockOptionGetCurrentOptionPositions`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string | 是 | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| symbol | query | string |  | Option contract symbol from `chain-info`. |
| posSide | query | string |  | Only long positions are supported.<br>枚举: `long` |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].category | string |  | Use `STOCK-OPTION` for stock options.<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | Option contract symbol from `chain-info`. |
| data.list[].marginCoin | string |  | Margin coin: `USDT`. |
| data.list[].posSide | string |  | Only long positions are supported.<br>枚举: `long` |
| data.list[].total | string |  | Contracts held. |
| data.list[].available | string |  | Contracts available to close: `total` minus `frozen`. |
| data.list[].frozen | string |  | Contracts frozen for closing orders. |
| data.list[].avgPrice | string |  | Average entry price in USD. |
| data.list[].markPrice | string |  | Not applicable to options. Returns an empty string. |
| data.list[].unrealisedPnl | string |  | Unrealized PnL in USD. |
| data.list[].profitRate | string |  | Position return. |
| data.list[].curRealisedPnl | string |  | Realized PnL in USDT, based on settled closing fills. |
| data.list[].openFeeTotal | string |  | Total opening fees in USDT. |
| data.list[].closeFeeTotal | string |  | Total closing fees in USDT. |
| data.list[].positionStatus | string |  | Position status: `normal`. |
| data.list[].optionSymbol | string |  | Option underlying, not the full contract symbol. |
| data.list[].optionType | string |  | `call` for a call option or `put` for a put option.<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | Strike price in USD. |
| data.list[].expirationDate | string |  | Expiration date as a Unix timestamp in milliseconds. |
| data.list[].isExpiration | string |  | Whether the contract has expired: `yes` or `no`. |
| data.list[].midPrice | string |  | Midpoint of the best bid and ask in USD. |
| data.list[].multiplier | string |  | Contract multiplier. |
| data.list[].marketValue | string |  | Position market value in USD. |
| data.list[].dneState | string |  | `yes` if a Do Not Exercise instruction is in effect, otherwise `no`. |
| data.list[].createdTime | string |  | Creation time in Unix milliseconds. |
| data.list[].updatedTime | string |  | Last update time in Unix milliseconds. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "marginCoin": "USDT",
        "posSide": "long",
        "total": "2",
        "available": "1",
        "frozen": "1",
        "avgPrice": "12.40",
        "markPrice": "",
        "unrealisedPnl": "5",
        "profitRate": "0.00201613",
        "curRealisedPnl": "0",
        "openFeeTotal": "1.30",
        "closeFeeTotal": "0",
        "positionStatus": "normal",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "isExpiration": "no",
        "midPrice": "12.425",
        "multiplier": "100",
        "marketValue": "2485",
        "dneState": "no",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ]
  }
}
```

## Get Option Account Bills

`GET /api/v3/option/account/financial-records`

Rate limit: 10/sec/UID<br/>Permission: UTA (read)<br/><br/>Reconcile changes to the isolated options account. The default range is the last 30 days. Query the last 90 days, up to 30 days per request.

Operation ID: `stockOptionGetOptionAccountBills`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| coin | query | string |  | Omit to return all assets. |
| type | query | string |  | Bill type. |
| startTime | query | string |  | Start time in Unix milliseconds. |
| endTime | query | string |  | End time in Unix milliseconds. |
| limit | query | string |  | Page size. Default and maximum: `100`. |
| cursor | query | string |  | Omit on the first request. Pass the previous response’s `cursor` for the next page. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].symbol | string |  | Option contract symbol. |
| data.list[].billId | string |  | Bill ID. |
| data.list[].coin | string |  | Asset symbol. |
| data.list[].type | string |  | Bill type:<br/>`OPTION_INCREASE_MARGIN_TRANSFER_OUT` Increase options margin: debit UTA<br/>`OPTION_INCREASE_MARGIN_TRANSFER_IN` Increase options margin: credit options account<br/>`OPTION_REDUCE_MARGIN_TRANSFER_IN` Reduce options margin: credit UTA<br/>`OPTION_REDUCE_MARGIN_TRANSFER_OUT` Reduce options margin: debit options account<br/>`OPTION_PLACE_FROZEN` Order placement: debit UTA<br/>`OPTION_PLACE_DEPOSIT` Order placement: credit options account<br/>`OPTION_DEALT_WITHDRAWAL` Trade: debit options account<br/>`OPTION_DEALT_RETURN` Trade: return funds to UTA<br/>`OPTION_EXERCISE_PAY_FROZEN` Freeze assets for exercise<br/>`OPTION_EXERCISE_PAY_WITHDRAWAL` Pay assets on exercise<br/>`OPTION_EXERCISE_RECEIVE` Receive assets on exercise<br/>`OPTION_FIXED_OPEN_LONG` Buy to open a long position<br/>`OPTION_FIXED_CLOSE_LONG` Sell to close a long position<br/>`OPTION_ORDER_FROZEN_RETURN` Return frozen order funds<br/>`OPTION_POSITION_CORPORATE_ACTION` Adjust position for a corporate action<br/>`OPTION_EXERCISE_POSITION_DEDUCT` Deduct exercised contracts<br/>`OPTION_CANCEL_OPEN` Cancel an opening order<br/>`OPTION_CANCEL_CLOSE` Cancel a closing order<br/>`OPTION_REBASE_SPLIT_IN` Stock split credit<br/>`OPTION_REBASE_MERGE_OUT` Reverse split debit<br/>`OPTION_LAPSED_POSITION_DEDUCT` Deduct expired contracts<br/>`OPTION_EXERCISE_IN` Cash settlement credit<br/>`OPTION_EXERCISE_OUT` Cash settlement debit<br/>`OPTION_EXERCISE_FROZEN_RETURN` Release assets frozen for exercise<br/>`OPTION_POSITION_ADJUST` Position adjustment |
| data.list[].amount | string |  | Signed change in the asset balance. |
| data.list[].balance | string |  | Balance after the change. |
| data.list[].createdTime | string |  | Creation time in Unix milliseconds. |
| data.cursor | string |  | Pass this cursor to retrieve the next page. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "symbol": "AAPL-270115C00250000",
        "billId": "1234567890123456788",
        "coin": "USDT",
        "type": "OPTION_FIXED_OPEN_LONG",
        "amount": "-1240.00",
        "balance": "1760.00",
        "createdTime": "1798557300000"
      }
    ],
    "cursor": ""
  }
}
```

## Transfer Option Account Assets

`POST /api/v3/option/account/transfer`

Rate limit: 1/sec/UID<br/>Permission: UTA transfer<br/><br/>Transfer USDT or an eligible rToken between your UTA and isolated options account. USDT supports two decimal places in either direction. When transferring from the UTA, you may use the UTA borrowing limit.<br/><br/>Transfer whole rToken units into the options account. Transfers out support up to eight decimal places.

Operation ID: `stockOptionTransferOptionAccountAssets`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| coin | string | 是 | `USDT` or an allowlisted rToken. |
| amount | string | 是 | Positive amount within the asset precision limit. |
| fromAccount | string | 是 | Source: `uta` for the unified account or `option` for the isolated options account.<br>枚举: `uta`, `option` |
| toAccount | string | 是 | Destination: `uta` or `option`. Must differ from `fromAccount`.<br>枚举: `uta`, `option` |
| clientOid | string |  | Client request ID. Reusing an ID under the same UID returns an error. |

```json
{
  "coin": "USDT",
  "amount": "1000",
  "fromAccount": "uta",
  "toAccount": "option",
  "clientOid": "opt-transfer-001"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | string |  | Transfer result. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": "success"
}
```

## Get Transferable Option Assets

`GET /api/v3/option/account/transferable`

Rate limit: 10/sec/UID<br/>Permission: UTA (read)<br/><br/>Check the maximum amount you can transfer from the specified account and the supported precision for USDT or an eligible rToken.

Operation ID: `stockOptionGetTransferableOptionAssets`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| coin | query | string | 是 | Asset symbol. |
| accountType | query | string | 是 | Source: `uta` for the unified account or `option` for the isolated options account.<br>枚举: `uta`, `option` |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].coin | string |  | Asset symbol. |
| data[].accountType | string |  | Source: `uta` for the unified account or `option` for the isolated options account.<br>枚举: `uta`, `option` |
| data[].maxTransferOutAmount | string |  | Maximum transferable amount. |
| data[].maxLoanTransferOutAmount | string |  | Amount transferable by borrowing. |
| data[].transferInPrecision | string |  | Decimal places for transfers in. |
| data[].transferOutPrecision | string |  | Decimal places for transfers out. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": [
    {
      "coin": "USDT",
      "accountType": "uta",
      "maxTransferOutAmount": "8520.00",
      "maxLoanTransferOutAmount": "0.00",
      "transferInPrecision": "2",
      "transferOutPrecision": "2"
    }
  ]
}
```


---

查询股票期权链与报价，管理统一账户的期权订单、行权指令、持仓及资产划转。

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/option/market/expiry-date` — 获取期权到期日
- `GET /api/v3/option/market/chain-info` — 获取期权链信息
- `GET /api/v3/option/market/instruments` — 获取期权合约信息
- `GET /api/v3/option/market/tickers` — 获取期权合约报价
- `POST /api/v3/trade/place-order` — 期权下单
- `POST /api/v3/trade/cancel-order` — 期权撤单
- `POST /api/v3/option/trade/do-not-exercise` — 放弃行权或撤销放弃行权
- `GET /api/v3/trade/unfilled-orders` — 查询期权当前委托
- `GET /api/v3/trade/history-orders` — 查询期权历史委托
- `GET /api/v3/trade/fills` — 查询期权成交明细
- `GET /api/v3/option/account/assets` — 查询期权账户资产
- `GET /api/v3/position/current-position` — 查询期权当前持仓
- `GET /api/v3/option/account/financial-records` — 查询期权账单流水
- `POST /api/v3/option/account/transfer` — 期权账户手动划转
- `GET /api/v3/option/account/transferable` — 查询可转出数量

## 获取期权到期日

`GET /api/v3/option/market/expiry-date`

限频规则: 1次/秒/IP<br/>权限: 公开接口，无需鉴权。<br/><br/>按正股代码查询期权到期日。选择列表中的 `expirationDate`，即可查询对应的期权链。

Operation ID: `stockOptionGetOptionExpirationDates`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| ticker | query | string | 是 | 正股代码。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  | 可选到期日列表。 |
| data.list[].expirationDate | string |  | 到期日，Unix 毫秒时间戳。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "expirationDate": "1800046800000"
      }
    ]
  }
}
```

## 获取期权链信息

`GET /api/v3/option/market/chain-info`

限频规则: 1次/秒/IP<br/>权限: 公开接口，无需鉴权。<br/><br/>查询指定正股和到期日下各行权价对应的看涨、看跌期权合约代码，用于查询报价或下单。

Operation ID: `stockOptionGetOptionChain`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| ticker | query | string | 是 | 正股代码。 |
| expirationDate | query | string | 是 | 到期日，Unix 毫秒时间戳。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].strikePrice | string |  | 行权价，单位为 USD。 |
| data.list[].callSymbol | string |  | 看涨期权合约代码。 |
| data.list[].putSymbol | string |  | 看跌期权合约代码。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "strikePrice": "250.000",
        "callSymbol": "AAPL-270115C00250000",
        "putSymbol": "AAPL-270115P00250000"
      }
    ]
  }
}
```

## 获取期权合约信息

`GET /api/v3/option/market/instruments`

限频规则: 1次/秒/IP<br/>权限: 公开接口，无需鉴权。<br/><br/>下单前可查询合约乘数、委托张数限制及开平仓状态。<br/><br/>以 `AAPL-270115C00250000` 为例：`AAPL` 为正股代码（最多 6 位），`270115` 为到期日（YYMMDD），`C` 表示看涨（`P` 表示看跌），`00250000` 为行权价乘以 1,000 后左侧补零至 8 位，对应行权价为 250 USD。

Operation ID: `stockOptionGetOptionContractDetails`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| symbol | query | string | 是 | 期权合约代码，可通过 `chain-info` 获取。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data.ticker | string |  | 正股代码。 |
| data.optionType | string |  | 期权类型：`call` 看涨，`put` 看跌。<br>枚举: `call`, `put` |
| data.strikePrice | string |  | 行权价，单位为 USD。 |
| data.expirationDate | string |  | 到期日，Unix 毫秒时间戳。 |
| data.multiplier | string |  | 合约乘数。 |
| data.isStandard | string |  | 是否为标准期权：`yes` 是，`no` 否。非标期权仅可平仓。<br>枚举: `yes`, `no` |
| data.status | string |  | 合约状态：`normal` 正常交易，`close_only` 仅可平仓。<br>枚举: `normal`, `close_only` |
| data.buyOpenStatus | string |  | 买入开仓状态。<br>枚举: `enabled`, `disabled` |
| data.sellCloseStatus | string |  | 卖出平仓状态。<br>枚举: `enabled`, `disabled` |
| data.minQty | string |  | 单笔最小委托张数，固定为 `1`。 |
| data.maxQty | string |  | 单笔最大委托张数。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "symbol": "AAPL-270115C00250000",
    "ticker": "AAPL",
    "optionType": "call",
    "strikePrice": "250.000",
    "expirationDate": "1800046800000",
    "multiplier": "100",
    "isStandard": "yes",
    "status": "normal",
    "buyOpenStatus": "enabled",
    "sellCloseStatus": "enabled",
    "minQty": "1",
    "maxQty": ""
  }
}
```

## 获取期权合约报价

`GET /api/v3/option/market/tickers`

限频规则: 10次/秒/IP<br/>权限: 延时行情无需鉴权。实时行情须通过 V3 鉴权，且 API Key 所属用户在 rToken 白名单内。<br/><br/>批量查询时，所有合约使用相同的行情权限。鉴权通过但不在白名单内的用户仅能获取延时行情。鉴权失败时返回鉴权错误，不会改为返回延时行情。<br/><br/>买盘或卖盘无报价时，该侧价格和数量均为空字符串。当日无成交时，`lastPrice` 为空字符串。

Operation ID: `stockOptionGetOptionTickers`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| symbol | query | string | 是 | 期权合约代码，多个代码用英文逗号分隔，单次最多 20 个。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data[].ticker | string |  | 正股代码。 |
| data[].bidPrice | string |  | 买一价（USD）。 |
| data[].bidQty | string |  | 买一量（张）。 |
| data[].askPrice | string |  | 卖一价（USD）。 |
| data[].askQty | string |  | 卖一量（张）。 |
| data[].lastPrice | string |  | 最新成交价（USD）。 |
| data[].volume | string |  | 当日成交量（张）。 |
| data[].prevClosePrice | string |  | 昨日收盘价（USD）。 |
| data[].ts | string |  | 行情快照的实际时间，Unix 毫秒时间戳，不是请求时间。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": [
    {
      "symbol": "AAPL-270115C00250000",
      "ticker": "AAPL",
      "bidPrice": "12.35",
      "bidQty": "20",
      "askPrice": "12.50",
      "askQty": "15",
      "lastPrice": "12.40",
      "volume": "3560",
      "prevClosePrice": "11.80",
      "ts": "1798557300000"
    }
  ]
}
```

## 期权下单

`POST /api/v3/trade/place-order`

限频规则: 10次/秒/UID<br/>权限: 统一账户交易读写权限<br/><br/>传入 `category=STOCK-OPTION`。仅支持买入开仓和卖出平仓。市价单只能卖出平仓，无买盘报价时拒单。请求成功仅表示订单已受理，最终状态请查询当前委托或历史委托。<br/><br/>买入时，系统从统一账户自动划入并冻结订单预估金额和预估费用所需的 USDT。订单结束后，未使用的资金划回统一账户。卖出成交所得自动划回统一账户；若预估费用超过预估成交金额，系统先划入差额。<br/><br/>统一账户强平期间暂停自动划转。买单及需补划费用的卖单下单失败（`45020`），其他卖单的成交所得留在期权逐仓账户。<br/><br/>期权忽略 `posSide`、`reduceOnly`、`marginMode`、`stpMode`、`autoBorrow`、`pxAmendType` 及止盈止损参数。

Operation ID: `stockOptionPlaceOptionOrder`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| category | string | 是 | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| symbol | string | 是 | 期权合约代码，可通过 `chain-info` 获取。 |
| qty | string | 是 | 委托张数，必须为正整数，最小为 1。 |
| side | string | 是 | `buy` 买入开仓，`sell` 卖出平仓。<br>枚举: `buy`, `sell` |
| orderType | string | 是 | `limit` 限价单，可开仓或平仓；`market` 市价单，仅限卖出平仓。<br>枚举: `limit`, `market` |
| price | string |  | 委托价（USD）。限价单必填，须为对应价格区间最小价格步长的整数倍；市价单忽略。 |
| timeInForce | string |  | 当日有效。仅支持 `gtd`，不传默认为 `gtd`。<br>枚举: `gtd` |
| clientOid | string |  | 自定义订单 ID。 |

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "qty": "2",
  "side": "buy",
  "orderType": "limit",
  "price": "12.40",
  "timeInForce": "gtd",
  "clientOid": "opt-001"
}
```

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | 订单 ID。 |
| data.clientOid | string |  | 自定义订单 ID。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "orderId": "1234567890123456789",
    "clientOid": "opt-001"
  }
}
```

## 期权撤单

`POST /api/v3/trade/cancel-order`

限频规则: 10次/秒/UID<br/>权限: 统一账户交易读写权限<br/><br/>可撤销状态为 `live` 或 `partially_filled` 的订单。`orderId` 和 `clientOid` 至少传一个，同时传入时以 `orderId` 为准。请求成功仅表示已受理，请查询委托确认最终状态。<br/><br/>撤单后解冻资金，仅将未成交部分对应的未使用 USDT 划回统一账户。

Operation ID: `stockOptionCancelOptionOrder`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| category | string | 是 | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| orderId | string |  | 订单 ID。 |
| clientOid | string |  | 自定义订单 ID。 |

```json
{
  "category": "STOCK-OPTION",
  "orderId": "1234567890123456789",
  "clientOid": "opt-001"
}
```

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | 订单 ID。 |
| data.clientOid | string |  | 自定义订单 ID。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "orderId": "1234567890123456789",
    "clientOid": "opt-001"
  }
}
```

## 放弃行权或撤销放弃行权

`POST /api/v3/option/trade/do-not-exercise`

限频规则: 1次/秒/UID<br/>权限: 统一账户交易读写权限<br/><br/>仅可在合约到期日当天收盘前提交或撤销放弃行权（DNE）申请。申请适用于该合约的全部多头持仓，不支持部分放弃。<br/><br/>默认情况下，收盘时的实值期权会自动行权，收盘后冻结交割资产。放弃行权后，合约到期作废，不冻结交割资产。虚值期权也可提交申请，但无论是否申请均不会自动行权。

Operation ID: `stockOptionSetDoNotExercise`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| symbol | string | 是 | 当日到期的期权合约代码。 |
| doNotExercise | string | 是 | `yes` 放弃行权；`no` 撤销放弃行权，恢复默认行权规则。<br>枚举: `yes`, `no` |
| clientOid | string |  | 自定义请求 ID。同一 UID 重复使用相同 ID 会报错。 |

```json
{
  "symbol": "AAPL-261229C00250000",
  "doNotExercise": "yes",
  "clientOid": "opt-dne-001"
}
```

### 响应 200：请求成功，无业务返回参数。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0
}
```

## 查询期权当前委托

`GET /api/v3/trade/unfilled-orders`

限频规则: 20次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>传 `category=STOCK-OPTION` 仅查询期权未成交和部分成交订单。不传 `category` 时结果也包含期权订单。期权不支持按 `symbol` 筛选。<br/><br/>未成交时 `feeDetail` 为空字符串。期权订单的 `amount`、`posSide`、`holdMode`、`marginMode`、`stpMode`、`reduceOnly` 及止盈止损相关字段返回 `null`。

Operation ID: `stockOptionGetOpenOptionOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳。 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认及最大值均为 `100`。 |
| cursor | query | string |  | 首次查询不传，翻页时传入上次响应的 `cursor`。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].orderId | string |  | 订单 ID。 |
| data.list[].clientOid | string |  | 自定义订单 ID。 |
| data.list[].category | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data.list[].orderType | string |  | `limit` 限价单，可开仓或平仓；`market` 市价单，仅限卖出平仓。<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` 买入开仓，`sell` 卖出平仓。<br>枚举: `buy`, `sell` |
| data.list[].price | string |  | 委托价格（USD），市价单为空字符串。 |
| data.list[].qty | string |  | 委托张数，必须为正整数，最小为 1。 |
| data.list[].cumExecQty | string |  | 累计成交张数。 |
| data.list[].cumExecValue | string |  | 累计成交额（USD），按每笔成交价 × 乘数 × 成交张数累加。 |
| data.list[].avgPrice | string |  | 成交均价（USD）。 |
| data.list[].timeInForce | string |  | 当日有效。仅支持 `gtd`，不传默认为 `gtd`。<br>枚举: `gtd` |
| data.list[].orderStatus | string |  | `new` 未成交，`partially_filled` 部分成交。 |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | 费用币种，固定为 `USDT`。 |
| data.list[].feeDetail[].fee | string |  | 平台手续费和代收费合计（USDT）。 |
| data.list[].stockSymbol | string |  | 正股代码。 |
| data.list[].optionSymbol | string |  | 期权标的代码，不是完整的期权合约代码。 |
| data.list[].optionType | string |  | 期权类型：`call` 看涨，`put` 看跌。<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | 行权价，单位为 USD。 |
| data.list[].expirationDate | string |  | 到期日，Unix 毫秒时间戳。 |
| data.list[].multiplier | string |  | 下单时的合约乘数，后续调整不影响该订单。 |
| data.list[].spotSymbol | string |  | 正股对应的现货交易对。 |
| data.list[].usdToUsdtRate | string |  | 下单时的 USD 兑 USDT 结算汇率。USD 金额乘以该汇率即为 USDT 金额。 |
| data.list[].createdTime | string |  | 创建时间，Unix 毫秒时间戳。 |
| data.list[].updatedTime | string |  | 更新时间，Unix 毫秒时间戳。 |
| data.cursor | string |  | 查询下一页时传入此游标。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "price": "12.40",
        "qty": "2",
        "cumExecQty": "1",
        "cumExecValue": "1240",
        "avgPrice": "12.40",
        "timeInForce": "gtd",
        "orderStatus": "partially_filled",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "stockSymbol": "AAPL",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "multiplier": "100",
        "spotSymbol": "rAAPLUSDT",
        "usdToUsdtRate": "1.0000",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## 查询期权历史委托

`GET /api/v3/trade/history-orders`

限频规则: 20次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>查询已成交或已撤销的订单。当日有效订单到期未成交时，状态为 `cancelled`。支持查询近 90 天的数据，单次跨度不超过 30 天。<br/><br/>未成交时 `feeDetail` 为空字符串。期权订单的 `amount`、`posSide`、`holdMode`、`marginMode`、`stpMode`、`reduceOnly` 及止盈止损相关字段返回 `null`。

Operation ID: `stockOptionGetOptionOrderHistory`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string | 是 | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| symbol | query | string |  | 传入期权合约代码，返回同一正股下所有期权合约的订单。 |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳。 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认及最大值均为 `100`。 |
| cursor | query | string |  | 首次查询不传，翻页时传入上次响应的 `cursor`。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].orderId | string |  | 订单 ID。 |
| data.list[].clientOid | string |  | 自定义订单 ID。 |
| data.list[].category | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data.list[].orderType | string |  | `limit` 限价单，可开仓或平仓；`market` 市价单，仅限卖出平仓。<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` 买入开仓，`sell` 卖出平仓。<br>枚举: `buy`, `sell` |
| data.list[].price | string |  | 委托价格（USD），市价单为空字符串。 |
| data.list[].qty | string |  | 委托张数，必须为正整数，最小为 1。 |
| data.list[].cumExecQty | string |  | 累计成交张数。 |
| data.list[].cumExecValue | string |  | 累计成交额（USD），按每笔成交价 × 乘数 × 成交张数累加。 |
| data.list[].avgPrice | string |  | 成交均价（USD）。 |
| data.list[].timeInForce | string |  | 当日有效。仅支持 `gtd`，不传默认为 `gtd`。<br>枚举: `gtd` |
| data.list[].orderStatus | string |  | `filled` 已成交，`cancelled` 已撤销。 |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | 费用币种，固定为 `USDT`。 |
| data.list[].feeDetail[].fee | string |  | 平台手续费和代收费合计（USDT）。 |
| data.list[].cancelReason | string |  | 撤单原因。 |
| data.list[].execType | string |  | 执行类型，固定为 `normal`。 |
| data.list[].stockSymbol | string |  | 正股代码。 |
| data.list[].optionSymbol | string |  | 期权标的代码，不是完整的期权合约代码。 |
| data.list[].optionType | string |  | 期权类型：`call` 看涨，`put` 看跌。<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | 行权价，单位为 USD。 |
| data.list[].expirationDate | string |  | 到期日，Unix 毫秒时间戳。 |
| data.list[].multiplier | string |  | 下单时的合约乘数，后续调整不影响该订单。 |
| data.list[].spotSymbol | string |  | 正股对应的现货交易对。 |
| data.list[].usdToUsdtRate | string |  | 下单时的 USD 兑 USDT 结算汇率。USD 金额乘以该汇率即为 USDT 金额。 |
| data.list[].createdTime | string |  | 创建时间，Unix 毫秒时间戳。 |
| data.list[].updatedTime | string |  | 更新时间，Unix 毫秒时间戳。 |
| data.cursor | string |  | 查询下一页时传入此游标。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "price": "12.40",
        "qty": "2",
        "cumExecQty": "2",
        "cumExecValue": "2480",
        "avgPrice": "12.40",
        "timeInForce": "gtd",
        "orderStatus": "filled",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "cancelReason": "",
        "execType": "normal",
        "stockSymbol": "AAPL",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "multiplier": "100",
        "spotSymbol": "rAAPLUSDT",
        "usdToUsdtRate": "1.0000",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## 查询期权成交明细

`GET /api/v3/trade/fills`

限频规则: 20次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>传 `category=STOCK-OPTION` 逐笔查询期权成交记录。支持查询近 90 天的数据，单次跨度不超过 30 天。<br/><br/>平台手续费及代收费按实际成交张数以 USD 计费，折算为 USDT 扣除。

Operation ID: `stockOptionGetOptionFills`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| orderId | query | string |  | 订单 ID。 |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳。 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认及最大值均为 `100`。 |
| cursor | query | string |  | 首次查询不传，翻页时传入上次响应的 `cursor`。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].execId | string |  | 成交 ID。 |
| data.list[].orderId | string |  | 订单 ID。 |
| data.list[].clientOid | string |  | 自定义订单 ID。 |
| data.list[].category | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data.list[].orderType | string |  | `limit` 限价单，可开仓或平仓；`market` 市价单，仅限卖出平仓。<br>枚举: `limit`, `market` |
| data.list[].side | string |  | `buy` 买入开仓，`sell` 卖出平仓。<br>枚举: `buy`, `sell` |
| data.list[].tradeSide | string |  | `open` 买入开仓，`close` 卖出平仓。 |
| data.list[].execPrice | string |  | 成交价（USD）。 |
| data.list[].execQty | string |  | 成交张数。 |
| data.list[].execValue | string |  | 成交额（USD）= 成交价 × 乘数 × 成交张数。 |
| data.list[].execPnl | string |  | 平仓盈亏，开仓成交为 `0`。 |
| data.list[].tradeScope | string |  | 流动性角色：`taker` 或 `maker`。 |
| data.list[].feeDetail | object[] |  |  |
| data.list[].feeDetail[].feeCoin | string |  | 费用币种，固定为 `USDT`。 |
| data.list[].feeDetail[].fee | string |  | 平台手续费和代收费合计（USDT）。 |
| data.list[].isRPI | string |  | 期权固定为 `no`。 |
| data.list[].createdTime | string |  | 创建时间，Unix 毫秒时间戳。 |
| data.list[].updatedTime | string |  | 更新时间，Unix 毫秒时间戳。 |
| data.cursor | string |  | 查询下一页时传入此游标。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "execId": "9876543210987654321",
        "orderId": "1234567890123456789",
        "clientOid": "opt-001",
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "orderType": "limit",
        "side": "buy",
        "tradeSide": "open",
        "execPrice": "12.40",
        "execQty": "1",
        "execValue": "1240",
        "execPnl": "0",
        "tradeScope": "taker",
        "feeDetail": [
          {
            "feeCoin": "USDT",
            "fee": "0.65"
          }
        ],
        "isRPI": "no",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ],
    "cursor": ""
  }
}
```

## 查询期权账户资产

`GET /api/v3/option/account/assets`

限频规则: 10次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>查询期权逐仓账户各币种资产。统一账户强平期间，自动划转暂停（`autoTransferStatus=paused`），买单及需补划费用的卖单下单失败，返回 `45020`。

Operation ID: `stockOptionGetOptionAccountAssets`

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.coinList | object[] |  | 币种列表。 |
| data.coinList[].coin | string |  | 币种名称。 |
| data.coinList[].qty | string |  | 持有数量 = 可用数量 + 冻结数量。 |
| data.coinList[].availableQty | string |  | 可用数量。 |
| data.coinList[].frozenQty | string |  | 挂单冻结数量与行权冻结数量之和。 |
| data.coinList[].mkvUsd | string |  | 币种价值（USD）。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "coinList": [
      {
        "coin": "USDT",
        "qty": "3000.00",
        "availableQty": "2000.00",
        "frozenQty": "1000.00",
        "mkvUsd": "3000.00"
      }
    ]
  }
}
```

## 查询期权当前持仓

`GET /api/v3/position/current-position`

限频规则: 20次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>传入 `category=STOCK-OPTION`。仅支持多头持仓，无持仓时列表为空。不传 `symbol` 则查询全部期权持仓。<br/><br/>期权的 `positionBalance`、`leverage`、`marginMode`、`holdMode`、`liquidationPrice`、`mmr`、`breakEvenPrice`、`totalFunding` 和 `cashDividend` 返回空字符串。

Operation ID: `stockOptionGetCurrentOptionPositions`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| category | query | string | 是 | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| symbol | query | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| posSide | query | string |  | 仅支持多头持仓，传 `long`。<br>枚举: `long` |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].category | string |  | 股票期权业务线，传 `STOCK-OPTION`。<br>枚举: `STOCK-OPTION` |
| data.list[].symbol | string |  | 期权合约代码，可通过 `chain-info` 获取。 |
| data.list[].marginCoin | string |  | 保证金币种，固定为 `USDT`。 |
| data.list[].posSide | string |  | 仅支持多头持仓，传 `long`。<br>枚举: `long` |
| data.list[].total | string |  | 持仓张数。 |
| data.list[].available | string |  | 可平张数 = `total` − `frozen`。 |
| data.list[].frozen | string |  | 平仓挂单冻结张数。 |
| data.list[].avgPrice | string |  | 持仓均价（USD）。 |
| data.list[].markPrice | string |  | 期权不适用，返回空字符串。 |
| data.list[].unrealisedPnl | string |  | 未实现盈亏（USD）。 |
| data.list[].profitRate | string |  | 持仓收益率。 |
| data.list[].curRealisedPnl | string |  | 当前已实现盈亏（USDT），按各笔平仓实际结算金额累计。 |
| data.list[].openFeeTotal | string |  | 累计开仓费用（USDT）。 |
| data.list[].closeFeeTotal | string |  | 累计平仓费用（USDT）。 |
| data.list[].positionStatus | string |  | 持仓状态，固定为 `normal`。 |
| data.list[].optionSymbol | string |  | 期权标的代码，不是完整的期权合约代码。 |
| data.list[].optionType | string |  | 期权类型：`call` 看涨，`put` 看跌。<br>枚举: `call`, `put` |
| data.list[].strikePrice | string |  | 行权价，单位为 USD。 |
| data.list[].expirationDate | string |  | 到期日，Unix 毫秒时间戳。 |
| data.list[].isExpiration | string |  | 是否已到期：`yes` 是，`no` 否。 |
| data.list[].midPrice | string |  | 盘口中间价（USD）。 |
| data.list[].multiplier | string |  | 合约乘数。 |
| data.list[].marketValue | string |  | 持仓市值（USD）。 |
| data.list[].dneState | string |  | 放弃行权申请状态：`yes` 已申请，`no` 未申请。 |
| data.list[].createdTime | string |  | 创建时间，Unix 毫秒时间戳。 |
| data.list[].updatedTime | string |  | 更新时间，Unix 毫秒时间戳。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "category": "STOCK-OPTION",
        "symbol": "AAPL-270115C00250000",
        "marginCoin": "USDT",
        "posSide": "long",
        "total": "2",
        "available": "1",
        "frozen": "1",
        "avgPrice": "12.40",
        "markPrice": "",
        "unrealisedPnl": "5",
        "profitRate": "0.00201613",
        "curRealisedPnl": "0",
        "openFeeTotal": "1.30",
        "closeFeeTotal": "0",
        "positionStatus": "normal",
        "optionSymbol": "AAPL",
        "optionType": "call",
        "strikePrice": "250.000",
        "expirationDate": "1800046800000",
        "isExpiration": "no",
        "midPrice": "12.425",
        "multiplier": "100",
        "marketValue": "2485",
        "dneState": "no",
        "createdTime": "1798557300000",
        "updatedTime": "1798557301000"
      }
    ]
  }
}
```

## 查询期权账单流水

`GET /api/v3/option/account/financial-records`

限频规则: 10次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>逐笔查询期权逐仓账户的资产变动。默认查询最近 30 天。支持查询近 90 天的数据，单次跨度不超过 30 天。

Operation ID: `stockOptionGetOptionAccountBills`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| coin | query | string |  | 币种，不传则返回所有币种的流水。 |
| type | query | string |  | 流水类型。 |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳。 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认及最大值均为 `100`。 |
| cursor | query | string |  | 首次查询不传，翻页时传入上次响应的 `cursor`。 |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  |  |
| data.list[].symbol | string |  | 期权合约代码。 |
| data.list[].billId | string |  | 流水 ID。 |
| data.list[].coin | string |  | 币种名称。 |
| data.list[].type | string |  | 流水类型：<br/>`OPTION_INCREASE_MARGIN_TRANSFER_OUT` 增加期权保证金，统一账户划出<br/>`OPTION_INCREASE_MARGIN_TRANSFER_IN` 增加期权保证金，期权账户划入<br/>`OPTION_REDUCE_MARGIN_TRANSFER_IN` 减少期权保证金，统一账户划入<br/>`OPTION_REDUCE_MARGIN_TRANSFER_OUT` 减少期权保证金，期权账户划出<br/>`OPTION_PLACE_FROZEN` 期权挂单，统一账户划出<br/>`OPTION_PLACE_DEPOSIT` 期权挂单，期权账户入金<br/>`OPTION_DEALT_WITHDRAWAL` 期权交易，期权账户出金<br/>`OPTION_DEALT_RETURN` 期权交易，资金返还统一账户<br/>`OPTION_EXERCISE_PAY_FROZEN` 期权行权资产冻结<br/>`OPTION_EXERCISE_PAY_WITHDRAWAL` 期权行权资产支出<br/>`OPTION_EXERCISE_RECEIVE` 期权行权资产收入<br/>`OPTION_FIXED_OPEN_LONG` 期权逐仓买入开仓<br/>`OPTION_FIXED_CLOSE_LONG` 期权逐仓卖出平仓<br/>`OPTION_ORDER_FROZEN_RETURN` 期权挂单冻结资产返还<br/>`OPTION_POSITION_CORPORATE_ACTION` 期权公司行动持仓调整<br/>`OPTION_EXERCISE_POSITION_DEDUCT` 期权行权持仓扣减<br/>`OPTION_CANCEL_OPEN` 期权撤销开仓<br/>`OPTION_CANCEL_CLOSE` 期权撤销平仓<br/>`OPTION_REBASE_SPLIT_IN` 期权拆股入账<br/>`OPTION_REBASE_MERGE_OUT` 期权合股出账<br/>`OPTION_LAPSED_POSITION_DEDUCT` 期权失效持仓扣减<br/>`OPTION_EXERCISE_IN` 期权现金交割入账<br/>`OPTION_EXERCISE_OUT` 期权现金交割出账<br/>`OPTION_EXERCISE_FROZEN_RETURN` 期权行权冻结资产返还<br/>`OPTION_POSITION_ADJUST` 期权持仓调整 |
| data.list[].amount | string |  | 带正负号的资产变动数量。 |
| data.list[].balance | string |  | 变动后账户余额。 |
| data.list[].createdTime | string |  | 创建时间，Unix 毫秒时间戳。 |
| data.cursor | string |  | 查询下一页时传入此游标。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": {
    "list": [
      {
        "symbol": "AAPL-270115C00250000",
        "billId": "1234567890123456788",
        "coin": "USDT",
        "type": "OPTION_FIXED_OPEN_LONG",
        "amount": "-1240.00",
        "balance": "1760.00",
        "createdTime": "1798557300000"
      }
    ],
    "cursor": ""
  }
}
```

## 期权账户手动划转

`POST /api/v3/option/account/transfer`

限频规则: 1次/秒/UID<br/>权限: 统一账户划转权限<br/><br/>在统一账户与期权逐仓账户间划转 USDT 或支持期权交易的 rToken。USDT 双向划转支持 2 位小数，从统一账户转入时可使用统一账户借币额度。<br/><br/>rToken 转入期权逐仓账户时数量须为整数，转出时最多支持 8 位小数。

Operation ID: `stockOptionTransferOptionAccountAssets`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| coin | string | 是 | `USDT` 或白名单内的 rToken。 |
| amount | string | 是 | 划转数量，须大于 0 且符合币种精度。 |
| fromAccount | string | 是 | 转出账户：`uta` 统一账户，`option` 期权逐仓账户。<br>枚举: `uta`, `option` |
| toAccount | string | 是 | 转入账户：`uta` 或 `option`，不能与 `fromAccount` 相同。<br>枚举: `uta`, `option` |
| clientOid | string |  | 自定义请求 ID。同一 UID 重复使用相同 ID 会报错。 |

```json
{
  "coin": "USDT",
  "amount": "1000",
  "fromAccount": "uta",
  "toAccount": "option",
  "clientOid": "opt-transfer-001"
}
```

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | string |  | 划转结果。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": "success"
}
```

## 查询可转出数量

`GET /api/v3/option/account/transferable`

限频规则: 10次/秒/UID<br/>权限: 统一账户只读权限<br/><br/>查询指定账户下 USDT 或符合条件的 rToken 的最大可转出数量及划转精度。

Operation ID: `stockOptionGetTransferableOptionAssets`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| coin | query | string | 是 | 币种名称。 |
| accountType | query | string | 是 | 转出账户：`uta` 统一账户，`option` 期权逐仓账户。<br>枚举: `uta`, `option` |

### 响应 200：请求成功

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].coin | string |  | 币种名称。 |
| data[].accountType | string |  | 转出账户：`uta` 统一账户，`option` 期权逐仓账户。<br>枚举: `uta`, `option` |
| data[].maxTransferOutAmount | string |  | 最大可转出数量。 |
| data[].maxLoanTransferOutAmount | string |  | 借贷可转出数量。 |
| data[].transferInPrecision | string |  | 转入数量精度（小数位数）。 |
| data[].transferOutPrecision | string |  | 转出数量精度（小数位数）。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1798557302000.0,
  "data": [
    {
      "coin": "USDT",
      "accountType": "uta",
      "maxTransferOutAmount": "8520.00",
      "maxLoanTransferOutAmount": "0.00",
      "transferInPrecision": "2",
      "transferOutPrecision": "2"
    }
  ]
}
```