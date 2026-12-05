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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-websocket/subscribe'
updated_at: 2026-12-05
---

# Subscribe

> Send a subscription request to begin a stream of data from the Prime WebSocket API.

> [!NOTE]
>
> Authenticated channel. Connect to: `wss://wss.prime.kraken.com/ws/v1`

Send a subscription request to begin a stream of data.

## Request

> [tab] Request Schema
>
> **reqid** `number` *required*
>
> Request ID - will be echoed back in the response structure.
>
> **type** `string` *required*
>
> Request type for initializing a subscription. Value: `subscribe`
>
> **tag** `string`
>
> Optional user generated tag to attach to stream data.
>
> **streams** `array` *required*
>
> Streams to subscribe to.
>
> **properties**
>
> **name** `string` *required*
>
> Subscription name (for example, "Security", "MarketDataSnapshot", "ExecutionReport").
>
> **...** `various`
>
> Any required or optional parameters described for the subscription names.
>
> **ts** `string`
>
> An ISO-8601 UTC string of the form `2019-02-13T05:17:32.000000Z`.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 1,
>   "type": "subscribe",
>   "streams": [
>     {
>       "name": "MarketDataSnapshot",
>       "Symbol": "BTC-USD"
>     }
>   ],
>   "ts": "2019-02-13T05:17:32.000000Z"
> }
> ```

## Response

> [tab] Response Schema
>
> **reqid** `number` *required*
>
> A number that relates this response to a request.
>
> **seqNum** `number` *required*
>
> The sequence number for this response per request. seqNum begins at 1 on the first message with this reqid and increments by one for each message sent on this reqid.
>
> **type** `string` *required*
>
> The stream name of the data, for example `MarketDataSnapshot`, or `error` for an error response.
>
> **tag** `string`
>
> An optional tag from the stream request.
>
> **ts** `string` *required*
>
> An ISO-8601 UTC string of the form `2019-02-13T05:17:32.000000Z`.
>
> **initial** `boolean`
>
> If this is initial data for a request, the initial flag will be set.
>
> **action** `string`
>
> "Update" or "Remove" - tells the client if the given entity should be removed or added/updated.
>
> **total\_count** `number`
>
> The total number of records for this stream.
>
> **data** `array` *required*
>
> Array of response data structured per subscription type.
>
> **next** `string`
>
> Present when more data is available. Pass it as `after` in a [page](https://docs.kraken.com/institutional/api-reference/prime-websocket/page.md) request to get the next page.
>
> **page** `boolean`
>
> `true` on messages that answer a [page](https://docs.kraken.com/institutional/api-reference/prime-websocket/page.md) request.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 1,
>   "type": "MarketDataSnapshot",
>   "ts": "2026-06-17T11:27:06.865086Z",
>   "initial": true,
>   "seqNum": 1,
>   "data": [
>     {
>       "Timestamp": "2026-06-17T11:27:06.863369Z",
>       "Symbol": "BTC-USD",
>       "Status": "Online",
>       "Bids": [
>         {
>           "Price": "64647.0",
>           "Size": "0.50000000"
>         },
>         {
>           "Price": "64647.0",
>           "Size": "2.50000000"
>         }
>       ],
>       "Offers": [
>         {
>           "Price": "64648.0",
>           "Size": "0.50000000"
>         },
>         {
>           "Price": "64648.0",
>           "Size": "2.50000000"
>         }
>       ]
>     }
>   ]
> }
> ```

## Notes

* `reqid` cannot be equal to 0. Send a unique `reqid` on each request; the server echoes it on every response to that request.
* `ts` is optional on requests, but we recommend sending it.
* `seqNum` is for debug purposes only, the client is not required to do any sequencing.
* If a request requires responses with different types, then multiple responses may have the `initial` flag set for different types.
* `action` is either `Update` or `Remove` and tells the client if the given entity should be removed or added/updated. The key for a given entity depends on the message type.
* Message types, stream names and field names are case-sensitive. For example, a `ping` request is rejected with `Unauthorized command: ping`.

## Errors

An error response has `type` set to `error`, the `reqid` of the failed request, a `seq` number (not `seqNum`) and an `error` object with a numeric `code` and a human-readable `msg`. See [Ping](https://docs.kraken.com/institutional/api-reference/prime-websocket/ping.md) for an example.

## Types

Fields in all Prime WebSocket messages use these encodings:

| Type | Encoding |
| :- | :- |
| datetime | An ISO-8601 UTC string of the form `2019-02-13T05:17:32.000000Z` |
| decimal | A string-encoded decimal, for example `"4.327"` for 4.327 |

Fields documented as `string` that hold prices, quantities, amounts or fees are decimals.

## Commands

Commands such as [NewOrderSingle](https://docs.kraken.com/institutional/api-reference/prime-websocket/new-order-single.md) use the same envelope, with the command name in `type` and the command fields in a `data` array. A command can return an error response; otherwise, read its results from the matching subscription (for example, ExecutionReport for orders). A missing required field is not always reported. A NewOrderSingle without `TimeInForce` is rejected with an ExecutionReport, but an OrderCancelReplaceRequest without `Symbol` gets no response at all. Always set every required field.
