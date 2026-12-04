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
source_url: 'https://docs.kraken.com/api-reference/rfqs/place-new-offer-on-an-open-rfq'
updated_at: 2026-12-04
---

# Place new offer on an open RFQ

> Place a new offer on the specified open RFQ. At least one of bid or ask must be provided.

HTTP 200 is returned for both a successful placement and a rejected offer (`status:
failed`). A rejected offer includes `reason` and, when the rejection came from validating
one quoted side, `side` (`bid` or `ask`). Bid is checked first; request-level failures omit
`side`.



## OpenAPI

````yaml /openapi/futures-rest.yaml post /rfqs/place-offer/{rfqUid}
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
  /rfqs/place-offer/{rfqUid}:
    post:
      tags:
        - RFQs
      summary: Place new offer on an open RFQ
      description: >-
        Place a new offer on the specified open RFQ. At least one of bid or ask
        must be provided.


        HTTP 200 is returned for both a successful placement and a rejected
        offer (`status:

        failed`). A rejected offer includes `reason` and, when the rejection
        came from validating

        one quoted side, `side` (`bid` or `ask`). Bid is checked first;
        request-level failures omit

        `side`.
      operationId: placeRfqOffer
      parameters:
        - description: Unique identifier for the RFQ
          name: rfqUid
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - description: The bid price in USD
          name: bid
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/DecimalString'
        - description: The ask price in USD
          name: ask
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/DecimalString'
        - description: >-
            JSON-encoded per-leg bid pricing. Format: `[{"tradeable":
            "PF_XBTUSD", "price": 100}]`.

            When provided, bid/ask query params must be omitted.
          name: bidSide
          in: query
          required: false
          schema:
            type: string
        - description: >-
            JSON-encoded per-leg ask pricing. Format: `[{"tradeable":
            "PF_XBTUSD", "price": 101}]`.

            When provided, bid/ask query params must be omitted.
          name: askSide
          in: query
          required: false
          schema:
            type: string
      responses:
        '200':
          description: Offer placement result
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RfqOfferPlacementResponse'
        '403':
          $ref: '#/components/responses/ContractAccessForbidden'
        '404':
          description: RFQ feature is not enabled.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
      security:
        - general-api-key: []
          authent: []
components:
  schemas:
    DecimalString:
      type: string
      format: decimal
      example: '12.0353200'
    RfqOfferPlacementResponse:
      oneOf:
        - $ref: '#/components/schemas/RfqOfferPlacementSuccessResponse'
        - $ref: '#/components/schemas/RfqOfferPlacementFailureResponse'
      discriminator:
        propertyName: status
        mapping:
          placed: '#/components/schemas/RfqOfferPlacementSuccessResponse'
          failed: '#/components/schemas/RfqOfferPlacementFailureResponse'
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
    RfqOfferPlacementSuccessResponse:
      allOf:
        - $ref: '#/components/schemas/ResponseJson'
        - type: object
          properties:
            offerUId:
              type: string
              format: uuid
          required:
            - offerUId
    RfqOfferPlacementFailureResponse:
      allOf:
        - $ref: '#/components/schemas/ResponseJson'
        - type: object
          properties:
            reason:
              type: string
              enum:
                - rfqNotFound
                - insufficientMargin
                - maxPositionExceeded
                - wouldCauseLiquidation
                - fixedLeverageTooHigh
                - orderError
                - noBidOrAskProvided
                - marketRestricted
                - priceTooFarFromMarket
                - deltaLimitExceeded
                - vegaLimitExceeded
                - legMismatch
                - perLegAndPackagePricesProvided
                - accountNotFound
                - priceTooPrecise
                - maxLeverageExceeded
                - accountAuctioning
            side:
              type: string
              description: >-
                The first quoted side whose validation caused the placement
                rejection. Present only

                for per-quote-side failures (`bid` or `ask`). Bid is checked
                before ask, so a

                two-sided offer that fails both sides reports `bid`. Omitted for
                request-level

                failures such as a missing RFQ or mixed package and per-leg
                prices.
              enum:
                - bid
                - ask
          required:
            - reason
    _schemas_ErrorResponse:
      type: object
      properties:
        result:
          type: string
          enum:
            - error
        serverTime:
          type: string
          format: date-time
        errors:
          type: array
          items:
            $ref: '#/components/schemas/_schemas_Error'
      required:
        - result
        - serverTime
        - errors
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
    ResponseJson:
      type: object
      properties:
        result:
          type: string
          enum:
            - success
        serverTime:
          type: string
          format: date-time
      required:
        - result
        - serverTime
    _schemas_Error:
      type: object
      properties:
        code:
          type:
            - number
            - 'null'
        message:
          type: string
      required:
        - code
        - message
  responses:
    ContractAccessForbidden:
      x-summary: Contract access forbidden
      description: |-
        Account is not permitted to perform the requested trading operation.

        - Error `code`: 95 (contract access forbidden), 31 (account unverified),
          396 (investor type not eligible), or 397 (derivatives terms not accepted).
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/_schemas_ErrorResponse'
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
