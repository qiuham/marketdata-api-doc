---
exchange: bitget
source_url: https://www.bitget.com/docs/catalog/institutional-loan
api_type: REST
updated_at: 2026-12-30 19:07:37.369394
---

# Institutional Loan

Institutional lending (risk unit) APIs — bind UIDs, risk units, LTV, products, orders and repayments.

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `POST /api/v3/ins-loan/bind-uid` — Bind/Unbind UID to Risk Unit
- `GET /api/v3/ins-loan/ensure-coins-convert` — Get Margin Coin Info
- `GET /api/v3/ins-loan/ltv-convert` — Get LTV
- `GET /api/v3/ins-loan/ratio-config` — Get Real-Time Coin Ratios
- `GET /api/v3/ins-loan/default-ratio-config` — Get Coin Ratio Configuration
- `GET /api/v3/ins-loan/loan-order` — Get Loan Orders
- `GET /api/v3/ins-loan/product-infos` — Get Product Info
- `GET /api/v3/ins-loan/repaid-history` — Get Repayment Orders
- `GET /api/v3/ins-loan/risk-unit` — Get Risk Unit
- `GET /api/v3/ins-loan/symbols` — Get Trade Symbols
- `GET /api/v3/ins-loan/transfered` — Get Transferred Quantity
- `GET /api/v3/ins-loan/max-transferable` — Get Max Transferable Quantity

## Bind/Unbind UID to Risk Unit

`POST /api/v3/ins-loan/bind-uid`

Rate limit: 3/sec/UID<br/>Permission: UTA management (read or read/write)<br/><br/>Bind or unbind a sub-account UID. A risk unit supports up to 50 sub-accounts. Its designated lending sub-account cannot be unbound.<br/><br/>If you specify `riskUnitId`, call from the main account. Both `uid` and `riskUnitId` must identify its sub-accounts. Otherwise, call from the designated lending sub-account.<br/><br/>**Binding:** The sub-account must not belong to another risk unit. Before binding any sub-account, including a custody sub-account, the system switches it to multi-asset margin mode, enables automatic repayment, and selects all coins as collateral, in that order. Settings already in effect are skipped. If any change fails, binding fails.<br/><br/>**Unbinding:** The sub-account must belong to this risk unit and either have zero assets or belong to a risk unit with no outstanding or in-progress loan orders.

Operation ID: `institutionalLoanBindUid`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| riskUnitId | string |  | Risk Unit ID (Required for parent account calls, not required for risk unit account calls) |
| uid | string | 是 | Sub UID (limit 50 UIDs for one Risk Unit) |
| operate | string | 是 | `bind` Bind <br><br>`unbind` Unbind |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.riskUnitId | string |  | Risk Unit ID |
| data.uid | string |  | Bind or unbind the UID of the sub-account to the risk unit.<br><br>Bind: the UID and the riskUnitId belong to the same main account; the UID is not bound to other risk units.<br><br>Unbind: the API key for invoking the interface must be the UID of the exclusive sub-account for borrowing and lending within the main account or the risk unit; the UID is within the risk unit and is not equal to the riskUnitId; the assets of the UID are zero, or there are no outstanding or in-transit borrowing and lending orders for the riskUnitId. |
| data.operate | string |  | `bind` Bind <br><br>`unbind` Unbind |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1745725444960,
  "data": {
    "riskUnitId": "12345678",
    "uid": "12345678",
    "operate": "bind"
  }
}
```

## Get Margin Coin Info

`GET /api/v3/ins-loan/ensure-coins-convert`

Rate limit: 3/sec/UID

Get Margin Coin Info

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetMarginCoinInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | Product Id |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | Product Id |
| data.coinInfo | object[] |  | Spot margin coin |
| data.coinInfo[].coin | string |  | Margin coin |
| data.coinInfo[].convertRatio | string |  | Margin coin convert ratio |
| data.coinInfo[].maxConvertValue | string |  | Maximum convert value (USDT) |
| data.coinInfo[].convertRatioList | object[] |  | Tiered conversion rate |
| data.coinInfo[].convertRatioList[].ladder | string |  | Ladder |
| data.coinInfo[].convertRatioList[].convertRatio | string |  | Margin coin convert ratio |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697581815,
  "data": {
    "productId": "xxxxxxxx",
    "coinInfo": [
      {
        "coin": "USDC",
        "convertRatio": "1",
        "maxConvertValue": "1000",
        "convertRatioList": [
          {
            "ladder": "0-100000000",
            "convertRatio": "1"
          },
          {
            "ladder": "100000000-200000000",
            "convertRatio": "0.99"
          }
        ]
      },
      {
        "coin": "USDT",
        "convertRatio": "1",
        "maxConvertValue": "1000",
        "convertRatioList": [
          {
            "ladder": "0-100000000",
            "convertRatio": "1"
          },
          {
            "ladder": "100000000-200000000",
            "convertRatio": "0.99"
          }
        ]
      }
    ]
  }
}
```

## Get LTV

`GET /api/v3/ins-loan/ltv-convert`

Rate limit: 3/sec/UID<br/>Permission: UTA management (read or read/write)<br/>Update frequency: Once per second<br/><br/>Query the loan-to-value ratio (LTV) and maintenance margin of a risk unit. Omit `riskUnitId` when calling from the designated lending sub-account. When calling from the main account, set `riskUnitId` to the UID of the designated lending sub-account.

