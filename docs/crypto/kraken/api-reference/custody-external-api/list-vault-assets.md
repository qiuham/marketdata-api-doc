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
source_url: 'https://docs.kraken.com/api-reference/custody-external-api/list-vault-assets'
updated_at: 2026-12-19
---

# List vault assets

> Lists the custody assets a vault can be funded with by on-chain deposit, fiat deposit, or spot-to-vault transfer. Withdraw-only assets are omitted. Initiator and Reviewer API users must be a member of the vault.

Each entry includes the currency code, display metadata, and supported actions. The funding flags (`deposit`, `withdraw`, `transfer_to_spot`, `transfer_to_vault`) reflect what the requested vault can do rather than platform-wide support. `deposit` covers on-chain deposits only: an asset the vault funds by fiat deposit alone is listed with `deposit` set to `false`. Staking flags (`stake`, `stake_allocate`, `stake_deallocate`) and DeFi flags (`defi_allocate`, `defi_deallocate`) reflect platform-level catalog support.

Assets restricted for the vault organization by country or KYC attributes are omitted.

**Rate limit:** 200 requests per 30 seconds per IP.



## OpenAPI

````yaml /openapi/insto-custody-rest.yaml get /v0/insto/custody/vaults/{vault_id}/assets
openapi: 3.0.0
info:
  title: Insto Custody External REST API
  version: 1.0.0
  description: ''
servers:
  - url: https://api.kraken.com
    description: Production Server
security: []
tags:
  - name: Custody External API
