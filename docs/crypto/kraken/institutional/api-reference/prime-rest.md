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
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-rest'
updated_at: 2026-12-06
---

# Prime REST

> Programmatic access to Kraken Prime settlement

The Prime REST API provides programmatic access to Kraken's Prime brokerage
services. Use it to drive the settlement lifecycle for Prime trading
activity.

For trade execution and live exposure data, pair Prime REST with the
[Prime WebSocket API](https://docs.kraken.com/institutional/api-reference/prime-websocket/authentication.md) (real-time)
or the [Prime FIX API](https://docs.kraken.com/institutional/api-reference/prime-fix/overview.md)
(session-based, deterministic ordering).

> [!NOTE]
>
> Access to Prime requires onboarding. Contact
> [prime\_trading@kraken.com](mailto:prime_trading@kraken.com) or your Account
> Manager to begin.

## Connection

```text theme={null}
https://api.kraken.com/0
```

## Authentication

Prime REST uses the same HMAC-SHA512 signature scheme as the Spot REST API.
See the [Spot REST authentication
guide](https://docs.kraken.com/exchange/guides/rest/authentication.md) for the exact request signing
flow — the algorithm, headers, and nonce handling are identical.

Sign requests with a standard Kraken API key that has the permissions listed
below.

### API key permissions

| Endpoints | Required key permissions | Also required for organization keys |
| :- | :- | :- |
| `GetPrimeSettlementBatch`, `ListPrimeSettlementBatches` | **Orders and trades - Query open orders & trades** and **Orders and trades - Query closed orders & trades** | None |
| `CreatePrimeSettlementBatch`, `SettlePrimeSettlementBatchAsset` | **Orders and trades - Create & modify orders** | **Prime Ops** |

If your Prime account belongs to an organization, enable **Prime Ops** on the
API key in addition to the permissions above. Requests from an organization
key without **Prime Ops** are rejected with
`EGeneral:Permission denied:prime ops`.

## Typical workflow

**1. Trade**

Execute trades over Prime WebSocket or Prime FIX. Trades book against
your Prime credit line.

**2. Snapshot a settlement batch**

At the end of a trading period, call
[`CreatePrimeSettlementBatch`](https://docs.kraken.com/api-reference/settlement/create-prime-settlement-batch)
to capture all unsettled trades into a batch. Each batch contains legs
representing the net position per asset, and `trade_ids` listing the
trade IDs included in the snapshot. Only one batch per `asset_kind` can
be active at a time.

**3. Wait for Kraken to confirm the batch**

A new batch has `confirmed: false` until Kraken confirms it. There is no
confirm endpoint. Poll
[`GetPrimeSettlementBatch`](https://docs.kraken.com/api-reference/settlement/get-prime-settlement-batch)
until `batch.attributes.confirmed` is `true` before you settle. Calling
`SettlePrimeSettlementBatchAsset` on an unconfirmed batch returns
`EOTC:Conflict:settlement batch is not confirmed`.

**4. Settle each outgoing leg**

For each `outgoing` leg you owe (where `can_settle` is `true`), call
[`SettlePrimeSettlementBatchAsset`](https://docs.kraken.com/api-reference/settlement/settle-prime-settlement-batch-asset)
to initiate the transfer. Kraken settles `incoming` legs. Track progress and retrieve `trade_ids` via
[`GetPrimeSettlementBatch`](https://docs.kraken.com/api-reference/settlement/get-prime-settlement-batch).

## Endpoint groups

> [card] [Settlement](https://docs.kraken.com/api-reference/settlement/create-prime-settlement-batch.md)
>
> Snapshot trades into batches and settle each leg.

## Errors

Responses include `result` and `error`. On success, `error` is an empty array.

Common error prefixes:

| Prefix | Meaning |
| :- | :- |
| `EOTC:Invalid arguments` | Invalid or missing request fields, or resource not found |
| `EOTC:Conflict` | Request conflicts with current state |
| `EGeneral:Permission denied` | The API key lacks a required permission |
| `EAPI:Invalid key` | The API key is not valid |
| `EService:Unavailable` | Service temporarily unavailable |
| `EGeneral:Internal error` | Unexpected server error (HTTP 500) |

Settlement errors you may encounter:

| Error | Meaning |
| :- | :- |
| `EOTC:Conflict:client already has an active settlement batch for this kind` | A batch of this `asset_kind` is still open. Settle it before you create another. |
| `EOTC:Invalid arguments:no trades to settle for asset kind <kind>` | There are no unsettled trades to capture. |
| `EOTC:Invalid arguments:settlement batch not found` | No batch with this `batch_id` exists on your account. |
| `EOTC:Invalid arguments:settlement batch leg not found` | The batch has no leg for this `asset`. |
| `EOTC:Conflict:settlement batch is not confirmed` | Wait until `confirmed` is `true` on `GetPrimeSettlementBatch`, then retry. |
| `EOTC:Conflict:settlement batch leg is locked` | The leg is already settled or being settled. |
| `EOTC:Invalid arguments:incoming legs are not supported for spot transfers` | Kraken settles `incoming` legs; only settle `outgoing` legs. |
| `EService:Unavailable` | Prime settlement is temporarily offline. Batch reads keep working; retry creates and settles later. |

## Related

> [card] [Prime WebSocket](https://docs.kraken.com/institutional/api-reference/prime-websocket/authentication.md)
>
> Real-time order entry, executions, exposure, and balance streaming.

> [card] [Prime FIX](https://docs.kraken.com/institutional/api-reference/prime-fix/overview.md)
>
> Session-based order entry with deterministic ordering and replay.

> [card] [Spot REST authentication](https://docs.kraken.com/exchange/guides/rest/authentication.md)
>
> HMAC-SHA512 signing flow shared with Prime REST.

> [card] [Choose your protocol](https://docs.kraken.com/institutional/guides/overview.md#choosing-your-protocol)
>
> Which Institutional API fits your workflow.