Operation ID: `institutionalLoanGetLTV`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| riskUnitId | query | string |  | Risk Unit ID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.ltv | string |  | Loan-to-value ratio. For HFT: (outstanding principal + interest) ÷ (total risk unit asset value − total maintenance margin). |
| data.subAccountUids | string[] |  | Sub-accounts user ID in Risk Unit |
| data.usdtBalance | string |  | Total assets (margin coins converted to USDT) |
| data.unpaidUsdtAmount | string |  | Total debt (converted to USDT) |
| data.mm | string |  | Maintenance margin in USDT. For HFT, the minimum margin needed to maintain the risk unit’s current positions, for example `23425.34`. For Hedge, returns `0`. |
| data.unpaidInfo | object[] |  | Debt details |
| data.unpaidInfo[].coin | string |  | Coin |
| data.unpaidInfo[].unpaidQty | string |  | Unpaid principle |
| data.unpaidInfo[].unpaidInterest | string |  | Unpaid interest |
| data.balanceInfo | object[] |  | Asset details |
| data.balanceInfo[].coin | string |  | Margin coin |
| data.balanceInfo[].price | string |  | Margin coin price |
| data.balanceInfo[].amount | string |  | Margin coin equity |
| data.balanceInfo[].convertedUsdtAmount | string |  | Margin conversion amount (converted to USDT) |
| data.delta | string |  | Current risk unit Delta (Hedge only; empty for HFT) |
| data.leverageRatio | string |  | Current position leverage ratio (Hedge only; empty for HFT) |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "ltv": "0.6667",
    "subAccountUids": [
      "xxxxxxxxxx",
      "xxxxxxxxxx"
    ],
    "usdtBalance": "1223",
    "unpaidUsdtAmount": "1.12",
    "mm": "0",
    "unpaidInfo": [
      {
        "coin": "USDT",
        "unpaidQty": "12",
        "unpaidInterest": "1.2"
      }
    ],
    "balanceInfo": [
      {
        "coin": "USDT",
        "price": "12",
        "amount": "1.2",
        "convertedUsdtAmount": "12"
      }
    ],
    "delta": "0.375",
    "leverageRatio": "1.38"
  }
}
```

## Get Real-Time Coin Ratios

`GET /api/v3/ins-loan/ratio-config`

Get the current Coin Ratio and concentration for each coin held by the risk unit. For mapped coins, only the primary coin is returned. Data may lag by a few seconds.<br/><br/>If you omit `riskUnitId`, call from the designated institutional lending account. If you specify `riskUnitId`, call from the main account and supply the UID of the designated lending account.<br/><br/>No data is returned for HFT risk units or risk units without a current institutional loan.

Operation ID: `institutionalLoanGetRealTimeCoinRatios`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| riskUnitId | query | string |  | Risk unit ID (the UID of its designated institutional lending account). Required when calling from the main account. Omit when calling from the designated lending account. |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].coin | string |  | Coin symbol. |
| data[].coinRatio | string |  | Current Coin Ratio for this coin. |
| data[].concentration | string |  | Current concentration as a decimal. For example, `0.545` means 54.5%. |
| data[].rwaStatus | string |  | Current trading session for a real-world asset (RWA). Omitted for non-RWA coins. |
| data[].coinDeltaValue | string |  | Net position value multiplied by the Coin Ratio. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1700000000000.0,
  "data": [
    {
      "coin": "NVDA",
      "coinRatio": "4.0",
      "concentration": "0.545",
      "rwaStatus": "closed",
      "coinDeltaValue": "1200"
    },
    {
      "coin": "BTC",
      "coinRatio": "1.0",
      "concentration": "0.320",
      "coinDeltaValue": "5600"
    }
  ]
}
```

## Get Coin Ratio Configuration

`GET /api/v3/ins-loan/default-ratio-config`

Get the default configuration and all enabled Coin Ratio configurations in one request. No parameters are required. Find the coin in `configList[].coinList` and use the settings for that group. If no group contains the coin, use `default`.

Operation ID: `institutionalLoanGetCoinRatioConfiguration`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.default | object |  | Fallback for coins without a specific configuration. |
| data.default.ratingCoefficient | string |  | Coefficient based on the collateral rating of the coin. |
| data.default.concentrationTiers | object[] |  | Concentration ranges and their weights. |
| data.default.concentrationTiers[].from | string |  | Lower bound of the concentration tier. |
| data.default.concentrationTiers[].to | string |  | Upper bound of the concentration tier. |
| data.default.concentrationTiers[].weight | string |  | Weight for this tier. |
| data.default.rwaWeights | object |  | Session weights apply only to RWA coins. Pre-market, regular, and after-hours sessions share the same trading-day weight. Overnight and non-trading days use separate weights. |
| data.default.rwaWeights.preMarket | string |  | Pre-market weight. |
| data.default.rwaWeights.inTrading | string |  | Regular trading hours weight. |
| data.default.rwaWeights.postMarket | string |  | After-hours weight. |
| data.default.rwaWeights.overnight | string |  | Overnight trading weight. |
| data.default.rwaWeights.closed | string |  | Weight when the market is closed. |
| data.configList | object[] |  | Enabled configurations grouped by coin list. |
| data.configList[].coinList | string[] |  | Coins that share this configuration. |
| data.configList[].ratingCoefficient | string |  | Coefficient based on the collateral rating of the coin. |
| data.configList[].concentrationTiers | object[] |  | Concentration ranges and their weights. |
| data.configList[].concentrationTiers[].from | string |  | Lower bound of the concentration tier. |
| data.configList[].concentrationTiers[].to | string |  | Upper bound of the concentration tier. |
| data.configList[].concentrationTiers[].weight | string |  | Weight for this tier. |
| data.configList[].rwaWeights | object |  | Session weights apply only to RWA coins. Pre-market, regular, and after-hours sessions share the same trading-day weight. Overnight and non-trading days use separate weights. |
| data.configList[].rwaWeights.preMarket | string |  | Pre-market weight. |
| data.configList[].rwaWeights.inTrading | string |  | Regular trading hours weight. |
| data.configList[].rwaWeights.postMarket | string |  | After-hours weight. |
| data.configList[].rwaWeights.overnight | string |  | Overnight trading weight. |
| data.configList[].rwaWeights.closed | string |  | Weight when the market is closed. |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1700000000000.0,
  "data": {
    "default": {
      "ratingCoefficient": "1.0",
      "concentrationTiers": [
        {
          "from": "0",
          "to": "0.20",
          "weight": "1.0"
        },
        {
          "from": "0.20",
          "to": "0.50",
          "weight": "1.5"
        },
        {
          "from": "0.50",
          "to": "1.00",
          "weight": "2.0"
        }
      ],
      "rwaWeights": {
        "preMarket": "1.0",
        "inTrading": "1.0",
        "postMarket": "1.0",
        "overnight": "1.5",
        "closed": "2.0"
      }
    },
    "configList": [
      {
        "coinList": [
          "NVDA",
          "BTC"
        ],
        "ratingCoefficient": "2.0",
        "concentrationTiers": [
          {
            "from": "0",
            "to": "0.20",
            "weight": "1.0"
          },
          {
            "from": "0.20",
            "to": "0.50",
            "weight": "1.5"
          },
          {
            "from": "0.50",
            "to": "1.00",
            "weight": "2.0"
          }
        ],
        "rwaWeights": {
          "preMarket": "1.0",
          "inTrading": "1.0",
          "postMarket": "1.0",
          "overnight": "1.5",
          "closed": "2.0"
        }
      },
      {
        "coinList": [
          "ETH",
          "SOL"
        ],
        "ratingCoefficient": "1.5",
        "concentrationTiers": [
          {
            "from": "0",
            "to": "0.20",
            "weight": "1.0"
          },
          {
            "from": "0.20",
            "to": "0.50",
            "weight": "1.5"
          },
          {
            "from": "0.50",
            "to": "1.00",
            "weight": "2.0"
          }
        ],
        "rwaWeights": {
          "preMarket": "1.0",
          "inTrading": "1.0",
          "postMarket": "1.0",
          "overnight": "1.5",
          "closed": "2.0"
        }
      }
    ]
  }
}
```

## Get Loan Orders

`GET /api/v3/ins-loan/loan-order`

Rate limit: 3/sec/UID

Get Loan Orders

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetLoanOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string |  | Loan order id. If not passed, then return all orders, sort by `loanTime` in descend |
| startTime | query | string |  | The start timestamp (ms) |
| endTime | query | string |  | The end timestamp (ms) |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  | Loan details |
| data[].orderId | string |  | Loan order ID |
| data[].orderProductId | string |  | Product Id |
| data[].uid | string |  | The designated UID that is used to bind INS loan product, loan and repayment |
| data[].loanTime | string |  | Loan timestamp, in milliseconds |
| data[].loanCoin | string |  | Loan coin |
| data[].loanAmount | string |  | Loan amount |
| data[].unpaidAmount | string |  | Unpaid principal |
| data[].unpaidInterest | string |  | Unpaid interest |
| data[].repaidAmount | string |  | Repaid principal |
| data[].repaidInterest | string |  | Repaid interest |
| data[].reserve | string |  | Reserve amount |
| data[].status | string |  | Not paid off `not_paid_off`;<br><br>Paid off `paid_off` |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": [
    {
      "orderId": "xxxxxxx",
      "orderProductId": "xxxxxx",
      "uid": "xxxxxx",
      "loanTime": "1713645576789",
      "loanCoin": "USDT",
      "loanAmount": "8400",
      "unpaidAmount": "8400",
      "unpaidInterest": "0",
      "repaidAmount": "1",
      "repaidInterest": "1.1",
      "reserve": "168",
      "status": "not_paid_off"
    }
  ]
}
```

