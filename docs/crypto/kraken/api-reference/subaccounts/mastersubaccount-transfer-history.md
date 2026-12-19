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
source_url: 'https://docs.kraken.com/api-reference/subaccounts/mastersubaccount-transfer-history'
updated_at: 2026-12-19
---

# Master/subaccount transfer history

> List successful transfers involving one selected account within the master/subaccount model supported by `/0/private/AccountTransfer`, newest first.

Transfers between accounts in the newer Organisations model and wallet transfers, including transfers between Spot and Futures, are excluded.

Omit the account selectors to use the authenticated user's current account. Use `x-account-id` to select an authorized account by its public account ID (IIBAN), or `account_id` to select an authorized wallet account. Each request selects one account; `all` and multiple account IDs are not supported. Results also respect any query-time restrictions configured on the API key.

To retrieve another page, pass `next_cursor` from the previous response as `cursor`, keeping the same account selection. Stop when `next_cursor` is absent.

Use the standard [Spot REST authentication](/exchange/guides/rest/authentication), as for `AccountTransfer`.

**API Key Permissions Required:** `Funds permissions - Query`




## OpenAPI

````yaml /openapi/spot-rest.yaml post /private/ListAccountTransfers
openapi: 3.0.0
info:
  title: REST API
  version: 1.1.0
  description: ''
servers:
  - url: https://api.kraken.com/0
    description: Production Server
security:
  - API-Key: []
    API-Sign: []
tags:
  - name: Market Data
  - name: Account Data
  - name: Trading
  - name: Algo Trading
    description: >
      Algo Trading endpoints create and manage **strategies**: parent
      instructions that Kraken executes on your behalf as a series of regular
      child orders.


      The only strategy available today is **TWAP** (time-weighted average
      price). A TWAP buys or sells a total `volume` evenly between `starttm` and
      `expiretm`. How child orders are sized, timed and placed is managed by
      Kraken and may change as execution improves.


      An algo runs as a strategy. In Kraken Pro, TWAP strategies show under
      Bots.


      ### Strategy lifecycle


      `pending` → `open` → `closed` | `expired` | `cancelled`


      - `pending`: accepted, waiting for `starttm`.

      - `open`: running, child orders are being placed.

      - `closed`: the full `volume` was filled before `expiretm`.

      - `expired`: `expiretm` was reached before the full `volume` was filled.

      - `cancelled`: cancelled with `CancelStrategy`.


      TWAP child orders are immediate-or-cancel limit orders and do not rest on
      the book. Completed child orders appear in `ClosedOrders`, and fills
      appear in trade history. Use the strategy endpoints to monitor overall
      progress.
  - name: funding-beta
    x-group: Funding (Beta)
    x-displayName: Funding (Beta)
  - name: Funding
    x-group: Funding (Legacy)
    x-displayName: Funding (Legacy)
  - name: Transfers
  - name: Subaccounts
    description: >-
      Subaccounts are currently only available to institutional clients. Please
      contact your Account Manager for more details.
  - name: Earn
    description: >
      The earn API allows interacting with all of Kraken's yield generating
      products. It replaces the old `/staking` part of the API.


      The different available earn products are represented by earn strategies.
      This corresponds to the legacy `Staking/Assets`. `Stake`/`Unstake` are
      replaced by `Allocate`/`Deallocate`.


      ### Overview of the available endpoints under `/Earn`:


      - `Strategies` - list all earn strategies for which you are eligible or
      have a balance.

      - `Allocations` - lists the balance in your earn account for each
      strategy. Requires the `Query Funds` API key permission.

      - `Allocate`/`Deallocate` - allocate/deallocate to an earn strategy
      through an async operation. Requires the `Earn Funds` API key permission.

      - `AllocateStatus`/`DeallocateStatus` - verifies the state of the last
      allocation/deallocation. Requires the `Earn Funds` or `Query Funds` API
      key permission.


      ### Example usage:


      ### Determine which funds are earning rewards:


      1. Call `Strategies` to obtain information about the relevant strategy.
      The `lock_type` field shows whether bonding/unbonding funds are earning
      yield. The relevant fields are `bonding_rewards`/`unbonding_rewards`.

      2. Call `Allocations` for the relevant strategy. From the previous step,
      for strategies where bonding/unbonding does not earn yield, substract
      these balances from `amount_allocated.total` to determine which balances
      are currently earning.


      ### Get allocatable balance:


      Call `/0/private/BalanceEx`, subtract `hold_trading` amount. Remaining
      balance is available for allocation to a strategy.


      ### Geo restrictions:


      Some earn strategies are not available in all geographic regions.
      `Strategies` will return only strategies available to the caller.
  - name: Transparency
