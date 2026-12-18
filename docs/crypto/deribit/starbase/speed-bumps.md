---
exchange: deribit
source_url: https://docs.deribit.com/starbase/speed-bumps
api_type: Starbase
updated_at: 2026-12-18 19:00:14.140394
---

# Speed Bumps

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Speed bumps in Starbase API for options trading, including how aggressive orders are delayed and how market makers are protected from latency arbitrage.

## Overview

> [!NOTE]
>
> SOL, XRP and HYPE linear perpetual futures have a 10 millisecond speed bump from 17 September 2026 until further notice.
>
> Based on positive results, including tighter bid-ask spreads and significantly deeper liquidity, we have decided to keep the 10 ms speed bump active. This supersedes the previously communicated end time of 20 September 2026 at 16:00 UTC.
>
> Linear BTC and ETH perpetual futures have the same 10 millisecond speed bump from 23 September 2026. Only non-linear BTC and ETH perpetual futures are currently exempt. We will communicate any further changes as needed.

Speed bumps apply to all instruments except non-linear BTC and ETH perpetual futures. All other instruments, including linear BTC and ETH perpetual futures, options, dated futures, other perpetuals, and related multi-leg instruments, have a fixed-length speed bump of 10 milliseconds. Any aggressive order or quote, that is, an order or quote that would immediately match, is made pending for the fixed 10-millisecond duration before being entered into the order book. No other member except the owner of the order or quote is informed that this order or quote is pending. Pending orders and quotes are stored in a FIFO queue. Any jitter on speed bump timing will not cause pending orders or quotes to overtake each other.

## Purpose

In the presence of a speed bump, any liquidity providing member has a fixed period of time to detect if their orders or quotes are stale due to newly available information and to send in cancellations of those orders or quotes. In other words, latency arbitrage that prices in information on sub-millisecond timescales is avoided. Market makers can tighten their bid-ask spreads as a result.

As Deribit's market will go from a sub-second latency exchange to a sub-millisecond exchange, we have deemed it necessary to protect our option market makers with a speed bump to make sure our liquidity can transition and deepen.

The speed bump is considered a permanent feature of the market, particularly for options.

## How Speed Bumps Work

The speed bump applies to anything entering the order book that would immediately match: new orders, quotes, and edits that cause a resting order or quote to aggress. Cancellations are never speed bumped. Trades that do not go through the order book, such as Block Trades, Block RFQ trades and position moves, are never speed bumped. For amendments, see the table below:

| | **Resting** | **Pending** |
| - | - | - |
| **Order amended to aggress** | Removed from book and made pending | Rejected with `SPEED_BUMPED`; order unchanged |
| **Order amended to rest** | Immediately amended | Rejected with `SPEED_BUMPED`; order unchanged |
| **Quote replaced to aggress** | Old quote removed and new quote made pending | Side reported `UNMODIFIED` with `SPEED_BUMPED`; quote unchanged |
| **Quote replaced to rest** | Old quote removed and new quote added to book | Side reported `UNMODIFIED` with `SPEED_BUMPED`; quote unchanged |

## Amending speed-bumped orders and quotes

