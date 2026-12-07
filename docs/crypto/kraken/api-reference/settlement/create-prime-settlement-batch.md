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
source_url: 'https://docs.kraken.com/api-reference/settlement/create-prime-settlement-batch'
updated_at: 2026-12-07
---

# Create Prime Settlement Batch

> Creates a new Prime settlement batch from pending unsettled trades. Only one active batch per `asset_kind` can exist at a time.

Optionally pass `asset_kind` in the request body to select which trades to include: `currency` (fiat and cryptocurrency positions; default) or `tokenized_equity` (tokenized equity positions).

The response includes `trade_ids` — the trade IDs captured in the batch.

A new batch is returned with `confirmed: false`. Kraken confirms the batch; poll
[Get Prime Settlement Batch](/api-reference/settlement/get-prime-settlement-batch) until `confirmed` is `true`
before you settle any leg with [Settle Prime Settlement Batch Asset](/api-reference/settlement/settle-prime-settlement-batch-asset).

Errors:
- `EOTC:Conflict:client already has an active settlement batch for this kind` while a batch of the same
  `asset_kind` is still open.
- `EOTC:Invalid arguments:no trades to settle for asset kind <kind>` when there are no unsettled trades to
  capture.
- `EService:Unavailable` while Prime settlement is temporarily offline.

**API Key Permissions Required:** `Orders and trades - Create & modify orders`. API keys that belong to an
organization also need `Prime Ops`; an organization key without it is rejected with
`EGeneral:Permission denied:prime ops`.




## OpenAPI

````yaml /openapi/prime-rest.yaml post /0/private/CreatePrimeSettlementBatch
openapi: 3.0.0
info:
  title: Prime REST API
  version: 1.0.0
  description: >
    Kraken Prime REST API — institutional-grade settlement. Companion REST
    surface to the Prime FIX and Prime WebSocket APIs.


    **Authentication.** These endpoints use the standard Kraken REST
    authentication (`API-Key` and `API-Sign` headers, with a `nonce` in the
    request body). Use a standard Kraken API key with the permissions listed on
    each endpoint.
servers:
  - url: https://api.kraken.com
    description: Production Server
security:
  - API-Key: []
    API-Sign: []
tags:
  - name: Settlement
paths:
  /0/private/CreatePrimeSettlementBatch:
    post:
      tags:
        - Settlement
      summary: Create Prime Settlement Batch
      description: >
        Creates a new Prime settlement batch from pending unsettled trades. Only
        one active batch per `asset_kind` can exist at a time.


        Optionally pass `asset_kind` in the request body to select which trades
        to include: `currency` (fiat and cryptocurrency positions; default) or
        `tokenized_equity` (tokenized equity positions).


        The response includes `trade_ids` — the trade IDs captured in the batch.


        A new batch is returned with `confirmed: false`. Kraken confirms the
        batch; poll

        [Get Prime Settlement
        Batch](/api-reference/settlement/get-prime-settlement-batch) until
        `confirmed` is `true`

        before you settle any leg with [Settle Prime Settlement Batch
        Asset](/api-reference/settlement/settle-prime-settlement-batch-asset).


        Errors:

        - `EOTC:Conflict:client already has an active settlement batch for this
        kind` while a batch of the same
          `asset_kind` is still open.
        - `EOTC:Invalid arguments:no trades to settle for asset kind <kind>`
        when there are no unsettled trades to
          capture.
        - `EService:Unavailable` while Prime settlement is temporarily offline.


        **API Key Permissions Required:** `Orders and trades - Create & modify
        orders`. API keys that belong to an

        organization also need `Prime Ops`; an organization key without it is
        rejected with

        `EGeneral:Permission denied:prime ops`.
      operationId: createPrimeSettlementBatch
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreatePrimeSettlementBatch'
      responses:
        '200':
          description: Settlement batch created.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CreatePrimeSettlementBatch1'
        '500':
          $ref: '#/components/responses/500'
