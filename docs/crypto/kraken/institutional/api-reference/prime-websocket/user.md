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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-websocket/user'
updated_at: 2026-12-21
---

# User

> Authenticated channel for streaming updates for the current Prime API user.

> [!NOTE]
>
> Authenticated channel. Connect to: `wss://wss.prime.kraken.com/ws/v1`

Request for updates for this Prime API user. No subscription parameters required.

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
> Array containing the User stream configuration.
>
> **properties**
>
> **name** `string` *required*
>
> Subscription name. Value: `User`

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 10,
>   "type": "subscribe",
>   "streams": [
>     {
>       "name": "User"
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
> Array of User data.
>
> **properties**
>
> **CustomerUserID** `string` *required*
>
> Server assigned ID of this Prime API user.
>
> **Email** `string` *required*
>
> Email of the Prime API user.
>
> **DisplayName** `string` *required*
>
> Friendly name for the Prime API user.
>
> **Config** `array` *required*
>
> List of user config settings.
>
> **properties**
>
> **Timestamp** `number` *required*
>
> Timestamp of config setting update, as nanoseconds since the Unix epoch.
>
> **CustomerUserID** `string` *required*
>
> Prime API user for this config setting.
>
> **Mode** `string`
>
> Setting whether config is enabled, values Enabled or Disabled.
>
> **Key** `string` *required*
>
> User config key.
>
> **Value** `string` *required*
>
> Configuration value, JSON-serialized and transmitted as a string. Escaped characters in the wire format are normal JSON encoding.
>
> **Permissions** `array`
>
> List of permissions for the Prime API user.
>
> **MarketAccountAuthorizations** `object`
>
> Market accounts this user can access. Each key is a market account name, and each value is the list of permissions the user has on that account. Use these names as `MarketAccount` in [New Order Single](https://docs.kraken.com/institutional/api-reference/prime-websocket/new-order-single.md) and [Quote Request](https://docs.kraken.com/institutional/api-reference/prime-websocket/quote-request.md).
>
> * `read::*` permissions, such as `read::orders`, let the user see the account.
> * To trade on an account, the user needs both `read::*` and `write::*` permissions, such as `read::orders` and `write::orders`. Orders and quote requests on an account with only `read::*` or only `write::*` permissions fail with `Unauthorized command`.
>
> If this field is absent, the user isn't restricted and can view and trade on every market account of its organization. These accounts are listed in the [accounts overview](https://pro.kraken.com/app/prime/settlement) in the Prime UI. Each update contains the user's full map, so replace any previous value instead of merging it. When a user's last authorization is removed, the stream might not send an update without this field. To get the current state, subscribe again.

> [tab] Example
>
> ```json theme={null}
> {
>   "reqid": 10,
>   "type": "User",
>   "ts": "2021-09-15T03:33:07.545223Z",
>   "initial": true,
>   "seqNum": 1,
>   "data": [
>     {
>       "CustomerUserID": "174K1Q9GC0C00",
>       "Email": "tom@company.com",
>       "DisplayName": "Tom",
>       "Config": [
>         {
>           "Timestamp": 1628004805337309202,
>           "CustomerUserID": "174K1Q9GC0C00",
>           "Key": "recentSymbols",
>           "Value": "{\"BTC-USD\":[1626111502357],\"ADA-USD\":[1626732116743],\"BCH-USD\":[1628004751665]}"
>         },
>         {
>           "Timestamp": 1628004805377207692,
>           "CustomerUserID": "174K1Q9GC0C00",
>           "Key": "symbol",
>           "Value": "\"BTC-USD\""
>         }
>       ],
>       "Permissions": [
>         "read::orders",
>         "write::orders",
>         "read::marketdata",
>         "read::entity"
>       ],
>       "MarketAccountAuthorizations": {
>         "market-account-1": [
>           "read::orders",
>           "write::orders",
>           "read::marketdata",
>           "read::entity"
>         ],
>         "market-account-2": ["read::orders", "read::marketdata", "read::entity"]
>       }
>     }
>   ]
> }
> ```
