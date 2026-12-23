---
exchange: bitget
source_url: https://www.bitget.com/docs/catalog/p2p
api_type: REST
updated_at: 2026-12-23 19:06:42.144259
---

# P2P

P2P common, advertisement, order management, and account management APIs.

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/p2p/balance` — Get Balance
- `GET /api/v3/p2p/ad-list` — Get Ad List
- `GET /api/v3/p2p/exchange-rate` — Get Exchange Rate
- `POST /api/v3/p2p/fee-simulate` — Fee Simulate
- `GET /api/v3/p2p/ad-limit` — Get Ad Limit
- `POST /api/v3/p2p/ad-create` — Create Ad
- `POST /api/v3/p2p/ad-update` — Update Ad
- `POST /api/v3/p2p/ad-operate` — Operate Ad
- `GET /api/v3/p2p/ad-info` — Get Ad Info
- `GET /api/v3/p2p/my-ads` — Get My Ads
- `GET /api/v3/p2p/pending-orders` — Get Pending Orders
- `GET /api/v3/p2p/all-orders` — Get All Orders
- `GET /api/v3/p2p/order-info` — Get Order Info
- `POST /api/v3/p2p/order-pay` — Confirm Payment
- `POST /api/v3/p2p/order-release` — Release Asset
- `GET /api/v3/p2p/chat-list` — Get Chat List
- `GET /api/v3/p2p/chat-messages` — Get Chat Messages
- `POST /api/v3/p2p/upload-file` — Upload Chat File
- `GET /api/v3/p2p/download-file` — Download File
- `POST /api/v3/p2p/chat-send` — Send Chat Message
- `POST /api/v3/p2p/chat-read` — Mark Chat Messages as Read
- `GET /api/v3/p2p/user-info` — Get User Info
- `GET /api/v3/p2p/currencies` — Get Currencies
- `GET /api/v3/p2p/pay-method` — Get Pay Methods
- `GET /api/v3/p2p/counterparty-info` — Get Counterparty Info

## Get Balance

`GET /api/v3/p2p/balance`

Rate limit: 10 times/1s/UID

Permission: UTA P2P (read)

Get the P2P account balance for a specified cryptocurrency, including total, frozen, and available balances.

Operation ID: `getP2pBalance`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Currency name |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.token | string |  | Currency |
| data.totalBalance | string |  | Total balance (excluding frozen balance) |
| data.frozenBalance | string |  | Frozen balance |
| data.availableBalance | string |  | Available balance |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "token": "USDT",
    "totalBalance": "10000",
    "frozenBalance": "500",
    "availableBalance": "9500"
  }
}
```

## Get Ad List

`GET /api/v3/p2p/ad-list`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the list of public P2P advertisements. Only ads in the published (on-shelf) status are returned.

Operation ID: `p2pAdManagementGetAdList`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Cryptocurrency, e.g. USDT, USDC |
| fiat | query | string | 是 | Fiat currency, e.g. CNY, USD |
| side | query | string | 是 | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| amount | query | string |  | Trade amount in fiat currency, used to filter eligible ads |
| pageNum | query | string | 是 | Page number, starting from 1. |
| limit | query | string | 是 | Number of items per page. Maximum: 10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  |  |
| data[].advId | string |  | Ad ID |
| data[].merchantId | string |  | Merchant ID |
| data[].merchantName | string |  | Merchant name |
| data[].token | string |  | Cryptocurrency |
| data[].fiat | string |  | Fiat currency |
| data[].side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data[].price | string |  | Ad price in fiat currency |
| data[].minAmount | string |  | Minimum trade amount per order in fiat currency |
| data[].maxAmount | string |  | Maximum trade amount per order in fiat currency |
| data[].quantity | string |  | Remaining tradable quantity in cryptocurrency |
| data[].payMethods | object[] |  | Supported payment methods |
| data[].payMethods[].payMethodId | string |  | Payment method ID |
| data[].payMethods[].payMethodName | string |  | Payment method name |
| data[].completedOrderNum | string |  | Total completed orders |
| data[].completedRate | string |  | Historical completion rate |
| data[].avgReleaseTime | string |  | Average coin release time in minutes |
| data[].createdTime | string |  | Ad creation time (ms timestamp) |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": [
    {
      "advId": "1234567890",
      "merchantId": "9876543210",
      "merchantName": "MerchantA",
      "token": "USDT",
      "fiat": "CNY",
      "side": "buy",
      "price": "7.28",
      "minAmount": "100",
      "maxAmount": "10000",
      "quantity": "500",
      "payMethods": [
        {
          "payMethodId": "1",
          "payMethodName": "Alipay"
        }
      ],
      "completedOrderNum": "1200",
      "completedRate": "0.99",
      "avgReleaseTime": "5",
      "createdTime": "1740000000000"
    }
  ]
}
```

## Get Exchange Rate

`GET /api/v3/p2p/exchange-rate`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the current P2P exchange rate for a cryptocurrency/fiat currency pair.

Operation ID: `p2pAdManagementGetExchangeRate`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Cryptocurrency, e.g. USDT |
| fiat | query | string | 是 | Fiat currency, e.g. CNY |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.rate | string |  | Exchange rate of the currency pair |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "rate": "7.28"
  }
}
```

## Fee Simulate

`POST /api/v3/p2p/fee-simulate`

Rate limit: 10/sec/UID

Permission: UTA P2P (read and write)

Pre-calculate the fee and tax for publishing a P2P advertisement. Use this endpoint before creating an ad to confirm the expected fee details.

Operation ID: `p2pAdManagementFeeSimulate`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Cryptocurrency, e.g. USDT |
| fiat | query | string | 是 | Fiat currency, e.g. CNY |
| side | query | string | 是 | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| marketType | query | string | 是 | Market type:<br><br>`public` public<br><br>`private` private |
| amount | query | string | 是 | Ad quantity in cryptocurrency |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.feeToken | string |  | Fee currency |
| data.feeAmount | string |  | Fee amount |
| data.taxToken | string |  | Tax currency |
| data.taxAmount | string |  | Tax amount |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "feeToken": "USDT",
    "feeAmount": "0.5",
    "taxToken": "USDT",
    "taxAmount": "0.1"
  }
}
```

## Get Ad Limit

`GET /api/v3/p2p/ad-limit`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the minimum and maximum quantity limits for publishing a P2P advertisement.

Operation ID: `p2pAdManagementGetAdLimit`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Cryptocurrency |
| fiat | query | string | 是 | Fiat currency |
| side | query | string | 是 | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.buyMinTokenAmount | string |  | Buy ad - minimum cryptocurrency amount, in USDT |
| data.buyMaxTokenAmount | string |  | Buy ad - maximum cryptocurrency amount, in USDT |
| data.sellMinTokenAmount | string |  | Sell ad - minimum cryptocurrency amount, in USDT |
| data.sellMaxTokenAmount | string |  | Sell ad - maximum cryptocurrency amount, in USDT |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "buyMinTokenAmount": "10",
    "buyMaxTokenAmount": "100000",
    "sellMinTokenAmount": "10",
    "sellMaxTokenAmount": "100000"
  }
}
```

## Create Ad

`POST /api/v3/p2p/ad-create`

Rate limit: 10/sec/UID

Permission: UTA P2P (read and write)

Create a new P2P advertisement. Merchants can set fixed or floating price, payment methods, quantity limits, and trader requirements.

Operation ID: `p2pAdManagementCreateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | Cryptocurrency, e.g. USDT |
| fiat | query | string | 是 | Fiat currency, e.g. CNY |
| side | query | string | 是 | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| priceType | query | string | 是 | Price type:<br><br>`fixed` fixed price<br><br>`floating` floating price |
| price | query | string |  | Fixed unit price<br><br>Required when `priceType=fixed` |
| premium | query | string |  | Premium rate<br><br>Required when `priceType=floating` |
| minAmount | query | string | 是 | Minimum trade amount per order in fiat currency |
| maxAmount | query | string | 是 | Maximum trade amount per order in fiat currency |
| quantity | query | string | 是 | Total ad quantity in cryptocurrency |
| payMethodIds | query | object[] | 是 | Payment method ID array |
| remark | query | string |  | Ad remarks |
| tradeTerms | query | string |  | Trade terms |
| payTimeLimit | query | string | 是 | Payment time limit in minutes: 5, 10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.advId | string |  | Ad ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "advId": "1234567890"
  }
}
```

## Update Ad

`POST /api/v3/p2p/ad-update`

Rate limit: 3/sec/UID

Permission: UTA P2P (read and write)

Update an existing P2P advertisement. Only the fields provided will be updated.

Operation ID: `p2pAdManagementUpdateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | Ad ID |
| priceType | query | string |  | Price type:<br><br>`fixed` fixed price<br><br>`floating` floating price |
| price | query | string |  | Fixed unit price<br><br>Required when `priceType=fixed` |
| premium | query | string |  | Premium rate<br><br>Required when `priceType=floating` |
| minAmount | query | string |  | Minimum trade amount per order in fiat currency |
| maxAmount | query | string |  | Maximum trade amount per order in fiat currency |
| quantity | query | string |  | Total ad quantity in cryptocurrency |
| payMethodIds | query | object[] |  | Payment method ID array |
| payTimeLimit | query | string | 是 | Payment time limit in minutes: 5, 10 |
| remark | query | string |  | Ad remarks |
| tradeTerms | query | string |  | Trade terms |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | Result of the operation |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## Operate Ad

`POST /api/v3/p2p/ad-operate`

Rate limit: 10/sec/UID

Permission: UTA P2P (read and write)

Change the status of a P2P advertisement: publish (on-shelf), delist (off-shelf), or remove.

Operation ID: `p2pAdManagementOperateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | Ad ID |
| operation | query | string | 是 | Operation:<br><br>`publish` publish (on-shelf)<br><br>`delist` delist (off-shelf)<br><br>`remove` remove |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | Result of the operation |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## Get Ad Info

`GET /api/v3/p2p/ad-info`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get detailed information for a specific P2P advertisement.

