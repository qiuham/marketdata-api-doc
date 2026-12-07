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
source_url: 'https://docs.polymarket.com/api-reference/get-book-depth-history'
updated_at: 2026-12-07
---

# Get Book Depth History

> Get a time series of order book liquidity for an instrument: mid price,
spread, and resting notional within 5, 10, 20, 50 and 100 bps of mid on
each side.

Built from the same 30-second snapshots as `/v1/info/book-history`. At the
`30s` interval each row is one snapshot; at coarser intervals each value is
the mean over the snapshots in the bucket, and `samples` says how many
there were. Snapshots where either side of the book is empty have no mid,
so they count toward `samples` but not toward `mid`, `spread_bps` or the
depth bands. A bucket with no two-sided snapshot returns those fields as
null.

`timestamp` is the bucket open time. Buckets with no snapshot are omitted.
Only closed 30-second windows are included: the window the current time
falls in never contributes, even when `end_timestamp` is later.
If no end time is provided, the current time will be used.
Maximum of 1000 entries returned per request. History starts 2026-05-05.
Timestamps are inclusive Unix milliseconds.

After a stock split, `mid` values recorded before it are returned in
current share units (divided by the split ratio). Notional and bps values
do not change with a split.


Request Weight: **10**

Cached 2s — a request served from cache costs **1**


## OpenAPI

````yaml /api-spec/perps-openapi.json get /v1/info/book-depth
openapi: 3.0.3
info:
  title: Polymarket Perps HTTP API
  version: 1.0.0
  description: HTTP API for Polymarket perpetual trading system.
  license:
    name: Apache 2.0
    url: https://www.apache.org/licenses/LICENSE-2.0.html
servers:
  - url: https://api.perpetuals.polymarket.com
    description: Production Perps HTTP API
security: []
paths:
  /v1/info/book-depth:
    get:
      summary: Get Book Depth History
      description: >
        Get a time series of order book liquidity for an instrument: mid price,

        spread, and resting notional within 5, 10, 20, 50 and 100 bps of mid on

        each side.


        Built from the same 30-second snapshots as `/v1/info/book-history`. At
        the

        `30s` interval each row is one snapshot; at coarser intervals each value
        is

        the mean over the snapshots in the bucket, and `samples` says how many

        there were. Snapshots where either side of the book is empty have no
        mid,

        so they count toward `samples` but not toward `mid`, `spread_bps` or the

        depth bands. A bucket with no two-sided snapshot returns those fields as

        null.


        `timestamp` is the bucket open time. Buckets with no snapshot are
        omitted.

        Only closed 30-second windows are included: the window the current time

        falls in never contributes, even when `end_timestamp` is later.

        If no end time is provided, the current time will be used.

        Maximum of 1000 entries returned per request. History starts 2026-05-05.

        Timestamps are inclusive Unix milliseconds.


        After a stock split, `mid` values recorded before it are returned in

        current share units (divided by the split ratio). Notional and bps
        values

        do not change with a split.
      operationId: getBookDepth
      parameters:
        - name: instrument_id
          in: query
          required: true
          schema:
            type: integer
            x-js-safe-integer: true
            format: int64
            minimum: 0
            maximum: 4294967295
            description: Instrument ID
        - name: interval
          in: query
          required: true
          schema:
            $ref: '#/components/schemas/book_depth_interval'
        - name: start_timestamp
          in: query
          required: true
          schema:
            $ref: '#/components/schemas/start_timestamp'
        - name: end_timestamp
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/end_timestamp'
        - name: cursor
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/unsupported_cursor'
      responses:
        '200':
          description: Book depth history response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookDepthResponse'
        '400':
          $ref: '#/components/responses/Error400Response'
        '408':
          $ref: '#/components/responses/Error408Response'
        '413':
          $ref: '#/components/responses/Error413Response'
        '429':
          $ref: '#/components/responses/Error429Response'
        '500':
          $ref: '#/components/responses/Error500Response'
        '503':
          $ref: '#/components/responses/Error503Response'
      security: []
