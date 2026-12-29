---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/block-rfq/private-get_block_rfq_account_quote_limits
api_type: JSON-RPC
updated_at: 2026-12-29 19:06:54.383784
---

# private/get_block_rfq_account_quote_limits

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Returns Block RFQ maker quote limits configured for the account (or for a subaccount when `subaccount_id` is provided). Returns an empty array when no matching limits are configured.

**Requirements**
- Uses the `account:read` scope (not `block_rfq:read`).
- Passing `subaccount_id` requires the `mainaccount` scope and a non-removed, non-vault subaccount belonging to the same main account.

**Constraints**
- Omit `currency_pair`, `kind`, or `subaccount_id` to leave them unset; passing `null` is rejected.
- `kind` cannot be specified without `currency_pair`.
- Request filtering uses `kind`; response items return the field as `instrument_kind`.

**Errors**
- `invalid_params` — `kind` is set without `currency_pair`, a parameter is unsupported or `null`, or `subaccount_id` is not allowed.

To create, update, or remove limits, use [private/set_block_rfq_account_quote_limits](https://docs.deribit.com/api-reference/block-rfq/private-set_block_rfq_account_quote_limits).

**📖 Related Article:** [Deribit Block RFQ API walkthrough](https://docs.deribit.com/articles/block-rfq-api-walkthrough)

**Scope:** `account:read` (plus `mainaccount` when `subaccount_id` is provided)

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_block_rfq_account_quote_limits)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_block_rfq_account_quote_limits
openapi: 3.0.0
info:
  title: Deribit API
  version: 2.1.1
servers:
  - url: https://test.deribit.com/api/v2
security: []
tags:
  - name: WebSocket Only
    description: Can only be used over websockets.
  - name: Public
    description: Public methods can be used without authentication.
  - name: Private
    description: >-
      <p>Private methods require authentication. All requests must include a
      valid OAuth2 token.</p>

      <p>A token can be requested using the <a
      href="#public-auth">/public/auth</a> method.</p>

      <p>When using the websockets protocol, the token must be included as a
      parameter <code>access_token</code> in the message. When using REST (HTTP
      GET), the token may also be passed in the <code>Authorization</code>
      header.</p>
  - name: Authentication
  - name: Session Management
  - name: Subscription Management
    description: >-
      Subscription works as [notifications](#notifications), so users will
      automatically (after subscribing) receive messages from the server.
      Overview for each channel response format is described in
      [subscriptions](#subscriptions) section.
  - name: Account Management
  - name: Trading
  - name: Market Data
  - name: Wallet
  - name: Chat
  - name: lsp
    description: >-
      Methods and notifications for the Liquidity Support Program (LSP), the
      mechanism that assigns risk from liquidated positions to designated LSP
      participant subaccounts before falling back to auto-deleveraging (ADL).
paths:
  /private/get_block_rfq_account_quote_limits:
    get:
      tags:
        - Block RFQ
        - Private
      description: >+
        Returns Block RFQ maker quote limits configured for the account (or for
        a subaccount when `subaccount_id` is provided). Returns an empty array
        when no matching limits are configured.


        **Requirements**

        - Uses the `account:read` scope (not `block_rfq:read`).

        - Passing `subaccount_id` requires the `mainaccount` scope and a
        non-removed, non-vault subaccount belonging to the same main account.


        **Constraints**

        - Omit `currency_pair`, `kind`, or `subaccount_id` to leave them unset;
        passing `null` is rejected.

        - `kind` cannot be specified without `currency_pair`.

        - Request filtering uses `kind`; response items return the field as
        `instrument_kind`.


        **Errors**

        - `invalid_params` — `kind` is set without `currency_pair`, a parameter
        is unsupported or `null`, or `subaccount_id` is not allowed.


        To create, update, or remove limits, use
        [private/set_block_rfq_account_quote_limits](https://docs.deribit.com/api-reference/block-rfq/private-set_block_rfq_account_quote_limits).


        **📖 Related Article:** [Deribit Block RFQ API
        walkthrough](https://docs.deribit.com/articles/block-rfq-api-walkthrough)


        **Scope:** `account:read` (plus `mainaccount` when `subaccount_id` is
        provided)


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_block_rfq_account_quote_limits)

      parameters:
        - name: subaccount_id
          in: query
          required: false
          schema:
            type: integer
            example: 9
          description: Id of a subaccount
        - name: currency_pair
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/index_name'
            example: btc_usd
          description: >
            Currency pair to filter by (for example, `btc_usd`).
            Case-insensitive; omit to return limits for all currency pairs. Do
            not pass `null`.


            Required when `kind` is provided.
        - name: kind
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/kind'
          description: >
            Instrument kind to filter by. Requires `currency_pair`. Omit to
            return limits for all kinds configured for that pair. Do not pass
            `null`.


            Block RFQ leg validation checks individual leg kinds (`future`,
            `option`, `spot`).
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 1
                  method: private/get_block_rfq_account_quote_limits
                  params:
                    currency_pair: btc_usd
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: >-
                  #/components/schemas/PrivateGetBlockRfqAccountQuoteLimitsResponse
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 1
                    result:
                      - currency_pair: btc_usd
                        instrument_kind: future
                        max_amount: 100000
                        max_spread: 50
                        allowed: true
                      - currency_pair: btc_usd
                        instrument_kind: option
                        max_amount: null
                        max_spread: null
                        allowed: false
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_block_rfq_account_quote_limits \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 1,
              "method": "private/get_block_rfq_account_quote_limits",
              "params": {
                "currency_pair": "btc_usd"
              }
            }'
components:
  schemas:
    index_name:
      enum:
        - btc_usd
        - eth_usd
        - ada_usdc
        - algo_usdc
        - avax_usdc
        - bch_usdc
        - bnb_usdc
        - btc_usdc
        - btcdvol_usdc
        - buidl_usdc
        - doge_usdc
        - dot_usdc
        - eurr_usdc
        - eth_usdc
        - ethdvol_usdc
        - hype_usdc
        - link_usdc
        - ltc_usdc
        - near_usdc
        - paxg_usdc
        - shib_usdc
        - sol_usdc
        - steth_usdc
        - ton_usdc
        - trump_usdc
        - trx_usdc
        - uni_usdc
        - usde_usdc
        - usyc_usdc
        - xrp_usdc
        - btc_usdt
        - eth_usdt
        - eurr_usdt
        - sol_usdt
        - steth_usdt
        - usdc_usdt
        - usde_usdt
        - btc_eurr
        - btc_usde
        - btc_usyc
        - eth_btc
        - eth_eurr
        - eth_usde
        - eth_usyc
        - steth_eth
        - paxg_btc
        - drbfix-btc_usdc
        - drbfix-eth_usdc
      type: string
      description: Index identifier, matches (base) cryptocurrency with quote currency
    kind:
      enum:
        - future
        - option
        - spot
        - future_combo
        - option_combo
      type: string
      description: >-
        Instrument kind: `"future"`, `"option"`, `"spot"`, `"future_combo"`,
        `"option_combo"`
    PrivateGetBlockRfqAccountQuoteLimitsResponse:
      properties:
        jsonrpc:
          type: string
          enum:
            - '2.0'
          description: The JSON-RPC version (2.0)
        id:
          type: integer
          description: The id that was sent in the request
        result:
          type: array
          items:
            $ref: '#/components/schemas/block_rfq_account_quote_limit'
          description: >-
            List of configured Block RFQ account quote limit entries. Empty when
            no matching limits exist.
      required:
        - result
        - jsonrpc
      type: object
    block_rfq_account_quote_limit:
      properties:
        currency_pair:
          type: string
          example: btc_usd
          description: >-
            Lowercase underscore-separated currency pair (for example,
            `"btc_usd"`).
        instrument_kind:
          $ref: '#/components/schemas/kind'
        max_amount:
          type: number
          nullable: true
          example: 100000
          description: >-
            Maximum aggregated open quote amount in the same direction for this
            `(currency_pair, instrument_kind)`, in leg trade-size units (USD for
            perpetual and inverse futures; base currency for options and linear
            futures). `null` when unset.
        max_spread:
          type: integer
          nullable: true
          example: 50
          description: >-
            Maximum allowed deviation from the instrument's mark (reference)
            price in basis points (`1` bps = `0.01%`), rounded to the
            instrument's order-book tick size. `null` when unset.
        allowed:
          type: boolean
          example: true
          description: >-
            Whether Block RFQ quoting is allowed for this `(currency_pair,
            instrument_kind)`.
      required:
        - currency_pair
        - instrument_kind
        - max_amount
        - max_spread
        - allowed
      type: object

````

## Related topics

- [private/set_block_rfq_account_quote_limits](https://docs.deribit.com/api-reference/block-rfq/private-set_block_rfq_account_quote_limits.md)
- [private/get_block_rfq_quotes](https://docs.deribit.com/api-reference/block-rfq/private-get_block_rfq_quotes.md)
- [private/get_block_rfqs](https://docs.deribit.com/api-reference/block-rfq/private-get_block_rfqs.md)
- [private/add_block_rfq_quote](https://docs.deribit.com/api-reference/block-rfq/private-add_block_rfq_quote.md)
- [private/get_block_rfq_user_info](https://docs.deribit.com/api-reference/block-rfq/private-get_block_rfq_user_info.md)