Operation ID: `p2pAdManagementGetAdInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | Ad ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.advId | string |  | Ad ID |
| data.side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data.priceType | string |  | Price type:<br><br>`fixed` fixed price<br><br>`floating` floating price |
| data.token | string |  | Cryptocurrency |
| data.fiat | string |  | Fiat currency |
| data.price | string |  | Ad price |
| data.amount | string |  | Ad quantity |
| data.minAmount | string |  | Minimum trade amount per order |
| data.maxAmount | string |  | Maximum trade amount per order |
| data.payDuration | string |  | Payment time limit in minutes |
| data.soldAmount | string |  | Sold quantity |
| data.lastAmount | string |  | Remaining quantity |
| data.premium | string |  | Premium rate |
| data.turnover | string |  | Turnover |
| data.remark | string |  | Ad remarks |
| data.tradeTerm | string |  | Trade terms |
| data.payMethodIds | object[] |  | Payment method ID array |
| data.payMethodIds[].payMethodId | string |  | Payment method ID |
| data.payMethodIds[].userPayMethodId | string |  | User payment method ID |
| data.tokenPrecision | string |  | Cryptocurrency decimal precision |
| data.fiatPrecision | string |  | Fiat currency decimal precision |
| data.market | string |  | Ad market:<br><br>`public` public<br><br>`private` private |
| data.avgTime | string |  | Average processing time (release time for sell / payment time for buy) |
| data.createdTime | string |  | Ad creation time |
| data.updatedTime | string |  | Ad last update time |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "advId": "1234567890",
    "side": "sell",
    "priceType": "fixed",
    "token": "USDT",
    "fiat": "CNY",
    "price": "7.28",
    "amount": "1000",
    "minAmount": "100",
    "maxAmount": "10000",
    "payDuration": "15",
    "soldAmount": "300",
    "lastAmount": "700",
    "premium": "",
    "turnover": "2184",
    "remark": "Fast release",
    "tradeTerm": "",
    "payMethodIds": [
      {
        "payMethodId": "1",
        "userPayMethodId": "101"
      }
    ],
    "tokenPrecision": "2",
    "fiatPrecision": "2",
    "market": "public",
    "avgTime": "5",
    "createdTime": "1740000000000",
    "updatedTime": "1740000001000"
  }
}
```

## Get My Ads

`GET /api/v3/p2p/my-ads`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the list of advertisements created by the current merchant account, with support for filtering by status, time range, currency, and pagination via cursor.

Operation ID: `p2pAdManagementGetMyAds`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | Start time. Unix timestamp in milliseconds, e.g. 1597026383085. Maximum query range: 90 days; single query range: 30 days |
| endTime | query | string |  | End time. Unix timestamp in milliseconds, e.g. 1597026383085 |
| limit | query | string |  | Number of items per page. Default: 10 |
| cursor | query | string |  | Cursor ID for pagination. Leave empty for the first request; pass the `nextId` returned in the previous response for subsequent requests |
| advId | query | string |  | Ad ID |
| token | query | string |  | Cryptocurrency |
| fiat | query | string |  | Fiat currency |
| status | query | string |  | Ad status:<br><br>`publish` on-shelf<br><br>`delist` off-shelf<br><br>`remove` removed. Returns all statuses if not provided |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | Data list |
| data.items[].advId | string |  | Ad ID |
| data.items[].side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data.items[].priceType | string |  | Price type:<br><br>`fixed` fixed price<br><br>`floating` floating price |
| data.items[].token | string |  | Cryptocurrency |
| data.items[].fiat | string |  | Fiat currency |
| data.items[].price | string |  | Ad price |
| data.items[].soldAmount | string |  | Sold quantity |
| data.items[].lastAmount | string |  | Remaining quantity |
| data.items[].payMethods | object[] |  | Payment method array |
| data.items[].payMethods[].payMethodId | string |  | Payment method ID |
| data.items[].status | string |  | Ad status:<br><br>`publish` on-shelf<br><br>`delist` off-shelf<br><br>`remove` removed |
| data.items[].createdTime | string |  | Ad creation time |
| data.items[].updatedTime | string |  | Ad last update time |
| data.nextId | string |  | Next page cursor ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "advId": "1234567890",
        "side": "sell",
        "priceType": "fixed",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "soldAmount": "300",
        "lastAmount": "700",
        "payMethods": [
          {
            "payMethodId": "1"
          }
        ],
        "status": "publish",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "1234567889"
  }
}
```

## Get Pending Orders

`GET /api/v3/p2p/pending-orders`

Rate limit: 10/sec/UID<br/><br/>Permission: UTA P2P (read)<br/><br/>Get the list of ongoing P2P orders (pending payment, pending release, or in appeal).<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementGetPendingOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string |  | Order ID |
| side | query | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell. Returns all types if not provided |
| startTime | query | string |  | Query start time. Unix timestamp in milliseconds |
| endTime | query | string |  | Query end time. Unix timestamp in milliseconds |
| cursor | query | string |  | Cursor for pagination |
| limit | query | string |  | Number of items per page. Maximum: 10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | Data list |
| data.items[].orderId | string |  | Order ID |
| data.items[].side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data.items[].token | string |  | Cryptocurrency |
| data.items[].fiat | string |  | Fiat currency |
| data.items[].price | string |  | Trade unit price |
| data.items[].amount | string |  | Trade amount in fiat currency |
| data.items[].quantity | string |  | Trade quantity in cryptocurrency |
| data.items[].fee | string |  | Fee |
| data.items[].counterparty | string |  | Counterparty nickname |
| data.items[].counterpartyRealName | string |  | The counterparty’s KYC-verified name. Empty if the counterparty has not completed KYC. Otherwise, you must decrypt the value with the corresponding private key. The decrypted name matches the counterparty’s `realName` in `order-info`. |
| data.items[].status | string |  | Order status:<br><br>`pending_payment` pending payment<br><br>`pending_release` pending release<br><br>`in_appeal` in appeal |
| data.items[].createdTime | string |  | Order creation time. Unix timestamp in milliseconds |
| data.items[].updatedTime | string |  | Order last update time. Unix timestamp in milliseconds |
| data.nextId | string |  | Next page cursor ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "orderId": "ORD123456",
        "side": "sell",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "amount": "728",
        "quantity": "100",
        "fee": "0",
        "counterparty": "UserA",
        "counterpartyRealName": "Lucia Fernandez",
        "status": "pending_release",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "ORD123455"
  }
}
```

## Get All Orders

`GET /api/v3/p2p/all-orders`