paths:
  /private/ListAccountTransfers:
    post:
      tags:
        - Subaccounts
      summary: Master/subaccount transfer history
      description: >
        List successful transfers involving one selected account within the
        master/subaccount model supported by `/0/private/AccountTransfer`,
        newest first.


        Transfers between accounts in the newer Organisations model and wallet
        transfers, including transfers between Spot and Futures, are excluded.


        Omit the account selectors to use the authenticated user's current
        account. Use `x-account-id` to select an authorized account by its
        public account ID (IIBAN), or `account_id` to select an authorized
        wallet account. Each request selects one account; `all` and multiple
        account IDs are not supported. Results also respect any query-time
        restrictions configured on the API key.


        To retrieve another page, pass `next_cursor` from the previous response
        as `cursor`, keeping the same account selection. Stop when `next_cursor`
        is absent.


        Use the standard [Spot REST
        authentication](/exchange/guides/rest/authentication), as for
        `AccountTransfer`.


        **API Key Permissions Required:** `Funds permissions - Query`
      operationId: listAccountTransfers
      parameters:
        - $ref: '#/components/parameters/account_id'
        - in: header
          name: x-account-id
          description: >-
            Public account ID (IIBAN) of an account the API key is authorized to
            query. Omit to use the authenticated user's current account.
          required: false
          schema:
            type: string
          example: ABCD 1234 EFGH 5678
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - nonce
              properties:
                nonce:
                  $ref: '#/components/schemas/nonce'
                cursor:
                  type: string
                  minLength: 1
                  maxLength: 64
                  description: >-
                    Continuation token from the previous response's
                    `next_cursor`. Omit for the first page.
                limit:
                  type: integer
                  minimum: 1
                  maximum: 50
                  default: 50
                  description: Maximum number of transfers to return.
              example:
                nonce: 1796083200000
                limit: 50
      responses:
        '200':
          description: >-
            Legacy response envelope. On success, `error` is empty and `result`
            contains the page. On failure, `error` contains the API errors.
          content:
            application/json:
              schema:
                type: object
                required:
                  - error
                properties:
                  error:
                    $ref: '#/components/schemas/error'
                  result:
                    type: object
                    required:
                      - transfers
                    properties:
                      transfers:
                        type: array
                        description: >-
                          Successful transfers involving the selected account,
                          newest first. Empty when no transfers match.
                        items:
                          type: object
                          required:
                            - transfer_id
                            - amount
                            - initiated_at
                          properties:
                            transfer_id:
                              type: string
                              description: >-
                                Transfer identifier, also used as the related
                                ledger entry's `refid`.
                            from:
                              type: object
                              description: Source account, when available.
                              properties:
                                iban:
                                  type: string
                                  description: >-
                                    Public account ID (IIBAN) of the source
                                    account owner, when available.
                            to:
                              type: object
                              description: Recipient account, when available.
                              properties:
                                iban:
                                  type: string
                                  description: >-
                                    Public account ID (IIBAN) of the recipient
                                    account owner, when available.
                            amount:
                              type: object
                              description: >-
                                Exact original transfer amount, before any loan
                                repayment deductions.
                              required:
                                - asset
                                - amount
                              properties:
                                asset:
                                  type: object
                                  required:
                                    - name
                                  properties:
                                    class:
                                      type: string
                                      description: Asset class, such as `currency`.
                                    name:
                                      type: string
                                      description: Asset name, such as `XBT`.
                                amount:
                                  type: string
                                  description: Exact decimal amount.
                            initiated_at:
                              type: string
                              format: date-time
                              description: >-
                                Time the transfer was requested, in RFC 3339
                                format.
                      next_cursor:
                        type: string
                        description: >-
                          Continuation token for the next page. Present only
                          when more results are available.
                example:
                  error: []
                  result:
                    transfers:
                      - transfer_id: TOH3AS2-LPCWR8-JDQGEU
                        from:
                          iban: ABCD 1234 EFGH 5678
                        to:
                          iban: IJKL 0987 MNOP 6543
                        amount:
                          asset:
                            class: currency
                            name: XBT
                          amount: '0.1'
                        initiated_at: '2026-12-01T00:00:00Z'
components:
  parameters:
    account_id:
      in: query
      name: account_id
      description: >-
        Public wallet account ID. Omit to use the authenticated user's default
        wallet. See [List Wallet
        Accounts](/api-reference/account-data/list-wallet-accounts).
      schema:
        type: string
      example: WX6V-JUKW-KKPB-QE36
      x-selected-account: true
      style: form
  schemas:
    nonce:
      description: Nonce used in construction of `API-Sign` header
      type: integer
      format: int64
    error:
      type: array
      items:
        description: Kraken API error
        type: string
        example: EGeneral:Invalid arguments
  securitySchemes:
    API-Key:
      type: apiKey
      description: The "API-Key" header should contain your API key.
      name: API-Key
      in: header
    API-Sign:
      type: apiKey
      description: >-
        Authenticated requests should be signed with the "API-Sign" header,
        using a signature generated with your private key, nonce, encoded
        payload, and URI path (including any query string, signed exactly as
        sent).
      name: API-Sign
      in: header
      x-default: <api-sign>

````
