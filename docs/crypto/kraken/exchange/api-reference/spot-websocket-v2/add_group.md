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
source_url: 'https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_group'
updated_at: 2026-12-17
---

# Add Group

> Place a group of related orders (OCO, OTO or bracket) via WebSocket

WSS
ws-auth.kraken.com/v2
add\_group

Places a group of related orders in a single request. The relationship between the orders is defined by the `group_type`:

* `oco` (One Cancels the Other): two orders placed at the same time, where the execution of one cancels or reduces the other.
* `oto` (One Triggers the Other): an entry order which, when filled, triggers the creation of one secondary order.
* `bracket` (One Triggers One Cancels the Other): an entry order with both a take-profit and a stop-loss exit, created when the entry order fills.

All orders in the group are validated together. If any order fails validation, the whole group is rejected and no orders are placed.

See the [group orders guide](https://docs.kraken.com/exchange/guides/general/group-orders.md) for the strategies, order roles, validation rules and current restrictions.

> [tab] Request
>
> **method** `string` *required*
>
> Value: `add_group`
>
> **params** `object` *required*
>
> **properties**
>
> **group\_type** `string` *required*
>
> One of: `oco`, `oto`, `bracket`
>
> The strategy applied to the group following fill events.
>
> * `oco`: One Cancels the Other. Both orders are live immediately; as one fills the other is reduced or cancelled.
> * `oto`: One Triggers the Other. The secondary order is created when the primary order fills.
> * `bracket`: A bracketed entry order with a profit-taking exit and a loss-limiting exit.
>
> **primary\_order** `object`
>
> Condition: Required for `oto` and `bracket`. Not accepted for `oco`.
>
> The entry order sent to the market. Orders in the `orders` array are triggered by fills on this order.
>
> Accepts the same order fields as the entries in `orders` below. Expand that property list for the full set of fields, noting the per-field conditions that distinguish `primary_order` from the entries in `orders`: the `market` and `iceberg` order types and `post_only` are accepted on `primary_order` only.
>
> **orders** `array of object` *required*
>
> The orders whose lifecycle depends on the `group_type`:
>
> * `oco`: exactly two orders, placed immediately. One is reduced or cancelled as the other fills.
> * `oto`: exactly one order, created when `primary_order` fills.
> * `bracket`: exactly two orders, created when `primary_order` fills.
>
> Each order accepts the same fields as [`add_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_order), with the restrictions noted below.
>
> **properties**
>
> **order\_type** `string` *required*
>
> One of: `limit`, `market`, `iceberg`, `stop-loss`, `stop-loss-limit`, `take-profit`, `take-profit-limit`, `trailing-stop`, `trailing-stop-limit`
>
> The execution model of the order. See [`add_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_order) for the full description of each type.
>
> Restrictions within a group:
>
> * `settle-position` is not accepted, for `primary_order` or for orders in the `orders` array.
> * `market` and `iceberg` are not accepted for orders in the `orders` array. Both are accepted for `primary_order`.
> * For `oto` and `bracket`, `primary_order` must be `market`, `limit`, `iceberg`, `stop-loss`, `stop-loss-limit`, `take-profit` or `take-profit-limit`. `trailing-stop` and `trailing-stop-limit` are not accepted as the entry order.
> * For `bracket`, one order in `orders` must be `limit`, `take-profit` or `take-profit-limit`, and the other must be `stop-loss`, `stop-loss-limit`, `trailing-stop` or `trailing-stop-limit`.
>
> **side** `string` *required*
>
> One of: `buy`, `sell`
>
> Side of the order.
>
> * For `oco`, both orders must be the same side.
> * For `oto` and `bracket`, orders in `orders` must be the opposite side to `primary_order`. For `bracket`, both must also match each other.
>
> **order\_qty** `float` *required*
>
> Order quantity in terms of the base asset. Every order in the group must specify the same quantity.
>
> **symbol** `string` *required*
>
> Example: `"BTC/USD"`
>
> The symbol of the currency pair. Every order in the group must use the same symbol.
>
> **limit\_price** `float`
>
> Limit price for order types that support limit price restriction.
>
> Must be an absolute price, except on `trailing-stop-limit` orders.
>
> **limit\_price\_type** `string`
>
> One of: `static`, `pct`, `quote`\\
>
> Default: `quote`\\
>
> Condition: Only available on trailing-stop-limit orders
>
> The units for the limit price. For `trailing-stop-limit` orders the value represents the offset from the trigger price; `0` sets a limit price equal to the trigger price.
>
> **triggers** `object`
>
> Condition: Required for triggered order types only
>
> The parameters for setting the trigger price conditions.
>
> **properties**
>
> **reference** `string`
>
> One of: `index`, `last`\\
>
> Default: `last`
>
> The reference price to track for triggering orders.
>
> * `index`: the index price in the broader market for this pair. Only available on pairs with an index price feed.
> * `last`: the last traded price in the Kraken order book for this pair.
>
> **price** `float` *required*
>
> The amount for the trigger price, used together with `price_type`.
>
> Within a group this must be an absolute price, except on `trailing-stop` and `trailing-stop-limit` orders.
>
> Note, for `trailing-stop` and `trailing-stop-limit` order types, the price represents the reversion from the peak. It is always a positive value with `pct` or `quote` offset.
>
> **price\_type** `string`
>
> One of: `static`, `pct`, `quote`\\
>
> Default: `static`
>
> The units for the trigger price. Only `static` may be used on order types other than `trailing-stop` and `trailing-stop-limit`.
>
> **time\_in\_force** `string`
>
> One of: `gtc`, `gtd`, `fok`\\
>
> Default: `gtc`
>
> Time-in-force specifies how long an order remains in effect before being expired.
>
> * `gtc`: Good Till Canceled.
> * `gtd`: Good Till Date, until the `expire_time` parameter.
> * `fok`: Fill Or Kill. Available for `limit` orders only.
>
> The `ioc` time-in-force is not supported for group orders.
>
> **expire\_time** `string`
>
> Format: RFC3339\\
>
> Example: `2022-12-25T09:30:59Z`\\
>
> Condition: GTD orders only
>
> Expiration time of the order. Every order in the group that uses the `gtd` time-in-force must specify the same expiry time.
>
> **margin** `boolean`
>
> Default: `false`
>
> Funds the order on margin using the maximum leverage for the pair. Every order in the group must use the same funding mode; a group cannot mix margin and spot orders.
>
> **post\_only** `boolean`
>
> Default: `false`\\
>
> Condition: `primary_order` with a limit price only
>
> Cancels the order if it will take liquidity on arrival. Not accepted on orders in the `orders` array, nor on a `market` `primary_order`.
>
> **reduce\_only** `boolean`
>
> Default: `false`
>
> Reduces an existing margin position without opening an opposite position.
>
> **display\_qty** `float`
>
> Condition: iceberg orders only, which within a group means `primary_order` only
>
> Defines the quantity to show in the book while the rest of the order quantity remains hidden. Minimum value is 1 / 15 of `order_qty`.
>
> **fee\_preference** `string`
>
> One of: `base`, `quote`
>
> Fee preference base or quote currency. `quote` is the default for buy orders, `base` is the default for sell orders.
>
> **deadline** `string`
>
> Format: RFC3339\\
>
> Example: `2022-12-25T09:30:59.123Z`
>
> The engine will prevent the order from matching after this time, protecting against latency on time sensitive orders. Range of valid offsets from current time is 500 milliseconds to 60 seconds, default is 5 seconds.
>
> **sender\_sub\_id** `string`
>
> Condition: For institutional accounts with enhanced Self Trade Prevention (STP)
>
> Adds an alphanumeric sub-account/trader identifier which enables STP to be performed at a more granular level.
>
> **cl\_ord\_id** `string`
>
> Optional client order identifier for this order, in the same formats accepted by [`add_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_order). Must be unique across the orders in the group. `order_userref` is not supported inside a group.
>
> **token** `string` *required*
>
> Authentication token. See [authentication guide](https://docs.kraken.com/exchange/guides/websockets/authentication.md) for details.
>
> **req\_id** `integer`
>
> Optional client originated request identifier sent as acknowledgment in the response.

> [tab] Response
>
> **method** `string`
>
> Value: `add_group`
>
> **result** `object`
>
> **properties**
>
> **group\_id** `string`
>
> Example: `"GA5JGQ-SBMRC-SCJ7J7"`
>
> Unique group identifier generated by Kraken. Use this value to cancel the group with [`cancel_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_group).
>
> **order\_ids** `array of string`
>
> Kraken order identifiers for the orders created in this group.
>
> For `oto` and `bracket` groups this includes the template orders, which are not yet live in the book. Secondary orders created later, when the primary fills, receive new identifiers reported on the [`executions`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/executions) channel.
>
> **error** `string`
>
> Error message. Condition: if `success` is `false`.
>
> **success** `boolean`
>
> Indicates if the request was successfully processed by the engine. One of: `true`, `false`
>
> **req\_id** `integer`
>
> Optional client originated request identifier sent as acknowledgment in the response.
>
> **time\_in** `string`
>
> The timestamp when the request was received on the wire, just prior to parsing data. Format: RFC3339. Example: `2022-12-25T09:30:59.123456Z`
>
> **time\_out** `string`
>
> The timestamp when the response was sent on the wire, just prior to transmitting data. Format: RFC3339. Example: `2022-12-25T09:30:59.123456Z`

> [!NOTE]
>
> The following [`add_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_order) parameters are not supported inside a group and will cause the group to be rejected: a per-order conditional close, `order_userref`, `effective_time`, `cash_order_qty`, `no_mpp`, and `stp_type` values other than the default `cancel_newest`.

```json Bracket request theme={null}
{
    "method": "add_group",
    "params": {
        "group_type": "bracket",
        "primary_order": {
            "order_type": "limit",
            "side": "buy",
            "order_qty": 1,
            "symbol": "BTC/USD",
            "limit_price": 50000
        },
        "orders": [
            {
                "order_type": "take-profit",
                "side": "sell",
                "order_qty": 1,
                "symbol": "BTC/USD",
                "triggers": {
                    "price": 55000,
                    "price_type": "static"
                }
            },
            {
                "order_type": "stop-loss",
                "side": "sell",
                "order_qty": 1,
                "symbol": "BTC/USD",
                "triggers": {
                    "price": 48500,
                    "price_type": "static"
                }
            }
        ],
        "token": "zGXT1dUQQjJjy5VmGXMegdDQngXXehNo5qbMBVolwEQ"
    },
    "req_id": 123456789
}
```

```json OTO request theme={null}
{
    "method": "add_group",
    "params": {
        "group_type": "oto",
        "primary_order": {
            "order_type": "limit",
            "side": "buy",
            "order_qty": 1,
            "symbol": "ETH/USD",
            "limit_price": 2000
        },
        "orders": [
            {
                "order_type": "trailing-stop",
                "side": "sell",
                "order_qty": 1,
                "symbol": "ETH/USD",
                "triggers": {
                    "price": 50,
                    "price_type": "quote"
                }
            }
        ],
        "token": "zGXT1dUQQjJjy5VmGXMegdDQngXXehNo5qbMBVolwEQ"
    },
    "req_id": 123456789
}
```

```json OCO request theme={null}
{
    "method": "add_group",
    "params": {
        "group_type": "oco",
        "orders": [
            {
                "order_type": "limit",
                "side": "sell",
                "order_qty": 100,
                "symbol": "SOL/USD",
                "limit_price": 150
            },
            {
                "order_type": "stop-loss",
                "side": "sell",
                "order_qty": 100,
                "symbol": "SOL/USD",
                "triggers": {
                    "price": 118,
                    "price_type": "static"
                }
            }
        ],
        "token": "zGXT1dUQQjJjy5VmGXMegdDQngXXehNo5qbMBVolwEQ"
    },
    "req_id": 123456789
}
```

```json Response theme={null}
{
    "method": "add_group",
    "req_id": 123456789,
    "result": {
        "group_id": "GA5JGQ-SBMRC-SCJ7J7",
        "order_ids": [
            "OZZW55-G2AYA-OXXN2K",
            "OMATTZ-YLDI4-OSENIC",
            "O6ELOG-74FY3-BIPGRN"
        ]
    },
    "success": true,
    "time_in": "2023-09-21T14:15:07.197274Z",
    "time_out": "2023-09-21T14:15:07.205301Z"
}
```