A speed-bumped order or quote side cannot be amended. It keeps its place in the speed bump queue and its release time, and enters the book unchanged when the speed bump elapses. Once it has been released, it can be amended as usual. To stop a speed-bumped order from trading, cancel it: it is converted to IOC (see [Cancelling Pending Orders](#cancelling-pending-orders)).

### Orders

An `AmendOrderRequest` for a speed-bumped order (`orderState = 4`) is rejected with [`AmendOrderReject`](https://docs.deribit.com/starbase/amending-order#amendorderreject-212) reason `SPEED_BUMPED` (`34`). This applies to any change of price, quantity or both, including a quantity reduction and a re-price to a passive price.

An amend sent while the order is still awaiting its pre-trade risk check is also rejected if the order has been speed-bumped by the time the amend is processed.

### Mass quotes

Each quote side is handled separately. Sides that are not speed-bumped are processed as usual.

| Scenario | Result for the speed-bumped side |
| - | - |
| Change of price or quantity, including a quantity reduction at the same price | `bidStatus` / `askStatus` = `1` (Unmodified) with `bidRejectReason` / `askRejectReason` = `SPEED_BUMPED` (`34`). Quote left unchanged in the queue |
| Same price and quantity re-sent | `1` (Unmodified), no reject reason |
| Quantity `0` | Converted to IOC, like a cancel |
| Request fails validation (bid at or above ask, or an invalid quantity) | Converted to IOC and reported `8` (Queued) with no reject reason. It can still trade at its existing price on release. The other side is rejected and its resting quote cancelled |
| Other side moved to or through the speed-bumped side's price | `1` (Unmodified) with `SPEED_BUMPED`, stays at its old price. The other side is processed normally and can rest at or through that price |
| Request trips MMP | Converted to IOC and reported `8` (Queued). It can still trade on release |

In the case where the other side is moved to or through the speed-bumped side's price, for example an ask speed-bumped at `100` and a new bid at `101` with an ask at `102`, the speed-bumped side matches like a new order on release. [Self-match prevention](https://docs.deribit.com/starbase/smp.md) cancels it if it would trade against your own quote.

The lifecycle of an aggressing order is: accepted by the gateway, held in the FIFO queue for the fixed speed bump duration, then released to the matching engine unchanged. How acceptance is exposed to the client depends on the protocol. The SBE gateway reports the queued state immediately, while WebSocket, REST, and FIX hide this intermediate state.

```mermaid theme={null}
sequenceDiagram
    autonumber
    participant M as Member
    participant GW as Gateway
    participant SB as Speed Bump (FIFO queue)
    participant OB as Matching Engine
    M->>GW: New aggressing order / quote
    GW->>SB: Queue order (aggresses)
    Note over M,GW: SBE reports queued immediately.<br/>WebSocket and REST wait for the next state.
    Note over SB: Held for fixed duration (10 ms)
    SB->>OB: Released after speed bump (unchanged)
    OB-->>GW: Open / filled / cancelled
    GW-->>M: Protocol response or event
```

## Mass Quotes

Quotes can only be entered via `MassQuoteRequest`. Each quote in such a batch is speed bumped individually, per side. One side of a quote can be added to the book immediately while the other side remains pending.

## Member Speed Bump Limit

Each speed bump configuration enforces a maximum number of **live speed-bumped orders per member**. The limit is scoped to the member (not per portfolio), and is configured alongside the speed bump delay and queue capacity. The default is **50** live speed-bumped orders per member for that configuration.

* Orders and quotes submitted without a member (for example [classic JSON-RPC](https://docs.deribit.com/articles/json-rpc-overview.md) or retail flow) do **not** count toward the limit and are exempt.
* Exceeding the limit rejects the new order or quote with `MEMBER_SPEED_BUMP_LIMIT_EXCEEDED` (SBE reject reason `29`; FIX `OrdRejReason` `69`).

## Cancelling Pending Orders

Cancelling a speed-bumped order or quote **converts it to IOC** rather than removing it immediately. When the speed bump period expires, it enters the book as IOC, attempts to fill, and any unfilled remainder is cancelled.

The following triggers all produce this IOC conversion:

* Single cancel (`CancelOrderRequest`) and mass cancels (`MassCancelRequest`, `MassQuoteCancelRequest`)
* Market Maker Protection (MMP) trigger
* Cancel on Disconnect (CoD)
* User-initiated portfolio lock

IOC conversion is intentional for MMP and portfolio lock: hard-cancelling pending aggressors would let clients use those triggers to pull speed-bumped orders. Clients that need to avoid unintended fills during an MMP freeze should use post-only order types. See [MMP and speed bumps](#mmp-and-speed-bumps) below.

`OrderPlaced` and `MassQuoteOrdersPlaced` do **not** carry a separate `timeInForce` field. Infer the IOC conversion from the subsequent status and `cancelReason` (typically `TIME_IN_FORCE` on a partial fill or cancel, or `Filled` if the IOC fully fills).

### Order message flow

For a single-order cancel, the exchange responds immediately with a `CancelOrderReject` carrying reason `SpeedBumpConvertedToIoc` (`8`). The order remains queued (`orderState = 4`).

Once the speed bump elapses:

* **Still matches**: `OrderPlaced` with any fills, then cancellation of the unfilled remainder (`cancelReason = TIME_IN_FORCE`).
* **No longer matches**: a standard cancel confirmation is sent.

If the order is already IOC (submitted as IOC or already converted), a subsequent cancel is rejected with `TimeInForce` (`7`).

```mermaid theme={null}
sequenceDiagram
    autonumber
    participant M as Member
    participant GW as Gateway
    participant SB as Speed Bump (FIFO queue)
    participant OB as Matching Engine
    M->>GW: New aggressing order
    GW->>SB: Queue order (aggresses)
    GW-->>M: NewOrderResponse, orderState = 4 (queued)
    M->>GW: Cancel (or MMP / CoD / portfolio lock)
    GW-->>M: CancelOrderReject, reason = SpeedBumpConvertedToIoc
    Note over SB: Order stays queued (orderState = 4), now IOC.<br/>Full speed bump still runs.
    SB->>OB: Release as IOC when speed bump elapses
    OB-->>M: OrderPlaced with fills (if it still matches)
    OB-->>M: Cancel unfilled remainder (cancelReason = TIME_IN_FORCE)
    Note over M: If it no longer matches on release,<br/>a standard cancel confirmation is sent instead.
```

### Mass quote message flow

Mass quotes are always submitted as GTC; there is no client-specified quote expiry. When a queued quote side is converted to IOC (cancel, MMP, CoD, or portfolio lock), the SBE flow is:

1. Immediate `MassQuoteResponse` with `bidStatus` / `askStatus` = `8` (Queued) for the speed-bumped side(s).
2. After the bump: `MassQuoteOrdersPlaced` with `status` and `cancelReason` set as applicable. For example `Filled`, or a cancel with `cancelReason = TIME_IN_FORCE` (possibly after a partial fill).

```mermaid theme={null}
sequenceDiagram
    autonumber
    participant M as Member
    participant GW as Gateway
    participant SB as Speed Bump (FIFO queue)
    participant OB as Matching Engine
    M->>GW: MassQuoteRequest (aggressing side)
    GW->>SB: Queue quote side
    GW-->>M: MassQuoteResponse, status = 8 (Queued)
    Note over SB: Cancel / MMP / CoD / portfolio lock<br/>converts queued side to IOC
    SB->>OB: Release as IOC when speed bump elapses
    OB-->>M: MassQuoteOrdersPlaced (Filled, or cancelReason = TIME_IN_FORCE)
```

### Cancel arriving before the order

If a cancel reaches the matching engine before the order it targets (for example while the order is still awaiting its risk check in the pre-trade risk layer), the order is also treated as **IOC** upon release.

### MMP and speed bumps

When MMP triggers, resting MMP orders are cancelled and the group is frozen, but any speed-bumped aggressor already in the queue is converted to IOC and can still trade when released, including during the freeze interval. That means MMP trade limits (quantity / delta / vega) can be exceeded by a fill from a previously queued order.

This also applies to speed-bumped quote sides in the mass quote that trips MMP, whether they were already speed-bumped or were speed-bumped earlier in the same request. They are converted to IOC and reported with status `8` (Queued) in the `MassQuoteResponse`.

Use post-only attributes if you need to avoid this path. The same IOC conversion applies to portfolio lock.

## Additional Behavior

**Applies to all API interfaces**: The speed bump applies regardless of which gateway or protocol is used. Orders and quotes submitted via the SBE gateway, REST API, or FIX gateway are all subject to the same speed bump.

**Applies to all members**: The speed bump is applied uniformly to every member. No member is exempt on the basis of size, volume, or latency profile.

**Full duration always runs**: The speed bump duration is always served in full based on market conditions at the time of submission. If the opposing liquidity that triggered the speed bump is cancelled before the bumped order is released, the order still completes its full bump period before entering the book. The matching engine does not re-evaluate pending orders when the order book changes.

**Event-driven release**: The speed bump is not a precise hardware timer. Pending orders are checked for release on every incoming message. In practice this means the delay is very close to the configured duration, but may be marginally longer during quiet periods. This has no effect on execution outcomes. Any message that would allow the order to release would itself have triggered the evaluation.

**WebSocket and REST visibility**: A speed bump is exposed as additional response latency, not as an order-state transition. A request does not return `order_state = "speed_bumped"`; it waits until the order reaches another state such as `open`, `filled`, or `cancelled`. The intermediate state is also suppressed from `user.changes.*.*` notifications. A speed-bumped order may temporarily appear with `order_state = "speed_bumped"` when querying open orders.

## Self Match Prevention and Speed Bumps

When a self-match is detected on a taker order that is currently speed-bumped and was submitted via the SBE gateway, the SMP mode is overridden to `CANCEL_MAKER` regardless of the value in the request. Orders submitted via the WebSocket API may use `CANCEL_TAKER` regardless of speed-bump state.

See [Self Match Prevention](https://docs.deribit.com/starbase/smp.md) for details.

## Post-Only Attributes

To guarantee that trading members aiming to provide passive liquidity are not encumbered by the speed bump, Starbase has post-only-reject and post-only-amend order and quote attributes. These attributes guarantee an avoidance of the speed bump.

## Message Flow During Speed Bump

### SBE Gateway

When a new order or quote aggresses and is speed bumped, the gateway immediately acknowledges the request with a queued status. A follow-up unsolicited message is sent once the speed bump period expires and the order or quote is entered into the book.

| Event | Immediate response | Follow-up unsolicited message |
| - | - | - |
| New order speed bumped | `NewOrderResponse (200)` with `orderState = 4` (queued) | `OrderPlaced` |
| Amend causes order to aggress | `AmendOrderResponse (210)` with `orderState = 4` (queued) | `OrderPlaced` |
| Quote side speed bumped | `MassQuoteResponse (230)` with `bidStatus` / `askStatus` = `8` (Queued) per affected side | `MassQuoteOrdersPlaced` |

`OrderPlaced` includes a fills repeating group (`numberOfFills > 0`) when the order matches immediately upon book entry. See [Unsolicited Events](https://docs.deribit.com/starbase/unsolicited-events.md) for the full message specifications.

### FIX Gateway

The FIX gateway suppresses the queued speed-bump state. It does not send an `ExecutionReport (8)` with `OrdStatus = A` (Pending New) or `OrdStatus = E` (Pending Replace) for this transition. The first report reflects the next externally visible state, such as New (`0`), Partially Filled (`1`), Filled (`2`), or Canceled (`4`).

See [Execution Reports](https://docs.deribit.com/fix-api/production/execution-reports.md) for the full field specifications.


## Related topics

- [Amending an Order](https://docs.deribit.com/starbase/amending-order.md)
- [JSON-RPC API Changelog](https://docs.deribit.com/changelogs/jsonrpc.md)
- [Mass Quotes](https://docs.deribit.com/starbase/mass-quotes.md)
- [Starbase API Changelog](https://docs.deribit.com/changelogs/starbase.md)
- [Starbase Mass Cancel Messages](https://docs.deribit.com/starbase/mass-cancel.md)