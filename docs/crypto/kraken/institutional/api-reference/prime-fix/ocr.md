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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-fix/ocr'
updated_at: 2026-12-04
---

# Order Cancel Request

> Cancel an existing order via FIX.

Cancel an existing order.

A successful order cancellation will result in an [execution report](https://docs.kraken.com/institutional/api-reference/prime-fix/er.md) with the OrdStatus set to 4 (Canceled).
Unsuccessful cancellation requests will result in an [Order Cancel Reject](https://docs.kraken.com/institutional/api-reference/prime-fix/ocrej.md) message with the reason of the rejection.

> [tab] FIX Specification
>
> **header** *required*
>
> MsgType `F`
>
> **11 - ClOrdID** `string` *required*
>
> Unique ID of the cancel request, as assigned by the client. Must be 36 characters or fewer. UUIDs are recommended.
>
> **41 - OrigClOrdID** `string` *required*
>
> ClOrdID(11) of the previous non-rejected order.
>
> **55 - Symbol** `string` *required*
>
> The symbol of the currency pair of the order, in the format `BASE-QUOTE`.
>
> **54 - Side** `integer` *required*
>
> Side of the order.
>
> <ul>
>   \*\*Possible values: \*\*
>   <li>`1` : Buy</li>
>   <li>`2` : Sell</li>
> </ul>
>
> **60 - TransactTime** `string` *required*
>
> Business timestamp for this request, in UTC.
>
> **trailer** *required*
