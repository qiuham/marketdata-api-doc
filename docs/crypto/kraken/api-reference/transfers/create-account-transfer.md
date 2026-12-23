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
source_url: 'https://docs.kraken.com/api-reference/transfers/create-account-transfer'
updated_at: 2026-12-23
---

# Create Account Transfer

> Transfer funds between accounts owned by the same user or organization, including Main (Kraken) and Pay (Krak).

Use [List Wallet Accounts](/api-reference/account-data/list-wallet-accounts) to find the public `account_id` for each account. Main and Krak have different account IDs: select the active `main` and `pay` accounts. Omitting `wallet` uses the ordinary balance of that exact account. To transfer back, swap `from` and `to`.

Use [Spot REST authentication](/exchange/guides/rest/authentication). For this endpoint, send the increasing authentication nonce in the `API-Nonce` header, not the body. Generate `API-Sign` using `/transfer/v1/account-transfers` as the URI path and the exact JSON body bytes as POST data.

Supply a fresh `Idempotency-Key` for each new transfer intent. To retry, keep the same key and JSON body, but use a fresh authentication nonce and signature. Requests with the same key and intent are deduplicated for at least 72 hours. Reusing the key for a different direct transfer is rejected. For organization transfers requiring approval, the first request wins even if a later request with the same key changes the body. Without an idempotency key, duplicate prevention is not guaranteed.

HTTP 200 does not by itself mean funds have moved: inspect `status`. `pending` means the transfer is executing or awaiting approval; `success` and `failed` are final outcomes. Organization approval requests can return `approval_request_id` before a `transfer_id` is available.

**API Key Permissions Required:** `transfer-internal`




## OpenAPI