Rate limit: 10/sec/UID<br/><br/>Permission: UTA P2P (read)<br/><br/>Get the full history of P2P orders with support for filtering by status, time range, and pagination via cursor. Maximum query range is 90 days; single query range cannot exceed 30 days.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementGetAllOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | Start time. Unix timestamp in milliseconds, e.g. 1597026383085. Maximum query range: 90 days; single query range: 30 days |
| endTime | query | string |  | End time. Unix timestamp in milliseconds, e.g. 1597026383085 |
| limit | query | string |  | Number of items per page. Default: 10 |
| cursor | query | string |  | Cursor ID for pagination. Leave empty for the first request; pass the `nextId` returned in the previous response for subsequent requests |
| orderId | query | string |  | Order ID |
| side | query | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell. Returns all types if not provided |
| status | query | string |  | Order status:<br><br>`pending_payment` pending payment<br><br>`pending_release` pending release<br><br>`completed` completed<br><br>`cancelled` cancelled<br><br>`in_appeal` in appeal. Returns all statuses if not provided |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | Data list |
| data.items[].orderId | string |  | Order ID |
| data.items[].side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data.items[].token | string |  | Cryptocurrency |
| data.items[].fiat | string |  | Fiat currency |
| data.items[].price | string |  | Trade unit price |
| data.items[].amount | string |  | Trade amount in fiat currency |
| data.items[].quantity | string |  | Trade quantity in cryptocurrency |
| data.items[].fee | string |  | Fee |
| data.items[].counterparty | string |  | Counterparty |
| data.items[].counterpartyRealName | string |  | The counterparty’s KYC-verified name. Empty if the counterparty has not completed KYC. Otherwise, you must decrypt the value with the corresponding private key. The decrypted name matches the counterparty’s `realName` in `order-info`. |
| data.items[].status | string |  | Order status:<br><br>`0` `pending_payment` pending payment<br><br>`1` `pending_release` pending release<br><br>`2` `completed` completed<br><br>`3` `cancelled` cancelled<br><br>`4` `in_appeal` in appeal |
| data.items[].createdTime | string |  | Order creation time. Unix timestamp in milliseconds |
| data.items[].updatedTime | string |  | Order last update time. Unix timestamp in milliseconds |
| data.nextId | string |  | Next page cursor ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "orderId": "ORD123456",
        "side": "sell",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "amount": "728",
        "quantity": "100",
        "fee": "0",
        "counterparty": "UserA",
        "counterpartyRealName": "Lucia Fernandez",
        "status": "completed",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "ORD123455"
  }
}
```

## Get Order Info

`GET /api/v3/p2p/order-info`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get detailed information for a specific P2P order, including payment method details, buyer/seller info, and order status.

Operation ID: `p2pOrderManagementGetOrderInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.orderId | string |  | Order ID |
| data.side | string |  | Trade direction:<br><br>`buy` buy<br><br>`sell` sell |
| data.token | string |  | Cryptocurrency |
| data.fiat | string |  | Fiat currency |
| data.price | string |  | Trade unit price |
| data.quantity | string |  | Trade quantity in cryptocurrency |
| data.amount | string |  | Trade amount in fiat currency |
| data.status | string |  | Order status:<br><br>`pending_payment` pending payment<br><br>`pending_release` pending release<br><br>`completed` completed<br><br>`cancelled` cancelled<br><br>`in_appeal` in appeal |
| data.advId | string |  | Corresponding ad ID |
| data.remark | string |  | Ad remarks |
| data.orderCancelCountdown | string |  | Remaining countdown for order cancellation in seconds |
| data.fee | string |  | Fee |
| data.verifyCapital | string |  | Whether asset-verification order:<br><br>`yes` yes<br><br>`no` no |
| data.payMethodDetail | object |  | Payment method details. Only returned for non-asset-verification orders |
| data.payMethodDetail.payMethodId | string |  | Payment method ID |
| data.payMethodDetail.payMethodName | string |  | Payment method name |
| data.payMethodDetail.payMethodUserName | string |  | Payee username |
| data.payMethodDetail.postscript | string |  | Postscript |
| data.payMethodDetail.payMethodInfo | object[] |  | Payment method info |
| data.payMethodDetail.payMethodInfo[].name | string |  | Field name |
| data.payMethodDetail.payMethodInfo[].type | string |  | Field type:<br><br>`file` image<br><br>`number` number<br><br>`txt` text |
| data.payMethodDetail.payMethodInfo[].value | string |  | Field value |
| data.sellUserInfo | object |  | Seller details |
| data.sellUserInfo.nickName | string |  | Nickname |
| data.sellUserInfo.realName | string |  | Real name |
| data.buyUserInfo | object |  | Buyer details |
| data.buyUserInfo.nickName | string |  | Nickname |
| data.buyUserInfo.realName | string |  | Real name |
| data.createdTime | string |  | Order creation time in ms |
| data.updatedTime | string |  | Order last update time in ms |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "orderId": "ORD123456",
    "side": "sell",
    "token": "USDT",
    "fiat": "CNY",
    "price": "7.28",
    "quantity": "100",
    "amount": "728",
    "status": "pending_release",
    "advId": "1234567890",
    "remark": "Fast release",
    "orderCancelCountdown": "600",
    "fee": "0",
    "verifyCapital": "no",
    "payMethodDetail": {
      "payMethodId": "1",
      "payMethodName": "Alipay",
      "payMethodUserName": "UserA",
      "postscript": "",
      "payMethodInfo": [
        {
          "name": "Account",
          "type": "txt",
          "value": "13800138000"
        }
      ]
    },
    "sellUserInfo": {
      "nickName": "MerchantA",
      "realName": "A"
    },
    "buyUserInfo": {
      "nickName": "UserA",
      "realName": "B"
    },
    "createdTime": "1740000000000",
    "updatedTime": "1740000001000"
  }
}
```

## Confirm Payment

`POST /api/v3/p2p/order-pay`

Rate limit: 10/sec/UID

Permission: UTA P2P (read and write)

Mark a P2P order as paid. Call this endpoint after the buyer has completed the payment to notify the seller.

Operation ID: `p2pOrderManagementConfirmPayment`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | Operation result |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## Release Asset

`POST /api/v3/p2p/order-release`

Rate limit: 10/sec/UID

Permission: UTA withdrawal

Confirm coin release for a P2P sell order after verifying the buyer's payment. This endpoint requires the withdrawal IP whitelist to be configured.

Operation ID: `p2pOrderManagementReleaseAsset`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | Operation result |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## Get Chat List

`GET /api/v3/p2p/chat-list`

Rate limit: 10/sec/UID<br/>Permission: UTA P2P (read)<br/><br/>List order chats by most recent message first. A chat opens automatically when an order is created. If you know the `orderId`, call `chat-messages` or `chat-send` directly.<br/><br/>The default range is the last 30 days. Query up to 30 days at a time within the last 90 days. Requests outside these limits return `60070`.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementGetChatList`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | Start of the range for the last message time, in Unix milliseconds. |
| endTime | query | string |  | End of the range for the last message time, in Unix milliseconds. |
| limit | query | string |  | Number of results per page. Default: 10. Maximum: 50.<br>默认: `10` |
| cursor | query | string |  | Omit on the first request. For the next page, pass `cursor` from the previous response. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.items | object[] |  | Order chats |
| data.items[].orderId | string |  | Order ID. Use it to retrieve or send messages. |
| data.items[].side | string |  | Your side of the order: `buy` or `sell`. |
| data.items[].orderStatus | string |  | Order status: `pending_payment`, `pending_release`, `completed`, `cancelled`, or `in_appeal`. |
| data.items[].counterparty | string |  | Counterparty nickname |
| data.items[].unreadCount | integer |  | Number of unread messages |
| data.cursor | string |  | Cursor for the next page. An empty value means there are no more results. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "items": [
      {
        "orderId": "1328765432109876543",
        "side": "sell",
        "orderStatus": "pending_release",
        "counterparty": "Lu***92",
        "unreadCount": 1
      }
    ],
    "cursor": ""
  }
}
```

## Get Chat Messages

`GET /api/v3/p2p/chat-messages`

Rate limit: 10/sec/UID<br/>Permission: UTA P2P (read)<br/><br/>Retrieve messages in descending `msgId` order for any order status. Orders older than 90 days return `60080`.<br/><br/>To poll for updates, set `startTime` to the latest `createdTime` received. The start time is inclusive, so deduplicate by `msgId`. To browse history, omit `startTime` and paginate with `cursor`.<br/><br/>The default range is the last 30 days. Query up to 30 days at a time within the last 90 days. Requests outside these limits return `60070`.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementGetChatMessages`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID. Your account must be the buyer or seller on this order. |
| startTime | query | string |  | Inclusive start time in Unix milliseconds. Returns messages with `createdTime` at or after this value. |
| endTime | query | string |  | End time in Unix milliseconds. |
| limit | query | string |  | Number of results per page. Default: 10. Maximum: 50.<br>默认: `10` |
| cursor | query | string |  | Omit on the first request. For the next page, pass `cursor` from the previous response. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  | Chat messages |
| data.list[].msgId | string |  | Message ID. Increases within each order. |
| data.list[].orderId | string |  | Order ID |
| data.list[].contentSource | integer |  | Sender: `1` buyer, `2` seller, `3` customer support. |
| data.list[].senderNickName | string |  | Masked buyer or seller nickname, or the support agent’s nickname. Empty for system messages. |
| data.list[].selfFlag | string |  | Whether your account sent the message: `yes` or `no`. |
| data.list[].contentType | integer |  | Message type: `1` text, `2` image, `3` video, `4` PDF. |
| data.list[].content | string |  | Text for text and system messages. Attachments return a signed URL valid for 1 hour. After it expires, use `download-file` to get a new URL. |
| data.list[].createdTime | string |  | Message creation time in Unix milliseconds. |
| data.cursor | string |  | Cursor for the next page. An empty value means there are no more results. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "list": [
      {
        "msgId": "5021",
        "orderId": "1328765432109876543",
        "contentSource": 1,
        "senderNickName": "Lu***92",
        "selfFlag": "no",
        "contentType": 1,
        "content": "I have paid. Please check your account.",
        "createdTime": "1797998036445"
      }
    ],
    "cursor": ""
  }
}
```

## Upload Chat File

`POST /api/v3/p2p/upload-file`

Rate limit: 1/sec/UID<br/>Permission: UTA P2P (read and write)<br/><br/>Upload an attachment as `multipart/form-data`. The file is bound to your UID and order for 24 hours. In `chat-send`, pass `fileType` as `msgType` and `filePath` as `content`. Once sent, the file is retained permanently.<br/><br/>The order must be in `pending_payment`, `pending_release`, or `in_appeal` status. Other statuses return `60073`.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementUploadChatFile`

### 请求体（multipart/form-data）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | Order ID. Your account must be the buyer or seller on this order. |
| file | string | 是 | Include the filename extension. JPG, JPEG, PNG and PDF files must not exceed 5 MB. MP4 videos must not exceed 10 MB. An invalid type or size returns `60076`. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.filePath | string |  | File path to pass as `content` in `chat-send`. |
| data.fileType | string |  | File type: `image`, `pdf`, or `video`. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "filePath": "p2p/chat/123456789/1328765432109876543/3f2a9c.png",
    "fileType": "image"
  }
}
```

## Download File

`GET /api/v3/p2p/download-file`

Rate limit: 1/sec/UID<br/>Permission: UTA P2P (read)<br/><br/>Get a signed URL for a chat attachment or a payment QR code. Use HTTP GET on the returned URL without API signature headers. The URL expires after 10 minutes. Call this endpoint again to renew it.<br/><br/>Attachment URLs in `chat-messages` are valid for 1 hour. Once a URL expires, use its `msgId` to request a new one.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementDownloadFile`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID. Your account must be the buyer or seller on this order. |
| msgId | query | string |  | For a chat attachment, pass the message ID from `chat-messages`. |
| paymentUrl | query | string |  | For a payment file such as a QR code, pass the file URL from the payment method. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | Order ID |
| data.fileType | string |  | `image`, `pdf`, or `video`. Payment QR codes always use `image`. |
| data.fileName | string |  | Original attachment filename or system-generated payment QR code filename. |
| data.fileSize | string |  | File size in bytes. |
| data.downloadUrl | string |  | Signed download URL valid for 10 minutes. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "orderId": "1328765432109876543",
    "fileType": "image",
    "fileName": "transfer.jpg",
    "fileSize": "184233",
    "downloadUrl": "https://cdn.bitget.com/p2p/chat/transfer.jpg?sig=..."
  }
}
```

## Send Chat Message

`POST /api/v3/p2p/chat-send`

Rate limit: 5/sec/UID<br/>Permission: UTA P2P (read and write)<br/><br/>Send text or an attachment in an order chat. A maximum of 60 messages per order is allowed in 5 minutes. Exceeding this limit returns `60079`.<br/><br/>The order must be in `pending_payment`, `pending_release`, or `in_appeal` status. Other statuses return `60073`.<br/><br/>Reusing a `clientRequestId` under the same UID within 24 hours returns the original result. If content checks reject a message, `60078` is returned with the rule type in `msg`.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementSendChatMessage`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | Order ID. Your account must be the buyer or seller on this order. |
| msgType | string | 是 | Message type: `text`, `image`, `pdf`, or `video`. For attachments, match the `fileType` from `upload-file`.<br>枚举: `text`, `image`, `pdf`, `video` |
| content | string |  | Required for `msgType=text`: 1–1,000 characters. For an attachment, pass the `filePath` returned by `upload-file`. |
| clientRequestId | string |  | Client message ID for deduplication. Must be unique per UID and contain only letters and digits, up to 32 characters. |

```json
{
  "orderId": "1328765432109876543",
  "msgType": "text",
  "content": "Please send the payment receipt.",
  "clientRequestId": "ord1328765msg01"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.msgId | string |  | Message ID |
| data.orderId | string |  | Order ID |
| data.clientRequestId | string |  | Client message ID. Empty if omitted. |
| data.createdTime | string |  | Message creation time in Unix milliseconds. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "msgId": "5022",
    "orderId": "1328765432109876543",
    "clientRequestId": "ord1328765msg01",
    "createdTime": "1797998040711"
  }
}
```

## Mark Chat Messages as Read

`POST /api/v3/p2p/chat-read`

