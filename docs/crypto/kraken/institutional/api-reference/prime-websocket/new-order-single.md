---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: digital_asset
domain: exchanges
provider: kraken
provider_name: Kraken
product: api
product_id: kraken
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-websocket/new-order-single'
updated_at: 2026-12-19
---

# New Order Single

> Authenticated command to submit a new order against available liquidity or an open RFQ.

> [!NOTE]
>
> Authenticated channel. Connect to: `wss://wss.prime.kraken.com/ws/v1`

Command used to submit a new order either against any provided liquidity or an open RFQ. Results of this command will be visible in the Order, ExecutionReport and Trade streams which will track the lifecycle of the order. See [Order lifecycle](https://docs.kraken.com/institutional/api-reference/prime-websocket/order-lifecycle.md) for the recommended workflow and the order state change matrices.

## Request

> [tab] Request Schema
>
> **reqid** `number` *required*
>
> Request ID.
>
> **type** `string` *required*
>
> Command type. Value: `NewOrderSingle`
>
> **data** `array` *required*
>
> Order data array.
>
> **properties**
>
> **Symbol** `string` *required*
>
> Symbol of the security to submit an order on (for example, `BTC-USD`).
>
> **ClOrdID** `string` *required*
>
> Unique Client Order ID for this request. We recommend a UUID4 or another globally unique identifier.
>
> **Side** `string` *required*
>
> Side of the order. Possible values: `Buy`, `Sell`
>
> **OrderQty** `string` *required*
>
> Order quantity in units of Currency.
>
> **OrdType** `string` *required*
>
> Order type. Possible values: `Market`, `Limit`, `RFQ`
>
> **Price** `string`
>
> Order limit price. Required when `OrdType` is `Limit`. Must not be set for `StopMarket` orders. Optional when `OrdType` is `RFQ` — include it only to validate against a limit price; if omitted, the order executes at the quoted price.
>
> **Currency** `string`
>
> The currency that the quantity is specified in. If not specified, defaults to the base currency for the symbol.
>
> **TimeInForce** `string`
>
> Specifies how long the order remains in effect. Possible values: `GoodTillCancel`, `FillAndKill`, `FillOrKill`. Required unless `OrdType` is `RFQ`. An order without it is rejected with `OrdRejReason` `NoAvailableMarket` and `Text` `no available market for order`. RFQ orders are always executed as `FillOrKill`, so you can omit this field on them.
>
> **Strategy** `string`
>
> Optional order strategy to use for algorithmic orders. Possible values: `SteadyPace`, `TWAP`, `TimeSliced`, `StopLimit`, `StopMarket`. See [Supported Order Strategies](#supported-order-strategies).
>
> **QuoteID** `string`
>
> QuoteID to trade on. Required when `OrdType` is `RFQ`.
>
> **RFQID** `string`
>
> RFQID to trade on. Required when `OrdType` is `RFQ`.
>
> **AllowedSlippage** `string`
>
> Optional allowed price slippage for Limit order placed against RFQ.
>
> **MarketAccount** `string`
>
> Name of the market account to place the order on, for example `default`. Your organization's market accounts are listed in the [accounts overview](https://pro.kraken.com/app/prime/settlement) in the Prime UI. If your access is restricted to specific accounts, `MarketAccountAuthorizations` on the [User](https://docs.kraken.com/institutional/api-reference/prime-websocket/user.md) stream lists them.
>
> * Required when you can trade on more than one market account. If you omit it, the request fails with `Multiple MarketAccounts for Counterparty: <id>; must specify MarketAccount in payload`. If you can trade on only one market account, you can omit it and the order uses that account.
> * An unknown name fails with `could not parse NewOrderSingle data`. An account you can't trade on fails with `Unauthorized command: NewOrderSingle`.
> * When `OrdType` is `RFQ`, use the same market account as the [Quote Request](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote-request.md). Otherwise, the order is rejected with `OrdRejReason` `BrokerOption` and `Text` `Order MarketAccount must match Quote Market Account`.
>
> The [Execution Report](https://docs.kraken.com/institutional/api-reference/prime-websocket/execution-report.md) and [Trade](https://docs.kraken.com/institutional/api-reference/prime-websocket/trade.md) streams return this value in `MarketAccount`.
>
> **TransactTime** `string`
>
> Transaction timestamp. Format: ISO-8601 UTC (for example, `2019-02-13T05:17:32.000000Z`)
>
> **Parameters** `object`
>
> Strategy-specific parameters. Required keys depend on `Strategy` — see [Supported Order Strategies](#supported-order-strategies) below.

> [tab] Limit Example
>
> Use this for a standard resting limit order with no algorithmic strategy:
>
> ```json theme={null}
> {
>   "reqid": 12,
>   "type": "NewOrderSingle",
>   "data": [
>     {
>       "Symbol": "BTC-USD",
>       "ClOrdID": "4d489920-15da-11ec-b5e7-7f4881f01b7d",
>       "Side": "Buy",
>       "TransactTime": "2021-09-15T04:06:28.530000Z",
>       "OrderQty": "0.01",
>       "OrdType": "Limit",
>       "Price": "43000",
>       "Currency": "BTC",
>       "TimeInForce": "GoodTillCancel",
>       "MarketAccount": "market-account-1"
>     }
>   ]
> }
> ```

> [tab] RFQ Example
>
> Accept an open quote by sending `NewOrderSingle` with `OrdType` set to `RFQ`. Use `QuoteID` and `RFQID` from the latest `Open` update on the [Quote](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote.md) stream. `Price` is optional — omit it to trade at the quoted price, or set it to enforce a limit.
>
> ```json theme={null}
> {
>   "reqid": 41,
>   "type": "NewOrderSingle",
>   "data": [
>     {
>       "Symbol": "BTC-USD",
>       "ClOrdID": "4d489920-15da-11ec-b5e7-7f4881f01b7d",
>       "Side": "Buy",
>       "TransactTime": "2021-09-15T04:06:28.530000Z",
>       "OrderQty": "0.30000000",
>       "OrdType": "RFQ",
>       "QuoteID": "20e240c5-9a82-4731-809e-91b3a2bf2f49",
>       "RFQID": "8688ceab-ea67-416c-8ce1-9b63d6c0fe4e",
>       "MarketAccount": "market-account-1"
>     }
>   ]
> }
> ```

## Accepting a quote (RFQ)

To trade against an open RFQ:

1. Subscribe to [Quote](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote.md), [Execution Report](https://docs.kraken.com/institutional/api-reference/prime-websocket/execution-report.md), and [Trade](https://docs.kraken.com/institutional/api-reference/prime-websocket/trade.md).
2. Send a [Quote Request](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote-request.md) and wait for `QuoteStatus` `Open`.
3. Send `NewOrderSingle` with `OrdType` `RFQ`, `QuoteID` and `RFQID` from the `Open` quote, matching `Side`/`Symbol`/`OrderQty`, and optional `Price` if you need limit validation. RFQ orders are always executed as `FillOrKill` — you may omit `TimeInForce`.
4. Monitor execution and trade streams for fill or reject. The quote moves to `Filled` when accepted.

Command requests do not return a direct ack; results arrive on the subscribed streams. A command can still return an error response. An RFQ ends at its `EndTime`, and each quote expires at its `ValidUntilTime` unless you accept it with `NewOrderSingle` or cancel the quote with [Quote Cancel Request](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote-cancel-request.md).

## Supported Order Strategies

The **Limit Example** tab above omits `Strategy` entirely — suitable for a single resting limit order. Set `Strategy` when you need algorithmic execution; each strategy requires its own `Parameters` fields.

### SteadyPace

A schedule-based algorithm that divides an order into suborders (clips) and submits them at equal, user-defined intervals.

**Required parameters:**

| Parameter | Type | Description |
| - | - | - |
| `ClipSize` | decimal | Quantity sent on each clip (must be less than total `OrderQty`). A clip below the security's minimum clip size is rejected with `Selected strategy params are invalid`. |
| `ClipInterval` | string | Interval between clips (for example, `1m`, `30s`). |

**Optional parameters:**

| Parameter | Type | Description |
| - | - | - |
| `StartTime` | string | ISO-8601 UTC time when the schedule begins sending clips. |
| `EndTime` | string | ISO-8601 UTC expire time for the order. |
| `Variance` | decimal | Randomization factor applied to clip sizes. A variance of `0.1` (10%) on a clip size of `1.0` gives clips between `0.9` and `1.1`. |
| `ErrorAction` | string | Behavior when a clip fails (for example, `Pause`). |

`ClipInterval` is a duration string: a sequence of decimal numbers, each with an optional fraction and a unit suffix, such as `90s`, `1m30s` or `2h45m`. Valid units are `ns`, `us` (or `µs`), `ms`, `s`, `m` and `h`.

Omitting `ClipSize` or `ClipInterval` produces an incomplete request.

```json theme={null}
{
  "reqid": 13,
  "type": "NewOrderSingle",
  "data": [
    {
      "Symbol": "BTC-USD",
      "ClOrdID": "4d489920-15da-11ec-b5e7-7f4881f01b7d",
      "Side": "Buy",
      "TransactTime": "2021-09-15T04:06:28.530000Z",
      "OrderQty": "0.05",
      "OrdType": "Limit",
      "Price": "43000",
      "Currency": "BTC",
      "TimeInForce": "GoodTillCancel",
      "Strategy": "SteadyPace",
      "Parameters": {
        "ClipSize": "0.01",
        "ClipInterval": "1m",
        "ErrorAction": "Pause"
      }
    }
  ]
}
```

### StopLimit

This strategy places a limit order at `Price` once the stop price has been met. Use `OrdType` `Limit` and set `Price`. For a Buy StopLimit order, the stop price must be above the current market price. For a Sell StopLimit order, the stop price must be below the current market price.

**Required parameters:**

| Parameter | Type | Description |
| - | - | - |
| `TriggerPrice` | decimal | The price that must be met to place the limit order. |

**Optional parameters:**

| Parameter | Type | Description |
| - | - | - |
| `EndTime` | string | ISO-8601 UTC expire time for the order. |

```json theme={null}
{
  "reqid": 14,
  "type": "NewOrderSingle",
  "data": [
    {
      "Symbol": "BTC-USD",
      "ClOrdID": "6b1e7d3a-15da-11ec-b5e7-7f4881f01b7d",
      "Side": "Buy",
      "TransactTime": "2021-09-15T04:06:28.530000Z",
      "OrderQty": "0.01",
      "OrdType": "Limit",
      "Price": "45100",
      "Currency": "BTC",
      "TimeInForce": "GoodTillCancel",
      "Strategy": "StopLimit",
      "Parameters": {
        "TriggerPrice": "45000"
      }
    }
  ]
}
```

### StopMarket

This strategy will only place a market order once the specified stop price has been met. Use `OrdType` `Market` with `TimeInForce` `FillAndKill` or `FillOrKill`, and do not set `Price`. For a Buy StopMarket order, the stop price must be above the current market price. For a Sell StopMarket order, the stop price must be below the current market price.

**Required parameters:**

| Parameter | Type | Description |
| - | - | - |
| `TriggerPrice` | decimal | The price that must be met to place the market order. |

**Optional parameters:**

| Parameter | Type | Description |
| - | - | - |
| `StartTime` | string | ISO-8601 UTC time when the order starts watching for the trigger. |

```json theme={null}
{
  "reqid": 15,
  "type": "NewOrderSingle",
  "data": [
    {
      "Symbol": "BTC-USD",
      "ClOrdID": "5a0f6c2e-15da-11ec-b5e7-7f4881f01b7d",
      "Side": "Sell",
      "TransactTime": "2021-09-15T04:06:28.530000Z",
      "OrderQty": "0.01",
      "OrdType": "Market",
      "Currency": "BTC",
      "TimeInForce": "FillAndKill",
      "Strategy": "StopMarket",
      "Parameters": {
        "TriggerPrice": "40000"
      }
    }
  ]
}
```

### TWAP

A time-weighted average price algorithm that works the order over a schedule that ends at `EndTime`. Use `OrdType` `Limit` with `TimeInForce` `GoodTillCancel`.

**Required parameters:**

| Parameter | Type | Description |
| - | - | - |
| `EndTime` | string | ISO-8601 UTC time when the schedule ends. Must be later than `StartTime`, or now if `StartTime` is omitted. |

**Optional parameters:**

| Parameter | Type | Description |
| - | - | - |
| `StartTime` | string | ISO-8601 UTC time when the schedule begins. Until then, ExecutionReports carry `DecisionStatus` `WaitingForStartTime`. |
| `BoundsControl` | integer | How closely execution follows the schedule: `1` (narrow), `2` (standard) or `3` (wide). |

```json theme={null}
{
  "reqid": 16,
  "type": "NewOrderSingle",
  "data": [
    {
      "Symbol": "BTC-USD",
      "ClOrdID": "7c2f8e4b-15da-11ec-b5e7-7f4881f01b7d",
      "Side": "Buy",
      "TransactTime": "2021-09-15T04:06:28.530000Z",
      "OrderQty": "0.02",
      "OrdType": "Limit",
      "Price": "43000",
      "Currency": "BTC",
      "TimeInForce": "GoodTillCancel",
      "Strategy": "TWAP",
      "Parameters": {
        "EndTime": "2021-09-15T05:06:28.530000Z"
      }
    }
  ]
}
```

### TimeSliced

Splits the order into clips of `ClipSize` and sends them evenly between `StartTime` and `EndTime`. Use `OrdType` `Limit` with `TimeInForce` `GoodTillCancel`.

**Required parameters:**

| Parameter | Type | Description |
| - | - | - |
| `ClipSize` | decimal | Quantity sent on each clip. |
| `EndTime` | string | ISO-8601 UTC time when the schedule ends. |

**Optional parameters:**

| Parameter | Type | Description |
| - | - | - |
| `StartTime` | string | ISO-8601 UTC time when the schedule begins. |
| `Variance` | decimal | Randomization factor applied to clip sizes, as for `SteadyPace`. |

```json theme={null}
{
  "reqid": 17,
  "type": "NewOrderSingle",
  "data": [
    {
      "Symbol": "BTC-USD",
      "ClOrdID": "8d3a9f5c-15da-11ec-b5e7-7f4881f01b7d",
      "Side": "Buy",
      "TransactTime": "2021-09-15T04:06:28.530000Z",
      "OrderQty": "0.02",
      "OrdType": "Limit",
      "Price": "43000",
      "Currency": "BTC",
      "TimeInForce": "GoodTillCancel",
      "Strategy": "TimeSliced",
      "Parameters": {
        "ClipSize": "0.01",
        "EndTime": "2021-09-15T05:06:28.530000Z"
      }
    }
  ]
}
```
