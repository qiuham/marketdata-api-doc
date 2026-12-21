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
source_url: 'https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_group'
updated_at: 2026-12-21
---

# Cancel Group

> Cancel a group of related orders by group identifier via WebSocket

WSS
ws-auth.kraken.com/v2
cancel\_group

The `cancel_group` request cancels a single group of orders, identified by the Kraken group identifier returned by [`add_group`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/add_group).

Cancelling the group cancels the orders belonging to it and closes the group. On success, the identifiers of the cancelled orders are returned.

Note, the details of the individual cancelled orders will also be streamed on the [`executions`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/executions) channel.

To cancel a single order within a group rather than the whole group, use [`cancel_order`](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/cancel_order). See the [group orders guide](https://docs.kraken.com/exchange/guides/general/group-orders.md) for the effect of cancelling an individual order by role.

> [tab] Request
>
> **method** `string` *required*
>
> Value: `cancel_group`
>
> **params** `object` *required*
>
> **properties**
>
> **group\_id** `string` *required*
>
> Example: `"GA5JGQ-SBMRC-SCJ7J7"`
>
> The Kraken group identifier of the group to be cancelled.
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
> Value: `cancel_group`
>
> **result** `object`
>
> **properties**
>
> **group\_id** `string`
>
> Example: `"GA5JGQ-SBMRC-SCJ7J7"`
>
> The Kraken group identifier of the cancelled group.
>
> **order\_ids** `array of string`
>
> Kraken order identifiers for the orders cancelled in this group.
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

```json Request theme={null}
{
    "method": "cancel_group",
    "params": {
        "group_id": "GA5JGQ-SBMRC-SCJ7J7",
        "token": "zGXT1dUQQjJjy5VmGXMegdDQngXXehNo5qbMBVolwEQ"
    },
    "req_id": 123456789
}
```

```json Response theme={null}
{
    "method": "cancel_group",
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