Rate limit: 10/sec/UID<br/>Permission: UTA P2P (read and write)<br/><br/>Mark messages through the specified `msgId` as read, inclusive. This works for any order status. The read position can only move forward.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pOrderManagementMarkChatMessagesasRead`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | Order ID. Your account must be the buyer or seller on this order. |
| msgId | string |  | Last message ID to mark as read, inclusive. Omit to mark through the latest message. |

```json
{
  "orderId": "1328765432109876543",
  "msgId": "5021"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.readUpTo | string |  | ID of the last message marked as read |
| data.unreadCount | string |  | Number of unread messages remaining |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "readUpTo": "5021",
    "unreadCount": "0"
  }
}
```

## Get User Info

`GET /api/v3/p2p/user-info`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the current merchant's P2P account information, including account level, trading statistics, and posting limits.

Operation ID: `p2pUserInfoGetUserInfo`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.uid | string |  | Account ID |
| data.nickName | string |  | Nickname |
| data.accountLevel | string |  | Account level:<br><br>`starter` regular user<br><br>`advanced` advanced merchant<br><br>`master` top merchant |
| data.completedOrderNum | string |  | Total completed orders |
| data.positiveRate | string |  | Positive review rate (decimal, e.g. 0.99 = 99%) |
| data.completedOrderNum30D | string |  | Orders completed in the last 30 days |
| data.completedRate30D | string |  | Completion rate in the last 30 days |
| data.avgPayTime30D | string |  | Average payment time in the last 30 days in minutes |
| data.avgReleaseTime30D | string |  | Average coin release time in the last 30 days in minutes |
| data.equityDetail | object |  | Posting limit details |
| data.equityDetail.maxAdvSellNum | string |  | Maximum number of sell ads |
| data.equityDetail.maxAdvSellLimit | string |  | Maximum sell ad total amount in USDT |
| data.equityDetail.maxAdvBuyNum | string |  | Maximum number of buy ads |
| data.equityDetail.maxAdvBuyLimit | string |  | Maximum buy ad total amount in USDT |
| data.equityDetail.totalMaxPendingOrder | string |  | Maximum total pending orders |
| data.equityDetail.advMaxPendingOrder | string |  | Maximum pending orders per ad |
| data.registerTime | string |  | Registration time. Unix timestamp in milliseconds |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "uid": "1234567890",
    "nickName": "MerchantA",
    "accountLevel": "advanced",
    "completedOrderNum": "500",
    "positiveRate": "0.99",
    "completedOrderNum30D": "50",
    "completedRate30D": "0.98",
    "avgPayTime30D": "3",
    "avgReleaseTime30D": "5",
    "equityDetail": {
      "maxAdvSellNum": "5",
      "maxAdvSellLimit": "100000",
      "maxAdvBuyNum": "5",
      "maxAdvBuyLimit": "100000",
      "totalMaxPendingOrder": "20",
      "advMaxPendingOrder": "5"
    },
    "registerTime": "1600000000000"
  }
}
```

## Get Currencies

`GET /api/v3/p2p/currencies`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the list of supported cryptocurrencies and fiat currencies for P2P trading, along with their precision, price limits, and available payment methods.

Operation ID: `p2pUserInfoGetCurrencies`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.tokenDetailList | object[] |  | Cryptocurrency list |
| data.tokenDetailList[].token | string |  | Cryptocurrency, e.g. USDT |
| data.tokenDetailList[].precision | string |  | Decimal places |
| data.fiatDetailList | object[] |  | Fiat currency list |
| data.fiatDetailList[].fiat | string |  | Fiat currency, e.g. CNY |
| data.fiatDetailList[].precision | string |  | Decimal places |
| data.fiatDetailList[].floatRateMin | string |  | Minimum floating price ratio |
| data.fiatDetailList[].floatRateMax | string |  | Maximum floating price ratio |
| data.fiatDetailList[].fixedRateMin | string |  | Minimum fixed price ratio |
| data.fiatDetailList[].fixedRateMax | string |  | Maximum fixed price ratio |
| data.fiatDetailList[].adMinLimit | string |  | Ad minimum amount limit |
| data.fiatDetailList[].adMaxLimit | string |  | Ad maximum amount limit |
| data.fiatDetailList[].payMethods | object |  | Payment method info |
| data.fiatDetailList[].payMethods.payMethodName | string |  | Payment method name |
| data.fiatDetailList[].payMethods.iconUrl | string |  | Payment method icon URL |
| data.fiatDetailList[].payMethods.payMethodId | string |  | Payment method ID |
| data.fiatDetailList[].withdrawalLimit | object |  | Withdrawal limits (required for private ads) |
| data.fiatDetailList[].withdrawalLimit.withdrawLimitKey | string |  | Display name, e.g. T+1 |
| data.fiatDetailList[].withdrawalLimit.withdrawLimitValue | string |  | Value, e.g. 1 |
| data.fiatDetailList[].payTimeLimit | integer[] |  | Available payment time limits for ads, e.g. [10, 20] |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "tokenDetailList": [
      {
        "token": "USDT",
        "precision": "2"
      }
    ],
    "fiatDetailList": [
      {
        "fiat": "CNY",
        "precision": "2",
        "floatRateMin": "0.8",
        "floatRateMax": "1.2",
        "fixedRateMin": "6.5",
        "fixedRateMax": "8.5",
        "adMinLimit": "100",
        "adMaxLimit": "1000000",
        "payMethods": {
          "payMethodName": "Alipay",
          "iconUrl": "https://example.com/icon.png",
          "payMethodId": "1"
        },
        "withdrawalLimit": {
          "withdrawLimitKey": "T+1",
          "withdrawLimitValue": "1"
        },
        "payTimeLimit": [
          10,
          20
        ]
      }
    ]
  }
}
```

## Get Pay Methods

`GET /api/v3/p2p/pay-method`

Rate limit: 10/sec/UID

Permission: UTA P2P (read)

Get the payment methods configured for the current merchant account. Use the returned IDs when creating or updating ads.

Operation ID: `p2pUserInfoGetPayMethods`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  |  |
| data[].payMethodId | string |  | Payment method ID |
| data[].payMethodName | string |  | Payment method name |
| data[].payMethodUserName | string |  | Payee username |
| data[].userPayMethodId | string |  | User payment method ID |
| data[].payMethodInfo | object[] |  | Payment method info |
| data[].payMethodInfo[].name | string |  | Field name |
| data[].payMethodInfo[].type | string |  | Field type:<br><br>`file` image<br><br>`number` number<br><br>`txt` text |
| data[].payMethodInfo[].value | string |  | Field value |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": [
    {
      "payMethodId": "1",
      "payMethodName": "Alipay",
      "payMethodUserName": "UserA",
      "userPayMethodId": "101",
      "payMethodInfo": [
        {
          "name": "Account",
          "type": "txt",
          "value": "13800138000"
        }
      ]
    }
  ]
}
```

## Get Counterparty Info

`GET /api/v3/p2p/counterparty-info`

