---
exchange: deribit
source_url: https://docs.deribit.com/starbase/unsolicited-events
api_type: Starbase
updated_at: 2026-12-21 19:00:27.764694
---

# Starbase Unsolicited Events

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Server-initiated Starbase Binary API events: maker OrderFilled fills, OrdersCanceled, MMP trigger and unfreeze events, and opt-in liquidation notifications.

## Unsolicited events

Unsolicited events are sent by the exchange when activity occurs on your resting orders or quotes without you directly requesting it. Examples include fills as a maker, system cancellations, or MMP triggers.

> [!NOTE]
>
> **Maker vs. taker fills**: `OrderFilled` unsolicited events are only sent to the **maker**. If your order or quote was the aggressor (taker), all fill information is returned directly on the acknowledgement message (`NewOrderResponse`, `AmendOrderResponse`, or `MassQuoteResponse`). You will not receive a separate `OrderFilled` event for taker fills. The exception is [liquidation notifications](#liquidation-notifications): a session that opts in receives fills of exchange-initiated liquidation orders on its portfolio as unsolicited `OrderFilled`, whether the liquidation order was maker or taker.

### OrderFilled (300)

Event generated when one or more resting orders are filled by a taker order. This may include orders from different instruments if the taker order was for a combo instrument and matched an implied order.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of entry into the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | blockLengthOfFills | uint16 | 2 | 60 (bytes) |
| 4 | numberOfFills | uint16 | 2 | Indicates the length of the following repeating group containing all immediate fills when the order was submitted |
| ->5 | clientOrderId | int64 | 8 | Numeric client order ID. Set to the `quoteId` if the order was submitted as part of a `MassQuote` |
| ->6 | orderId | int64 | 8 | Numeric exchange assigned order ID |
| ->7 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->8 | matchId | int64 | 8 | Transaction ID representing match, shared by all fills within match |
| ->9 | fillPrice | Price9 | 8 | Price of fill |
| ->10 | fillQty | Decimal72 | 9 | Quantity of fill |
| ->11 | totalFilled | Decimal72 | 9 | Cumulative amount filled |
| ->12 | side | int8 | 1 | `1`=BUY `-1`=SELL |
| ->13 | flags | uint8 | 1 | Defined in following table |
| 14 | blockLengthOfLegs | uint16 | 2 | 34 (bytes) |
| 15 | numberOfLegs | uint16 | 2 | Indicates the length of the following repeating group containing all combo leg quantities and prices. Non-zero for trades on combo instruments only. |
| ->16 | matchId | int64 | 8 | Transaction ID representing match. |
| ->17 | instrumentId | int64 | 8 | Numeric instrument ID. |
| ->18 | legPrice | Price9 | 8 | Price of this leg in the combo instrument |
| ->19 | legQuantity | Decimal72 | 9 | Quantity of this leg in the combo instrument |
| ->20 | legSide | int8 | 1 | `1`=BUY `-1`=SELL |

The table below outlines the content of field 13 (flags).

| Bit number (from last to first) | Name | Description |
| - | - | - |
| 1 | isQuote | `0`=False (order) `1`=True (quote) |
| 2 | isFullyFilled | `0`=PartiallyFilled `1`=FullyFilled |
| 3 | isLiquidation | `0`=False `1`=True (fill of an exchange-initiated liquidation order on this portfolio). Added in schema version `22`. Set only on sessions that opted in to [liquidation notifications](#liquidation-notifications) |
| 4 | Reserved for future use | |
| 5 | Reserved for future use | |
| 6 | Reserved for future use | |
| 7 | Reserved for future use | |
| 8 | Reserved for future use | |

> [!NOTE]
>
> **Large maker fill events**: When the fills of one event do not fit in one message, they are sent in several `OrderFilled` messages. Each message is self-contained: it repeats the root fields and holds whole fills, each with its legs. `OrderFilled` has no `isLastMessage` flag, and its layout is unchanged in schema version `24`. Process each message on its own. `totalFilled` on each fill is the cumulative filled quantity of that order.

### OrdersCanceled (310)

Event generated when one or more orders and/or quotes submitted via this binary API session are canceled for some reason other than in direct response to a request on this same session (`NewOrderRequest`, `AmendOrderRequest`, `CancelOrderRequest`, `MassQuoteRequest`). For example, end-of-day expiries, liquidation, admin action, a mass cancel, an MMP trigger, or a cancel sent from a different session.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of entry into the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | flags | uint8 | 1 | `0`=isLastMessage |
| 4 | cancelCorrelationId | int64 | 8 | `correlationId` of the cancel request that caused the cancel. For a cancel sent from another SBE session, the `correlationId` of that session's `CancelOrderRequest` or `CancelOrderByIdRequest`. For a cancel sent another way, an ID assigned by the gateway or system that sent it. Null (`0x8000000000000000`) when the cancel was not caused by a single cancel request. Added in schema version `25`. |
| 5 | cancelApiKeyId | int32 | 4 | ID of the API key of the session that sent the cancel request. Null (`0x80000000`) when there is none. Added in schema version `25`. |
| 6 | blockLengthOfOrders | uint16 | 2 | 35 (bytes) |
| 7 | numberOfOrders | uint16 | 2 | Length of the following repeating group of canceled orders |
| ->8 | clientOrderId | int64 | 8 | Numeric client order ID |
| ->9 | orderId | int64 | 8 | Numeric exchange assigned order ID |
| ->10 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->11 | totalFilled | Decimal72 | 9 | Filled quantity of canceled order |
| ->12 | cancelReason | int8 | 1 | See [Cancel Reason Codes](https://docs.deribit.com/starbase/binary-api-reference.md#cancel-reason-codes) |
| ->13 | flags | uint8 | 1 | `1`=isQuote |

> [!NOTE]
>
> **Cross-session cancels** (schema version `17`): When another session cancels an order this session submitted, this session receives `OrdersCanceled` with `cancelReason` = `12` (`BY_REQUEST`) if it negotiated schema version `17` or later. The cancelling session receives [`CancelOrderResponse` (220)](https://docs.deribit.com/starbase/cancelling-order#cancelorderresponse-220). Sessions negotiated below `17` still receive `CancelOrderResponse` on the submitting session. See [Cross-session cancels](https://docs.deribit.com/starbase/cancelling-order.md#cross-session-cancels).

> [!NOTE]
>
> **Cancel source** (schema version `25`): `cancelCorrelationId` (field 4) and `cancelApiKeyId` (field 5) identify the cancel request behind a cross-session cancel. For a cancel sent from another SBE session, `cancelCorrelationId` equals the `correlationId` on that session's `CancelOrderResponse`, so the two messages can be matched. Both fields are null on every other `OrdersCanceled`, for example after a mass cancel, an MMP trigger, a disconnect, an expiry or a liquidation.
>
> The fields are sent only to sessions that negotiate schema version `25` or later. On those sessions every `OrdersCanceled` has the new layout: the root block is 29 bytes instead of 17, the `orders` group starts 12 bytes later, and the message header `version` is `25`. Sessions below `25` receive the unchanged layout, without the two fields.

> [!NOTE]
>
> **Liquidation cancels**: Orders cancelled by liquidation arrive on the gateway where the order was originally placed. Consistent with [event scoping](https://docs.deribit.com/starbase/gateway-connectivity.md#connecting-to-multiple-gateways), they are not broadcast to your other sessions. Monitor `OrdersCanceled` with `cancelReason = 5` (`LIQUIDATION`) on every order-entry session to detect them. To also receive the resulting liquidation fills and LSP/ADL position moves, opt in to [liquidation notifications](#liquidation-notifications).

### OrderPlaced (312)

Unsolicited event sent when a speed-bumped order completes the speed bump period and is entered into the book. Sent to the session that originally submitted the order. When the order matches immediately upon book entry, `numberOfFills` is greater than 0 and the fills repeating group is populated.

If the fills do not fit in one message, `OrderPlaced` carries the final order state and as many fills as fit, with `messageFlags.isLastMessage` unset. The remaining fills follow in one or more [`OrderFillsContinued` (316)](#orderfillscontinued-316) messages for the same `orderId`. See [Multi-part fill messages](https://docs.deribit.com/starbase/binary-api-reference.md#multi-part-fill-messages).

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of entry into the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | clientOrderId | int64 | 8 | Numeric client order ID |
| 4 | orderId | int64 | 8 | Numeric exchange assigned order ID |
| 5 | instrumentId | int64 | 8 | Numeric instrument ID |
| 6 | limitPrice | Price9 | 8 | Price at which the order was placed in the book |
| 7 | quantity | Decimal72 | 9 | Quantity |
| 8 | totalFilled | Decimal72 | 9 | Total quantity filled upon book entry. `0` if no immediate fills |
| 9 | visibleQty | Decimal72 | 9 | Amount currently visible in market data |
| 10 | status | int8 | 1 | `1`=Active `2`=Filled `3`=Cancelled (if cancelled during the speed bump period) |
| 11 | cancelReason | int8 | 1 | See [Cancel Reason Codes](https://docs.deribit.com/starbase/binary-api-reference.md#cancel-reason-codes) |
| 12 | correlationId | int64 | 8 | `correlationId` from the originating `NewOrderRequest` |
| 13 | messageFlags | uint8 | 1 | Bit 0: `isLastMessage`. `1` when this message holds every fill. `0` when the remaining fills follow in [`OrderFillsContinued` (316)](https://docs.deribit.com/starbase/unsolicited-events#orderfillscontinued-316) messages. The order state in this message is final in both cases. Added in schema version `24`. |
| 14 | blockLengthOfFills | uint16 | 2 | 25 (bytes) |
| 15 | numberOfFills | uint16 | 2 | Number of fills. `0` if the order entered the book without immediately matching |
| ->16 | matchId | int64 | 8 | Transaction ID representing match |
| ->17 | fillPrice | Price9 | 8 | Price of fill |
| ->18 | fillQty | Decimal72 | 9 | Quantity of fill |
| 19 | blockLengthOfLegs | uint16 | 2 | 34 (bytes) |
| 20 | numberOfLegs | uint16 | 2 | Indicates the length of the following repeating group containing all combo leg quantities and prices. Non-zero for trades on combo instruments only. |
| ->21 | matchId | int64 | 8 | Transaction ID representing match. |
| ->22 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->23 | legPrice | Price9 | 8 | Price of this leg in the combo instrument |
| ->24 | legQty | Decimal72 | 9 | Quantity of this leg in the combo instrument |
| ->25 | legSide | int8 | 1 | `1`=BUY `-1`=SELL |

> [!NOTE]
>
> `correlationId` (field 12) and the 3-byte alignment padding preceding it were added in schema version `8`; earlier versions of this message did not carry a `correlationId`.

### MassQuoteOrdersPlaced (314)

Unsolicited event sent when one or more speed-bumped quote sides complete the speed bump period and are entered into the book. Sent to the session that originally submitted the `MassQuoteRequest`. Each placed side is reported as an entry in the `orders` repeating group (with `status` and `cancelReason`). When a side was converted to IOC during the bump, infer that from `status` / `cancelReason`. There is no separate `timeInForce` field. See [Mass quote message flow](https://docs.deribit.com/starbase/speed-bumps.md#mass-quote-message-flow).

If the fills do not fit in one message, `MassQuoteOrdersPlaced` carries the final state of its order rows and as many fills as fit, with `messageFlags.isLastMessage` unset. The remaining fills follow in one or more [`MassQuoteFillsContinued` (318)](#massquotefillscontinued-318) messages for the same `mmpGroupId`. If the order rows themselves do not fit, the event is sent as several consecutive `MassQuoteOrdersPlaced` messages, each with a subset of the order rows and only their fills, and each followed by its own continuations when needed.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of entry into the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | mmpGroupId | int64 | 8 | Identifier of MMP group |
| 4 | messageFlags | uint8 | 1 | Bit 0: `isLastMessage`. `1` when this message holds every fill. `0` when the remaining fills follow in [`MassQuoteFillsContinued` (318)](https://docs.deribit.com/starbase/unsolicited-events#massquotefillscontinued-318) messages. The quote and order state in this message is final in both cases. Added in schema version `24`. |
| 5 | blockLengthOfOrders | uint16 | 2 | Bytes per entry in the orders repeating group |
| 6 | numberOfOrders | uint16 | 2 | Number of placed quote-side orders in this message |
| ->7 | clientOrderId | int64 | 8 | Numeric client order ID |
| ->8 | orderId | int64 | 8 | Numeric exchange assigned order ID |
| ->9 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->10 | price | Price9 | 8 | Limit price |
| ->11 | quantity | Decimal72 | 9 | Quantity |
| ->12 | totalFilled | Decimal72 | 9 | Total quantity filled upon book entry. `0` if no immediate fills |
| ->13 | visibleQty | Decimal72 | 9 | Amount currently visible in market data |
| ->14 | side | int8 | 1 | `1`=BUY `-1`=SELL |
| ->15 | status | int8 | 1 | `1`=Active `2`=Filled `3`=Cancelled `4`=Queued |
| ->16 | cancelReason | int8 | 1 | See [Cancel Reason Codes](https://docs.deribit.com/starbase/binary-api-reference.md#cancel-reason-codes) |
| 17 | blockLengthOfFills | uint16 | 2 | Bytes per entry in the fills repeating group |
| 18 | numberOfFills | uint16 | 2 | Number of fills. `0` if no immediate fills |
| ->19 | matchId | int64 | 8 | Transaction ID representing match |
| ->20 | orderId | int64 | 8 | Order ID that received the fill |
| ->21 | fillPrice | Price9 | 8 | Price of fill |
| ->22 | fillQty | Decimal72 | 9 | Quantity of fill |
| 23 | blockLengthOfLegs | uint16 | 2 | Bytes per entry in the legs repeating group |
| 24 | numberOfLegs | uint16 | 2 | Non-zero for trades on combo instruments only |
| ->25 | matchId | int64 | 8 | Transaction ID representing match |
| ->26 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->27 | legPrice | Price9 | 8 | Price of this leg in the combo instrument |
| ->28 | legQty | Decimal72 | 9 | Quantity of this leg in the combo instrument |
| ->29 | legSide | int8 | 1 | `1`=BUY `-1`=SELL |

> [!WARNING]
>
> **Schema version `24` and later only.** `messageFlags` on `OrderPlaced` and `MassQuoteOrdersPlaced`, and the `OrderFillsContinued` and `MassQuoteFillsContinued` messages, are sent only to sessions that negotiate schema version `24` or later. A session below `24` receives only the first message of an oversized event: the order state covers every fill, but the fills groups hold only the fills that fit. Move to schema version `24` to receive every fill.

### OrderFillsContinued (316)

Fills that did not fit in the preceding [`NewOrderResponse` (200)](https://docs.deribit.com/starbase/placing-new-order#neworderresponse-200), [`AmendOrderResponse` (210)](https://docs.deribit.com/starbase/amending-order#amendorderresponse-210) or [`OrderPlaced` (312)](#orderplaced-312), sent when that message has `messageFlags.isLastMessage` unset. Added in schema version `24`.

* Sent immediately after the first message, to the same sessions, for the same `orderId`
* Holds only fills and their legs. A fill and its legs are always in the same message. The order state (`totalFilled`, `status`, `visibleQty`) is on the first message only, and is already final there
* `isLastMessage` is set on the last continuation. Treat the response as complete only when you receive it
* Match a continuation to its first message by `orderId` (and `correlationId`)

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Same as the first message |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | clientOrderId | int64 | 8 | Numeric client order ID |
| 4 | correlationId | int64 | 8 | `correlationId` of the message this continues |
| 5 | orderId | int64 | 8 | Numeric exchange assigned order ID |
| 6 | instrumentId | int64 | 8 | Numeric instrument ID |
| 7 | messageFlags | uint8 | 1 | Bit 0: `isLastMessage`. `1` on the last message of the response |
| 8 | blockLengthOfFills | uint16 | 2 | 25 (bytes) |
| 9 | numberOfFills | uint16 | 2 | Number of fills in the following repeating group |
| ->10 | matchId | int64 | 8 | Transaction ID representing match |
| ->11 | fillPrice | Price9 | 8 | Price of fill |
| ->12 | fillQty | Decimal72 | 9 | Quantity of fill |
| 13 | blockLengthOfLegs | uint16 | 2 | 34 (bytes) |
| 14 | numberOfLegs | uint16 | 2 | Non-zero for trades on combo instruments only |
| ->15 | matchId | int64 | 8 | Transaction ID representing match |
| ->16 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->17 | legPrice | Price9 | 8 | Price of this leg in the combo instrument |
| ->18 | legQty | Decimal72 | 9 | Quantity of this leg in the combo instrument |
| ->19 | legSide | int8 | 1 | `1`=BUY `-1`=SELL |

### MassQuoteFillsContinued (318)

Fills that did not fit in the preceding [`MassQuoteResponse` (230)](https://docs.deribit.com/starbase/mass-quotes#massquoteresponse-230) or [`MassQuoteOrdersPlaced` (314)](#massquoteordersplaced-314), sent when that message has `messageFlags.isLastMessage` unset. Added in schema version `24`.

* Sent immediately after the first message, to the same sessions, for the same `mmpGroupId`. Each session receives the fills of its own orders
* Each fill row carries the `orderId` and `instrumentId` of the quote order that was filled. A fill and its legs are always in the same message. Quote and order state is on the first message only, and is already final there
* `isLastMessage` is set on the last continuation. Treat the response as complete only when you receive it
* After a `MassQuoteResponse`, `correlationId` is that response's `correlationId`. After a `MassQuoteOrdersPlaced`, `correlationId` is null (`0x8000000000000000`): match by `mmpGroupId`

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Same as the first message |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | correlationId | int64 | 8 | `correlationId` of the `MassQuoteResponse` this continues. Null (`0x8000000000000000`) when it continues a `MassQuoteOrdersPlaced` |
| 4 | mmpGroupId | int64 | 8 | Identifier of MMP group |
| 5 | messageFlags | uint8 | 1 | Bit 0: `isLastMessage`. `1` on the last message of the response |
| 6 | blockLengthOfBidFills | uint16 | 2 | 41 (bytes) |
| 7 | numberOfBidFills | uint16 | 2 | Number of buy fills in the following repeating group |
| ->8 | matchId | int64 | 8 | Transaction ID representing match |
| ->9 | orderId | int64 | 8 | Numeric exchange assigned order ID of the filled quote order |
| ->10 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->11 | fillPrice | Price9 | 8 | Price of fill |
| ->12 | fillQty | Decimal72 | 9 | Quantity of fill |
| 13 | blockLengthOfAskFills | uint16 | 2 | 41 (bytes) |
| 14 | numberOfAskFills | uint16 | 2 | Number of sell fills in the following repeating group |
| ->15 | matchId | int64 | 8 | Transaction ID representing match |
| ->16 | orderId | int64 | 8 | Numeric exchange assigned order ID of the filled quote order |
| ->17 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->18 | fillPrice | Price9 | 8 | Price of fill |
| ->19 | fillQty | Decimal72 | 9 | Quantity of fill |
| 20 | blockLengthOfLegs | uint16 | 2 | 34 (bytes) |
| 21 | numberOfLegs | uint16 | 2 | Non-zero for trades on combo instruments only |
| ->22 | matchId | int64 | 8 | Transaction ID representing match |
| ->23 | instrumentId | int64 | 8 | Numeric instrument ID |
| ->24 | legPrice | Price9 | 8 | Price of this leg in the combo instrument |
| ->25 | legQty | Decimal72 | 9 | Quantity of this leg in the combo instrument |
| ->26 | legSide | int8 | 1 | `1`=BUY `-1`=SELL |

### MassQuoteMmpTriggered (320)

Event generated when a mass quote Market Maker Protection limit is triggered. Followed by one or more OrdersCanceled messages. Sent only on the order entry gateways that serve the product group of the event's currency pair.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of trigger in the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | mmpGroupId | int64 | 8 | Identifier of MMP group |
| 4 | frozenUntil | int64 | 8 | Nanoseconds since epoch |
| 5 | quantityLevel | double | 8 | The total traded quantity, within a given interval, at the time of the trigger |
| 6 | vegaLevel | double | 8 | The change in vega exposure within a given interval, at the time of the trigger |
| 7 | deltaLevel | double | 8 | The change in delta within a given interval, at the time of the trigger |
| 8 | trigger | int8 | 1 | 0=quantity 1=delta 2=vega |

### OrdersMmpTriggered (322)

Event generated when an orders Market Maker Protection limit is triggered. Followed by one or more OrdersCanceled messages. Sent only on the order entry gateways that serve the product group of the event's currency pair.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of trigger in the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | indexId | int64 | 8 | Underlying [index](https://docs.deribit.com/starbase/market-model.md#index) ID, same as `index_id` on [`public/get_instruments`](https://docs.deribit.com/api-reference/market-data/public-get_instruments) and `currencyPairId` in the SBE schema |
| 4 | frozenUntil | int64 | 8 | Nanoseconds since epoch |
| 5 | quantityLevel | double | 8 | The total traded quantity, within a given interval, at the time of the trigger |
| 6 | vegaLevel | double | 8 | The change in vega exposure within a given interval, at the time of the trigger |
| 7 | deltaLevel | double | 8 | The change in delta within a given interval |
| 8 | trigger | int8 | 1 | 0=quantity 1=delta 2=vega |

### MassQuoteMmpUnfrozen (324)

Event generated when a mass quote Market Maker Protection group is unfrozen, either in response to a reset request or because the `frozenUntil` timer elapsed. Sent only on the order entry gateways that serve the product group of the event's currency pair.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of trigger in the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | mmpGroupId | int64 | 8 | Identifier of MMP group |
| 4 | correlationId | int64 | 8 | Client-assigned ID, or `0x8000000000000000` if unsolicited (timer elapsed) |

### OrdersMmpUnfrozen (326)

Event generated when an orders Market Maker Protection group is unfrozen, either in response to a reset request or because the `frozenUntil` timer elapsed. Sent only on the order entry gateways that serve the product group of the event's currency pair.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of trigger in the order book |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | indexId | int64 | 8 | Underlying [index](https://docs.deribit.com/starbase/market-model.md#index) ID, same as `index_id` on [`public/get_instruments`](https://docs.deribit.com/api-reference/market-data/public-get_instruments) and `currencyPairId` in the SBE schema |
| 4 | correlationId | int64 | 8 | Client-assigned ID, or `0x8000000000000000` if unsolicited (timer elapsed) |

### Liquidation notifications

Sessions can opt in to unsolicited notifications about liquidations on their portfolio by setting `liquidationNotifications=1` on [`LogonRequest`](https://docs.deribit.com/starbase/session-messages#logonrequest-1) with `schemaVersion` `22` or later. A logon that sets the flag with a lower `schemaVersion` is rejected. Sessions that do not opt in see no change.

An opted-in session receives:

* **Liquidation fills**: an unsolicited [`OrderFilled` (300)](#orderfilled-300) for each fill of an exchange-initiated liquidation order on the portfolio, with `flags.isLiquidation` (bit 3) set. This covers resting, aggressive, speed-bumped, and replaced liquidation orders. If the same session also submitted an order filled in the same event, it receives a single `OrderFilled` that carries both its own fills and the liquidation fills.
* **Position moves**: a [`PositionMoved` (330)](#positionmoved-330) message when a Liquidity Support Provider (LSP) or Auto-Deleveraging (ADL) assignment moves a position into or out of the portfolio. Admin position moves are not reported.

Notifications go to every connected session of the portfolio that opted in, on any API key. These notifications are an exception to the usual [event scoping](https://docs.deribit.com/starbase/gateway-connectivity.md#connecting-to-multiple-gateways). A client that opts in on both the A and B gateway receives a copy on each session and should deduplicate by `matchId`.

### PositionMoved (330)

Unsolicited event sent to opted-in sessions when an LSP or ADL assignment moves a position into or out of this portfolio. Added in schema version `22`. Each portfolio involved in a move is notified on its opted-in sessions: the liquidated portfolio with `role=TAKER`, and the receiving portfolio with `role=MAKER`. The two notifications share the same `matchId`.

| Field | Name | Type | Length | Description |
| - | - | - | - | - |
| 1 | transactTime | int64 | 8 | Nanoseconds since epoch. Time of the move in the matching engine |
| 2 | execId | int64 | 8 | Exchange-assigned event ID |
| 3 | instrumentId | int64 | 8 | Numeric instrument ID |
| 4 | matchId | int64 | 8 | Transaction ID of the move, shared by the `TAKER` and `MAKER` notifications of the same move |
| 5 | price | Price9 | 8 | Price at which the position was moved |
| 6 | quantity | Decimal72 | 9 | Quantity moved |
| 7 | side | int8 | 1 | Side of this portfolio's position change: `1`=BUY `-1`=SELL |
| 8 | role | int8 | 1 | `1`=TAKER (this portfolio is the source of the move, the liquidated portfolio) `2`=MAKER (this portfolio received the moved position) |
| 9 | reason | int8 | 1 | `1`=LSP (position absorbed by a Liquidity Support Provider) `2`=ADL (position assigned by Auto-Deleveraging) |


## Related topics

- [Starbase Market Maker Protection (MMP)](https://docs.deribit.com/starbase/mmp.md)
- [Starbase FIX Drop Copy API](https://docs.deribit.com/starbase/fix-drop-copy-api.md)
- [Speed Bumps](https://docs.deribit.com/starbase/speed-bumps.md)
- [Starbase Mass Cancel Messages](https://docs.deribit.com/starbase/mass-cancel.md)
- [Binary API Reference](https://docs.deribit.com/starbase/binary-api-reference.md)