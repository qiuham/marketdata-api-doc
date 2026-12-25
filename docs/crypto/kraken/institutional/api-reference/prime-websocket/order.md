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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-websocket/order'
updated_at: 2026-12-25
---

# Order Updates

> Authenticated channel for streaming real-time order status updates.

> [!NOTE]
>
> Authenticated channel. Connect to: `wss://wss.prime.kraken.com/ws/v1`

Request stream of Order updates. Each Order update carries the latest state of an order, with fields similar to [ExecutionReport](https://docs.kraken.com/institutional/api-reference/prime-websocket/execution-report.md).

## Subscribe Request

> [tab] Subscribe Schema
>
> **reqid** `number` *required*
>
> Request ID - will be echoed back in the response structure.
>
> **type** `string` *required*
>
> Request type. Value: `subscribe`
>
> **streams** `array` *required*
>
> Array containing the Order stream configuration.
>
> **properties**
>
> **name** `string` *required*
>
> Subscription name. Value: `Order`
>
> **StartDate** `string`
>
> If provided, the subscription will return orders that were submitted after this time. An ISO-8601 UTC string of the form 2019-02-13T05:17:32.000000Z.
>
> **EndDate** `string`
>
> If provided, the subscription will return orders that were submitted before this time. An ISO-8601 UTC string of the form 2019-02-13T05:17:32.000000Z.
>
> **Symbol** `string`
>
> If provided, Symbol of the security to get the orders for.
>
> **Statuses** `array`
>
> If provided, array of order statuses to include, for example `["New", "Filled"]`. A comma-separated string is not supported and returns no data.
>
> **OrderID** `string`
>
> If provided, filter by OrderID.
>
> **RFQID** `string`
>
> If provided, filter by RFQID.
>
> **MarketAccounts** `array`
>
> If provided, array of market account names to filter by, for example `["default"]`.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 7,
>   "type": "subscribe",
>   "streams": [
>     {
>       "name": "Order",
>       "StartDate": "2021-09-14T00:00:00.000000Z"
>     }
>   ]
> }
> ```

## Response

> [tab] Response Schema
>
> **reqid** `number` *required*
>
> A number that relates this response to a request.
>
> **type** `string` *required*
>
> The type of message sent.
>
> **ts** `string` *required*
>
> An ISO-8601 UTC string of the form `2019-02-13T05:17:32.000000Z`.
>
> **initial** `boolean`
>
> If this is initial data for a request, the initial flag will be set.
>
> **seqNum** `number` *required*
>
> The sequence number for this response per request.
>
> **action** `string`
>
> "Update" or "Remove" - tells the client if the given entity should be removed or added/updated.
>
> **data** `array` *required*
>
> Array of Order data with a similar structure to [ExecutionReport](https://docs.kraken.com/institutional/api-reference/prime-websocket/execution-report.md). Each update carries the ExecutionReport fields for the order's latest state, such as `SubmitTime`, `ExecID`, `LeavesQty`, `CumQty`, `AvgPx`, `TimeInForce` and `AmountCurrency`; see ExecutionReport for their descriptions and allowed values. The fields below are always present.
>
> **properties**
>
> **Timestamp** `string` *required*
>
> Timestamp of the message.
>
> **Symbol** `string` *required*
>
> Symbol of the order security.
>
> **OrderID** `string` *required*
>
> Server assigned Order ID, will be a UUID.
>
> **ClOrdID** `string` *required*
>
> Client assigned Order ID for the last request.
>
> **Side** `string` *required*
>
> "Buy" or "Sell".
>
> **ExecType** `string` *required*
>
> Describes the specific execution.
>
> **OrdStatus** `string` *required*
>
> Identifies current status of order.
>
> **OrderQty** `string` *required*
>
> Order quantity.
>
> **OrdType** `string` *required*
>
> Order type.
>
> **Currency** `string` *required*
>
> Currency of Quantity.
>
> **DecisionStatus** `string`
>
> Whether the order is working. See [ExecutionReport](https://docs.kraken.com/institutional/api-reference/prime-websocket/execution-report.md) for the possible values.
>
> **CustomerUser** `string`
>
> The Prime API user associated with this order.
>
> **MarketAccount** `string`
>
> Market account the order was placed on, for example `default`.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 7,
>   "type": "Order",
>   "ts": "2021-09-14T22:26:44.518538Z",
>   "initial": false,
>   "seqNum": 3,
>   "data": [
>     {
>       "Timestamp": "2021-09-14T22:26:44.505519Z",
>       "Symbol": "BTC-USD",
>       "OrderID": "b35b1c3b-a304-4224-919f-9db1319de188",
>       "ClOrdID": "d7635e40-15aa-11ec-b0a2-2554a9e1e7a4",
>       "SubmitTime": "2021-09-14T22:26:44.457050Z",
>       "ExecID": "c73fcf77-aaa1-46e7-9260-f625d6416646",
>       "Side": "Buy",
>       "ExecType": "New",
>       "OrdStatus": "New",
>       "OrderQty": "0.10000000",
>       "OrdType": "Market",
>       "Currency": "BTC",
>       "LeavesQty": "0.10000000",
>       "CumQty": "0",
>       "AvgPx": "0",
>       "TimeInForce": "FillOrKill",
>       "LastPx": "0",
>       "LastQty": "0",
>       "LastAmt": "0",
>       "LastFee": "0",
>       "CumAmt": "0",
>       "DecisionStatus": "Active",
>       "AmountCurrency": "USD",
>       "CustomerUser": "tom@company.com",
>       "MarketAccount": "default"
>     }
>   ]
> }
> ```