## Get Product Info

`GET /api/v3/ins-loan/product-infos`

Rate limit: 3/sec/UID

Get Product Info

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetProductInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | Product Id |
| clientType | query | string |  | Client type: Hedge/HFT |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | Product Id |
| data.leverage | string |  | The maximum leverage for this loan product. 2x/4x |
| data.supportUsdtContract | string |  | Whether USDT-M Futures are supported. YES/NO |
| data.supportCoinContract | string |  | Whether Coin-M Futures are supported. YES/NO |
| data.supportUsdcContract | string |  | Whether USDC-M Futures are supported. YES/NO |
| data.transferLine | string |  | Restrict line for transfer, eg: 0.6667 |
| data.spotBuyLine | string |  | Restrict line for Spot buy, eg: 0.8 |
| data.usdtContractOpenLine | string |  | Restrict line for USDT-M Futures open position, eg: 0.8 |
| data.coinContractOpenLine | string |  | Restrict line for Coin-M Futures open position, eg: 0.8 |
| data.usdcContractOpenLine | string |  | Restrict line for USDC-M Futures open position, eg: 0.8 |
| data.liquidationLine | string |  | Line for liquidation, eg: 0.9 |
| data.stopLiquidationLine | string |  | Line for stop liquidation, eg: 0.75 |
| data.deltaThreshold | string |  | Delta exceed threshold (Hedge only), eg: 0.5 |
| data.leverageThreshold | string |  | Position leverage ratio threshold (Hedge only), eg: 5 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697573019,
  "data": {
    "productId": "xxxxxxxx",
    "leverage": "2",
    "supportUsdtContract": "YES",
    "supportCoinContract": "YES",
    "supportUsdcContract": "YES",
    "transferLine": "0.6667",
    "spotBuyLine": "0.8",
    "usdtContractOpenLine": "0.8",
    "coinContractOpenLine": "0.8",
    "usdcContractOpenLine": "0.8",
    "liquidationLine": "0.9",
    "stopLiquidationLine": "0.75",
    "deltaThreshold": "0.5",
    "leverageThreshold": "5"
  }
}
```

## Get Repayment Orders

`GET /api/v3/ins-loan/repaid-history`

Rate limit: 3/sec/UID

Get Repayment Orders

- By default, query the data of the past two years.

- At most, support querying the data of the past two years.

- Only display the data of successfully repaid orders.

- Only display the repayment orders under the unified account. The orders under the spot account can be queried through the v2 version.

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetRepaymentOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | The start timestamp (ms) |
| endTime | query | string |  | The end timestamp (ms) |
| limit | query | string |  | Limit default 100; max 100 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  | Repayment orders |
| data[].repayOrderId | string |  | Repaid order ID |
| data[].repaidTime | string |  | Repaid timestamp (ms) |
| data[].coin | string |  | Repaid coin |
| data[].repayAmount | string |  | Repaid principle |
| data[].repayInterest | string |  | Repaid interest |
| data[].repayType | string |  | Repaid type: `all` All repayment; `part` partial repayment |
| data[].businessType | string |  | Business type: `normal` normal repayment; `liquidation` repaid by liquidation |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": [
    {
      "repayOrderId": "xxxxxxx",
      "businessType": "liquidation",
      "repayType": "part",
      "repaidTime": "1745654869294",
      "coin": "USDT",
      "repayAmount": "5092.45423168",
      "repayInterest": "0"
    },
    {
      "repayOrderId": "xxxxxxx",
      "businessType": "normal",
      "repayType": "all",
      "repaidTime": "1713645576789",
      "coin": "USDT",
      "repaidAmount": "1",
      "repaidInterest": "1.1"
    }
  ]
}
```

## Get Risk Unit

`GET /api/v3/ins-loan/risk-unit`

Rate limit: 3/sec/UID

