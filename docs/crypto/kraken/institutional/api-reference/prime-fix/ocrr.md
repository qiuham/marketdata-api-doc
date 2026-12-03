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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-fix/ocrr'
updated_at: 2026-12-03
---

# Order Cancel Replace Request

> Amend the price, quantity, or other attributes of an existing FIX order.

The Order Cancel-Replace Request message (MsgType=G) is used to amend the price or quantity of an existing order.

> [tab] FIX Specification
>
> **header** *required*
>
> MsgType `G`
>
> **11 - ClOrdID** `string` *required*
>
> Unique ID of the cancel/replace request, as assigned by the client. Must be 36 characters or fewer. UUIDs are recommended.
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
> **40 - OrdType** `char` *required*
>
> The execution model of the order.
>
> <ul>
>   \*\*Possible values: \*\*
>   <li>`1` : Market</li>
>   <li>`2` : Limit</li>
> </ul>
>
> **38 - OrderQty** `float` *required*
>
> New total size of the order, in units of Currency(15), including any quantity already filled. For example, replacing a 10 order that has 3 filled with OrderQty(38)=8 leaves 5 open.
>
> **44 - Price** `float`
>
> Limit price of the order. Required when OrdType(40)=2 (Limit).
>
> **60 - TransactTime** `string` *required*
>
> Business timestamp for this request, in UTC. See [Timestamps](https://docs.kraken.com/institutional/api-reference/prime-fix/overview.md#timestamps).
>
> **trailer** *required*