Rate limit: 10/sec/UID<br/>Permission: UTA P2P (read)<br/><br/>Look up the counterparty’s profile and trading statistics by `orderId`, not UID. You can query ongoing orders and orders from the last 90 days. Other orders return `60080`.<br/><br/>Statistics use the same definitions as `user-info`. The response excludes phone numbers, email addresses, bank card numbers, and identity document numbers.<br/><br/>Only main accounts of Advanced merchants or higher are eligible (`60051`). No withdrawal permission or allowlisting is required.<br/><br/>Bitget encrypts sensitive information in the response with the public key you configured for P2P chat. You must use the corresponding private key to decrypt this information. See [How to configure and manage your encryption public key for P2P chat](https://www.bitget.com/support/articles/12560603903277).

Operation ID: `p2pUserInfoGetCounterpartyInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | Order ID. Your account must be the buyer or seller on this order. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.nickName | string |  | Counterparty nickname |
| data.realName | string |  | The counterparty’s KYC-verified name. You must decrypt the response data with the corresponding private key to read this field. The name matches the counterparty’s `realName` in `order-info` and can be used to verify the name on the transfer. |
| data.role | string |  | Counterparty role: `buyer` or `seller`. |
| data.isMerchant | string |  | Whether the counterparty is a verified merchant: `yes` or `no`. |
| data.accountLevel | string |  | Account level: `starter` regular user, `advanced` Advanced merchant, `master` Master merchant. |
| data.kycLevel | string |  | KYC level: `none` unverified, `basic` basic verification, `advanced` advanced verification. |
| data.emailBound | string |  | Whether an email address is linked: `yes` or `no`. |
| data.mobileBound | string |  | Whether a phone number is linked: `yes` or `no`. |
| data.completedOrderNum | string |  | Total completed orders |
| data.completedOrderNum30D | string |  | Completed orders in the last 30 days |
| data.completedRate30D | string |  | Completion rate over the last 30 days. `0.98` means 98%. |
| data.avgPayTime30D | string |  | Average payment time as a buyer over the last 30 days, in minutes. |
| data.avgReleaseTime30D | string |  | Average release time as a seller over the last 30 days, in minutes. |
| data.tradeVolume30D | string |  | Trading volume over the last 30 days, in USDT. |
| data.positiveRate | string |  | Positive feedback rate. `0.99` means 99%. |
| data.appealCount30D | string |  | Number of appeals involving this user in the last 30 days |
| data.firstTrade | string |  | Whether this is the first trade with your account: `yes` or `no`. |
| data.registerTime | string |  | Registration time in Unix milliseconds. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "nickName": "Lu***92",
    "realName": "Lucia Fernandez",
    "role": "buyer",
    "isMerchant": "yes",
    "accountLevel": "advanced",
    "kycLevel": "basic",
    "emailBound": "yes",
    "mobileBound": "yes",
    "completedOrderNum": "500",
    "completedOrderNum30D": "49",
    "completedRate30D": "0.98",
    "avgPayTime30D": "3",
    "avgReleaseTime30D": "5",
    "tradeVolume30D": "12000",
    "positiveRate": "0.99",
    "appealCount30D": "0",
    "firstTrade": "no",
    "registerTime": "1600000000000"
  }
}
```


---

P2P 公共信息、广告管理、订单管理与账户管理接口。

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/p2p/balance` — 查询当前账户余额
- `GET /api/v3/p2p/ad-list` — 获取公开广告列表
- `GET /api/v3/p2p/exchange-rate` — 查询汇率
- `POST /api/v3/p2p/fee-simulate` — 广告前置（手续费试算）
- `GET /api/v3/p2p/ad-limit` — 发布广告查询限额信息
- `POST /api/v3/p2p/ad-create` — 创建广告
- `POST /api/v3/p2p/ad-update` — 更新广告
- `POST /api/v3/p2p/ad-operate` — 变更广告状态
- `GET /api/v3/p2p/ad-info` — 获取广告详情
- `GET /api/v3/p2p/my-ads` — 获取我的广告列表
- `GET /api/v3/p2p/pending-orders` — 获取进行中订单
- `GET /api/v3/p2p/all-orders` — 获取全部订单
- `GET /api/v3/p2p/order-info` — 获取订单详情
- `POST /api/v3/p2p/order-pay` — 标记订单已付款（确认付款）
- `POST /api/v3/p2p/order-release` — 释放资产（确认放币）
- `GET /api/v3/p2p/chat-list` — 获取聊天列表
- `GET /api/v3/p2p/chat-messages` — 获取聊天消息列表
- `POST /api/v3/p2p/upload-file` — 上传聊天文件
- `GET /api/v3/p2p/download-file` — 下载文件
- `POST /api/v3/p2p/chat-send` — 发送聊天消息
- `POST /api/v3/p2p/chat-read` — 标记消息已读
- `GET /api/v3/p2p/user-info` — 获取当前商家账户信息
- `GET /api/v3/p2p/currencies` — 获取支持交易的法币/数字币信息
- `GET /api/v3/p2p/pay-method` — 获取当前账户支付方式
- `GET /api/v3/p2p/counterparty-info` — 获取对手方信息

## 查询当前账户余额

`GET /api/v3/p2p/balance`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

查询指定加密货币的P2P账户余额，包括总余额、冻结余额和可用余额。

Operation ID: `getP2pBalance`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 币种名称 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.token | string |  | 币种 |
| data.totalBalance | string |  | 余额（不包括冻结余额） |
| data.frozenBalance | string |  | 冻结余额 |
| data.availableBalance | string |  | 可用余额 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "token": "USDT",
    "totalBalance": "10000",
    "frozenBalance": "500",
    "availableBalance": "9500"
  }
}
```

## 获取公开广告列表

`GET /api/v3/p2p/ad-list`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取P2P公开广告列表，仅返回上架状态的广告。

Operation ID: `p2pAdManagementGetAdList`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 加密货币，如 USDT、USDC |
| fiat | query | string | 是 | 法币，如 CNY、USD |
| side | query | string | 是 | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| amount | query | string |  | 交易金额，单位为法币，用于过滤可接单广告 |
| pageNum | query | string | 是 | 页码，从1开始 |
| limit | query | string | 是 | 每页条数，最大 10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  |  |
| data[].advId | string |  | 广告ID |
| data[].merchantId | string |  | 广告商编号 |
| data[].merchantName | string |  | 广告商名称 |
| data[].token | string |  | 加密货币币种 |
| data[].fiat | string |  | 法币币种 |
| data[].side | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| data[].price | string |  | 广告价格，单位为法币 |
| data[].minAmount | string |  | 单笔最小交易额，单位为法币 |
| data[].maxAmount | string |  | 单笔最大交易额，单位为法币 |
| data[].quantity | string |  | 剩余可交易数量，单位为加密货币 |
| data[].payMethods | object[] |  | 支持的支付方式列表 |
| data[].payMethods[].payMethodId | string |  | 支付方式ID |
| data[].payMethods[].payMethodName | string |  | 支付方式名称 |
| data[].completedOrderNum | string |  | 累计完成订单数 |
| data[].completedRate | string |  | 历史成交率 |
| data[].avgReleaseTime | string |  | 平均放币时长，单位为分钟 |
| data[].createdTime | string |  | 广告创建时间（ms时间戳） |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": [
    {
      "advId": "1234567890",
      "merchantId": "9876543210",
      "merchantName": "MerchantA",
      "token": "USDT",
      "fiat": "CNY",
      "side": "buy",
      "price": "7.28",
      "minAmount": "100",
      "maxAmount": "10000",
      "quantity": "500",
      "payMethods": [
        {
          "payMethodId": "1",
          "payMethodName": "支付宝"
        }
      ],
      "completedOrderNum": "1200",
      "completedRate": "0.99",
      "avgReleaseTime": "5",
      "createdTime": "1740000000000"
    }
  ]
}
```

## 查询汇率

`GET /api/v3/p2p/exchange-rate`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

查询指定加密货币与法币的P2P实时汇率。

Operation ID: `p2pAdManagementGetExchangeRate`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 加密货币，如 USDT |
| fiat | query | string | 是 | 法币，如 CNY |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.rate | string |  | 币对汇率 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "rate": "7.28"
  }
}
```

## 广告前置（手续费试算）

`POST /api/v3/p2p/fee-simulate`

限频: 10次/秒/UID

权限: 统一账户P2P读写权限

发布广告前预先计算手续费和税费。建议在创建广告前调用此接口以确认预期费用。

Operation ID: `p2pAdManagementFeeSimulate`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 加密货币，如 USDT |
| fiat | query | string | 是 | 法币，如 CNY |
| side | query | string | 是 | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| marketType | query | string | 是 | 市场类型：<br><br>`public` 公开<br><br>`private` 私有 |
| amount | query | string | 是 | 发布广告数量，单位为加密货币 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.feeToken | string |  | 手续费币种 |
| data.feeAmount | string |  | 手续费数量 |
| data.taxToken | string |  | 收税币种 |
| data.taxAmount | string |  | 收税数量 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "feeToken": "USDT",
    "feeAmount": "0.5",
    "taxToken": "USDT",
    "taxAmount": "0.1"
  }
}
```

## 发布广告查询限额信息

`GET /api/v3/p2p/ad-limit`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

查询发布P2P广告的数量最小值和最大值限制。

Operation ID: `p2pAdManagementGetAdLimit`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 数字货币 |
| fiat | query | string | 是 | 法币 |
| side | query | string | 是 | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.buyMinTokenAmount | string |  | 购买广告-数字币最小限额，单位为USDT |
| data.buyMaxTokenAmount | string |  | 购买广告-数字币最大限额，单位为USDT |
| data.sellMinTokenAmount | string |  | 出售广告-数字币最小限额，单位为USDT |
| data.sellMaxTokenAmount | string |  | 出售广告-数字币最大限额，单位为USDT |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "buyMinTokenAmount": "10",
    "buyMaxTokenAmount": "100000",
    "sellMinTokenAmount": "10",
    "sellMaxTokenAmount": "100000"
  }
}
```

## 创建广告

`POST /api/v3/p2p/ad-create`

限频: 10次/秒/UID

权限: 统一账户P2P读写权限

创建新的P2P广告。商家可设置固定价或浮动价、支付方式、数量限制及交易方要求。

Operation ID: `p2pAdManagementCreateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| token | query | string | 是 | 加密货币，如 USDT |
| fiat | query | string | 是 | 法币，如 CNY |
| side | query | string | 是 | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| priceType | query | string | 是 | 价格类型：<br><br>`fixed` 固定价<br><br>`floating` 浮动价 |
| price | query | string |  | 固定单价<br><br>`priceType=fixed` 时必填 |
| premium | query | string |  | 溢价率<br><br>`priceType=floating` 时必填 |
| minAmount | query | string | 是 | 单笔最小交易额，单位为法币 |
| maxAmount | query | string | 是 | 单笔最大交易额，单位为法币 |
| quantity | query | string | 是 | 挂单总量，单位为加密货币 |
| payMethodIds | query | object[] | 是 | 支付方式ID数组 |
| remark | query | string |  | 广告备注 |
| tradeTerms | query | string |  | 交易条款 |
| payTimeLimit | query | string | 是 | 付款期限，单位为分钟：5、10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.advId | string |  | 广告ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "advId": "1234567890"
  }
}
```

## 更新广告

`POST /api/v3/p2p/ad-update`

限频: 3次/秒/UID

权限: 统一账户P2P读写权限

更新已有的P2P广告信息，仅传入的字段会被更新。