Get Risk Unit, only the parent account API Key can use this endpoint

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetRiskUnit`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.riskUnitId | string[] |  | All risk unit IDs, i.e. the loan disbursement account UIDs of all risk units |
| data.riskUnitList | object[] |  | Risk unit list |
| data.riskUnitList[].unitId | string |  | Risk unit ID (loan disbursement account UID) |
| data.riskUnitList[].clientType | string |  | Client type: Hedge/HFT |
| data.riskUnitList[].loanTradingAccountUids | string[] |  | Loan trading account UIDs in the risk unit |
| data.riskUnitList[].fundCustodySubAccountUids | string[] |  | Custody sub-account UIDs in the risk unit |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1745725444960,
  "data": {
    "riskUnitId": [
      "1222222222",
      "1222222223"
    ],
    "riskUnitList": [
      {
        "unitId": "1222222222",
        "clientType": "HFT",
        "loanTradingAccountUids": [
          "3333333331",
          "3333333332"
        ],
        "fundCustodySubAccountUids": [
          "4444444441"
        ]
      },
      {
        "unitId": "1222222223",
        "clientType": "Hedge",
        "loanTradingAccountUids": [
          "3333333333"
        ],
        "fundCustodySubAccountUids": [
          "4444444442",
          "4444444443"
        ]
      }
    ]
  }
}
```

## Get Trade Symbols

`GET /api/v3/ins-loan/symbols`

Rate limit: 3/sec/UID

Get Trade Symbols

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetTradeSymbols`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | Product Id |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | Product Id |
| data.spotSymbols | string[] |  | Spot trading pairs |
| data.marginLeverage | string |  | The allowable maximum leverage for Spot margin trading |
| data.usdtContractLeverage | string |  | The allowed default leverage for USDT-M Futures |
| data.coinContractLeverage | string |  | The allowed default leverage for Coin-M Futures |
| data.usdcContractLeverage | string |  | The allowed default leverage for USDC-M Futures |
| data.usdtContractSymbols | object[] |  | USDT-M Futures Object <br><br>If `supportUsdtContract`=`NO`, then it returns "[]" <br><br>If there are whitelist symbols, it returns those whitelist data |
| data.usdtContractSymbols[].symbol | string |  | Symbol name |
| data.usdtContractSymbols[].leverage | string |  | Maximum leverage |
| data.coinContractSymbols | object[] |  | Coin-M Futures Object <br><br>If `supportCoinContract`=`NO`, then it returns "[]" <br><br>If there are whitelist symbols, it returns those whitelist data |
| data.coinContractSymbols[].symbol | string |  | Symbol name |
| data.coinContractSymbols[].leverage | string |  | Maximum leverage |
| data.usdcContractSymbols | object[] |  | USDC-M Futures Object <br><br>If `supportUsdcContract`=`NO`, then it returns "[]" <br><br>If there are whitelist symbols, it returns those whitelist data |
| data.usdcContractSymbols[].symbol | string |  | Symbol name |
| data.usdcContractSymbols[].leverage | string |  | Maximum leverage |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "productId": "xxxxxxxx",
    "spotSymbols": [
      "USDCUSDT",
      "BTCUSDT",
      "ETHUSDT",
      "BGBUSDT"
    ],
    "marginLeverage": "",
    "usdtContractLeverage": "3",
    "coinContractLeverage": "3",
    "usdcContractLeverage": "3",
    "usdtContractSymbols": [
      {
        "symbol": "BTCUSDT",
        "leverage": "15"
      },
      {
        "symbol": "ETHUSDT",
        "leverage": "5"
      }
    ],
    "coinContractSymbols": [],
    "usdcContractSymbols": [
      {
        "symbol": "BTCUSD",
        "leverage": "5"
      }
    ]
  }
}
```

## Get Transferred Quantity

`GET /api/v3/ins-loan/transfered`

Rate limit: 3/sec/UID<br/>Permission: UTA management (read or read/write)<br/><br/>Get the amount that can be transferred out of a risk unit.

Operation ID: `institutionalLoanGetTransferredQuantity`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| userId | query | string |  | User Id (Master account or sub-accounts) |
| coin | query | string | 是 | Coin |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.coin | string |  | Coin name |
| data.transfered | string |  | Quantity available to transfer out of the risk unit. |
| data.userId | string |  | User Id |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "coin": "USDT",
    "transfered": "1223",
    "userId": "xxxxxxxxxx"
  }
}
```

## Get Max Transferable Quantity

`GET /api/v3/ins-loan/max-transferable`

Rate limit: 3/sec/UID

Get the maximum transferable quantity out of a UTA account in a risk unit. Only the parent account of the transfer-out account, or a UID within the risk unit, can call this endpoint.

The result only reflects the institutional loan limit. Transfers out of / into a custody sub-account may be subject to additional limits from the custody channel, which must be applied on top of this result.

- Rate limit: 3/sec/UID

- Permission: UTA mgt. (read)

Operation ID: `institutionalLoanGetMaxTransferable`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| fromUserId | query | string |  | Transfer-out UID<br><br>Required when called by the parent account; not required when called by a sub-account UID (only its own quantity can be queried)<br><br>Only supports querying the transfer-out quantity of UTA accounts within a risk unit |
| toUserId | query | string | 是 | Transfer-in UID |
| inAccountType | query | string | 是 | Transfer-in account type<br><br>`spot` Funding account<br><br>`uta` Unified account<br><br>`p2p` OTC account |
| coin | query | string | 是 | Coin name, e.g. USDT |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.coin | string |  | Coin name |
| data.maxTransfer | string |  | Max transferable quantity (without UTA borrowing)<br><br>Within the same risk unit, from the loan group to a custody sub-account: institutional loan net-value transferable quantity |
| data.borrowMaxTransfer | string |  | Max transferable quantity with UTA borrowing<br><br>Within the same risk unit, from the loan group to a custody sub-account: always `0` (borrowing transfer not supported) |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1764662400000.0,
  "data": {
    "coin": "USDT",
    "maxTransfer": "15000000",
    "borrowMaxTransfer": "0"
  }
}
```


---

