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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-fix/nos'
updated_at: 2026-12-22
---

# New Order Single

> Submit a new order via FIX.

The NewOrderSingle message is used to submit a new order. To place a StopLimit, StopMarket or TakeProfitLimit order, choose an [order strategy](#order-strategies) with TargetStrategy(847).

The supported order types are:

* Market (`1`): The order executes immediately at the best available price.
* Limit (`2`): The order only trades at the limit price or better.

> [tab] FIX Specification
>
> **header** *required*
>
> MsgType `D`
>
> **1 - Account** `string`
>
> Name of the market account to place the order on, for example `default`. Your organization's market accounts are listed in the [accounts overview](https://pro.kraken.com/app/prime/settlement) in the Prime UI.
>
> <ul>
>   <li>Required when you can trade on more than one active market account. If you omit it, the order is rejected with OrdRejReason(103)=15 (Unknown account) and Text(58) `Bad Account`. If you can trade on only one active market account, you can omit it and the order uses that account.</li>
>   <li>An unknown or inactive account name is rejected the same way. Use the account name, not a name in the `dealer/...` format.</li>
> </ul>
>
> Execution Reports return this value in Account(1).
>
> **11 - ClOrdID** `string` *required*
>
> Unique identifier for Order as assigned by the client. Must be 36 characters or fewer. UUIDs are recommended.
>
> **55 - Symbol** `string` *required*
>
> The symbol of the currency pair to place an order on in the format `BASE-QUOTE`.
>
> **54 - Side** `integer` *required*
>
> Side of the order.
>
> <ul>
>   \*\*Possible values: \*\*
>   <li>`1` : Buy</li>
>   <li>`2` : Sell</li>
> </ul>
>
> **40 - OrdType** `char` *required*
>
> The execution model of the order.
>
> <ul>
>   \*\*Possible values: \*\*
>   <li>`1` : Market</li>
>   <li>`2` : Limit</li>
> </ul>
>
> **38 - OrderQty** `float` *required*
>
> Size of the order, in units of Currency(15). Defaults to the base currency of the symbol.
>
> **15 - Currency** `string`
>
> The currency the quantity is specified in. If not
> specified, defaults to the base currency for the
> symbol.
>
> **44 - Price** `float`
>
> Limit price of the order. Required when OrdType(40)=2 (Limit). Must not be set for StopMarket orders.
>
> **59 - TimeInForce** `char` *required*
>
> Specifies how long the order remains in effect.
>
> <ul>
>   \*\*Possible values: \*\*
>   <li>`1` : GTC (Good till canceled)</li>
>   <li>`3` : IOC (Immediate or Cancel)</li>
>   <li>`4` : Fill Or Kill (FOK) </li>
> </ul>
>
> **60 - TransactTime** `string` *required*
>
> Business timestamp for this request, in UTC.
>
> **126 - ExpireTime** `string`
>
> Optional expiration time for the order, as a UTC timestamp. Only valid on orders with TimeInForce=1 (GTC).
>
> **168 - EffectiveTime** `string`
>
> Time at which this order will activate and begin sending orders to the market, as a UTC timestamp.
>
> **847 - TargetStrategy** `string`
>
> Allows specifying an order strategy type. See [Order strategies](#order-strategies) for the parameters of each strategy.
>
> <ul>
>   **Possible values:**
>   <li>`StopLimit` : This strategy will only place the order once the specified stop price has been met. For a Buy StopLimit order, the stop price must be *above* the current market price. For a Sell StopLimit order, the stop price must be *below* the current market price. </li>
>   <li>`StopMarket` : This strategy will only place a market order once the specified stop price has been met. For a Buy StopMarket order, the stop price must be *above* the current market price. For a Sell StopMarket order, the stop price must be *below* the current market price.</li>
>   <li>`TakeProfitLimit` : This strategy will only place the order once the specified take profit price has been met. For a Buy TakeProfitLimit order, the take profit price must be *below* the current market price. For a Sell TakeProfitLimit order, the take profit price must be *above* the current market price.</li>
> </ul>
>
> **957 - NoStrategyParams** `integer`
>
> The number of strategy parameter repeating groups
>
> **958 - StrategyParameterName** `string`
>
> The name of the StrategyParameter being set
>
> **960 - StrategyParameterValue** `string`
>
> The value for the StrategyParameter being set
>
> **20030 - CancelOnDisconnect** `string`
>
> Whether or not this order should be canceled when this session is disconnected. Possible values: Y, N. Default: Y
>
> **trailer** *required*

> [tab] Example
>
> ```text theme={null}
> 8=FIX.4.4|9=147|35=D|34=2|49=CLIENT_COMPID|52=20220915-18:30:01.335|56=KRAKEN_COMPID|11=id-220912164936074-1152|38=1|40=2|44=1630.123|54=2|55=ETH-USD|59=1|60=20220915-14:30:01|10=228|
> ```

## Order strategies

Set TargetStrategy(847) to the strategy name. Send its parameters in the NoStrategyParams(957) repeating group, with one StrategyParameterName(958) and StrategyParameterValue(960) pair for each parameter.

### StopLimit

The limit order is placed once the trigger price is reached. Use OrdType(40)=2 (Limit) and set Price(44).

| Parameter | Required | Description |
| - | - | - |
| `TriggerPrice` | Yes | Price that triggers the limit order. For a Buy order it must be above the current market price. For a Sell order it must be below. |
| `TriggerSource` | No | Optional aggregation used to construct the trigger reference rate. |
| `EndTime` | No | Optional expiration time for the order, as an ISO-8601 UTC string such as `2019-02-13T05:17:32.000000Z`. |

### StopMarket

A market order is placed once the trigger price is reached. Use OrdType(40)=1 (Market) with TimeInForce(59)=3 (IOC) or 4 (FOK), and do not set Price(44).

| Parameter | Required | Description |
| - | - | - |
| `TriggerPrice` | Yes | Price that triggers the market order. For a Buy order it must be above the current market price. For a Sell order it must be below. |
| `TriggerSource` | No | Optional aggregation used to construct the trigger reference rate. |
| `StartTime` | No | Optional start time for the order, as an ISO-8601 UTC string such as `2019-02-13T05:17:32.000000Z`. |

### TakeProfitLimit

The limit order is placed once the take-profit trigger price is reached. Use OrdType(40)=2 (Limit) and set Price(44).

| Parameter | Required | Description |
| - | - | - |
| `TriggerPrice` | Yes | Price that triggers the limit order. For a Buy order it must be below the current market price. For a Sell order it must be above. |
| `TriggerSource` | No | Optional aggregation used to construct the trigger reference rate. |
| `EndTime` | No | Optional expiration time for the order, as an ISO-8601 UTC string such as `2019-02-13T05:17:32.000000Z`. |

While a strategy order waits for its trigger, Execution Reports carry DecisionStatus(20032)=T (Waiting for Trigger).