components:
  schemas:
    CreatePrimeSettlementBatch:
      title: Create Prime Settlement Batch Request Body
      type: object
      properties:
        nonce:
          $ref: '#/components/schemas/Nonce'
        asset_kind:
          type: string
          nullable: true
          description: |
            Kind of assets to include in the settlement batch.
            - `currency` — Settle fiat and cryptocurrency positions.
            - `tokenized_equity` — Settle tokenized equity positions.

            If not specified, defaults to `currency`.
          enum:
            - currency
            - tokenized_equity
          default: currency
          example: currency
      additionalProperties: false
      required:
        - nonce
    CreatePrimeSettlementBatch1:
      description: Response containing the newly created Prime settlement batch.
      type: object
      properties:
        result:
          type: object
          properties:
            batch:
              $ref: '#/components/schemas/SettlementBatch'
          required:
            - batch
          additionalProperties: false
        error:
          $ref: '#/components/schemas/Error'
      required:
        - result
        - error
      additionalProperties: false
    Nonce:
      description: Nonce used in construction of `API-Sign` header
      type: integer
      format: int64
    SettlementBatch:
      description: Prime settlement batch data.
      type: object
      properties:
        id:
          type: string
          description: Unique identifier for the settlement batch.
          example: B_Y7T2LPVX
        attributes:
          type: object
          description: Batch attributes.
          properties:
            status:
              type: string
              description: >
                Current status of the batch.

                - `unsettled` — The batch has no legs settled.

                - `partially_settled` — The batch has some but not all legs
                settled.

                - `settled` — The batch has all legs settled.

                - `completed` — The batch has been settled and fully processed.
              enum:
                - unsettled
                - partially_settled
                - settled
                - completed
              example: unsettled
            confirmed:
              type: boolean
              description: >-
                Whether Kraken has confirmed the batch. You can settle legs only
                after the batch is confirmed.
              example: false
            created_at:
              type: integer
              format: int64
              description: Unix timestamp in milliseconds when the batch was created.
              example: 1700000000000
            updated_at:
              type: integer
              format: int64
              nullable: true
              description: >-
                Unix timestamp in milliseconds when the batch was last updated.
                Omitted if the batch has never been updated.
              example: 1700000100000
            trade_count:
              type: integer
              format: int64
              description: Number of trades in the batch.
              example: 5
            settlement_due_at:
              type: integer
              format: int64
              nullable: true
              description: >
                Unix timestamp in milliseconds by which the batch must be
                settled. Late settlement fees may apply to amounts still
                unsettled after this time, as set out in your agreement. Set
                when the batch is confirmed and does not change. Omitted until
                the batch is confirmed, or when no settlement deadline applies
                to the batch.
              example: 1700086400000
            asset_kind:
              type: string
              description: |
                Kind of assets included in the settlement batch.
                - `currency` — Fiat and cryptocurrency positions.
                - `tokenized_equity` — Tokenized equity positions.
              enum:
                - currency
                - tokenized_equity
              example: currency
          required:
            - status
            - confirmed
            - created_at
            - trade_count
            - asset_kind
        legs:
          type: array
          description: Settlement batch legs.
          items:
            $ref: '#/components/schemas/BatchLeg'
        trade_ids:
          type: array
          description: >
            Trade IDs included in the batch. Returned by Get Prime Settlement
            Batch and Create Prime Settlement Batch, and omitted by List Prime
            Settlement Batches.
          items:
            type: string
          example:
            - 3f435d6b-62fd-4f26-b1c5-68ef573d93ef
            - 7f6a6d75-6470-4f65-8b24-9858f28ede83
      required:
        - id
        - attributes
        - legs
    Error:
      type: array
      description: Empty on success. On failure, contains one or more error strings.
      items:
        description: Kraken API error string
        type: string
        example: EOTC:Invalid arguments
    BatchLeg:
      description: >-
        A leg of a Prime settlement batch representing a single asset's net
        position.
      type: object
      properties:
        id:
          type: integer
          format: int64
          description: Identifier of the leg within Kraken.
          example: 4217
        status:
          type: string
          description: >
            Current settlement status of the leg.

            - `unsettled` — No settlement has been initiated for this leg.

            - `partially_settled` — A settlement transfer has completed but did
            not cover the full amount.

            - `in_progress` — A settlement transfer is currently in progress.

            - `settled` — The leg has been fully settled.
          enum:
            - unsettled
            - partially_settled
            - in_progress
            - settled
          example: unsettled
        asset:
          type: string
          description: Asset being settled.
          example: BTC
        amount:
          type: string
          description: Net amount of the asset to be settled.
          example: '1.5'
        remaining_amount:
          type: string
          description: >
            Unsigned amount of the leg still to be settled, after any
            settlements already applied. Equals the absolute value of `amount`
            until a settlement is applied, and is `"0"` when the leg is fully
            settled.
          example: '1.5'
        direction:
          type: string
          description: |
            Direction of the settlement from the client's perspective.
            - `incoming` — The client will receive this asset from Kraken.
            - `outgoing` — The client owes this asset to Kraken.
          enum:
            - incoming
            - outgoing
          example: outgoing
        can_settle:
          type: boolean
          description: >
            Whether this leg is eligible for settlement right now. Only
            `unsettled` legs can be settled: returns `false` if a spot transfer
            is already in progress, or the leg is `partially_settled` or
            `settled`. For `incoming` legs (client receives), settlement is
            handled by Kraken and this is always `false`. This flag does not
            reflect batch confirmation: it can be `true` on a batch that is not
            yet confirmed, and settling that leg returns
            `EOTC:Conflict:settlement batch is not confirmed` until the batch is
            confirmed.
          example: true
        settled_at:
          type: integer
          format: int64
          nullable: true
          description: >-
            Unix timestamp in milliseconds when the leg was settled. Omitted
            until the leg is `settled`.
        latest_spot_transfer:
          nullable: true
          description: >-
            The most recent spot transfer started for this leg with Settle Prime
            Settlement Batch Asset. Omitted if there is none.
          type: object
          properties:
            id:
              type: integer
              format: int64
              description: Identifier of the spot transfer within Kraken.
              example: 918
            status:
              type: string
              description: Status of the spot transfer.
              enum:
                - pending
                - completed
                - failed
              example: completed
            amount:
              type: string
              description: Amount transferred.
              example: '1.5'
            asset:
              type: string
              description: Asset transferred.
              example: BTC
            external_transfer_id:
              type: string
              nullable: true
              description: >-
                External transfer identifier. Omitted while the transfer is
                `pending`.
              example: TOH3AS2-LPCWR8-JDQGEU
            error_message:
              type: string
              nullable: true
              description: >-
                Error text when the transfer failed. Omitted unless `status` is
                `failed`.
            created_at:
              type: integer
              format: int64
              description: Unix timestamp in milliseconds when the transfer was created.
              example: 1700000200000
          required:
            - status
            - amount
            - asset
            - created_at
      required:
        - status
        - asset
        - amount
        - remaining_amount
        - direction
        - can_settle
  responses:
    '500':
      description: Internal Server Error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: array
                items:
                  type: string
            required:
              - error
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
        payload, and URI path.
      name: API-Sign
      in: header
      x-default: <api-sign>

````
