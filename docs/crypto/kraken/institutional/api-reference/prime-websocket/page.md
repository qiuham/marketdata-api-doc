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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-websocket/page'
updated_at: 2026-12-05
---

# Continue Paged Stream

> Request the next page of data when a paged stream response includes a next field.

> [!NOTE]
>
> Authenticated channel. Connect to: `wss://wss.prime.kraken.com/ws/v1`

Large snapshots, such as a [Trade](https://docs.kraken.com/institutional/api-reference/prime-websocket/trade.md) subscription with an early `StartDate`, are delivered in pages. A message with a `next` field means more data is available. To get the next page, send the request below with `after` set to that `next` value. When a message has no `next` field, you have reached the last page.

## Request

> [tab] Request Schema
>
> **reqid** `number` *required*
>
> The request ID to continue the page. Must match the original request ID from the [Subscribe](https://docs.kraken.com/institutional/api-reference/prime-websocket/subscribe.md) request.
>
> **type** `string` *required*
>
> Request type for continuing the paged stream. Value: `page`
>
> **streams** `array` *required*
>
> Streams to continue paging.
>
> **properties**
>
> **name** `string` *required*
>
> Subscription name to continue the page.
>
> **after** `string` *required*
>
> Delivered `next` value from the paged stream payload.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 3,
>   "type": "page",
>   "streams": [
>     {
>       "name": "Trade",
>       "after": "aGVsbG8="
>     }
>   ]
> }
> ```

## Response

The response structure remains the same as the original subscription, with additional data continuing from where the previous page ended.

> [tab] Response Schema
>
> Same structure as the original subscription response, with `page` set to `true` and `initial` set to `false`. The message has another `next` field if more pages are available.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 3,
>   "type": "Trade",
>   "ts": "2026-11-30T14:33:29.805951Z",
>   "initial": false,
>   "seqNum": 1,
>   "page": true,
>   "next": "QzT1H-NTCU6xpJ875fgb6kGLSNz6MnWP",
>   "data": [
>     {
>       "Timestamp": "2026-11-30T14:33:29.801207Z",
>       "Symbol": "BTC-USD",
>       "OrderID": "1b6b882b-e2fc-4774-ad2d-9db4df536f29",
>       "TradeID": "a0ec46f2-6d0e-451a-a4f1-2a0be7d32d26",
>       "Side": "Buy",
>       "TransactTime": "2026-11-30T14:33:29.796531Z",
>       "ExecType": "Trade",
>       "Currency": "BTC",
>       "Price": "59352.6",
>       "Quantity": "0.01000000",
>       "Amount": "593.53",
>       "TradeStatus": "Confirmed",
>       "AmountCurrency": "USD"
>     }
>   ]
> }
> ```