机构借贷（风险单元）接口 — UID 绑定、风险单元、风险率、产品、借贷订单与还款。

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `POST /api/v3/ins-loan/bind-uid` — 绑定/解绑UID
- `GET /api/v3/ins-loan/ensure-coins-convert` — 查询保证金币种信息
- `GET /api/v3/ins-loan/ltv-convert` — 查询风险率
- `GET /api/v3/ins-loan/ratio-config` — 查询实时 Coin Ratio
- `GET /api/v3/ins-loan/default-ratio-config` — 查询 Coin Ratio 配置
- `GET /api/v3/ins-loan/loan-order` — 查询借贷订单信息
- `GET /api/v3/ins-loan/product-infos` — 查询产品信息
- `GET /api/v3/ins-loan/repaid-history` — 查询还款订单信息
- `GET /api/v3/ins-loan/risk-unit` — 查询风险单元
- `GET /api/v3/ins-loan/symbols` — 查询支持交易对信息
- `GET /api/v3/ins-loan/transfered` — 查询可划出金额
- `GET /api/v3/ins-loan/max-transferable` — 查询风险单元可转出数量

## 绑定/解绑UID

`POST /api/v3/ins-loan/bind-uid`

限频规则: 3次/秒/UID<br/>权限：统一账户管理只读或读写权限<br/><br/>将子账户 UID 绑定至风险单元或解除绑定。每个风险单元最多支持 50 个子账户，借贷专属子账户不可解绑。<br/><br/>传入 `riskUnitId` 时，须由母账户调用，`uid` 和 `riskUnitId` 均须为该母账户下的子账户 UID。不传时，须由借贷专属子账户调用。<br/><br/>**绑定**：子账户不能已绑定至其他风险单元。绑定前，系统依次将待绑定子账户（含资金托管子账户）切换为多币种保证金模式、开启自动还币、将全部币种设为抵押品。已符合要求的设置会跳过，任一项切换失败则绑定失败。<br/><br/>**解绑**：子账户须属于该风险单元，且满足以下任一条件：子账户资产为零，或该风险单元没有未结清或在途的借贷订单。

Operation ID: `institutionalLoanBindUid`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| riskUnitId | string |  | 风险单元ID，即借贷专属子账户UID |
| uid | string | 是 | 绑定或解绑到风险单元的子账户UID |
| operate | string | 是 | bind 绑定 <br><br>unbind 解绑 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.riskUnitId | string |  | 风险单元ID，即借贷专属子账户UID |
| data.uid | string |  | 绑定或解绑到风险单元的子账户UID<br><br>绑定：uid 和riskUnitId 同归属一个主账户；uid 未绑定到其他风险单元；<br><br>解绑：调用接口的API key必须为主账户或风险单元内借贷专属子账户UID；uid 在风险单元内且不等于riskUnitId；uid 资产为零 或 riskUnitId 无未结清或在途的借贷订单 |
| data.operate | string |  | bind 绑定 <br><br>unbind 解绑 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1745725444960,
  "data": {
    "riskUnitId": "12345678",
    "uid": "12345678",
    "operate": "bind"
  }
}
```

## 查询保证金币种信息

`GET /api/v3/ins-loan/ensure-coins-convert`

限频规则: 3次/秒/UID

查询保证金币种信息

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetMarginCoinInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | 产品ID，保证唯一性 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | 产品ID |
| data.coinInfo | object[] |  | 保证金币种信息 |
| data.coinInfo[].coin | string |  | 保证金币种 |
| data.coinInfo[].convertRatio | string |  | 保证金折算率 |
| data.coinInfo[].maxConvertValue | string |  | 最大折算金额（USDT） |
| data.coinInfo[].convertRatioList | object[] |  | 阶梯折算率 |
| data.coinInfo[].convertRatioList[].ladder | string |  | 阶梯上下限 |
| data.coinInfo[].convertRatioList[].convertRatio | string |  | 折算率 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697581815,
  "data": {
    "productId": "xxxxxxxx",
    "coinInfo": [
      {
        "coin": "USDC",
        "convertRatio": "1",
        "maxConvertValue": "1000",
        "convertRatioList": [
          {
            "ladder": "0-100000000",
            "convertRatio": "1"
          },
          {
            "ladder": "100000000-200000000",
            "convertRatio": "0.99"
          }
        ]
      },
      {
        "coin": "USDT",
        "convertRatio": "1",
        "maxConvertValue": "1000",
        "convertRatioList": [
          {
            "ladder": "0-100000000",
            "convertRatio": "1"
          },
          {
            "ladder": "100000000-200000000",
            "convertRatio": "0.99"
          }
        ]
      }
    ]
  }
}
```

## 查询风险率

`GET /api/v3/ins-loan/ltv-convert`

限频规则: 3次/秒/UID<br/>权限：统一账户管理只读或读写权限<br/>更新频率：每秒一次<br/><br/>查询风险单元的风险率（LTV）及维持保证金。不传 `riskUnitId` 时须由借贷专属子账户调用；传入时须由母账户调用，参数值为借贷专属子账户 UID。

