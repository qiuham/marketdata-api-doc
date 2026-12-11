---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/api-reference/market-data/get-fee-rate'
updated_at: 2026-12-11
---

# Get fee rate

> Deprecated. Returns the market's legacy base fee, which only shows whether
the market charges fees: `1000` when it does, `0` when it does not. It is
not the rate charged on trades. To check whether a market charges fees,
use Gamma's `feesEnabled`, or check that `fd` is present on
`GET /clob-markets/{condition_id}`. For the rate, see
[Trading Fees](/market-data/market-details#trading-fees).
The token ID can be provided either as a query parameter or as a path parameter.




## OpenAPI

````yaml /api-spec/clob-openapi.yaml get /fee-rate
openapi: 3.1.0
info:
  title: Polymarket CLOB API
  description: Polymarket CLOB API Reference
  license:
    name: MIT
    identifier: MIT
  version: 1.0.0
servers:
  - url: https://clob.polymarket.com
    description: Production CLOB API
  - url: https://clob-staging.polymarket.com
    description: Staging CLOB API
security: []
tags:
  - name: Trade
    description: Trade endpoints
  - name: Markets
    description: Market data endpoints
  - name: Account
    description: Account and authentication endpoints
  - name: Notifications
    description: User notification endpoints
  - name: Rewards
    description: Rewards and earnings endpoints
  - name: Rebates
    description: Maker rebate endpoints
paths:
  /fee-rate:
    get:
      tags:
        - Market Data
      summary: Get fee rate
      description: >
        Deprecated. Returns the market's legacy base fee, which only shows
        whether

        the market charges fees: `1000` when it does, `0` when it does not. It
        is

        not the rate charged on trades. To check whether a market charges fees,

        use Gamma's `feesEnabled`, or check that `fd` is present on

        `GET /clob-markets/{condition_id}`. For the rate, see

        [Trading Fees](/market-data/market-details#trading-fees).

        The token ID can be provided either as a query parameter or as a path
        parameter.
      operationId: getFeeRate
      parameters:
        - name: token_id
          in: query
          description: Token ID (asset ID)
          required: false
          schema:
            type: string
          example: 0xabc123def456...
      responses:
        '200':
          description: Successfully retrieved fee rate
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FeeRate'
              example:
                base_fee: 1000
        '400':
          description: Bad request - Invalid token id
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              example:
                error: Invalid token id
        '404':
          description: Not found - Fee rate not found for market
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              example:
                error: fee rate not found for market
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              example:
                error: Internal server error
      deprecated: true
      security: []
components:
  schemas:
    FeeRate:
      type: object
      required:
        - base_fee
      properties:
        base_fee:
          type: integer
          format: int64
          deprecated: true
          description: >-
            Deprecated. `1000` when the market charges fees, `0` when it does
            not. Not a fee rate; read the market's fee schedule instead.
          example: 1000
    ErrorResponse:
      type: object
      required:
        - error
      properties:
        error:
          type: string
          description: Error message
        code:
          type: string
          description: Machine-readable error code, when provided
        retry_after_seconds:
          type: integer
          description: Number of seconds to wait before retrying, when provided

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