components:
  schemas:
    book_depth_interval:
      type: string
      description: Bucket size for book depth history. `30s` returns every snapshot.
      enum:
        - 30s
        - 1m
        - 5m
        - 15m
        - 1h
        - 4h
        - 1d
    start_timestamp:
      type: integer
      description: Start timestamp in milliseconds
      example: 1767225600000
    end_timestamp:
      type: integer
      description: End timestamp in milliseconds
      example: 1767229200000
    unsupported_cursor:
      type: string
      description: >-
        This route does not support cursor-based pagination and never returns a
        cursor to page with. Any value supplied here is rejected with a 400
        `invalid cursor` error rather than being accepted or ignored; omit this
        parameter.
    BookDepthResponse:
      type: object
      required:
        - data
        - more
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/BookDepthEntry'
          maxItems: 1000
        more:
          $ref: '#/components/schemas/more'
    BookDepthEntry:
      type: object
      required:
        - timestamp
        - samples
        - mid
        - spread_bps
        - bid_depth
        - ask_depth
      properties:
        timestamp:
          $ref: '#/components/schemas/book_ts'
        samples:
          $ref: '#/components/schemas/book_samples'
        mid:
          $ref: '#/components/schemas/book_mid'
        spread_bps:
          $ref: '#/components/schemas/spread_bps'
        bid_depth:
          $ref: '#/components/schemas/BookDepthBands'
        ask_depth:
          $ref: '#/components/schemas/BookDepthBands'
    more:
      type: boolean
      description: More data available
    Error400:
      title: Error400
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    Error408:
      title: Error408
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    Error413:
      title: Error413
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    Error429:
      title: Error429
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    Error500:
      title: Error500
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    Error503:
      title: Error503
      type: object
      required:
        - status
        - error
      properties:
        status:
          type: string
          enum:
            - err
        error:
          $ref: '#/components/schemas/error'
    book_ts:
      type: integer
      x-js-safe-integer: true
      description: >-
        Start of the 30-second window (or the bucket) this row belongs to, in
        Unix milliseconds
      example: 1767225600000
    book_samples:
      type: integer
      x-js-safe-integer: true
      description: Number of 30-second snapshots in the bucket
      example: 10
    book_mid:
      type: string
      nullable: true
      description: >-
        Mean mid price ((best bid + best ask) / 2) over the bucket's two-sided
        snapshots
      example: '102345.5'
    spread_bps:
      type: string
      nullable: true
      description: >-
        Mean best bid/ask spread in bps of mid over the bucket's two-sided
        snapshots
      example: '1.4'
    BookDepthBands:
      type: object
      description: >-
        Resting notional in quote units within N bps of mid on one side. Each
        value is null when the bucket has no two-sided snapshot.
      required:
        - '5'
        - '10'
        - '20'
        - '50'
        - '100'
      properties:
        '5':
          type: string
          nullable: true
          description: Notional within 5 bps of mid
          example: '125000.00'
        '10':
          type: string
          nullable: true
          description: Notional within 10 bps of mid
          example: '310000.00'
        '20':
          type: string
          nullable: true
          description: Notional within 20 bps of mid
          example: '640000.00'
        '50':
          type: string
          nullable: true
          description: Notional within 50 bps of mid
          example: '1150000.00'
        '100':
          type: string
          nullable: true
          description: Notional within 100 bps of mid
          example: '1420000.00'
    error:
      type: string
      description: >-
        Error identifier. For domain rejections and transport errors
        (`401`/`404`/`429`/`500`) this is a stable, machine-readable snake_case
        identifier that is part of the API contract and safe to branch on, e.g.
        `insufficient_margin`, `insufficient_balance`, `order_not_found`,
        `reduce_only_invalid`, `price_outside_bounds`, `position_not_found`,
        `position_exists`, `open_orders_exist`, `invalid_margin_mode`,
        `invalid_margin_amount`, `margin_below_required_initial`,
        `account_liquidating`, `instrument_close_only`, `instrument_settled`,
        `settlement_price_unavailable`, `settlement_insurance_insufficient`,
        `settlement_invalid_state`, `unauthorized`, `not_found`.
        `instrument_close_only` means user orders must reduce an existing
        position; `instrument_settled` is permanent. Settlement readiness errors
        leave the instrument and accounts unchanged. For `400` it is a
        human-readable validation detail whose wording may change. See the Error
        handling guide for the domain identifiers. (Post-only / Fill-or-Kill
        outcomes are order statuses such as `post_only_rejected`, not
        rejections.)
      example: insufficient_margin
  responses:
    Error400Response:
      description: |
        Bad request — the request was malformed or failed validation (bad query
        parameters, unparseable body, invalid signature, or a domain pre-check).
        The `error` field is a human-readable validation detail.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error400'
    Error408Response:
      description: |
        Request Timeout — the request body was not delivered within the
        gateway's read deadline. Protects against slow uploads holding
        connections open; send the complete body promptly and retry.
        `error` is `request_body_timeout`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error408'
    Error413Response:
      description: |
        Content Too Large — the request body exceeds the gateway's size cap,
        judged on the declared `Content-Length` or the actual stream. Split
        oversized batches into smaller requests. `error` is
        `payload_too_large`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error413'
    Error429Response:
      description: >
        Too Many Requests. `error` distinguishes the limit that was hit:

        `ip_rate_limited` (per-IP token bucket), `action_rate_limited`
        (per-account

        action rate), or `open_orders_limit` (resting open-order cap).
      headers:
        Retry-After:
          description: >
            Whole seconds to wait before retrying. Present only on token-bucket

            rate-limit rejections (`ip_rate_limited` and `action_rate_limited`);
            a

            conservative estimate of when enough capacity will have refilled to

            admit the request. Absent on `open_orders_limit`, which is a
            capacity

            limit, not a rate limit — waiting does not free order slots; cancel

            resting orders or wait for fills instead.
          schema:
            type: integer
            example: 2
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error429'
    Error500Response:
      description: |
        Internal server error. `error` is `internal_error`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error500'
    Error503Response:
      description: |
        Service unavailable — safe to retry with backoff, honoring
        `Retry-After` when present. `error` is
        `service_unavailable`.

        Most causes are a request deliberately shed before it reached the
        engine, so the request definitely did not execute: the replica's
        pod-level in-flight cap (shed before dispatch, with `Retry-After`), a
        database read shed as backpressure under overload (by the local read
        gate or by the database server's concurrency cap — the query never
        executed), a required internal cache that is stale or not yet primed
        and would return wrong data, or a full bounded deferred-write queue.

        On a subset of order/state-mutating routes, this status is also
        returned when the engine round-trip itself times out with zero
        responses observed. That is retryable engine backpressure, but —
        unlike the sheds above — it does not prove non-execution: the command
        may already have been admitted, with its response simply not reaching
        the gateway before the deadline. This status is only used for that
        case on routes that are safe to retry regardless (idempotent
        state-setting, or an engine-side replay guard); routes where a bare
        retry cannot safely resolve the ambiguity keep the outcome a
        non-retryable 500 instead.
      headers:
        Retry-After:
          description: |
            Whole seconds to wait before retrying. Present on pre-dispatch
            in-flight-cap sheds — a transient overload signal, so the hint is
            short and constant.
          schema:
            type: integer
            example: 1
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error503'

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