Operation ID: `p2pAdManagementUpdateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | 广告ID |
| priceType | query | string |  | 价格类型：<br><br>`fixed` 固定价<br><br>`floating` 浮动价 |
| price | query | string |  | 固定单价<br><br>`priceType=fixed` 时必填 |
| premium | query | string |  | 溢价率<br><br>`priceType=floating` 时必填 |
| minAmount | query | string |  | 单笔最小交易额，单位为法币 |
| maxAmount | query | string |  | 单笔最大交易额，单位为法币 |
| quantity | query | string |  | 挂单总量，单位为加密货币 |
| payMethodIds | query | object[] |  | 支付方式ID数组 |
| payTimeLimit | query | string | 是 | 付款期限，单位为分钟：5、10 |
| remark | query | string |  | 广告备注 |
| tradeTerms | query | string |  | 交易条款 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | 操作结果 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## 变更广告状态

`POST /api/v3/p2p/ad-operate`

限频: 10次/秒/UID

权限: 统一账户P2P读写权限

变更P2P广告状态：上架、下架或移除。

Operation ID: `p2pAdManagementOperateAd`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | 广告ID |
| operation | query | string | 是 | 操作：<br><br>`publish` 上架<br><br>`delist` 下架<br><br>`remove` 移除 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | 操作结果 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## 获取广告详情

`GET /api/v3/p2p/ad-info`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取指定P2P广告的详细信息。

Operation ID: `p2pAdManagementGetAdInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| advId | query | string | 是 | 广告ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.advId | string |  | 广告ID |
| data.side | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| data.priceType | string |  | 价格类型：<br><br>`fixed` 固定价<br><br>`floating` 浮动价 |
| data.token | string |  | 数字货币 |
| data.fiat | string |  | 法币 |
| data.price | string |  | 广告价格 |
| data.amount | string |  | 广告数量 |
| data.minAmount | string |  | 单笔最小交易额 |
| data.maxAmount | string |  | 单笔最大交易额 |
| data.payDuration | string |  | 付款时限，单位为分钟 |
| data.soldAmount | string |  | 已售出数量 |
| data.lastAmount | string |  | 剩余数量 |
| data.premium | string |  | 溢价率 |
| data.turnover | string |  | 成交量 |
| data.remark | string |  | 广告备注 |
| data.tradeTerm | string |  | 交易条款 |
| data.payMethodIds | object[] |  | 支付方式ID数组 |
| data.payMethodIds[].payMethodId | string |  | 支付方式ID |
| data.payMethodIds[].userPayMethodId | string |  | 用户支付方式ID |
| data.tokenPrecision | string |  | 数字货币精度 |
| data.fiatPrecision | string |  | 法币精度 |
| data.market | string |  | 广告市场：<br><br>`public` 公开<br><br>`private` 私有 |
| data.avgTime | string |  | 平均用时（出售为放币，购买为付款） |
| data.createdTime | string |  | 广告创建时间 |
| data.updatedTime | string |  | 广告更新时间 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "advId": "1234567890",
    "side": "sell",
    "priceType": "fixed",
    "token": "USDT",
    "fiat": "CNY",
    "price": "7.28",
    "amount": "1000",
    "minAmount": "100",
    "maxAmount": "10000",
    "payDuration": "15",
    "soldAmount": "300",
    "lastAmount": "700",
    "premium": "",
    "turnover": "2184",
    "remark": "快速放币",
    "tradeTerm": "",
    "payMethodIds": [
      {
        "payMethodId": "1",
        "userPayMethodId": "101"
      }
    ],
    "tokenPrecision": "2",
    "fiatPrecision": "2",
    "market": "public",
    "avgTime": "5",
    "createdTime": "1740000000000",
    "updatedTime": "1740000001000"
  }
}
```

## 获取我的广告列表

`GET /api/v3/p2p/my-ads`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取当前商家账号发布的广告列表，支持按状态、时间范围、币种筛选以及游标分页。

Operation ID: `p2pAdManagementGetMyAds`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | 开始时间戳，Unix时间戳的毫秒数格式，如 1597026383085。最大查询范围90天，单次查询范围不超过30天 |
| endTime | query | string |  | 结束时间戳，Unix时间戳的毫秒数格式，如 1597026383085 |
| limit | query | string |  | 每页条目数，默认 10 |
| cursor | query | string |  | 游标ID，用于翻页。首次调用不传，后续调用传上次返回的 `nextId` |
| advId | query | string |  | 广告ID |
| token | query | string |  | 加密货币币种 |
| fiat | query | string |  | 法币币种 |
| status | query | string |  | 广告状态：<br><br>`publish` 已上架<br><br>`delist` 已下架<br><br>`remove` 已删除。不传则默认返回全部状态 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | 数据集合 |
| data.items[].advId | string |  | 广告ID |
| data.items[].side | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| data.items[].priceType | string |  | 价格类型：<br><br>`fixed` 固定价<br><br>`floating` 浮动价 |
| data.items[].token | string |  | 数字货币 |
| data.items[].fiat | string |  | 法币 |
| data.items[].price | string |  | 广告价格 |
| data.items[].soldAmount | string |  | 已售出数量 |
| data.items[].lastAmount | string |  | 剩余数量 |
| data.items[].payMethods | object[] |  | 支付方式数组 |
| data.items[].payMethods[].payMethodId | string |  | 支付方式ID |
| data.items[].status | string |  | 广告状态：<br><br>`publish` 已上架<br><br>`delist` 已下架<br><br>`remove` 已删除 |
| data.items[].createdTime | string |  | 广告创建时间 |
| data.items[].updatedTime | string |  | 广告更新时间 |
| data.nextId | string |  | 下一页标识ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "advId": "1234567890",
        "side": "sell",
        "priceType": "fixed",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "soldAmount": "300",
        "lastAmount": "700",
        "payMethods": [
          {
            "payMethodId": "1"
          }
        ],
        "status": "publish",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "1234567889"
  }
}
```

## 获取进行中订单

`GET /api/v3/p2p/pending-orders`

限频规则: 10次/秒/UID<br/><br/>权限: 统一账户P2P只读权限<br/><br/>获取进行中的P2P订单列表（待付款、待放币或申诉中）。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementGetPendingOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string |  | 订单编号 |
| side | query | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出。不传则默认为全部类型 |
| startTime | query | string |  | 查询开始时间，Unix毫秒时间戳 |
| endTime | query | string |  | 查询结束时间，Unix毫秒时间戳 |
| cursor | query | string |  | 游标 |
| limit | query | string |  | 每页条数，最大 10 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | 数据集合 |
| data.items[].orderId | string |  | 订单编号 |
| data.items[].side | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| data.items[].token | string |  | 加密货币币种 |
| data.items[].fiat | string |  | 法币币种 |
| data.items[].price | string |  | 成交单价 |
| data.items[].amount | string |  | 成交金额，单位为法币 |
| data.items[].quantity | string |  | 成交数量，单位为加密货币 |
| data.items[].fee | string |  | 手续费 |
| data.items[].counterparty | string |  | 交易对象昵称 |
| data.items[].counterpartyRealName | string |  | 对手方的 KYC 认证姓名。对手方未完成 KYC 时为空；非空时必须使用对应的私钥解密。解密后的姓名与 `order-info` 中对手方的 `realName` 一致。 |
| data.items[].status | string |  | 订单状态：<br><br>`pending_payment` 待付款<br><br>`pending_release` 待放币<br><br>`in_appeal` 申诉中 |
| data.items[].createdTime | string |  | 订单创建时间，Unix毫秒时间戳 |
| data.items[].updatedTime | string |  | 订单更新时间，Unix毫秒时间戳 |
| data.nextId | string |  | 下一页标识ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "orderId": "ORD123456",
        "side": "sell",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "amount": "728",
        "quantity": "100",
        "fee": "0",
        "counterparty": "UserA",
        "counterpartyRealName": "Lucia Fernandez",
        "status": "pending_release",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "ORD123455"
  }
}
```

## 获取全部订单

`GET /api/v3/p2p/all-orders`

限频规则: 10次/秒/UID<br/><br/>权限: 统一账户P2P只读权限<br/><br/>获取P2P全部历史订单，支持按状态、时间范围筛选及游标分页。最大查询范围90天，单次查询范围不超过30天。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementGetAllOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | 开始时间戳，Unix时间戳的毫秒数格式，如 1597026383085。最大查询范围90天，单次查询范围不超过30天 |
| endTime | query | string |  | 结束时间戳，Unix时间戳的毫秒数格式，如 1597026383085 |
| limit | query | string |  | 每页条目数，默认 10 |
| cursor | query | string |  | 游标ID，用于翻页。首次调用不传，后续调用传上次返回的 `nextId` |
| orderId | query | string |  | 订单编号 |
| side | query | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出。不传则默认为全部类型 |
| status | query | string |  | 订单状态：<br><br>`pending_payment` 待付款<br><br>`pending_release` 待放币<br><br>`completed` 已完成<br><br>`cancelled` 已取消<br><br>`in_appeal` 申诉中。不传则默认为全部状态 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.items | object[] |  | 数据集合 |
| data.items[].orderId | string |  | 订单编号 |
| data.items[].side | string |  | 交易方向：<br><br>`buy` 买入<br><br>`sell` 卖出 |
| data.items[].token | string |  | 加密货币币种 |
| data.items[].fiat | string |  | 法币币种 |
| data.items[].price | string |  | 成交单价 |
| data.items[].amount | string |  | 成交金额，单位为法币 |
| data.items[].quantity | string |  | 成交数量，单位为加密货币 |
| data.items[].fee | string |  | 手续费 |
| data.items[].counterparty | string |  | 交易对象 |
| data.items[].counterpartyRealName | string |  | 对手方的 KYC 认证姓名。对手方未完成 KYC 时为空；非空时必须使用对应的私钥解密。解密后的姓名与 `order-info` 中对手方的 `realName` 一致。 |
| data.items[].status | string |  | 订单状态：<br><br>`0` `pending_payment` 待付款<br><br>`1` `pending_release` 待放币<br><br>`2` `completed` 已完成<br><br>`3` `cancelled` 已取消<br><br>`4` `in_appeal` 申诉中 |
| data.items[].createdTime | string |  | 订单创建时间，Unix毫秒时间戳 |
| data.items[].updatedTime | string |  | 订单更新时间，Unix毫秒时间戳 |
| data.nextId | string |  | 下一页标识ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "items": [
      {
        "orderId": "ORD123456",
        "side": "sell",
        "token": "USDT",
        "fiat": "CNY",
        "price": "7.28",
        "amount": "728",
        "quantity": "100",
        "fee": "0",
        "counterparty": "UserA",
        "counterpartyRealName": "Lucia Fernandez",
        "status": "completed",
        "createdTime": "1740000000000",
        "updatedTime": "1740000001000"
      }
    ],
    "nextId": "ORD123455"
  }
}
```

## 获取订单详情

`GET /api/v3/p2p/order-info`

限频规则: 10次/秒/UID

权限: 统一账户P2P只读权限

获取指定P2P订单的详细信息，包括支付方式详情、买卖双方信息及订单状态。

Operation ID: `p2pOrderManagementGetOrderInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.orderId | string |  | 订单ID |
| data.side | string |  | 交易方向：<br><br>`buy` 买<br><br>`sell` 卖 |
| data.token | string |  | 加密货币 |
| data.fiat | string |  | 法币 |
| data.price | string |  | 成交单价 |
| data.quantity | string |  | 成交数量（加密货币） |
| data.amount | string |  | 成交金额（法币） |
| data.status | string |  | 订单状态：<br><br>`pending_payment` 待付款<br><br>`pending_release` 待放币<br><br>`completed` 已完成<br><br>`cancelled` 已取消<br><br>`in_appeal` 申诉中 |
| data.advId | string |  | 对应广告ID |
| data.remark | string |  | 广告备注 |
| data.orderCancelCountdown | string |  | 订单取消倒计时剩余时间，单位为秒 |
| data.fee | string |  | 手续费 |
| data.verifyCapital | string |  | 是否验资订单：<br><br>`yes` 验资单<br><br>`no` 非验资单 |
| data.payMethodDetail | object |  | 支付方式详情，仅非验资订单返回 |
| data.payMethodDetail.payMethodId | string |  | 支付方式ID |
| data.payMethodDetail.payMethodName | string |  | 支付方式名称 |
| data.payMethodDetail.payMethodUserName | string |  | 收款方用户名称 |
| data.payMethodDetail.postscript | string |  | 附言内容 |
| data.payMethodDetail.payMethodInfo | object[] |  | 支付方式信息 |
| data.payMethodDetail.payMethodInfo[].name | string |  | 字段名称 |
| data.payMethodDetail.payMethodInfo[].type | string |  | 字段类型：<br><br>`file` 图片<br><br>`number` 数字<br><br>`txt` 文本 |
| data.payMethodDetail.payMethodInfo[].value | string |  | 字段值 |
| data.sellUserInfo | object |  | 卖家详情 |
| data.sellUserInfo.nickName | string |  | 昵称 |
| data.sellUserInfo.realName | string |  | 真实姓名 |
| data.buyUserInfo | object |  | 买家详情 |
| data.buyUserInfo.nickName | string |  | 昵称 |
| data.buyUserInfo.realName | string |  | 真实姓名 |
| data.createdTime | string |  | 订单创建时间（ms） |
| data.updatedTime | string |  | 最近更新时间（ms） |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "orderId": "ORD123456",
    "side": "sell",
    "token": "USDT",
    "fiat": "CNY",
    "price": "7.28",
    "quantity": "100",
    "amount": "728",
    "status": "pending_release",
    "advId": "1234567890",
    "remark": "快速放币",
    "orderCancelCountdown": "600",
    "fee": "0",
    "verifyCapital": "no",
    "payMethodDetail": {
      "payMethodId": "1",
      "payMethodName": "支付宝",
      "payMethodUserName": "UserA",
      "postscript": "",
      "payMethodInfo": [
        {
          "name": "账号",
          "type": "txt",
          "value": "13800138000"
        }
      ]
    },
    "sellUserInfo": {
      "nickName": "MerchantA",
      "realName": "A"
    },
    "buyUserInfo": {
      "nickName": "UserA",
      "realName": "B"
    },
    "createdTime": "1740000000000",
    "updatedTime": "1740000001000"
  }
}
```