````yaml /openapi/spot-rest.yaml post /transfer/v1/account-transfers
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
  /transfer/v1/account-transfers:
    post:
      tags:
        - Transfers
      summary: Create Account Transfer
      description: >
        Transfer funds between accounts owned by the same user or organization,
        including Main (Kraken) and Pay (Krak).


        Use [List Wallet
        Accounts](/api-reference/account-data/list-wallet-accounts) to find the
        public `account_id` for each account. Main and Krak have different
        account IDs: select the active `main` and `pay` accounts. Omitting
        `wallet` uses the ordinary balance of that exact account. To transfer
        back, swap `from` and `to`.


        Use [Spot REST authentication](/exchange/guides/rest/authentication).
        For this endpoint, send the increasing authentication nonce in the
        `API-Nonce` header, not the body. Generate `API-Sign` using
        `/transfer/v1/account-transfers` as the URI path and the exact JSON body
        bytes as POST data.


        Supply a fresh `Idempotency-Key` for each new transfer intent. To retry,
        keep the same key and JSON body, but use a fresh authentication nonce
        and signature. Requests with the same key and intent are deduplicated
        for at least 72 hours. Reusing the key for a different direct transfer
        is rejected. For organization transfers requiring approval, the first
        request wins even if a later request with the same key changes the body.
        Without an idempotency key, duplicate prevention is not guaranteed.


        HTTP 200 does not by itself mean funds have moved: inspect `status`.
        `pending` means the transfer is executing or awaiting approval;
        `success` and `failed` are final outcomes. Organization approval
        requests can return `approval_request_id` before a `transfer_id` is
        available.


        **API Key Permissions Required:** `transfer-internal`
      operationId: createAccountTransferV1
      parameters:
        - in: header
          name: Idempotency-Key
          required: false
          description: >-
            UUID identifying one transfer intent. Reuse it only when retrying
            the same request.
          schema:
            type: string
            format: uuid
          example: 06620135-9f63-41c4-a263-517c676eb69f
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - from
                - to
                - amount
              properties:
                from:
                  description: Source account and optional wallet.
                  allOf:
                    - $ref: '#/components/schemas/AccountTransferParticipant'
                to:
                  description: Destination account and optional wallet.
                  allOf:
                    - $ref: '#/components/schemas/AccountTransferParticipant'
                amount:
                  type: object
                  required:
                    - asset_amount
                  properties:
                    asset_amount:
                      type: object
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
                              maxLength: 32
                              default: currency
                              description: >-
                                Asset class, such as currency or
                                tokenized_asset.
                            name:
                              type: string
                              minLength: 1
                              maxLength: 16
                              description: Asset name, for example USDC.
                        amount:
                          type: string
                          pattern: ^[+]?(([0-9]+(\.[0-9]*)?)|(\.[0-9]+))$
                          description: >-
                            Positive decimal amount, encoded as a string to
                            preserve precision. Zero is rejected.
                          example: '0.01'
                    rebase_multiplier:
                      type: string
                      enum:
                        - rebased
                        - base_tokens
                      default: rebased
                      description: >-
                        Whether the amount uses rebased units or base token
                        units.
                note:
                  type: string
                  maxLength: 140
                  description: Optional note recorded on both accounts' ledgers.
            examples:
              mainToKrak:
                summary: Main to Krak
                value:
                  from:
                    account_id: ABCD 1234 EFGH 5678
                  to:
                    account_id: IJKL 0987 MNOP 6543
                  amount:
                    asset_amount:
                      asset:
                        class: currency
                        name: USDC
                      amount: '0.01'
              krakToMain:
                summary: Krak to Main
                value:
                  from:
                    account_id: IJKL 0987 MNOP 6543
                  to:
                    account_id: ABCD 1234 EFGH 5678
                  amount:
                    asset_amount:
                      asset:
                        class: currency
                        name: USDC
                      amount: '0.01'
      responses:
        '200':
          description: Transfer request processed. Check status for the business outcome.
          content:
            application/json:
              schema:
                type: object
                required:
                  - status
                properties:
                  transfer_id:
                    type: string
                    description: >-
                      Transfer or transfer-request identifier, when available.
                      Direct execution can return it while pending.
                      Approval-routed requests return it only once final.
                  approval_request_id:
                    type: string
                    description: >-
                      Approval-request identifier, present when organization
                      approval is required.
                  status:
                    type: string
                    enum:
                      - success
                      - pending
                      - failed
              examples:
                completed:
                  summary: Completed transfer
                  value:
                    transfer_id: TABCD12-EFGHI-JKLMNO
                    status: success
                awaitingApproval:
                  summary: Awaiting organization approval
                  value:
                    approval_request_id: 06620135-9f63-41c4-a263-517c676eb69f
                    status: pending
        '400':
          description: Invalid request field or unsupported account/wallet selection.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
              example:
                type: tag:kraken.com,2025:InvalidArgument
                status: 400
                title: InvalidArgument
                data:
                  field: amount.asset_amount.amount
                source: Service
        '401':
          description: Authentication failed.
        '403':
          description: >-
            Caller does not have permission to transfer between the selected
            accounts.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
        '409':
          description: >-
            Insufficient funds, an ineligible account, or an idempotency key
            reused for a different direct transfer.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
        '423':
          description: Account settings or withdrawals are locked.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
        '429':
          description: A transfer limit was exceeded or the service is temporarily busy.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
        '500':
          description: Internal service error.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/AccountTransferProblem'
      security:
        - API-Key: []
          API-Sign: []
          API-Nonce: []
      servers:
        - url: https://api.kraken.com
          description: Production Server
components:
  schemas:
    AccountTransferParticipant:
      type: object
      required:
        - account_id
      properties:
        account_id:
          type: string
          minLength: 1
          maxLength: 32
          description: >-
            Exact public account ID from List Wallet Accounts. Replace the
            example IDs with your own Main and Krak account IDs.
        wallet:
          type: object
          nullable: true
          description: >-
            Wallet within this exact account. Omit or pass null to select its
            default wallet.
          required:
            - type
          properties:
            type:
              type: string
              enum:
                - default
                - derivatives_multi_collateral
              description: >-
                `default` selects the ordinary balance, including for a Krak
                account. `derivatives_multi_collateral` selects the account's
                Futures multi-collateral wallet, where supported.
    AccountTransferProblem:
      type: object
      required:
        - type
        - status
        - title
      properties:
        type:
          type: string
          format: uri
          description: Problem type identifying the error.
        status:
          type: integer
          description: HTTP status code.
        title:
          type: string
          description: Error name.
        data:
          type: object
          additionalProperties: true
          description: Error-specific details, such as the invalid request field.
        source:
          type: string
          description: Component reporting the error.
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
    API-Nonce:
      type: apiKey
      description: >-
        The "API-Nonce" header should contain an always-increasing 64-bit
        integer, most commonly a Unix timestamp in milliseconds. Each request
        must use a nonce greater than the nonce of the previous request signed
        with the same API key.
      name: API-Nonce
      in: header
      x-default: <api-nonce>

````
