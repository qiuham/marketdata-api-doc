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
source_url: 'https://docs.kraken.com/api-reference/multi-collateral/set-leverage-settings'
updated_at: 2026-12-06
---

# Set leverage settings

> Sets a contract's max leverage, either isolating the position at it or capping the
leverage of a cross-margined position, or restores plain cross margin.

When specifying a max leverage without a margin mode, the contract's margin mode will be
isolated.

Calling this endpoint can result in the following error codes:
- 87: Contract does not exist
- 88: Contract not a multi-collateral futures contract
- 41: Would cause liquidation
- 393: Cross max leverage setting disabled
- 31: Account verification incomplete
- 396: Investor type not eligible
- 397: Derivatives terms not accepted



## OpenAPI

````yaml /openapi/futures-rest.yaml put /leveragepreferences
openapi: 3.1.0
info:
  title: Kraken Futures Trading API
  version: v3
  description: Market data and order management endpoints.
servers:
  - url: https://futures.kraken.com/derivatives/api/v3
    description: Kraken Futures
    x-kfOnly: true
security: []
tags:
  - name: Multi-Collateral
    description: Endpoints pertaining to the multi-collateral (MC) futures markets.
  - name: Instrument Details
    description: >-
      - The `/instruments/status` endpoint provides a list of statuses for all
      instruments.

      - The `/instruments/{symbol}/status` endpoint provides the status of a
      single instrument.
  - name: Account Information
  - name: Assignment Program
  - name: Fee Schedules
    description: >-
      **DEPRECATED** — Effective 2026-06-22, the fee values returned by these

      endpoints no longer reflect the fees actually charged on Futures trades.

      Futures fee calculation has been migrated to a centralised Kraken fee

      service.


      To determine the fee rate applied to your trades, use the Spot

      [`GetTradeVolume`](https://docs.kraken.com/api/docs/rest-api/get-trade-volume)

      endpoint authenticated with a Spot API key.
  - name: General
  - name: Historical Data
  - name: Historical Funding Rates
  - name: Market Data
  - name: Order Management
  - name: Trading Settings
  - name: Subaccounts
  - name: Transfers
  - name: RFQs
paths:
  /leveragepreferences:
    put:
      tags:
        - Multi-Collateral
      summary: Set leverage settings
      description: >-
        Sets a contract's max leverage, either isolating the position at it or
        capping the

        leverage of a cross-margined position, or restores plain cross margin.


        When specifying a max leverage without a margin mode, the contract's
        margin mode will be

        isolated.


        Calling this endpoint can result in the following error codes:

        - 87: Contract does not exist

        - 88: Contract not a multi-collateral futures contract

        - 41: Would cause liquidation

        - 393: Cross max leverage setting disabled

        - 31: Account verification incomplete

        - 396: Investor type not eligible

        - 397: Derivatives terms not accepted
      operationId: setLeverageSetting
      parameters:
        - description: Symbol for the leverage preference.
          name: symbol
          in: query
          required: true
          schema:
            type: string
        - description: >
            Max leverage to set.


            When present, the symbol's position is margined at no more than this
            leverage, in

            the margin mode given by `marginMode`.

            When missing, the symbol's margin mode will be set to plain "cross".
          name: maxLeverage
          in: query
          required: false
          schema:
            type: number
        - description: >
            The margin mode the max leverage applies in. Defaults to "isolated".


            "isolated" isolates the position at the max leverage. "cross" keeps
            the position in

            cross margin and floors its initial margin at `1 / maxLeverage`.
          name: marginMode
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/LeveragePreferenceMarginMode'
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/SuccessResponse'
                  - $ref: '#/components/schemas/ErrorResponse'
              examples:
                success:
                  $ref: '#/components/examples/SuccessExample'
        '409':
          $ref: '#/components/responses/CancelOnly'
      security:
        - general-api-key: []
          authent: []
components:
  schemas:
    LeveragePreferenceMarginMode:
      x-kfOnly: true
      description: >-
        The margin mode a max leverage applies in: "isolated" isolates the
        position at it, "cross"

        keeps the position in cross margin with its initial margin floored at `1
        / maxLeverage`.
      type: string
      enum:
        - isolated
        - cross
    SuccessResponse:
      allOf:
        - $ref: '#/components/schemas/ResultSuccess'
        - $ref: '#/components/schemas/ServerTime'
    ErrorResponse:
      allOf:
        - title: Errors
          type: object
          properties:
            errors:
              type: array
              items:
                $ref: '#/components/schemas/Error'
            error:
              $ref: '#/components/schemas/Error'
          required:
            - error
        - $ref: '#/components/schemas/ResultError'
        - $ref: '#/components/schemas/ServerTime'
    ResultSuccess:
      type: object
      properties:
        result:
          type: string
          enum:
            - success
          example: success
      required:
        - result
    ServerTime:
      type: object
      properties:
        serverTime:
          description: Server time in Coordinated Universal Time (UTC)
          type: string
          format: date-time
          example: '2020-08-27T17:03:33.196Z'
      required:
        - serverTime
    Error:
      type: string
      description: |-
        Error description.

          - `accountInactive`: The Futures account the request refers to is inactive
          - `accountNotFound`: The account the transfer request refers to could not be found
          - `accountVerificationIncomplete`: The account has not completed derivatives verification
          - `apiLimitExceeded`: The API limit for the calling IP address has been exceeded
          - `authenticationError`: The request could not be authenticated
          - `cancelOnly`: The venue is in cancel-only mode and accepts only cancellations until it is lifted
          - `cannotTransferBonusCurrency`: Deprecated and no longer returned, since bonus currency has been removed
          - `cashAccountTypeAccessForbidden`: The account's platform does not give access to the requested wallet
          - `cashAccountTypeNotFound`: The requested wallet does not exist
          - `derivativesTermsNotAccepted`: The derivatives terms have not been accepted
          - `insufficientFunds`: The amount requested for transfer is below the amount of funds available
          - `invalidAccount`: The Futures account the transfer request refers to is invalid
          - `invalidAmount`: The amount the transfer request refers to is invalid
          - `invalidArgument`: One or more arguments provided are invalid
          - `invalidCurrency`: The currency cannot be transferred between the requested wallets
          - `invalidUnit`: The unit the transfer request refers to is invalid
          - `investorTypeNotEligible`: The investor category is not eligible for derivatives trading
          - `Json Parse Error`: The request failed to pass valid JSON as an argument
          - `marketUnavailable`: The market is currently unavailable
          - `nonceBelowThreshold`: The provided nonce is below the threshold
          - `nonceDuplicate`: The provided nonce is a duplicate as it has been used in a previous request
          - `notFound`: The requested information could not be found
          - `requiredArgumentMissing`: One or more required arguments are missing
          - `Server Error`: There was an error processing the request
          - `transferFailed`: The transfer was refused for a reason the venue does not disclose
          - `Unavailable`: The endpoint being called is unavailable
          - `unknownError`: An unknown error has occurred
      enum:
        - accountInactive
        - accountNotFound
        - accountVerificationIncomplete
        - apiLimitExceeded
        - authenticationError
        - cancelOnly
        - cannotTransferBonusCurrency
        - cashAccountTypeAccessForbidden
        - cashAccountTypeNotFound
        - derivativesTermsNotAccepted
        - insufficientFunds
        - invalidAccount
        - invalidAmount
        - invalidArgument
        - invalidCurrency
        - invalidUnit
        - investorTypeNotEligible
        - Json Parse Error
        - marketUnavailable
        - nonceBelowThreshold
        - nonceDuplicate
        - notFound
        - requiredArgumentMissing
        - Server Error
        - transferFailed
        - Unavailable
        - unknownError
    ResultError:
      type: object
      properties:
        result:
          type: string
          enum:
            - error
          example: error
      required:
        - result
  examples:
    SuccessExample:
      value:
        result: success
        serverTime: '2022-06-28T14:48:58.711Z'
  responses:
    CancelOnly:
      description: The venue is cancel-only.
  securitySchemes:
    general-api-key:
      type: apiKey
      description: General API key with **full** access
      in: header
      name: APIKey
      x-inlineDescription: true
    authent:
      type: apiKey
      description: Authentication string
      in: header
      name: Authent
      x-inlineDescription: true
      x-default: <authent>

````