## 标记订单已付款（确认付款）

`POST /api/v3/p2p/order-pay`

限频规则: 10次/秒/UID

权限: 统一账户P2P读写权限

将P2P订单标记为已付款。买方完成付款后调用此接口通知卖方。

Operation ID: `p2pOrderManagementConfirmPayment`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | 操作结果 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## 释放资产（确认放币）

`POST /api/v3/p2p/order-release`

限频规则: 10次/秒/UID

权限: 统一账户提币权限

P2P出售订单中，卖方确认收款后调用此接口释放加密货币给买方。此接口需要配置提币IP白名单。

Operation ID: `p2pOrderManagementReleaseAsset`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | string |  | 操作结果 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": "success"
}
```

## 获取聊天列表

`GET /api/v3/p2p/chat-list`

限频规则: 10次/秒/UID<br/>权限: 统一账户 P2P 只读权限<br/><br/>按最后一条消息的时间从新到旧返回订单聊天。每笔订单创建时自动开启聊天。已知 `orderId` 时，可直接调用 `chat-messages` 或 `chat-send`。<br/><br/>默认查询最近 30 天。可查询近 90 天的数据，单次跨度不超过 30 天，超出范围返回 `60070`。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementGetChatList`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | 按最后一条消息的时间筛选。开始时间，Unix 毫秒时间戳。 |
| endTime | query | string |  | 按最后一条消息的时间筛选。结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认 10，最大 50。<br>默认: `10` |
| cursor | query | string |  | 首次查询时不传。查询下一页时，传入上次响应的 `cursor`。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.items | object[] |  | 订单聊天列表 |
| data.items[].orderId | string |  | 订单 ID，可用于查询或发送消息。 |
| data.items[].side | string |  | 当前账户的交易方向：`buy` 买入，`sell` 卖出。 |
| data.items[].orderStatus | string |  | 订单状态：`pending_payment` 待付款、`pending_release` 待放币、`completed` 已完成、`cancelled` 已取消、`in_appeal` 申诉中。 |
| data.items[].counterparty | string |  | 对手方昵称 |
| data.items[].unreadCount | integer |  | 未读消息数 |
| data.cursor | string |  | 下一页游标。为空表示没有下一页。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "items": [
      {
        "orderId": "1328765432109876543",
        "side": "sell",
        "orderStatus": "pending_release",
        "counterparty": "Lu***92",
        "unreadCount": 1
      }
    ],
    "cursor": ""
  }
}
```

## 获取聊天消息列表

`GET /api/v3/p2p/chat-messages`

限频规则: 10次/秒/UID<br/>权限: 统一账户 P2P 只读权限<br/><br/>按 `msgId` 降序查询订单聊天消息。所有订单状态均可查询，订单超过 90 天返回 `60080`。<br/><br/>增量轮询时，将上次最新消息的 `createdTime` 作为 `startTime`。结果包含该时间点，请按 `msgId` 去重。翻阅历史消息时不传 `startTime`，使用 `cursor` 分页。<br/><br/>默认查询最近 30 天。可查询近 90 天的数据，单次跨度不超过 30 天，超出范围返回 `60070`。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementGetChatMessages`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |
| startTime | query | string |  | 起始时间（含），Unix 毫秒时间戳。返回 `createdTime` 大于或等于该值的消息。 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳。 |
| limit | query | string |  | 每页条数，默认 10，最大 50。<br>默认: `10` |
| cursor | query | string |  | 首次查询时不传。查询下一页时，传入上次响应的 `cursor`。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.list | object[] |  | 消息列表 |
| data.list[].msgId | string |  | 消息 ID，在同一订单内递增。 |
| data.list[].orderId | string |  | 订单 ID |
| data.list[].contentSource | integer |  | 发送方：`1` 买家，`2` 卖家，`3` 客服。 |
| data.list[].senderNickName | string |  | 买卖双方的脱敏昵称或客服昵称。系统消息为空。 |
| data.list[].selfFlag | string |  | 是否由当前账户发送：`yes` 是，`no` 否。 |
| data.list[].contentType | integer |  | 消息类型：`1` 文本，`2` 图片，`3` 视频，`4` PDF。 |
| data.list[].content | string |  | 文本及系统消息返回文本。附件消息返回有效期为 1 小时的签名下载链接，过期后可调用 `download-file` 获取新链接。 |
| data.list[].createdTime | string |  | 消息创建时间，Unix 毫秒时间戳。 |
| data.cursor | string |  | 下一页游标。为空表示没有下一页。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "list": [
      {
        "msgId": "5021",
        "orderId": "1328765432109876543",
        "contentSource": 1,
        "senderNickName": "Lu***92",
        "selfFlag": "no",
        "contentType": 1,
        "content": "我已付款，请查收。",
        "createdTime": "1797998036445"
      }
    ],
    "cursor": ""
  }
}
```

## 上传聊天文件

`POST /api/v3/p2p/upload-file`

限频规则: 1次/秒/UID<br/>权限: 统一账户 P2P 读写权限<br/><br/>使用 `multipart/form-data` 上传附件。文件绑定当前 UID 和订单，上传后保留 24 小时。调用 `chat-send` 时将 `fileType` 作为 `msgType`、`filePath` 作为 `content`。发送成功后文件永久保存。<br/><br/>仅支持状态为 `pending_payment`、`pending_release` 或 `in_appeal` 的订单，其他状态返回 `60073`。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementUploadChatFile`

### 请求体（multipart/form-data）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |
| file | string | 是 | 文件名须带扩展名。JPG、JPEG、PNG 图片及 PDF 文档不超过 5 MB，MP4 视频不超过 10 MB。不支持的类型或大小返回 `60076`。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.filePath | string |  | 文件路径，作为 `chat-send` 的 `content` 传入。 |
| data.fileType | string |  | 文件类型：`image` 图片、`pdf` 文档、`video` 视频。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "filePath": "p2p/chat/123456789/1328765432109876543/3f2a9c.png",
    "fileType": "image"
  }
}
```

## 下载文件

`GET /api/v3/p2p/download-file`

限频规则: 1次/秒/UID<br/>权限: 统一账户 P2P 只读权限<br/><br/>获取聊天附件或订单收款二维码的签名下载链接。使用 HTTP GET 访问返回的链接，无需携带 API 签名请求头。链接有效期为 10 分钟，过期后请重新调用本接口。<br/><br/>`chat-messages` 返回的附件链接可直接使用 1 小时，过期后可凭 `msgId` 获取新链接。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementDownloadFile`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |
| msgId | query | string |  | 下载聊天附件时，传入 `chat-messages` 返回的消息 ID。 |
| paymentUrl | query | string |  | 下载收款二维码等支付方式文件时，传入支付方式中的文件链接。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.orderId | string |  | 订单 ID |
| data.fileType | string |  | `image` 图片、`pdf` 文档、`video` 视频。收款二维码固定为 `image`。 |
| data.fileName | string |  | 聊天附件的原始文件名，或系统生成的收款二维码文件名。 |
| data.fileSize | string |  | 文件大小，单位为字节。 |
| data.downloadUrl | string |  | 签名下载链接，有效期为 10 分钟。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "orderId": "1328765432109876543",
    "fileType": "image",
    "fileName": "transfer.jpg",
    "fileSize": "184233",
    "downloadUrl": "https://cdn.bitget.com/p2p/chat/transfer.jpg?sig=..."
  }
}
```

## 发送聊天消息

`POST /api/v3/p2p/chat-send`

限频规则: 5次/秒/UID<br/>权限: 统一账户 P2P 读写权限<br/><br/>向订单聊天发送文本或附件。同一订单每 5 分钟最多发送 60 条消息，超限返回 `60079`。<br/><br/>仅支持状态为 `pending_payment`、`pending_release` 或 `in_appeal` 的订单，其他状态返回 `60073`。<br/><br/>同一 UID 在 24 小时内重复提交相同的 `clientRequestId`，将返回首次发送结果。消息未通过内容检查时返回 `60078`，`msg` 包含规则类型。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementSendChatMessage`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |
| msgType | string | 是 | 消息类型：`text` 文本、`image` 图片、`pdf` 文档、`video` 视频。发送附件时须与 `upload-file` 返回的 `fileType` 一致。<br>枚举: `text`, `image`, `pdf`, `video` |
| content | string |  | `msgType=text` 时必填，长度为 1–1000 个字符。发送附件时传入 `upload-file` 返回的 `filePath`。 |
| clientRequestId | string |  | 自定义消息 ID，用于防止重复提交。同一 UID 下唯一，最长 32 位，仅支持字母和数字。 |

```json
{
  "orderId": "1328765432109876543",
  "msgType": "text",
  "content": "请发送付款凭证。",
  "clientRequestId": "ord1328765msg01"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.msgId | string |  | 消息 ID |
| data.orderId | string |  | 订单 ID |
| data.clientRequestId | string |  | 自定义消息 ID，未传时为空。 |
| data.createdTime | string |  | 消息创建时间，Unix 毫秒时间戳。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "msgId": "5022",
    "orderId": "1328765432109876543",
    "clientRequestId": "ord1328765msg01",
    "createdTime": "1797998040711"
  }
}
```

## 标记消息已读

`POST /api/v3/p2p/chat-read`

