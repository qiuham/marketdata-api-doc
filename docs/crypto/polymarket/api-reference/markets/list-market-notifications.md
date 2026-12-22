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
source_url: 'https://docs.polymarket.com/api-reference/markets/list-market-notifications'
updated_at: 2026-12-22
---

# List market notifications

> Returns published announcements about changes that can affect multiple markets, such as updates to resolution rules. Notifications are global and appear newest first after their scheduled publication time.




## OpenAPI

````yaml /api-spec/gamma-openapi.yaml get /market-notifications
openapi: 3.0.3
info:
  title: Markets API
  version: 1.0.0
  description: REST API specification for public endpoints used by the Markets service.
servers:
  - url: https://gamma-api.polymarket.com
    description: Polymarket Gamma API Production Server
security: []
tags:
  - name: Gamma Status
    description: Gamma API status and health check
  - name: Sports
    description: Sports-related endpoints including teams and game data
  - name: Tags
    description: Tag management and related tag operations
  - name: Events
    description: Event management and event-related operations
  - name: Markets
    description: Market data and market-related operations
  - name: Comments
    description: Comment system and user interactions
  - name: Series
    description: Series management and related operations
  - name: Profiles
    description: User profile management
  - name: Search
    description: Search functionality across different entity types
  - name: taker-tier
    description: Taker rebate tiers and weighted volume
  - name: maker-tier
    description: Maker rebate tiers and weighted volume
paths:
  /market-notifications:
    get:
      tags:
        - Markets
      summary: List market notifications
      description: >
        Returns published announcements about changes that can affect multiple
        markets, such as updates to resolution rules. Notifications are global
        and appear newest first after their scheduled publication time.
      operationId: listMarketNotifications
      parameters:
        - name: limit
          in: query
          description: Maximum number of notifications to return.
          schema:
            type: integer
            format: int64
            minimum: 1
            maximum: 100
            default: 20
        - name: after_cursor
          in: query
          description: >-
            Pass the `next_cursor` from the previous response to get the next
            page.
          schema:
            type: string
      responses:
        '200':
          description: Published market notifications
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublishedMarketNotificationsResponse'
        '422':
          description: Invalid limit or cursor
          content:
            application/json:
              schema:
                type: object
                required:
                  - type
                  - error
                properties:
                  type:
                    type: string
                  error:
                    type: string
components:
  schemas:
    PublishedMarketNotificationsResponse:
      type: object
      required:
        - notifications
      properties:
        notifications:
          type: array
          nullable: true
          description: Published notifications, newest first.
          items:
            $ref: '#/components/schemas/PublishedMarketNotification'
        next_cursor:
          type: string
          description: Cursor for the next page. Omitted on the last page.
    PublishedMarketNotification:
      type: object
      required:
        - id
        - message
        - publishedAt
      properties:
        id:
          type: integer
          format: int64
        message:
          type: string
        publishedAt:
          type: string
          format: date-time

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