Operation ID: `institutionalLoanGetLTV`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| riskUnitId | query | string |  | 风险单元内，借贷专属子账户UID |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.ltv | string |  | 风险率。HFT 风险率 =（未还本金 + 利息）÷（风险单元资产总值 − 总维持保证金）。 |
| data.subAccountUids | string[] |  | 绑定机构借贷产品的风险单元的子账号UID，包括借贷专属子账户 |
| data.usdtBalance | string |  | 总资产(保证金币种资产折算为USDT资产)，小数点后8位，截位取值 |
| data.unpaidUsdtAmount | string |  | 总负债 (USDT) |
| data.mm | string |  | 维持保证金（USDT）。HFT 风险单元返回维持当前仓位所需的最低保证金，例如 `23425.34`；Hedge 风险单元返回 `0`。 |
| data.unpaidInfo | object[] |  | 负债明细 |
| data.unpaidInfo[].coin | string |  | 币种 |
| data.unpaidInfo[].unpaidQty | string |  | 未还本金，小数点后8位，截位取值 |
| data.unpaidInfo[].unpaidInterest | string |  | 未还利息，小数点后8位，截位取值 |
| data.balanceInfo | object[] |  | 资产明细 |
| data.balanceInfo[].coin | string |  | 保证金币种 |
| data.balanceInfo[].price | string |  | 保证金币种价格 |
| data.balanceInfo[].amount | string |  | 保证金权益，小数点后8位，截位取值 |
| data.balanceInfo[].convertedUsdtAmount | string |  | 保证金折算金额(USDT)小数点后8位，截位取值 |
| data.delta | string |  | 当前风险单元 Delta 值（仅 Hedge 用户返回值；HFT 用户返回空） |
| data.leverageRatio | string |  | 当前仓位杠杆倍数（仅 Hedge 用户返回值；HFT 用户返回空） |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "ltv": "0.6667",
    "subAccountUids": [
      "xxxxxxxxxx",
      "xxxxxxxxxx"
    ],
    "usdtBalance": "1223",
    "unpaidUsdtAmount": "1.12",
    "mm": "0",
    "unpaidInfo": [
      {
        "coin": "USDT",
        "unpaidQty": "12",
        "unpaidInterest": "1.2"
      }
    ],
    "balanceInfo": [
      {
        "coin": "USDT",
        "price": "12",
        "amount": "1.2",
        "convertedUsdtAmount": "12"
      }
    ],
    "delta": "0.375",
    "leverageRatio": "1.38"
  }
}
```

## 查询实时 Coin Ratio

`GET /api/v3/ins-loan/ratio-config`

查询风险单元持有的各币种的实时 Coin Ratio 和集中度。存在币种映射关系时，仅返回主币种的明细。数据可能有数秒延迟。<br/><br/>不传 `riskUnitId` 时，须由机构借贷配资放贷账户调用。传入 `riskUnitId` 时，须由母账户调用，参数值为配资放贷账户的 UID。<br/><br/>若风险单元类型为 HFT，或该风险单元当前没有机构借贷，则不返回数据。

Operation ID: `institutionalLoanGetRealTimeCoinRatios`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| riskUnitId | query | string |  | 风险单元 ID，即该风险单元的机构借贷配资放贷账户 UID。母账户调用时必填，配资放贷账户查询自身时不传。 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object[] |  |  |
| data[].coin | string |  | 币种名称。 |
| data[].coinRatio | string |  | 该币种当前的 Coin Ratio。 |
| data[].concentration | string |  | 当前集中度，以小数表示。例如 `0.545` 表示 54.5%。 |
| data[].rwaStatus | string |  | 当前 RWA 交易时段状态。仅 RWA 币种返回此字段，非 RWA 币种不返回。 |
| data[].coinDeltaValue | string |  | 净头寸价值 × Coin Ratio。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1700000000000.0,
  "data": [
    {
      "coin": "NVDA",
      "coinRatio": "4.0",
      "concentration": "0.545",
      "rwaStatus": "closed",
      "coinDeltaValue": "1200"
    },
    {
      "coin": "BTC",
      "coinRatio": "1.0",
      "concentration": "0.320",
      "coinDeltaValue": "5600"
    }
  ]
}
```

## 查询 Coin Ratio 配置

`GET /api/v3/ins-loan/default-ratio-config`

一次返回默认配置和所有已启用的 Coin Ratio 配置，无需传入参数。在 `configList[].coinList` 中查找目标币种，使用该组的配置。若没有匹配的币种，则使用 `default`。

Operation ID: `institutionalLoanGetCoinRatioConfiguration`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer (int64) |  |  |
| data | object |  |  |
| data.default | object |  | 没有单独配置的币种使用此默认配置。 |
| data.default.ratingCoefficient | string |  | 根据币种抵押品等级确定的评级系数。 |
| data.default.concentrationTiers | object[] |  | 集中度档位及对应权重。 |
| data.default.concentrationTiers[].from | string |  | 集中度档位下限。 |
| data.default.concentrationTiers[].to | string |  | 集中度档位上限。 |
| data.default.concentrationTiers[].weight | string |  | 该档位的集中度权重。 |
| data.default.rwaWeights | object |  | 仅适用于 RWA 币种。盘前、盘中、盘后使用相同的交易日非夜盘权重，夜盘和休市分别使用交易日夜盘权重和非交易日权重。 |
| data.default.rwaWeights.preMarket | string |  | 盘前权重。 |
| data.default.rwaWeights.inTrading | string |  | 盘中权重。 |
| data.default.rwaWeights.postMarket | string |  | 盘后权重。 |
| data.default.rwaWeights.overnight | string |  | 夜盘权重。 |
| data.default.rwaWeights.closed | string |  | 休市权重。 |
| data.configList | object[] |  | 已启用的币种配置组。 |
| data.configList[].coinList | string[] |  | 共用该组配置的所有币种。 |
| data.configList[].ratingCoefficient | string |  | 根据币种抵押品等级确定的评级系数。 |
| data.configList[].concentrationTiers | object[] |  | 集中度档位及对应权重。 |
| data.configList[].concentrationTiers[].from | string |  | 集中度档位下限。 |
| data.configList[].concentrationTiers[].to | string |  | 集中度档位上限。 |
| data.configList[].concentrationTiers[].weight | string |  | 该档位的集中度权重。 |
| data.configList[].rwaWeights | object |  | 仅适用于 RWA 币种。盘前、盘中、盘后使用相同的交易日非夜盘权重，夜盘和休市分别使用交易日夜盘权重和非交易日权重。 |
| data.configList[].rwaWeights.preMarket | string |  | 盘前权重。 |
| data.configList[].rwaWeights.inTrading | string |  | 盘中权重。 |
| data.configList[].rwaWeights.postMarket | string |  | 盘后权重。 |
| data.configList[].rwaWeights.overnight | string |  | 夜盘权重。 |
| data.configList[].rwaWeights.closed | string |  | 休市权重。 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1700000000000.0,
  "data": {
    "default": {
      "ratingCoefficient": "1.0",
      "concentrationTiers": [
        {
          "from": "0",
          "to": "0.20",
          "weight": "1.0"
        },
        {
          "from": "0.20",
          "to": "0.50",
          "weight": "1.5"
        },
        {
          "from": "0.50",
          "to": "1.00",
          "weight": "2.0"
        }
      ],
      "rwaWeights": {
        "preMarket": "1.0",
        "inTrading": "1.0",
        "postMarket": "1.0",
        "overnight": "1.5",
        "closed": "2.0"
      }
    },
    "configList": [
      {
        "coinList": [
          "NVDA",
          "BTC"
        ],
        "ratingCoefficient": "2.0",
        "concentrationTiers": [
          {
            "from": "0",
            "to": "0.20",
            "weight": "1.0"
          },
          {
            "from": "0.20",
            "to": "0.50",
            "weight": "1.5"
          },
          {
            "from": "0.50",
            "to": "1.00",
            "weight": "2.0"
          }
        ],
        "rwaWeights": {
          "preMarket": "1.0",
          "inTrading": "1.0",
          "postMarket": "1.0",
          "overnight": "1.5",
          "closed": "2.0"
        }
      },
      {
        "coinList": [
          "ETH",
          "SOL"
        ],
        "ratingCoefficient": "1.5",
        "concentrationTiers": [
          {
            "from": "0",
            "to": "0.20",
            "weight": "1.0"
          },
          {
            "from": "0.20",
            "to": "0.50",
            "weight": "1.5"
          },
          {
            "from": "0.50",
            "to": "1.00",
            "weight": "2.0"
          }
        ],
        "rwaWeights": {
          "preMarket": "1.0",
          "inTrading": "1.0",
          "postMarket": "1.0",
          "overnight": "1.5",
          "closed": "2.0"
        }
      }
    ]
  }
}
```

## 查询借贷订单信息

`GET /api/v3/ins-loan/loan-order`

限频规则: 3次/秒/UID

查询借贷订单信息

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetLoanOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| orderId | query | string |  | 借贷订单ID。若不传，则返回全部。按照loanTime降序排列 |
| startTime | query | string |  | 开始时间戳 (毫秒) |
| endTime | query | string |  | 结束时间戳 (毫秒) |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  | 借贷详情 |
| data[].orderId | string |  | 借贷订单ID |
| data[].orderProductId | string |  | 产品ID |
| data[].uid | string |  | 机构借贷放款和还款UID |
| data[].loanTime | string |  | 放款时间戳（毫秒） |
| data[].loanCoin | string |  | 借款币种 |
| data[].loanAmount | string |  | 借款金额 |
| data[].unpaidAmount | string |  | 未还本金 |
| data[].unpaidInterest | string |  | 未还利息 |
| data[].repaidAmount | string |  | 已还本金 |
| data[].repaidInterest | string |  | 已还利息 |
| data[].reserve | string |  | 备付金 |
| data[].status | string |  | 未还清 `not_paid_off`；<br><br>已还清 `paid_off` |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": [
    {
      "orderId": "xxxxxxx",
      "orderProductId": "xxxxxx",
      "uid": "xxxxxx",
      "loanTime": "1713645576789",
      "loanCoin": "USDT",
      "loanAmount": "8400",
      "unpaidAmount": "8400",
      "unpaidInterest": "0",
      "repaidAmount": "1",
      "repaidInterest": "1.1",
      "reserve": "168",
      "status": "not_paid_off"
    }
  ]
}
```