限频规则: 10次/秒/UID<br/>权限: 统一账户 P2P 读写权限<br/><br/>将指定订单中截至 `msgId`（含）的消息标记为已读。所有订单状态均可调用，已读位置只能前进，不能回退。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pOrderManagementMarkChatMessagesasRead`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |
| msgId | string |  | 截止消息 ID（含）。不传则标记至最新消息。 |

```json
{
  "orderId": "1328765432109876543",
  "msgId": "5021"
}
```

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.readUpTo | string |  | 当前已读到的消息 ID |
| data.unreadCount | string |  | 标记后剩余的未读消息数 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "readUpTo": "5021",
    "unreadCount": "0"
  }
}
```

## 获取当前商家账户信息

`GET /api/v3/p2p/user-info`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取当前商家的P2P账户信息，包括账户等级、交易统计数据和发布权益限制。

Operation ID: `p2pUserInfoGetUserInfo`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.uid | string |  | 账户ID |
| data.nickName | string |  | 昵称 |
| data.accountLevel | string |  | 账户等级：<br><br>`starter` 普通用户<br><br>`advanced` 进阶商家<br><br>`master` 顶级商家 |
| data.completedOrderNum | string |  | 交易总订单数 |
| data.positiveRate | string |  | 好评率，小数形式，如0.99代表99% |
| data.completedOrderNum30D | string |  | 30日成单 |
| data.completedRate30D | string |  | 30日成单率 |
| data.avgPayTime30D | string |  | 30日平均付款时长，单位为分钟 |
| data.avgReleaseTime30D | string |  | 30日平均放币时长，单位为分钟 |
| data.equityDetail | object |  | 权益详情 |
| data.equityDetail.maxAdvSellNum | string |  | 发布出售广告最大数量 |
| data.equityDetail.maxAdvSellLimit | string |  | 发布出售广告最大限额，单位为USDT |
| data.equityDetail.maxAdvBuyNum | string |  | 发布购买广告最大数量 |
| data.equityDetail.maxAdvBuyLimit | string |  | 发布购买广告最大限额，单位为USDT |
| data.equityDetail.totalMaxPendingOrder | string |  | 最大进行中订单数量 |
| data.equityDetail.advMaxPendingOrder | string |  | 单个广告下最大进行中订单数量 |
| data.registerTime | string |  | 注册时间，Unix毫秒时间戳 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "uid": "1234567890",
    "nickName": "MerchantA",
    "accountLevel": "advanced",
    "completedOrderNum": "500",
    "positiveRate": "0.99",
    "completedOrderNum30D": "50",
    "completedRate30D": "0.98",
    "avgPayTime30D": "3",
    "avgReleaseTime30D": "5",
    "equityDetail": {
      "maxAdvSellNum": "5",
      "maxAdvSellLimit": "100000",
      "maxAdvBuyNum": "5",
      "maxAdvBuyLimit": "100000",
      "totalMaxPendingOrder": "20",
      "advMaxPendingOrder": "5"
    },
    "registerTime": "1600000000000"
  }
}
```

## 获取支持交易的法币/数字币信息

`GET /api/v3/p2p/currencies`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取P2P交易支持的加密货币和法币列表，以及精度、价格限制和可用支付方式。

Operation ID: `p2pUserInfoGetCurrencies`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.tokenDetailList | object[] |  | 数字币列表 |
| data.tokenDetailList[].token | string |  | 加密货币，如 USDT |
| data.tokenDetailList[].precision | string |  | 小数位 |
| data.fiatDetailList | object[] |  | 法币列表 |
| data.fiatDetailList[].fiat | string |  | 法币，如 CNY |
| data.fiatDetailList[].precision | string |  | 小数位 |
| data.fiatDetailList[].floatRateMin | string |  | 最小浮动价格比率 |
| data.fiatDetailList[].floatRateMax | string |  | 最大浮动价格比率 |
| data.fiatDetailList[].fixedRateMin | string |  | 最小固定价格比率 |
| data.fiatDetailList[].fixedRateMax | string |  | 最大固定价格比率 |
| data.fiatDetailList[].adMinLimit | string |  | 广告最小限额 |
| data.fiatDetailList[].adMaxLimit | string |  | 广告最大限额 |
| data.fiatDetailList[].payMethods | object |  | 支付方式信息 |
| data.fiatDetailList[].payMethods.payMethodName | string |  | 支付方式名称 |
| data.fiatDetailList[].payMethods.iconUrl | string |  | 支付方式图标 |
| data.fiatDetailList[].payMethods.payMethodId | string |  | 支付方式ID |
| data.fiatDetailList[].withdrawalLimit | object |  | 提现限制（私有广告时需要） |
| data.fiatDetailList[].withdrawalLimit.withdrawLimitKey | string |  | 展示名，如 T+1 |
| data.fiatDetailList[].withdrawalLimit.withdrawLimitValue | string |  | 值，如 1 |
| data.fiatDetailList[].payTimeLimit | integer[] |  | 广告发布可选超时时间，如 [10, 20] |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": {
    "tokenDetailList": [
      {
        "token": "USDT",
        "precision": "2"
      }
    ],
    "fiatDetailList": [
      {
        "fiat": "CNY",
        "precision": "2",
        "floatRateMin": "0.8",
        "floatRateMax": "1.2",
        "fixedRateMin": "6.5",
        "fixedRateMax": "8.5",
        "adMinLimit": "100",
        "adMaxLimit": "1000000",
        "payMethods": {
          "payMethodName": "支付宝",
          "iconUrl": "https://example.com/icon.png",
          "payMethodId": "1"
        },
        "withdrawalLimit": {
          "withdrawLimitKey": "T+1",
          "withdrawLimitValue": "1"
        },
        "payTimeLimit": [
          10,
          20
        ]
      }
    ]
  }
}
```

## 获取当前账户支付方式

`GET /api/v3/p2p/pay-method`

限频: 10次/秒/UID

权限: 统一账户P2P只读权限

获取当前商家账号配置的支付方式，创建或更新广告时使用返回的ID。

Operation ID: `p2pUserInfoGetPayMethods`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  |  |
| data[].payMethodId | string |  | 支付方式ID |
| data[].payMethodName | string |  | 支付方式名称 |
| data[].payMethodUserName | string |  | 收款方用户名称 |
| data[].userPayMethodId | string |  | 用户支付方式ID |
| data[].payMethodInfo | object[] |  | 支付方式信息 |
| data[].payMethodInfo[].name | string |  | 字段名称 |
| data[].payMethodInfo[].type | string |  | 字段类型：<br><br>`file` 图片<br><br>`number` 数字<br><br>`txt` 文本 |
| data[].payMethodInfo[].value | string |  | 字段值 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1740000000000.0,
  "data": [
    {
      "payMethodId": "1",
      "payMethodName": "支付宝",
      "payMethodUserName": "UserA",
      "userPayMethodId": "101",
      "payMethodInfo": [
        {
          "name": "账号",
          "type": "txt",
          "value": "13800138000"
        }
      ]
    }
  ]
}
```

## 获取对手方信息

`GET /api/v3/p2p/counterparty-info`

限频规则: 10次/秒/UID<br/>权限: 统一账户 P2P 只读权限<br/><br/>通过 `orderId` 查询订单对手方的信息与交易统计。不支持通过 UID 查询。可查询进行中的订单及近 90 天的订单，超出范围返回 `60080`。<br/><br/>统计口径与 `user-info` 一致。不返回手机号、邮箱地址、银行卡号或证件号码。<br/><br/>仅限进阶及以上商家的母账户使用（`60051`）。无需提币权限或白名单。<br/><br/>Bitget 使用您配置的 P2P 聊天公钥加密响应中的敏感信息。您必须使用与该公钥配对的私钥解密这些信息。公钥配置方法请参阅 [P2P 聊天加密公钥配置与管理指南](https://www.bitget.com/zh-CN/support/articles/12560603903277)

Operation ID: `p2pUserInfoGetCounterpartyInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string | 是 | 订单 ID。当前账户须为该订单的买方或卖方。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.nickName | string |  | 对手方昵称 |
| data.realName | string |  | 对手方的 KYC 认证姓名。必须使用对应的私钥解密响应数据后才能读取。解密后的姓名与 `order-info` 中对手方的 `realName` 一致，可用于核对转账户名。 |
| data.role | string |  | 对手方角色：`buyer` 买方，`seller` 卖方。 |
| data.isMerchant | string |  | 是否为认证商家：`yes` 是，`no` 否。 |
| data.accountLevel | string |  | 账户等级：`starter` 普通用户，`advanced` 进阶商家，`master` 顶级商家。 |
| data.kycLevel | string |  | KYC 等级：`none` 未认证，`basic` 初级认证，`advanced` 高级认证。 |
| data.emailBound | string |  | 是否已绑定邮箱：`yes` 是，`no` 否。 |
| data.mobileBound | string |  | 是否已绑定手机：`yes` 是，`no` 否。 |
| data.completedOrderNum | string |  | 累计完成订单数 |
| data.completedOrderNum30D | string |  | 近 30 天成单数 |
| data.completedRate30D | string |  | 近 30 天成单率。`0.98` 表示 98%。 |
| data.avgPayTime30D | string |  | 近 30 天作为买方的平均付款时长，单位为分钟。 |
| data.avgReleaseTime30D | string |  | 近 30 天作为卖方的平均放币时长，单位为分钟。 |
| data.tradeVolume30D | string |  | 近 30 天成交量，单位为 USDT。 |
| data.positiveRate | string |  | 好评率。`0.99` 表示 99%。 |
| data.appealCount30D | string |  | 近 30 天参与的申诉次数 |
| data.firstTrade | string |  | 是否与当前账户首次交易：`yes` 是，`no` 否。 |
| data.registerTime | string |  | 注册时间，Unix 毫秒时间戳。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1797998050000.0,
  "data": {
    "nickName": "Lu***92",
    "realName": "Lucia Fernandez",
    "role": "buyer",
    "isMerchant": "yes",
    "accountLevel": "advanced",
    "kycLevel": "basic",
    "emailBound": "yes",
    "mobileBound": "yes",
    "completedOrderNum": "500",
    "completedOrderNum30D": "49",
    "completedRate30D": "0.98",
    "avgPayTime30D": "3",
    "avgReleaseTime30D": "5",
    "tradeVolume30D": "12000",
    "positiveRate": "0.99",
    "appealCount30D": "0",
    "firstTrade": "no",
    "registerTime": "1600000000000"
  }
}
```