paths:
  /v0/insto/custody/vaults/{vault_id}/assets:
    get:
      tags:
        - Custody External API
      summary: List vault assets
      description: >-
        Lists the custody assets a vault can be funded with by on-chain deposit,
        fiat deposit, or spot-to-vault transfer. Withdraw-only assets are
        omitted. Initiator and Reviewer API users must be a member of the vault.


        Each entry includes the currency code, display metadata, and supported
        actions. The funding flags (`deposit`, `withdraw`, `transfer_to_spot`,
        `transfer_to_vault`) reflect what the requested vault can do rather than
        platform-wide support. `deposit` covers on-chain deposits only: an asset
        the vault funds by fiat deposit alone is listed with `deposit` set to
        `false`. Staking flags (`stake`, `stake_allocate`, `stake_deallocate`)
        and DeFi flags (`defi_allocate`, `defi_deallocate`) reflect
        platform-level catalog support.


        Assets restricted for the vault organization by country or KYC
        attributes are omitted.


        **Rate limit:** 200 requests per 30 seconds per IP.
      operationId: getV0InstoCustodyVaultsVaultIdAssets
      parameters:
        - in: path
          name: vault_id
          required: true
          description: >-
            Vault identifier, a `V`-prefixed 14-char base32 string with a final
            check character.
          schema:
            type: string
            example: VABCDEF234567A
          style: simple
      responses:
        '200':
          description: >-
            OK. Returns the custody assets the vault can be funded with, with
            display metadata and the actions the vault supports.
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    name:
                      type: string
                      description: >-
                        Localized asset name (e.g. `Bitcoin`, `Ethereum`, `US
                        Dollar`).
                      example: Bitcoin
                    full_name:
                      type: string
                      description: >-
                        Localized asset name followed by the asset code in
                        parentheses (e.g. `Bitcoin (BTC)`).
                      example: Bitcoin (BTC)
                    asset:
                      type: string
                      description: Asset currency code (e.g. `BTC`, `ETH`, `USD`).
                      example: BTC
                    asset_class:
                      type: string
                      description: >-
                        Asset class label, one of: `currency`, `equity`, `nft`,
                        `tokenized_asset`, `futures_contract`.
                      example: currency
                    symbol:
                      type: string
                      description: >-
                        Visual symbol or glyph for the asset (e.g. `$`). Empty
                        when the catalog has no glyph.
                      example: ₿
                    decimals:
                      type: integer
                      format: int32
                      description: >-
                        Number of decimal places used to record amounts of the
                        asset.
                      example: 8
                    display_decimals:
                      type: integer
                      format: int32
                      description: >-
                        Number of decimal places shown when displaying amounts
                        in a UI.
                      example: 5
                    withdraw:
                      type: boolean
                      description: Whether the vault can withdraw this asset.
                      example: true
                    deposit:
                      type: boolean
                      description: >-
                        Whether the vault can deposit this asset on-chain. False
                        when the vault funds the asset by fiat deposit alone.
                      example: true
                    transfer_to_spot:
                      type: boolean
                      description: >-
                        Whether the vault can transfer this asset to a spot
                        account.
                      example: true
                    transfer_to_vault:
                      type: boolean
                      description: >-
                        Whether a spot account can transfer this asset into this
                        vault.
                      example: true
                    stake:
                      type: boolean
                      description: >-
                        Whether custody supports staking this asset at the
                        platform level.
                      example: false
                    network:
                      type: string
                      description: >-
                        Blockchain network name (e.g. `Bitcoin`, `Ethereum`,
                        `Solana`). Currently omitted from responses.
                      example: Bitcoin
                    defi_allocate:
                      type: boolean
                      description: >-
                        Whether custody supports allocating this asset into a
                        DeFi strategy at the platform level.
                      example: false
                    defi_deallocate:
                      type: boolean
                      description: >-
                        Whether this asset is a DeFi receipt token that custody
                        supports deallocating from a DeFi strategy at the
                        platform level.
                      example: false
                    stake_allocate:
                      type: boolean
                      description: >-
                        Whether custody supports allocating this asset into
                        staking at the platform level.
                      example: false
                    stake_deallocate:
                      type: boolean
                      description: >-
                        Whether custody supports deallocating this asset from
                        staking at the platform level.
                      example: false
                  required:
                    - name
                    - full_name
                    - asset
                    - asset_class
                    - symbol
                    - decimals
                    - display_decimals
                    - withdraw
                    - deposit
                    - transfer_to_spot
                    - transfer_to_vault
                    - stake
                    - defi_allocate
                    - defi_deallocate
                    - stake_allocate
                    - stake_deallocate
        '400':
          description: Bad Request. The request failed validation.
          content:
            application/problem+json:
              schema:
                description: >-
                  Error responses follow `Problem Details for HTTP APIs`
                  ([rfc7807]).


                  [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                type: object
                properties:
                  type:
                    description: >-
                      URL uniquely identifying the error type relative to an
                      operation
                    type: string
                    enum:
                      - tag:kraken.com,2025:BadRequest
                    example: tag:kraken.com,2025:BadRequest
                  status:
                    description: HTTP status (provided for convenience)
                    type: integer
                    format: uint16
                    minimum: 0
                    example: 400
                  title:
                    description: Short human-readable summary
                    type: string
                    example: Bad Request
                  detail:
                    nullable: true
                    description: Help to solve the problem
                    type: string
                    example: Invalid request parameter.
                  instance:
                    nullable: true
                    description: Link to debug data for this particular error
                    type: string
                    example: https://debug.kraken.com/req/01HXYZABCDEF
                  data:
                    description: Error-specific payload.
                    type: object
                    properties:
                      message:
                        description: Human-readable description of the validation failure.
                        type: string
                        example: Invalid request parameter.
                    required:
                      - message
                required:
                  - data
                  - status
                  - title
                  - type
        '403':
          description: >-
            Forbidden. The caller lacks access to the requested vault, or the
            vault identifier is malformed or unknown.
          content:
            application/problem+json:
              schema:
                description: >-
                  Error responses follow `Problem Details for HTTP APIs`
                  ([rfc7807]).


                  [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                type: object
                properties:
                  type:
                    description: >-
                      URL uniquely identifying the error type relative to an
                      operation
                    type: string
                    enum:
                      - tag:kraken.com,2025:PermissionDenied
                    example: tag:kraken.com,2025:PermissionDenied
                  status:
                    description: HTTP status (provided for convenience)
                    type: integer
                    format: uint16
                    minimum: 0
                    example: 403
                  title:
                    description: Short human-readable summary
                    type: string
                    example: Forbidden
                  detail:
                    nullable: true
                    description: Help to solve the problem
                    type: string
                    example: The caller is not authorized to perform this action.
                  instance:
                    nullable: true
                    description: Link to debug data for this particular error
                    type: string
                    example: https://debug.kraken.com/req/01HXYZABCDEF
                  data:
                    description: Error-specific payload.
                    type: object
                    properties:
                      message:
                        description: Human-readable description of why access was denied.
                        type: string
                        example: Permission denied.
                    required:
                      - message
                required:
                  - data
                  - status
                  - title
                  - type
        '500':
          description: >-
            Internal Server Error. An unhandled exception occurred while serving
            the request.
          content:
            application/problem+json:
              schema:
                oneOf:
                  - description: >-
                      Error responses follow `Problem Details for HTTP APIs`
                      ([rfc7807]).


                      [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                    type: object
                    properties:
                      type:
                        description: >-
                          URL uniquely identifying the error type relative to an
                          operation
                        type: string
                        enum:
                          - tag:kraken.com,2025:gateway/ReadUpstream
                        example: tag:kraken.com,2025:gateway/ReadUpstream
                      status:
                        description: HTTP status (provided for convenience)
                        type: integer
                        format: uint16
                        minimum: 0
                        example: 500
                      title:
                        description: Short human-readable summary
                        type: string
                        example: Internal Server Error
                      detail:
                        nullable: true
                        description: Help to solve the problem
                        type: string
                        example: Failed to read response from upstream custody service.
                      instance:
                        nullable: true
                        description: Link to debug data for this particular error
                        type: string
                        example: https://debug.kraken.com/req/01HXYZABCDEF
                      data:
                        description: Custom data attached to this problem
                    required:
                      - data
                      - status
                      - title
                      - type
                  - description: >-
                      Error responses follow `Problem Details for HTTP APIs`
                      ([rfc7807]).


                      [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                    type: object
                    properties:
                      type:
                        description: >-
                          URL uniquely identifying the error type relative to an
                          operation
                        type: string
                        enum:
                          - tag:kraken.com,2025:gateway/WriteResponse
                        example: tag:kraken.com,2025:gateway/WriteResponse
                      status:
                        description: HTTP status (provided for convenience)
                        type: integer
                        format: uint16
                        minimum: 0
                        example: 500
                      title:
                        description: Short human-readable summary
                        type: string
                        example: Internal Server Error
                      detail:
                        nullable: true
                        description: Help to solve the problem
                        type: string
                        example: Failed to write response to upstream custody service.
                      instance:
                        nullable: true
                        description: Link to debug data for this particular error
                        type: string
                        example: https://debug.kraken.com/req/01HXYZABCDEF
                      data:
                        description: Custom data attached to this problem
                    required:
                      - data
                      - status
                      - title
                      - type
                  - description: >-
                      Error responses follow `Problem Details for HTTP APIs`
                      ([rfc7807]).


                      [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                    type: object
                    properties:
                      type:
                        description: >-
                          URL uniquely identifying the error type relative to an
                          operation
                        type: string
                        enum:
                          - tag:kraken.com,2025:gateway/Connect
                        example: tag:kraken.com,2025:gateway/Connect
                      status:
                        description: HTTP status (provided for convenience)
                        type: integer
                        format: uint16
                        minimum: 0
                        example: 500
                      title:
                        description: Short human-readable summary
                        type: string
                        example: Internal Server Error
                      detail:
                        nullable: true
                        description: Help to solve the problem
                        type: string
                        example: Failed to connect to upstream custody service.
                      instance:
                        nullable: true
                        description: Link to debug data for this particular error
                        type: string
                        example: https://debug.kraken.com/req/01HXYZABCDEF
                      data:
                        description: Custom data attached to this problem
                    required:
                      - data
                      - status
                      - title
                      - type
                  - description: >-
                      Error responses follow `Problem Details for HTTP APIs`
                      ([rfc7807]).


                      [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                    type: object
                    properties:
                      type:
                        description: >-
                          URL uniquely identifying the error type relative to an
                          operation
                        type: string
                        enum:
                          - tag:kraken.com,2025:gateway/Fatal
                        example: tag:kraken.com,2025:gateway/Fatal
                      status:
                        description: HTTP status (provided for convenience)
                        type: integer
                        format: uint16
                        minimum: 0
                        example: 500
                      title:
                        description: Short human-readable summary
                        type: string
                        example: Internal Server Error
                      detail:
                        nullable: true
                        description: Help to solve the problem
                        type: string
                        example: >-
                          A fatal gateway error occurred while serving the
                          request.
                      instance:
                        nullable: true
                        description: Link to debug data for this particular error
                        type: string
                        example: https://debug.kraken.com/req/01HXYZABCDEF
                      data:
                        description: Custom data attached to this problem
                    required:
                      - data
                      - status
                      - title
                      - type
                  - description: >-
                      Error responses follow `Problem Details for HTTP APIs`
                      ([rfc7807]).


                      [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                    type: object
                    properties:
                      type:
                        description: >-
                          URL uniquely identifying the error type relative to an
                          operation
                        type: string
                        enum:
                          - tag:kraken.com,2025:Unknown
                        example: tag:kraken.com,2025:Unknown
                      status:
                        description: HTTP status (provided for convenience)
                        type: integer
                        format: uint16
                        minimum: 0
                        example: 500
                      title:
                        description: Short human-readable summary
                        type: string
                        example: Internal Server Error
                      detail:
                        nullable: true
                        description: Help to solve the problem
                        type: string
                        example: >-
                          An unexpected error occurred while serving the
                          request.
                      instance:
                        nullable: true
                        description: Link to debug data for this particular error
                        type: string
                        example: https://debug.kraken.com/req/01HXYZABCDEF
                      data:
                        type: object
                        properties:
                          message:
                            type: string
                            description: >-
                              Human-readable description of the underlying
                              failure.
                            example: Unhandled exception while servicing the request.
                          core_error:
                            type: string
                            description: Identifier for the originating error.
                            example: InternalError
                        required:
                          - message
                          - core_error
                        description: >-
                          Error-specific payload returned for an unhandled
                          exception.
                    required:
                      - data
                      - status
                      - title
                      - type
        '503':
          description: >-
            Service Unavailable. The custody service could not connect to a
            downstream dependency.
          content:
            application/problem+json:
              schema:
                description: >-
                  Error responses follow `Problem Details for HTTP APIs`
                  ([rfc7807]).


                  [rfc7807]: https://datatracker.ietf.org/doc/html/rfc7807
                type: object
                properties:
                  type:
                    description: >-
                      URL uniquely identifying the error type relative to an
                      operation
                    type: string
                    enum:
                      - tag:kraken.com,2025:gateway/Connect
                    example: tag:kraken.com,2025:gateway/Connect
                  status:
                    description: HTTP status (provided for convenience)
                    type: integer
                    format: uint16
                    minimum: 0
                    example: 503
                  title:
                    description: Short human-readable summary
                    type: string
                    example: Service Unavailable
                  detail:
                    nullable: true
                    description: Help to solve the problem
                    type: string
                    example: >-
                      Downstream custody service is temporarily unreachable;
                      retry with backoff.
                  instance:
                    nullable: true
                    description: Link to debug data for this particular error
                    type: string
                    example: https://debug.kraken.com/req/01HXYZABCDEF
                  data:
                    description: Custom data attached to this problem
                    example: {}
                required:
                  - data
                  - status
                  - title
                  - type
      security:
        - API Key Auth (key): []
          API Key Auth (signature): []
          API Key Auth (nonce): []
components:
  securitySchemes:
    API Key Auth (key):
      type: apiKey
      in: header
      name: api-key
    API Key Auth (signature):
      type: apiKey
      in: header
      name: api-sign
      x-default: <api-sign>
    API Key Auth (nonce):
      type: apiKey
      in: header
      name: api-nonce
      x-default: <api-nonce>

````