## 查询产品信息

`GET /api/v3/ins-loan/product-infos`

限频规则: 3次/秒/UID

查询产品信息

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetProductInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | 产品ID，保证唯一性 |
| clientType | query | string |  | 客户类型：Hedge / HFT |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | 产品ID |
| data.leverage | string |  | 该借贷产品的最大杠杆倍数，2 或 4 |
| data.supportUsdtContract | string |  | 是否支持U本位合约交易：YES 是；NO 否 |
| data.supportCoinContract | string |  | 是否支持币本位合约交易：YES 是；NO 否 |
| data.supportUsdcContract | string |  | 是否支持USDC合约交易：YES 是；NO 否 |
| data.transferLine | string |  | 限制划转线，举例：0.6667 |
| data.spotBuyLine | string |  | 限制现货买入线，举例：0.8 |
| data.usdtContractOpenLine | string |  | 限制U本位合约开仓线，举例：0.8 |
| data.coinContractOpenLine | string |  | 限制币本位合约开仓线，举例：0.8 |
| data.usdcContractOpenLine | string |  | 限制USDC合约开仓线，举例：0.8 |
| data.liquidationLine | string |  | 强平还款线，举例：0.9 |
| data.stopLiquidationLine | string |  | 停止强平线，举例：0.75 |
| data.deltaThreshold | string |  | Delta 超限阈值（仅 Hedge 用户），举例：0.5 |
| data.leverageThreshold | string |  | 仓位杠杆倍数阈值（仅 Hedge 用户），举例：5 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697573019,
  "data": {
    "productId": "xxxxxxxx",
    "leverage": "2",
    "supportUsdtContract": "YES",
    "supportCoinContract": "YES",
    "supportUsdcContract": "YES",
    "transferLine": "0.6667",
    "spotBuyLine": "0.8",
    "usdtContractOpenLine": "0.8",
    "coinContractOpenLine": "0.8",
    "usdcContractOpenLine": "0.8",
    "liquidationLine": "0.9",
    "stopLiquidationLine": "0.75",
    "deltaThreshold": "0.5",
    "leverageThreshold": "5"
  }
}
```

## 查询还款订单信息

`GET /api/v3/ins-loan/repaid-history`

限频规则: 3次/秒/UID

查询还款订单信息

- 默认查询过去2年的数据

- 最多支持查询过去2年的数据

- 仅展示还款成功的订单数据

- 仅展示统一账户下还款订单，现货账户下订单通过v2版本查询

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetRepaymentOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| startTime | query | string |  | 开始时间戳 (毫秒) |
| endTime | query | string |  | 结束时间戳 (毫秒) |
| limit | query | string |  | 返回数量限制。[1, 100], 默认: 100 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object[] |  | 还款订单列表 |
| data[].repayOrderId | string |  | 还款订单号 |
| data[].repaidTime | string |  | 还款时间（毫秒） |
| data[].coin | string |  | 还款币种 |
| data[].repayAmount | string |  | 还款本金 |
| data[].repayInterest | string |  | 还款利息 |
| data[].repayType | string |  | 还款类型：<br><br>`all`: 全部还款<br><br>`part`: 部分还款 |
| data[].businessType | string |  | 还款方式: <br><br>`normal`: 正常还款<br><br>`liquidation`: 系统强平还款 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": [
    {
      "repayOrderId": "xxxxxxx",
      "businessType": "liquidation",
      "repayType": "part",
      "repaidTime": "1745654869294",
      "coin": "USDT",
      "repayAmount": "5092.45423168",
      "repayInterest": "0"
    },
    {
      "repayOrderId": "xxxxxxx",
      "businessType": "normal",
      "repayType": "all",
      "repaidTime": "1713645576789",
      "coin": "USDT",
      "repaidAmount": "1",
      "repaidInterest": "1.1"
    }
  ]
}
```

## 查询风险单元

