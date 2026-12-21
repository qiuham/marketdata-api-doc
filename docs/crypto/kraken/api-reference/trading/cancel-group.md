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
source_url: 'https://docs.kraken.com/api-reference/trading/cancel-group'
updated_at: 2026-12-21
---

# Cancel Group

> Cancel a single group of orders, identified by the Kraken group identifier returned by [AddGroup](/api-reference/trading/add-group).

Cancelling the group cancels the orders belonging to it and closes the group. On success, the identifiers of the cancelled orders are returned.

To cancel a single order within a group rather than the whole group, use [CancelOrder](/api-reference/trading/cancel-order). See the [group orders guide](/exchange/guides/general/group-orders) for the effect of cancelling an individual order by role.

**API Key Permissions Required:** `Orders and trades - Create & modify orders` or `Orders and trades - Cancel & close orders`




## OpenAPI

````yaml /openapi/spot-rest.yaml post /private/CancelGroup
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
  /private/CancelGroup:
    post:
      tags:
        - Trading
      summary: Cancel Group
      description: >
        Cancel a single group of orders, identified by the Kraken group
        identifier returned by [AddGroup](/api-reference/trading/add-group).


        Cancelling the group cancels the orders belonging to it and closes the
        group. On success, the identifiers of the cancelled orders are returned.


        To cancel a single order within a group rather than the whole group, use
        [CancelOrder](/api-reference/trading/cancel-order). See the [group
        orders guide](/exchange/guides/general/group-orders) for the effect of
        cancelling an individual order by role.


        **API Key Permissions Required:** `Orders and trades - Create & modify
        orders` or `Orders and trades - Cancel & close orders`
      operationId: cancelGroup
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/cancel-group'
      responses:
        '200':
          description: >
            Returns the identifier of the cancelled group and the identifiers of
            the cancelled orders.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/cancel-group-2'
components:
  schemas:
    cancel-group:
      title: Cancel Group Request Body
      required:
        - nonce
        - group_id
      type: object
      properties:
        nonce:
          $ref: '#/components/schemas/nonce'
        group_id:
          description: The Kraken group identifier of the group to be cancelled.
          type: string
          example: GA5JGQ-SBMRC-SCJ7J7
      example:
        nonce: 1726839037755
        group_id: GA5JGQ-SBMRC-SCJ7J7
    cancel-group-2:
      type: object
      properties:
        result:
          title: GroupCancelled
          type: object
          properties:
            order_ids:
              description: Kraken order identifiers for the orders cancelled in this group.
              type: array
              items:
                type: string
        error:
          $ref: '#/components/schemas/error'
      example:
        error: []
        result:
          order_ids:
            - OZZW55-G2AYA-OXXN2K
            - OMATTZ-YLDI4-OSENIC
            - O6ELOG-74FY3-BIPGRN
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
