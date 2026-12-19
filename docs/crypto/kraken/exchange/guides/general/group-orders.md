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
source_url: 'https://docs.kraken.com/exchange/guides/general/group-orders'
updated_at: 2026-12-19
---

# Spot Group Orders

> How to place One-Cancels-the-Other (OCO), One-Triggers-the-Other (OTO) and Bracket order groups, including the order roles, template lifecycle and validation rules

Group orders let you submit several related orders in a single request and have the exchange manage the relationship between them. The group reacts to fills automatically, so you do not need to watch the market and send follow-up orders yourself.

Each group has a `group_type` that determines what happens when one of its orders trades.

| Group type | Name | Strategy |
| - | - | - |
| `oco` | One Cancels the Other | Two orders are placed at the same time. When one trades, the other is reduced or cancelled. |
| `oto` | One Triggers the Other | An entry order is placed. When it fills, a single secondary order is created. |
| `bracket` | Bracketed entry order | An entry order is placed with both a take-profit and a stop-loss exit. When the entry fills, both exits are created as an OCO pair. |

A group is placed with [`AddGroup`](https://docs.kraken.com/api-reference/trading/add-group) (REST) or [`add_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_group) (WebSocket v2), and cancelled with [`CancelGroup`](https://docs.kraken.com/api-reference/trading/cancel-group) or [`cancel_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_group).

The request examples in this guide use WebSocket v2 field names. Over REST the same values are sent with the `AddGroup` parameter names (`ordertype`, `type`, `volume`, `pair`, `price`), documented on the [`AddGroup`](https://docs.kraken.com/api-reference/trading/add-group) reference.

> [!NOTE]
>
> Group orders are available for Spot trading only, including synthetic pairs and xStocks. Futures group orders are not placed through these endpoints.

> [!WARNING]
>
> **Conditional orders are being decommissioned.** From 1 February 2027, the conditional close on REST `AddOrder` and `AddOrderBatch` and WebSocket v1 `addOrder` (`close[ordertype]`, `close[price]`, `close[price2]`), and the `conditional` section on WebSocket v2 `add_order` and `batch_add` will no longer be supported. Group orders replace them. See [Migrating from conditional close](#migrating-from-conditional-close).

## Migrating from conditional close

A conditional close attaches one secondary order to an order, and the exchange creates it when the order fills. A group does the same with explicit, validated orders.

| You used to send | Send instead |
| - | - |
| One order with a conditional close (a take-profit **or** a stop-loss) | An [`oto`](#one-triggers-the-other) group. The order becomes `primary_order` and the conditional close becomes the single entry in `orders`. |
| Two orders, one with each exit, managed by your client | A `bracket` group. The entry order is the `primary_order` and both exits go in `orders`. |

Differences to account for when you migrate:

* The secondary order is a full order, so it needs its own symbol, side, quantity, order type and prices. It must be the opposite side to the primary and use the same quantity and symbol.
* `userref` (REST) and `order_userref` (WebSocket v2) cannot be set on orders in a group. Use `cl_ord_id`, with a different value for each order.

See [Parameters not supported in groups](#parameters-not-supported-in-groups) for the full list of restrictions.

## Order roles

Every order in a group is assigned a **role** when the group is created. The role is reported as `group_role` on the [`executions`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/executions) channel and in order queries.

| Role | Applies to | Description |
| - | - | - |
| `primary` | `oto`, `bracket` | The entry order. Fills on this order activate the secondary orders. |
| `template` | `oto`, `bracket` | A blueprint for the secondary order. It holds the quantity still waiting to be activated and is not a live order in the book. |
| `secondary` | `oto`, `bracket` | A real order in the book, created from the template after the primary fills. |
| `child` | `oco` | An order that is live immediately and is not contingent on a primary fill. |

Every order in a group also carries the `group_id` of its group and the `group_type` of the strategy.

### The template lifecycle

For `oto` and `bracket` groups, the secondary orders you specify in `orders` do not reach the order book straight away. They are held as **templates** until the primary order fills.

When the primary order trades, the exchange converts template quantity into live `secondary` orders. This happens inside the exchange, so no round trip to your client is required.

Fills drive the group on both **partial** and **full** executions:

* On a **partial** fill of the primary, the secondary orders are created proportionally to the quantity that traded. The template retains the remaining quantity.
* On a **full** fill of the primary, the remaining template quantity is converted entirely.

Because each fill on the primary creates secondary quantity, a primary order that fills in several parts will produce several secondary orders.

## Group strategies

> [tab] OCO
>
> ### One Cancels the Other
>
> An `oco` group places two orders at once, on the **same side**, and keeps their quantities synchronised. When one order trades, the other is reduced by the same amount, or cancelled once the first is fully filled. Only the combined quantity of one order can ever trade.
>
> This is useful when you hold a position and want to exit it either into strength or into weakness, whichever the market reaches first.
>
> **Example:** you hold 100 SOL and the market is near 125 USD. You want to sell at 150 USD if the market rallies, or cut the position at 118 USD if it falls. Sending both as an `oco` group guarantees you sell 100 SOL in total, not 200.
>
> ```json OCO group (WebSocket v2) theme={null}
> {
>     "group_type": "oco",
>     "orders": [
>         {
>             "order_type": "limit",
>             "side": "sell",
>             "order_qty": 100,
>             "symbol": "SOL/USD",
>             "limit_price": 150
>         },
>         {
>             "order_type": "stop-loss",
>             "side": "sell",
>             "order_qty": 100,
>             "symbol": "SOL/USD",
>             "triggers": {
>                 "price": 118,
>                 "price_type": "static"
>             }
>         }
>     ]
> }
> ```
>
> **Rules**
>
> | Scope | Rule |
> | - | - |
> | `primary_order` | Not accepted. Both orders are live at the same time, so there is no entry order. |
> | `orders` | Exactly two orders are required. |
> | `orders` | Neither can be a `market` or `iceberg` order. |
> | All orders | Both orders must be the **same side**. |
> | All orders | Both orders must be the same symbol and the same quantity. |
>
> Because only one of the two orders can trade, funds are held for the more expensive of the two. The adjustment of the sibling order happens atomically inside the matching engine, so the group cannot overfill.

> [tab] OTO
>
> ### One Triggers the Other
>
> An `oto` group places an entry order and holds a single secondary order as a template. When the entry order fills, the secondary order is created on the opposite side.
>
> **Example:** you want to buy 1 ETH at 2,000 USD, and if that fills, immediately place a trailing stop that locks in profit if the market reverses by 50 USD from its peak.
>
> ```json OTO group (WebSocket v2) theme={null}
> {
>     "group_type": "oto",
>     "primary_order": {
>         "order_type": "limit",
>         "side": "buy",
>         "order_qty": 1,
>         "symbol": "ETH/USD",
>         "limit_price": 2000
>     },
>     "orders": [
>         {
>             "order_type": "trailing-stop",
>             "side": "sell",
>             "order_qty": 1,
>             "symbol": "ETH/USD",
>             "triggers": {
>                 "price": 50,
>                 "price_type": "quote"
>             }
>         }
>     ]
> }
> ```
>
> **Rules**
>
> | Scope | Rule |
> | - | - |
> | `primary_order` | Required. |
> | `primary_order` | Must be one of `market`, `limit`, `iceberg`, `stop-loss`, `stop-loss-limit`, `take-profit`, `take-profit-limit`. `trailing-stop` and `trailing-stop-limit` are not accepted as the entry order. |
> | `orders` | Exactly one secondary order is required. |
> | `orders` | Must be the **opposite side** to the primary order. |
> | `orders` | Cannot be a `market` or `iceberg` order. |
> | All orders | Must be the same symbol and the same quantity. |

> [tab] Bracket
>
> ### Bracket
>
> A `bracket` group places an entry order with two exits: one to take profit and one to limit loss. When the entry order fills, both exits are created and behave as an OCO pair, so only one of them can fully trade.
>
> This strategy is also called OTOCO (One Triggers One Cancels the Other), which describes the two stages:
>
> * **OTO stage:** the entry order fills, which triggers creation of the two exit orders.
> * **OCO stage:** as one exit fills, the other is reduced or cancelled.
>
> **Example:** you want to buy 1 BTC at 50,000 USD, take profit at 55,000 USD, and cap your loss at 48,500 USD.
>
> ```json Bracket group (WebSocket v2) theme={null}
> {
>     "group_type": "bracket",
>     "primary_order": {
>         "order_type": "limit",
>         "side": "buy",
>         "order_qty": 1,
>         "symbol": "BTC/USD",
>         "limit_price": 50000
>     },
>     "orders": [
>         {
>             "order_type": "take-profit",
>             "side": "sell",
>             "order_qty": 1,
>             "symbol": "BTC/USD",
>             "triggers": {
>                 "price": 55000,
>                 "price_type": "static"
>             }
>         },
>         {
>             "order_type": "stop-loss",
>             "side": "sell",
>             "order_qty": 1,
>             "symbol": "BTC/USD",
>             "triggers": {
>                 "price": 48500,
>                 "price_type": "static"
>             }
>         }
>     ]
> }
> ```
>
> **Rules**
>
> | Scope | Rule |
> | - | - |
> | `primary_order` | Required. |
> | `primary_order` | Must be one of `market`, `limit`, `iceberg`, `stop-loss`, `stop-loss-limit`, `take-profit`, `take-profit-limit`. `trailing-stop` and `trailing-stop-limit` are not accepted as the entry order. |
> | `orders` | Exactly two secondary orders are required. |
> | `orders` | Both must be the same side as each other, and the **opposite side** to the primary order. |
> | `orders` | Neither can be a `market` or `iceberg` order. |
> | `orders` | One must be a profit-taking type: `limit`, `take-profit` or `take-profit-limit`. |
> | `orders` | The other must be a loss-limiting type: `stop-loss`, `stop-loss-limit`, `trailing-stop` or `trailing-stop-limit`. |
> | All orders | Must be the same symbol and the same quantity. |
>
> The two secondary orders may be supplied in either order within the `orders` array.

## Validation

All orders in a group are validated together. **If any order in the group fails validation, the entire group is rejected** and no orders are placed.

Individual orders in a group accept the same parameters as [`AddOrder`](https://docs.kraken.com/api-reference/trading/add-order) and [`add_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_order), with the exceptions below.

### Parameters that must match across all orders

| Parameter | Requirement |
| - | - |
| Symbol | All orders must use the same trading pair. Cross-symbol groups are not supported. |
| Quantity | All orders must specify the same quantity. |
| Margin | All orders must use the same funding mode. A group cannot mix margin and spot orders. |
| Expiry time | All orders using the `gtd` time-in-force must specify the same expiry time. |

### Parameters not supported in groups

| Parameter | Notes |
| - | - |
| Conditional close | A per-order conditional close is not accepted inside a group. Use a `bracket` group instead of attaching a close order to a leg. |
| `settle-position` | Not accepted as an order type in a group, in either the `primary_order` or the `orders` array. |
| Volume in quote currency | Orders funded by quote-currency volume are not accepted in a group. |
| Scheduled start time | Not supported. A group cannot be scheduled to begin at a future time. |
| Order user reference | A user reference (`userref` over REST, `order_userref` on WebSocket v2) cannot be set on an order inside a group. Use a client order identifier (`cl_ord_id`) instead. Each order in a group needs a different `cl_ord_id`; a duplicate is rejected. |
| Self Trade Prevention | Only the default cancel-newest behaviour is supported. Cancelling the oldest order or both orders is rejected (`cancel_oldest` and `cancel_both` on WebSocket v2, `cancel-oldest` and `cancel-both` over REST). |
| Market Price Protection | The flag to disable Market Price Protection is not supported. |
| Immediate-or-cancel | The `ioc` time-in-force is not supported for group orders. |
| Post-only | Accepted on the primary order only. Secondary and child orders cannot be post-only. |

### Current restrictions

The following restrictions apply to group orders today and are expected to be relaxed as group support is extended.

| Restriction | Notes |
| - | - |
| Absolute prices only | Relative prices, whether percentage or quote-currency offsets, are accepted only on `trailing-stop` and `trailing-stop-limit` orders. Every other order in a group must use an absolute price. |

> [!WARNING]
>
> Because relative prices are currently rejected on all order types except trailing stops, a bracket built with percentage offsets such as `+5%` or `-2%` will be rejected. Specify absolute trigger and limit prices instead.

## Amending and cancelling

There is no separate amend request for groups. Individual orders in a group are amended with [`AmendOrder`](https://docs.kraken.com/api-reference/trading/amend-order) or [`amend_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/amend_order), referencing the order identifier of the leg you want to change. The group relationship is preserved across the amend.

A group cannot be changed from one `group_type` to another.

### Which fields can be amended

| Field | Primary | Template | Secondary / Child |
| - | - | - | - |
| Quantity | Yes. The new quantity is reflected on the other orders in the group. | No. Taken from the primary. | Secondary (`oto`, `bracket`): no, taken from the primary. Child (`oco`): yes, the new quantity is reflected on the sibling. |
| Limit price | Yes | Yes. Applied to secondary orders generated from the template. | Yes |
| Trigger price | Yes | Yes. Applied to secondary orders generated from the template. | Yes |

For `oco` groups, amending the quantity of one child order is automatically reflected on the other, keeping the pair synchronised.

### Cancelling

Cancelling a group with [`CancelGroup`](https://docs.kraken.com/api-reference/trading/cancel-group) or [`cancel_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_group) cancels the orders belonging to that group and closes the group. The response lists the identifiers of the orders that were cancelled.

Individual orders within a group can also be cancelled with [`CancelOrder`](https://docs.kraken.com/api-reference/trading/cancel-order) or [`cancel_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_order), by order identifier. Because the orders in a group are linked, cancelling one order affects the others:

* Cancelling the **primary** order of an `oto` or `bracket` group closes the group, and any of its orders that are still templates are cancelled with it.
* Cancelling one **child** order of an `oco` group cancels its sibling and closes the group.
* A **template** order cannot be cancelled on its own, because the group depends on it. Cancel the group instead.

To cancel every order associated with a group in one request, prefer [`CancelGroup`](https://docs.kraken.com/api-reference/trading/cancel-group) or [`cancel_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_group) over cancelling orders individually.

## Rate limits

Every order in a group counts toward your [rate limits](https://docs.kraken.com/exchange/guides/general/ratelimits.md) when the group is placed. A secondary order that is created later, when the primary fills, does not consume additional rate limit budget.

## Monitoring groups

Orders in a group are reported like any other order, with the addition of the `group_id`, `group_type` and `group_role` fields.

* On WebSocket v2, order and fill events for group orders, including secondary orders created by a trigger, are streamed on the [`executions`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/executions) channel. This includes groups placed from another session or client.
* Over REST, group orders appear in [`OpenOrders`](https://docs.kraken.com/api-reference/account-data/get-open-orders), [`ClosedOrders`](https://docs.kraken.com/api-reference/account-data/get-closed-orders) and [`QueryOrders`](https://docs.kraken.com/api-reference/account-data/query-orders-info).

Template orders are reported with `group_role` of `template`. They represent quantity waiting to be activated rather than a live order resting in the book.
