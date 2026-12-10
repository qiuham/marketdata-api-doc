---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/nex/trading-reference'
updated_at: 2026-12-10
---

# Trading Reference

> NEX order events, settlement updates and API behavior.

Track an order's execution and settlement separately when processing responses
and user-feed events. For an introduction, see [How NEX Works](https://docs.polymarket.com/nex/whats-different.md).

## Settlement Updates

Matching and settlement run separately. NEX returns the matching result without
waiting for an on-chain transaction. Fills against several makers can share one
settlement ID, with each maker’s fill recorded in `maker_orders`.

Settlement updates arrive on the user feed:

* The `POST /order` reply has one entry in `tradeIDs` per settlement group, not
  one per fill, and no `transactionsHashes`. Read each maker's fill from
  `maker_orders` rather than counting `tradeIDs`.
* `MATCHED` trades have an empty `transaction_hash`. The hash arrives with
  `CONFIRMED`.
* There is no `MINED` status. Trades go from `MATCHED` to `CONFIRMED` or
  `FAILED`.
* `CONFIRMED` is the only final state. A `FAILED` update can still be followed
  by `CONFIRMED`, and a second `CONFIRMED` can arrive with a new
  `transaction_hash`.
* Events can arrive out of order. `CONFIRMED` or `FAILED` can arrive before
  `MATCHED`, and user-feed events can arrive before the `POST /order` reply. Key
  trades on the trade ID, and ignore a `MATCHED` that arrives after `CONFIRMED`
  or `FAILED`.

## Order Events

Order reads and user-feed events use these statuses:

* `MATCHED`: a taker fills completely, or an incoming order trades and its
  remainder is canceled.
* `CANCELED`: an unfilled FAK, or an order you cancel.
* `INVALID`: an order removed by the exchange.

On the user feed, every accepted order gets an `order` event, including orders
that never rest on the book:

* A taker that fills completely gets a `PLACEMENT` with status `MATCHED`.
* An incoming order whose remainder is canceled gets a single `CANCELLATION`
  and no `PLACEMENT`, with status `MATCHED` if it traded or `CANCELED` if it
  didn't. This includes a GTC or GTD order that trades and leaves a remainder
  below the minimum order size; the current CLOB drops that remainder without
  sending an event.
* A FOK that can't fill is rejected and gets no event. In a delayed market, a
  FOK that can't fill when it is released gets a `CANCELLATION` with status
  `CANCELED`.

Treat a `CANCELLATION`, or a `PLACEMENT` with status `MATCHED`, as the end of
the order.

### Self-Trade Prevention

NEX prevents self-trades by canceling an incoming order’s remaining size when it
reaches your own resting order. Fills completed before that point are kept.

### Delays and Balances

* **Taker delays:** below one second, the order reply waits for the result. At
  one second or more, it returns `delayed` and the result arrives on the user feed.
  Held orders cannot be canceled or replaced.
* **Balances:** deposits and other on-chain changes become usable once NEX
  indexes their block.

## Market Data

* Book sizes use up to six decimal places and aren't rounded to `0.01` (for
  example, `2.005`). A remainder smaller than `0.01` is canceled.
* `price_change` includes only the outcome tokens you subscribed to.
* `best_bid_ask` is sent when the best bid or ask changes, rather than after
  every trade.

Market-channel `book` messages and `price_changes[]` entries include `epoch`
and `seq` to help detect missed updates. The book `hash` is deprecated in their
favor. NEX keeps sending it, computed as today, until the December 29, 2026
maintenance window, 10:00–11:00 am ET (15:00–16:00 UTC). During that window,
`hash` becomes an empty string; the key stays. During the grace period, a
message's entries for one token share the hash of that token's book after the
whole update, so verify after applying them all. See
[Market Feed Sequencing](https://docs.polymarket.com/nex/market-feed-sequencing.md) for the rollout dates and
how to handle gaps and reconnects.

## API Reads

| Request | Behavior on NEX |
| - | - |
| Order pagination | Follow `next_cursor` until `LTE=`, even if a page has fewer results than requested. |
| Malformed order IDs, `market` or `asset_id` on order reads | Return `400` rather than an empty result. |
| Paths with a trailing slash | Return `404` rather than redirecting. |
| Fill notifications | Have an empty `transaction_hash`. Deduplicate by `(trade_id, order_id)`. |

A large burst of user events can close a connection with `Channel buffer full`.
Reconnect, resubscribe, and read your open orders and recent trades to reconcile
any missed activity.

## Error Messages

Order rejections that the current CLOB also returns keep the wording in
[Error Codes](https://docs.polymarket.com/resources/error-codes.md). This includes the tick size, minimum
size, duplicate, post-only, FOK, FAK and market-not-ready messages.

NEX adds the rejections below. Order rejections return `400` from `POST /order`
and a per-order `errorMsg` from `POST /orders`.

| Message | Meaning |
| - | - |
| `not enough balance / allowance: the balance is not enough -> balance: …, required amount: …` | Insufficient balance. `required amount` includes your open orders. The current CLOB reports `order amount`. |
| `account is frozen`, `account is paused` | The account can't place orders. |
| `account is not registered` | NEX has no balance on record for the wallet. |
| `open order limit reached` | The account has too many open orders. |
| `order exceeded the matching work limit` | The order would match against more resting orders than a single order allows. Try a smaller order. |
| `could not process order`, `could not cancel order` | An internal error. Check the order's state before you retry. A failed cancel is listed in `not_canceled`. |

A held order that can't be placed when it is released returns its reason, such
as `order expired while held for the market's taker delay`,
`order failed risk checks when released` or
`market was cleared while the order was held`.

Match on the HTTP status and a stable message prefix, such as
`not enough balance / allowance`, rather than the full string.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
