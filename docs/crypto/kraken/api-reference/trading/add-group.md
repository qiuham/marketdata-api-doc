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
source_url: 'https://docs.kraken.com/api-reference/trading/add-group'
updated_at: 2026-12-22
---

# Add Group

> Place a group of related orders in a single request. The relationship between the orders is defined by the `group_type`:

* &bull; `oco` (One Cancels the Other): two orders placed at the same time, where the execution of one cancels or reduces the other.
* &bull; `oto` (One Triggers the Other): an entry order which, when filled, triggers the creation of one secondary order.
* &bull; `bracket` (One Triggers One Cancels the Other): an entry order with both a take-profit and a stop-loss exit, created when the entry order fills.

All orders in the group are validated together. If any order fails validation, the whole group is rejected and no orders are placed.

For the strategies, order roles, validation rules and current restrictions, see the [group orders guide](/exchange/guides/general/group-orders).

**Note**: To attach both a take-profit and a stop-loss to an order, use a `bracket` group. The `close[ordertype]` parameter on [AddOrder](/api-reference/trading/add-order) supports a single conditional close only.

**API Key Permissions Required:** `Orders and trades - Create & modify orders`




## OpenAPI

````yaml /openapi/spot-rest.yaml post /private/AddGroup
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
  /private/AddGroup:
    post:
      tags:
        - Trading
      summary: Add Group
      description: >
        Place a group of related orders in a single request. The relationship
        between the orders is defined by the `group_type`:


        * &bull; `oco` (One Cancels the Other): two orders placed at the same
        time, where the execution of one cancels or reduces the other.

        * &bull; `oto` (One Triggers the Other): an entry order which, when
        filled, triggers the creation of one secondary order.

        * &bull; `bracket` (One Triggers One Cancels the Other): an entry order
        with both a take-profit and a stop-loss exit, created when the entry
        order fills.


        All orders in the group are validated together. If any order fails
        validation, the whole group is rejected and no orders are placed.


        For the strategies, order roles, validation rules and current
        restrictions, see the [group orders
        guide](/exchange/guides/general/group-orders).


        **Note**: To attach both a take-profit and a stop-loss to an order, use
        a `bracket` group. The `close[ordertype]` parameter on
        [AddOrder](/api-reference/trading/add-order) supports a single
        conditional close only.


        **API Key Permissions Required:** `Orders and trades - Create & modify
        orders`
      operationId: addGroup
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/add-group'
      responses:
        '200':
          description: >
            Returns the identifier of the created group and the identifiers of
            the orders created within it.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/add-group-2'
