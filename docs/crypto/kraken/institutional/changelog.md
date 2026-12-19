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
source_url: 'https://docs.kraken.com/institutional/changelog'
updated_at: 2026-12-19
---

# Release notes

> A history of changes to Kraken's Institutional APIs

## 2026

### 17 December 2026 — Custody REST vault assets endpoint

* Added `GET /v0/insto/custody/vaults/{vault_id}/assets` (`List vault assets`), which returns the custody assets a specific vault can be funded with, including vault-scoped funding flags (`deposit`, `withdraw`, `transfer_to_spot`, `transfer_to_vault`) and organization restrictions.
* Clarified that `GET /v0/insto/custody/assets` (`List assets`) returns the unauthenticated platform-level catalog; use `GET /v0/insto/custody/vaults/{vault_id}/assets` for vault-specific funding availability.

### 17 December 2026 — Prime market accounts

* Prime WebSocket: documented `MarketAccount` on NewOrderSingle and QuoteRequest. It's required when you can trade on more than one market account, and an RFQ order must use the quote's market account
* Prime WebSocket: added the `MarketAccounts` subscription filter to Balance, Exposure, Order, ExecutionReport, Trade and Quote, and the `MarketAccount` field to Balance, Exposure, Order and ExecutionReport
* Prime WebSocket: expanded `MarketAccountAuthorizations` on User
* Prime FIX: Account(1) on New Order Single is required when you can trade on more than one active market account. A missing or unknown account is rejected with OrdRejReason(103)=15 and Text(58) `Bad Account`. Execution Report returns Account(1)

### 30 November 2026 — Prime documentation corrections

* Prime WebSocket: the authentication signature uses URL-safe base64
* Prime WebSocket: `Statuses` on Order and ExecutionReport is an array, `TimeInForce` is required except on RFQ orders, and OrderCancelReplaceRequest can't change an order's strategy
* Prime WebSocket: documented `CumFee` and `DecisionStatus` on ExecutionReport, the `page` flag on paged responses, and the common error response
* Prime REST: documented the leg and spot transfer `id` fields, which fields are omitted rather than null, and that a `limit` above 200 is treated as 200
* Prime FIX: documented EncryptMethod(98) and RawDataLength(95) on Logon, and that the Logon signature uses URL-safe base64

### 28 November 2026 — Prime REST API user endpoints removed

* Removed the Prime API user and API user key endpoints from Prime REST: `CreatePrimeApiUser`, `GetPrimeApiUser`, `ListPrimeApiUsers`, `UpdatePrimeApiUser`, `UpdatePrimeApiUserRoles`, `CreatePrimeApiUserKey`, `ListPrimeApiUserKeys`, `UpdatePrimeApiUserKey` and `DeletePrimeApiUserKey`. These endpoints are no longer available through the API
* Prime REST now covers settlement only

### 25 November 2026 — Prime WebSocket

* Added `ExternalComments` to `ExecutionReport`. It carries the comment the trading desk set when it placed the order. Only present on orders the desk places

### 20 November 2026 — Prime REST, WebSocket and FIX corrections

* Prime REST: added `settlement_due_at` to batches, `remaining_amount` and the `latest_spot_transfer` fields to legs, and the missing settle errors
* Prime WebSocket: added the missing ExecutionReport fields, including `OrdRejReason`, `CxlRejReason`, `Text`, `FeeCurrency` and `LastFeeCurrency`
* Prime WebSocket: added the Order lifecycle page with the order state change matrices, and the RFQ workflow
* Prime WebSocket: documented the `StopMarket`, `TWAP` and `TimeSliced` strategies on New Order Single, added an example request for each order strategy, and fixed the `SteadyPace` example clip size
* Prime WebSocket: all streams require an authenticated connection; reference data and market data pages no longer say "Public channel"
* Prime FIX: added the Overview page (connectivity, session setup, timestamps, cancel on disconnect, drop copy) and the Order lifecycle page with the FIX order state change matrices
* Prime FIX: added the StopMarket strategy and the strategy parameters for StopLimit, StopMarket and TakeProfitLimit on New Order Single
* Prime FIX: corrected required fields and descriptions on the header, New Order Single, Order Cancel Request, Execution Report and Security List, and replaced the `{{ Customer }}` placeholder in examples with explicit placeholder CompIDs

### 4 November 2026 — Prime REST permissions

* API keys that belong to an organization now need the **Prime Ops** permission for `CreatePrimeSettlementBatch`, `SettlePrimeSettlementBatchAsset`, and all API user and API user key endpoints. Requests without it are rejected with `EGeneral:Permission denied:prime ops`
* Documented the required API key permissions for the API user and API user key endpoints

### 8 October 2026 — OTC REST v1

* `GetOtcOptionsTradeHistory` now returns `symbol`, `premium_settlement_time`, `expiry_settlement_time`, `scheduled_premium_settlement_time` and `scheduled_expiry_settlement_time`, plus `reference_index` for cash-settled options
* Added the optional `updated_after` request parameter, which returns only trades whose trade, settlement, or close record was updated at or after the given time. `start_date` and `end_date` still apply.
* `symbol` keeps a fractional strike. 2.60 prints as `2.6`

### 7 September 2026 — Prime REST errors

* Corrected Prime REST error examples

### 2 September 2026 — OTC REST v1

* Added `GetOtcSpotTradeHistory` and `GetOtcOptionsTradeHistory` endpoints for retrieving booked OTC trade history