`GET /api/v3/ins-loan/risk-unit`

限频规则: 3次/秒/UID

查询风险单元，只能借贷主账户创建的API KEY调用

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetRiskUnit`

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.riskUnitId | string[] |  | 所有风险单元 ID，即所有风险单元的配资放贷账户 UID |
| data.riskUnitList | object[] |  | 风险单元列表 |
| data.riskUnitList[].unitId | string |  | 风险单元 ID（配资放贷账户 UID） |
| data.riskUnitList[].clientType | string |  | 客户类型：Hedge / HFT |
| data.riskUnitList[].loanTradingAccountUids | string[] |  | 风险单元内的配资交易账户 UID 列表 |
| data.riskUnitList[].fundCustodySubAccountUids | string[] |  | 风险单元内的资金托管子账户 UID 列表 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1745725444960,
  "data": {
    "riskUnitId": [
      "1222222222",
      "1222222223"
    ],
    "riskUnitList": [
      {
        "unitId": "1222222222",
        "clientType": "HFT",
        "loanTradingAccountUids": [
          "3333333331",
          "3333333332"
        ],
        "fundCustodySubAccountUids": [
          "4444444441"
        ]
      },
      {
        "unitId": "1222222223",
        "clientType": "Hedge",
        "loanTradingAccountUids": [
          "3333333333"
        ],
        "fundCustodySubAccountUids": [
          "4444444442",
          "4444444443"
        ]
      }
    ]
  }
}
```

## 查询支持交易对信息

`GET /api/v3/ins-loan/symbols`

限频规则: 3次/秒/UID

查询支持交易对信息

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetTradeSymbols`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| productId | query | string | 是 | 产品ID，保证唯一性 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.productId | string |  | 产品ID |
| data.spotSymbols | string[] |  | 该现货交易对列表 |
| data.marginLeverage | string |  | 现货杠杆允许可借的最大杠杆 |
| data.usdtContractLeverage | string |  | U本位合约默认最大开仓杠杆 |
| data.coinContractLeverage | string |  | 币本位合约默认最大开仓杠杆 |
| data.usdcContractLeverage | string |  | USDC合约默认最大开仓杠杆 |
| data.usdtContractSymbols | object[] |  | U本位合约交易对列表<br><br>若`supportUsdtContract`为`NO`，则返回"[]"<br><br>若有白名单交易对，则返回白名单数据 |
| data.usdtContractSymbols[].symbol | string |  | 合约名称 |
| data.usdtContractSymbols[].leverage | string |  | 最大开仓杠杆 |
| data.coinContractSymbols | object[] |  | 币本位合约交易对列表<br><br>若`supportCoinContract`为`NO`，则返回"[]"<br><br>若有白名单交易对，则返回白名单数据 |
| data.coinContractSymbols[].symbol | string |  | 合约名称 |
| data.coinContractSymbols[].leverage | string |  | 最大开仓杠杆 |
| data.usdcContractSymbols | object[] |  | USDC合约交易对列表<br><br>若`supportUsdcContract`为`NO`，则返回"[]"<br><br>若有白名单交易对，则返回白名单数据 |
| data.usdcContractSymbols[].symbol | string |  | 合约名称 |
| data.usdcContractSymbols[].leverage | string |  | 最大开仓杠杆 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "productId": "xxxxxxxx",
    "spotSymbols": [
      "USDCUSDT",
      "BTCUSDT",
      "ETHUSDT",
      "BGBUSDT"
    ],
    "marginLeverage": "",
    "usdtContractLeverage": "3",
    "coinContractLeverage": "3",
    "usdcContractLeverage": "3",
    "usdtContractSymbols": [
      {
        "symbol": "BTCUSDT",
        "leverage": "15"
      },
      {
        "symbol": "ETHUSDT",
        "leverage": "5"
      }
    ],
    "coinContractSymbols": [],
    "usdcContractSymbols": [
      {
        "symbol": "BTCUSD",
        "leverage": "5"
      }
    ]
  }
}
```

## 查询可划出金额

`GET /api/v3/ins-loan/transfered`

限频规则: 3次/秒/UID<br/>权限：统一账户管理只读或读写权限<br/><br/>查询可划转出风险单元的资产数量。

Operation ID: `institutionalLoanGetTransferredQuantity`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| userId | query | string |  | 用户ID (Master account or sub-accounts) |
| coin | query | string | 是 | 币种名称, 如USDT<br><br>该字段用于单币种持仓查询 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.coin | string |  | 币种名称 |
| data.transfered | string |  | 可划出风险单元的资产数量。 |
| data.userId | string |  | 用户ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1711697588556,
  "data": {
    "coin": "USDT",
    "transfered": "1223",
    "userId": "xxxxxxxxxx"
  }
}
```

## 查询风险单元可转出数量

`GET /api/v3/ins-loan/max-transferable`

限频规则: 3次/秒/UID

查询风险单元内统一账户的最大可转出数量。调用方必须是转出方的母账户，或风险单元内的 UID。

返回结果仅为机构借贷侧限制；资金托管子账户的转出/转入可能还有托管渠道的其他限制，需叠加托管侧的限制。

- 限频规则: 3次/秒/UID

- 需要统一账户管理只读/读写权限

Operation ID: `institutionalLoanGetMaxTransferable`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| fromUserId | query | string |  | 转出方 UID<br><br>调用方为母账户时必填；调用方为子账户 UID 时无需填写，只能查询自己<br><br>仅支持查询风险单元内的统一账户转出数量 |
| toUserId | query | string | 是 | 转入方 UID |
| inAccountType | query | string | 是 | 转入账户类型<br><br>`spot` 资金账户<br><br>`uta` 统一账户<br><br>`p2p` OTC 账户 |
| coin | query | string | 是 | 币种名称，如 USDT |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.coin | string |  | 币种名称 |
| data.maxTransfer | string |  | 最大可转出（不含统一账户借币转出）<br><br>同一风险单元内，借贷配资组转入资金托管子账户时：为机构借贷净值可转 |
| data.borrowMaxTransfer | string |  | 借币最大可转出（含统一账户借币转出）<br><br>同一风险单元内，借贷配资组转入资金托管子账户时：固定为 `0`（不支持借币转出） |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1764662400000.0,
  "data": {
    "coin": "USDT",
    "maxTransfer": "15000000",
    "borrowMaxTransfer": "0"
  }
}
```