components:
  schemas:
    add-group:
      title: Add Group Request Body
      required:
        - nonce
        - group_type
        - orders
      type: object
      properties:
        nonce:
          $ref: '#/components/schemas/nonce'
        group_type:
          description: |
            The strategy applied to the group following fill events.

              * &bull; `oco` One Cancels the Other. Both orders are live immediately; as one fills the other is reduced or cancelled.
              * &bull; `oto` One Triggers the Other. The secondary order is created when the primary order fills.
              * &bull; `bracket` A bracketed entry order with a profit-taking exit and a loss-limiting exit.
          type: string
          enum:
            - oco
            - oto
            - bracket
        primary_order:
          description: >
            The entry order sent to the market. Orders in the `orders` array are
            triggered by fills on this order.


            Required for `oto` and `bracket`. Not accepted for `oco`, where both
            orders are live at the same time.
          allOf:
            - $ref: '#/components/schemas/add-group-order'
        orders:
          description: |
            The orders whose lifecycle depends on the `group_type`:

              * &bull; `oco` exactly two orders, placed immediately. One is reduced or cancelled as the other fills.
              * &bull; `oto` exactly one order, created when `primary_order` fills.
              * &bull; `bracket` exactly two orders, created when `primary_order` fills.
          type: array
          items:
            $ref: '#/components/schemas/add-group-order'
        deadline:
          description: >
            RFC3339 timestamp (e.g. 2021-04-01T00:18:45Z) after which the
            matching engine should reject the new order request, in presence of
            latency or order queueing: min now() + 2 seconds, max now() + 60
            seconds.


            This applies to the whole group, so it is set once at the request
            level rather than on individual orders.
          type: string
      example:
        nonce: 1726839037755
        group_type: bracket
        primary_order:
          ordertype: limit
          type: buy
          pair: XBTUSD
          volume: '1'
          price: '50000'
        orders:
          - ordertype: take-profit
            type: sell
            pair: XBTUSD
            volume: '1'
            price: '55000'
          - ordertype: stop-loss
            type: sell
            pair: XBTUSD
            volume: '1'
            price: '48500'
    add-group-2:
      type: object
      properties:
        result:
          title: GroupAdded
          type: object
          properties:
            group_id:
              description: >-
                Unique group identifier generated by Kraken. Use this value to
                cancel the group with
                [CancelGroup](/api-reference/trading/cancel-group).
              type: string
            order_ids:
              description: >
                Kraken order identifiers for the orders created in this group.


                For `oto` and `bracket` groups this includes the template
                orders, which are not yet live in the book. Secondary orders
                created later, when the primary fills, receive new identifiers.
              type: array
              items:
                type: string
        error:
          $ref: '#/components/schemas/error'
      example:
        error: []
        result:
          group_id: GA5JGQ-SBMRC-SCJ7J7
          order_ids:
            - OZZW55-G2AYA-OXXN2K
            - OMATTZ-YLDI4-OSENIC
            - O6ELOG-74FY3-BIPGRN
    nonce:
      description: Nonce used in construction of `API-Sign` header
      type: integer
      format: int64
    add-group-order:
      title: Group Order
      description: >
        An individual order within a group. Accepts the same parameters as
        [AddOrder](/api-reference/trading/add-order), with the restrictions
        below.


        Parameters that must be identical on every order in the group: `pair`,
        `volume`, the funding mode (a group cannot mix margin and spot orders),
        and `expiretm` on every order using the `GTD` time-in-force.


        Parameters that are **not supported** inside a group and will cause the
        group to be rejected: `userref`, `starttm`, `close[ordertype]`,
        `close[price]`, `close[price2]`, the `viqc` and `nompp` order flags, the
        `settle-position` order type, and `stptype` values other than the
        default `cancel-newest`.
      required:
        - pair
        - type
        - ordertype
        - volume
      type: object
      properties:
        ordertype:
          description: |
            The execution model of the order.

            Restrictions within a group:
              * &bull; `settle-position` is not accepted, for `primary_order` or for orders in the `orders` array.
              * &bull; `market` and `iceberg` are not accepted in the `orders` array. Both are accepted for `primary_order`.
              * &bull; For `oto` and `bracket`, `primary_order` must be `market`, `limit`, `iceberg`, `stop-loss`, `stop-loss-limit`, `take-profit` or `take-profit-limit`. `trailing-stop` and `trailing-stop-limit` are not accepted as the entry order.
              * &bull; For `bracket`, one order in `orders` must be `limit`, `take-profit` or `take-profit-limit`, and the other must be `stop-loss`, `stop-loss-limit`, `trailing-stop` or `trailing-stop-limit`.
          type: string
          enum:
            - market
            - limit
            - iceberg
            - stop-loss
            - take-profit
            - stop-loss-limit
            - take-profit-limit
            - trailing-stop
            - trailing-stop-limit
          example: limit
        type:
          description: |
            Order direction (buy/sell).

              * &bull; For `oco`, both orders must be the same side.
              * &bull; For `oto` and `bracket`, orders in `orders` must be the opposite side to `primary_order`. For `bracket`, both must also match each other.
          type: string
          enum:
            - buy
            - sell
        volume:
          description: >
            Order quantity in terms of the base asset. Every order in the group
            must specify the same quantity.
          type: string
          example: '1.0'
        pair:
          description: >
            Asset pair `id` or `altname`. Every order in the group must use the
            same pair.
          type: string
          example: XBTUSD
        asset_class:
          description: >-
            This parameter is required on requests for non-crypto pairs, i.e.
            use `tokenized_asset` for xstocks.
          type: string
          enum:
            - tokenized_asset
        price:
          description: >
            Price:

            * &bull; Limit price for `limit` and `iceberg` orders

            * &bull; Trigger price for `stop-loss`, `stop-loss-limit`,
            `take-profit`, `take-profit-limit`, `trailing-stop` and
            `trailing-stop-limit` orders


            > Note: Within a group, relative prices (the `+`, `-`, `#` prefixes
            and the `%` suffix) are accepted only on `trailing-stop` and
            `trailing-stop-limit` orders. All other orders in a group must use
            an absolute price.
          type: string
          example: '50000.0'
        price2:
          description: >
            Secondary price, the limit price for `stop-loss-limit`,
            `take-profit-limit` and `trailing-stop-limit` orders.


            > Note: Within a group, relative prices are accepted only on
            `trailing-stop-limit` orders.
          type: string
        trigger:
          description: |
            Price signal used to trigger the order.

              * &bull; `last` the last traded price in the Kraken order book for this pair (default)
              * &bull; `index` the index price in the broader market for this pair. Only available on pairs with an index price feed.
          type: string
          enum:
            - last
            - index
          default: last
        displayvol:
          description: >
            For `iceberg` orders only, which within a group means
            `primary_order` only, it defines the quantity to show in the book
            while the rest of the order quantity remains hidden. Minimum value
            is 1 / 15 of `volume`.
          type: string
        cl_ord_id:
          description: >
            An optional client order identifier for this order, in the same
            formats accepted by [AddOrder](/api-reference/trading/add-order). It
            must be unique across the orders in the group. `userref` is not
            supported inside a group.
          type: string
        leverage:
          description: >
            Amount of leverage desired. Every order in the group must use the
            same funding mode, so either all orders specify leverage or none do.
          type: string
          example: '5'
        reduce_only:
          description: >
            If `true`, reduces an existing margin position without opening an
            opposite position.
          type: boolean
          default: false
        oflags:
          description: >
            Comma delimited list of order flags.

              * &bull; `post` post-only order, available when `ordertype` is `limit`. Accepted on `primary_order` only.
              * &bull; `fcib` prefer fee in base currency (default if selling)
              * &bull; `fciq` prefer fee in quote currency (default if buying, mutually exclusive with `fcib`)

            > Note: The `viqc` and `nompp` flags are not supported for group
            orders.
          type: string
          example: post
        timeinforce:
          description: >
            Time-in-force of the order to specify how long it should remain in
            the order book before being cancelled.

              * &bull; `GTC` Good Till Cancelled (default)
              * &bull; `GTD` Good Till Date, until the `expiretm` timestamp
              * &bull; `FOK` Fill Or Kill, available for `limit` orders only

            > Note: `IOC` is not supported for group orders.
          type: string
          enum:
            - GTC
            - GTD
            - FOK
          default: GTC
        expiretm:
          description: >
            Expiry time for `GTD` orders. Every order in the group using the
            `GTD` time-in-force must specify the same expiry time.
          type: string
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
