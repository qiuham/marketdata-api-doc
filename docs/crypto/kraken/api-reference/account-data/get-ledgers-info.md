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
source_url: 'https://docs.kraken.com/api-reference/account-data/get-ledgers-info'
updated_at: 2026-12-18
---

# Get Ledgers Info

> Retrieve information about ledger entries. 50 results are returned at a time, the most recent by default. Set `with_cursor` to page through results with `cursor`.

`count` in the response is not the total number of matching ledger entries. To read all results, use cursor pagination: set `with_cursor` and pass each `cursor.next` as `cursor` until the response has no `cursor.next`. If you still use offset pagination (`ofs`, deprecated), stop at the first page with fewer than 50 entries.

Pass `account_id` to retrieve ledger entries for a specific wallet. Omit it to use the authenticated user's default wallet. Use [List Wallet Accounts](/api-reference/account-data/list-wallet-accounts) to obtain wallet account IDs.

> **Note on Staking/Earn assets:** We have begun to migrate assets from our legacy Staking system over to a new Earn system. As such, the following assets may appear in your balances and ledger. Please see our [Support article](https://support.kraken.com/hc/en-us/articles/360039879471-What-is-Asset-S-and-Asset-M-) for more details. Note that these assets are "read-only", to interact with your balances in them please use the base asset (e.g. `USDT` to transact with your `USDT` and `USDT.F` balances).
> * `.B`, which represents balances in new yield-bearing products, similar to `.S` (staked) and `.M` (opt-in rewards) balances
> * `.F`, which represents balances earning automatically in Kraken Rewards

**API Key Permissions Required:** `Data - Query ledger entries`




## OpenAPI

````yaml /openapi/spot-rest.yaml post /private/Ledgers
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
  /private/Ledgers:
    post:
      tags:
        - Account Data
      summary: Get Ledgers Info
      description: >
        Retrieve information about ledger entries. 50 results are returned at a
        time, the most recent by default. Set `with_cursor` to page through
        results with `cursor`.


        `count` in the response is not the total number of matching ledger
        entries. To read all results, use cursor pagination: set `with_cursor`
        and pass each `cursor.next` as `cursor` until the response has no
        `cursor.next`. If you still use offset pagination (`ofs`, deprecated),
        stop at the first page with fewer than 50 entries.


        Pass `account_id` to retrieve ledger entries for a specific wallet. Omit
        it to use the authenticated user's default wallet. Use [List Wallet
        Accounts](/api-reference/account-data/list-wallet-accounts) to obtain
        wallet account IDs.


        > **Note on Staking/Earn assets:** We have begun to migrate assets from
        our legacy Staking system over to a new Earn system. As such, the
        following assets may appear in your balances and ledger. Please see our
        [Support
        article](https://support.kraken.com/hc/en-us/articles/360039879471-What-is-Asset-S-and-Asset-M-)
        for more details. Note that these assets are "read-only", to interact
        with your balances in them please use the base asset (e.g. `USDT` to
        transact with your `USDT` and `USDT.F` balances).

        > * `.B`, which represents balances in new yield-bearing products,
        similar to `.S` (staked) and `.M` (opt-in rewards) balances

        > * `.F`, which represents balances earning automatically in Kraken
        Rewards


        **API Key Permissions Required:** `Data - Query ledger entries`
      operationId: getLedgers
      parameters:
        - $ref: '#/components/parameters/account_id'
      requestBody:
        $ref: '#/components/requestBodies/info'
      responses:
        '200':
          description: Ledgers info retrieved.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/info-3'
                example:
                  error: []
                  result:
                    ledger:
                      L4UESK-KG3EQ-UFO4T5:
                        refid: TJKLXF-PGMUI-4NTLXU
                        time: 1688464484.1787
                        type: trade
                        subtype: ''
                        aclass: currency
                        asset: ZGBP
                        amount: '-24.5000'
                        fee: '0.0490'
                        balance: '459567.9171'
                      LMKZCZ-Z3GVL-CXKK4H:
                        refid: TBZIP2-F6QOU-TMB6FY
                        time: 1688444262.8888
                        type: trade
                        subtype: ''
                        aclass: currency
                        asset: ZUSD
                        amount: '0.9852'
                        fee: '0.0010'
                        balance: '52732.1132'
                    count: 2
components:
  parameters:
    account_id:
      in: query
      name: account_id
      description: >-
        Public wallet account ID. Omit to use the authenticated user's default
        wallet. See [List Wallet
        Accounts](/api-reference/account-data/list-wallet-accounts).
      schema:
        type: string
      example: WX6V-JUKW-KKPB-QE36
      x-selected-account: true
      style: form
  requestBodies:
    info:
      required: true
      content:
        application/json:
          schema:
            title: Get Ledgers Info Request Body
            required:
              - nonce
            type: object
            properties:
              nonce:
                $ref: '#/components/schemas/nonce'
              asset:
                description: >
                  Filter output by asset. Accepts one of the following formats:

                  * `all`, a single asset, or a comma delimited list of assets.

                  * A list of `{ asset, aclass }` objects, to filter by assets
                  of a specific asset class (e.g. `tokenized_asset`).
                default: all
                anyOf:
                  - type: string
                    title: Comma-delimited list
                    description: '`all`, or a comma delimited list of asset names.'
                  - type: array
                    title: List of assets with class
                    description: List of `{ asset, aclass }` objects.
                    items:
                      type: object
                      required:
                        - asset
                        - aclass
                      properties:
                        asset:
                          description: Asset name.
                          type: string
                        aclass:
                          description: Asset class of the asset.
                          type: string
                          enum:
                            - currency
                            - forex
                            - equity
                            - equity_pair
                            - nft
                            - derivatives
                            - tokenized_asset
                            - futures_contract
              aclass:
                description: >-
                  Filter output by asset class. Deprecated, use the `{ asset,
                  aclass }` list form of `asset` instead.
                type: string
                default: currency
                deprecated: true
              type:
                description: >
                  Filter output by ledger type. Accepts `all`, a single type, or
                  a comma delimited list of types (e.g. `deposit,withdrawal`). A
                  list returns the entries of every listed type, newest first.

                  * An invalid type anywhere in the list rejects the whole
                  request with `EGeneral:Invalid arguments`.

                  * `all` cannot be combined with other types.

                  * `staking` also returns Earn entries, alone or in a list.
                  `earn` returns only the Earn entries, which are reported as
                  `staking` or `transfer`.

                  * `spend` and `receive` are rejected. Use `sale`, which
                  returns both.

                  * `nft_rebate`, `margin_conversion`, `reserved_fee` and
                  `reservedfee` are aliases of `nftrebate`, `marginconversion`
                  and `reserve`.

                  * Pass the list as a string, not a JSON array, the same as the
                  comma delimited form of `asset`. It is limited to 1024
                  characters.
                default: all
                anyOf:
                  - type: string
                    title: Single type
                    description: '`all`, or a single ledger type.'
                    enum:
                      - all
                      - trade
                      - deposit
                      - withdrawal
                      - transfer
                      - margin
                      - adjustment
                      - rollover
                      - credit
                      - settled
                      - staking
                      - earn
                      - dividend
                      - sale
                      - nft_rebate
                      - margin_conversion
                      - reserved_fee
                      - reservedfee
                      - reward
                      - conversion
                      - nfttrade
                      - nftcreatorfee
                      - nftrebate
                      - marginconversion
                      - reserve
                      - blocktrade
                      - interest
                      - custodytransfer
                      - custodystaking
                      - equityfee
                      - corporateaction
                      - tradecorrection
                      - flexlinetransfer
                      - flexlineinterest
                      - subscription
                      - fcm
                      - krakcard
                      - bundletransfer
                      - hybridearndeposit
                      - hybridearnwithdrawal
                      - externalcustodydelegation
                      - externalcustodysettlement
                      - pay
                      - externalprop
                      - collateralconversion
                      - dextradewithdrawal
                      - dextradedeposit
                      - defiearnborrowwithdrawal
                      - defiearnborrowdeposit
                      - consumerborrowwithdrawal
                      - dualcurrencyinvestment
                      - credittransfer
                      - creditrepayment
                      - creditinterest
                      - consumerpredictionmarkets
                      - derivativesdeposit
                      - derivativeswithdrawal
                      - derivativesadmintransfer
                      - derivativestransfer
                      - derivativessubaccounttransfer
                      - derivativescrossexchangetransfer
                      - derivativescrossexchangetransferfailed
                      - derivativessettlement
                      - derivativesfuturestrade
                      - derivativespositiontransfer
                      - derivativesportfolioauctioning
                      - derivativesflexconversion
                      - derivativesfeecredit
                      - derivativesreferral
                      - derivativeskfeeapplied
                      - derivativesspottrade
                      - derivativesspotfeecredit
                      - derivativesinterestpayment
                      - derivativesinterestpaymentcredit
                      - derivativesfundingratechange
                      - derivativesfuturesliquidation
                      - derivativescoveredliquidation
                      - derivativesfuturesassignor
                      - derivativesfuturesassignee
                      - derivativesfuturesunwind
                      - derivativesfuturesunwindbankrupt
                      - derivativesfuturesunwindcounterparty
                      - derivativesloantransfer
                      - derivativesexternalcustodydelegation
                      - derivativesexternalcustodyundelegation
                      - derivativesexternalcustodyunbind
                      - derivativestaxwithheld
                      - derivativestaxrefund
                      - derivativestaxconversion
                      - derivativestransfersfee
                      - derivativeslegacy
                      - derivativesfuturesassignment
                      - derivativesrevenueshare
                      - derivativesmargintrade
                      - derivativesconversioncredit
                      - derivativesmarginpositionsettlement
                      - derivativesoptionstrade
                      - derivativeshedgetrade
                      - derivativesrfqtrade
                      - derivativesfuturespartialliquidation
                      - derivativescorporateaction
                  - type: string
                    title: Comma-delimited list
                    description: Comma delimited list of the single types, without `all`.
                    maxLength: 1024
              start:
                description: Starting unix timestamp or ledger ID of results (exclusive)
                type: integer
              end:
                description: Ending unix timestamp or ledger ID of results (inclusive)
                type: integer
              ofs:
                description: >-
                  Result offset for pagination. Deprecated, use `with_cursor`
                  and `cursor` instead. Offset pagination will be removed in a
                  future release, with separate notice. Must be absent or `0`
                  when `with_cursor` is `true`.
                type: integer
                deprecated: true
              with_cursor:
                description: >-
                  Use cursor-based pagination instead of `ofs`. Each page holds
                  up to 50 ledger entries, and the response includes
                  `cursor.next` when more entries are available. `start` and
                  `end` still narrow the range. `count` is returned as `null`.
                type: boolean
                default: false
              cursor:
                description: >-
                  Opaque pagination token from `cursor.next` of the previous
                  page. Requires `with_cursor`.
                type: string
              without_count:
                description: >-
                  Deprecated. No longer makes the request faster. If `true`,
                  `count` is returned as `null`, as it is when `with_cursor` is
                  `true`.
                type: boolean
                default: false
                deprecated: true
              rebase_multiplier:
                $ref: '#/components/schemas/rebase_multiplier'
              refids:
                description: >
                  Only return the entries booked for one of these IDs. Pass a
                  JSON array of up to 10 `{ type, id }` objects, not a comma
                  delimited string. An empty list applies no filter. Works with
                  both `with_cursor` and `ofs` pagination.

                  * An ID matches only the entry types its trade or flexline
                  books, so a trade ID never matches a flexline entry with the
                  same number.

                  * A synthetic trade ID matches the entries of its spot
                  settlement, and an equity futures trade ID those of its
                  futures settlement.

                  * An external trade ID also matches its prop trading margin
                  trade and rollover entries.

                  * An event contract trade ID matches no entry.

                  * More than 10 IDs, or an `id` that is not an ID of its
                  `type`, rejects the request with `EGeneral:Invalid arguments`.
                type: array
                maxItems: 10
                items:
                  type: object
                  required:
                    - type
                    - id
                  properties:
                    type:
                      description: >
                        Kind of ID in `id`.

                        * `trade`: public trade ID. Ledger entries carry spot
                        (`T`), equity (`ET`), FCM (`FT`) and external (`XT`)
                        trade IDs.

                        * `flexline`: flexline loan ID (`FLE`).
                      type: string
                      enum:
                        - trade
                        - flexline
                    id:
                      description: >-
                        Public refid as the response shows it, such as
                        `TQE4MS-W66A2-HNRLCE`.
                      type: string
                      minLength: 1
                      maxLength: 100
              quote:
                description: >
                  Asset to value each entry's `amount` and `fee` in, returned as
                  `quoted_amount` and `quoted_fee`. Only the `currency` asset
                  class is supported.

                  * Another `aclass` rejects the request with `EGeneral:Invalid
                  arguments`.

                  * An unknown asset rejects the request with `EQuery:Unknown
                  asset`.
                type: object
                required:
                  - asset
                  - aclass
                properties:
                  asset:
                    description: Asset name.
                    type: string
                  aclass:
                    description: Asset class of the asset.
                    type: string
                    enum:
                      - currency
            example:
              nonce: 1695828490
              type: trade
              start: 1695728276
              end: 1695828276
  schemas:
    info-3:
      type: object
      properties:
        result:
          title: LedgersInfo
          description: Ledgers Info
          type: object
          properties:
            ledger:
              type: object
              additionalProperties:
                x-additionalPropertiesName: ledger_id
                allOf:
                  - $ref: '#/components/schemas/ledger'
                  - type: object
                    properties:
                      quoted_amount:
                        description: >-
                          `amount` in the request's `quote` asset at the entry's
                          time. Omitted without `quote` or when no rate exists.
                        type: string
                      quoted_fee:
                        description: >-
                          `fee` in the request's `quote` asset at the entry's
                          time. Omitted without `quote` or when no rate exists.
                        type: string
            count:
              description: >
                `count` is not the total number of matching ledger entries. Do
                not use it to plan requests ahead, for example to work out the
                number of pages, fetch pages in parallel, show progress or
                display a total.


                * On a page with fewer than 50 entries, `count` is `ofs` plus
                the number of entries returned. This is the exact total, unless
                `ofs` was already past the last entry.

                * On a full page, `count` is `250000`. Once `ofs` plus the
                entries returned reaches `250000`, it is one more than that sum.

                * `count` is `null` when `without_count` or `with_cursor` is
                `true`.


                To read all matching entries, use cursor pagination with
                `with_cursor` and `cursor.next`. With offset pagination (`ofs`,
                deprecated), stop at the first page with fewer than 50 entries.
                Requesting one page at a time until `ofs` reaches `count` also
                still works.
              type: integer
              nullable: true
            cursor:
              $ref: '#/components/schemas/cursor'
        error:
          $ref: '#/components/schemas/error'
    nonce:
      description: Nonce used in construction of `API-Sign` header
      type: integer
      format: int64
    rebase_multiplier:
      type: string
      enum:
        - rebased
        - base
      default: rebased
      nullable: true
      description: |
        Optional parameter for viewing xStocks data. 
        - `rebased`: Display in terms of underlying equity.
        - `base`: Display in terms of SPV tokens.
    ledger:
      title: LedgerEntry
      description: Ledger Entry
      type: object
      required:
        - refid
        - time
        - type
        - subtype
        - aclass
        - asset
        - amount
        - fee
        - balance
      properties:
        refid:
          description: >-
            Reference Id of the parent transaction (trade, deposit, withdrawal,
            etc.) that caused the ledger entry.
          type: string
        time:
          description: Unix timestamp of ledger
          type: number
        type:
          description: >
            Type of ledger entry. The set is open, so accept values not listed
            here.


            | Type | Description |

            |------|-------------|

            | `trade` | Trade fill. The `subtype` names the market: spot,
            equities, FCM or an external venue. |

            | `deposit` | Funds credited to the account, such as a crypto or
            fiat deposit. |

            | `withdrawal` | Funds sent out of the account, such as a crypto or
            fiat withdrawal. |

            | `transfer` | Transfer between accounts or wallets, including Earn
            allocations, deallocations and migrations. |

            | `margin` | Margin trade fill. |

            | `adjustment` | Balance adjustment, such as an equity journal or an
            ACATS transfer. |

            | `rollover` | Margin rollover fee for keeping a margin position
            open. |

            | `credit` | Credit booked to the account. |

            | `settled` | Margin position settlement. |

            | `staking` | Staking and Earn rewards and airdrops. |

            | `reward` | Reward or bonus, such as an invite or welcome bonus. |

            | `dividend` | Dividend or airdrop paid on a held asset. |

            | `spend` | Outgoing leg of an instant buy or sell, where the amount
            is negative. |

            | `receive` | Incoming leg of an instant buy or sell, where the
            amount is positive. |

            | `conversion` | Asset conversion. |

            | `nfttrade` | NFT trade. |

            | `nftcreatorfee` | Fee paid to an NFT creator. |

            | `nftrebate` | Buyer rebate on an NFT trade. |

            | `marginconversion` | Conversion booked against margin collateral.
            |

            | `reserve` | Fee reserved against the account. |

            | `blocktrade` | Block trade fill. |

            | `interest` | Margin interest charged to the account. |

            | `custodytransfer` | Custody transfer. The `subtype` gives the
            direction. |

            | `custodystaking` | Custody staking allocation, deallocation,
            reward or slashing. |

            | `equityfee` | Fee charged on an equity position. The `subtype`
            names the fee. |

            | `corporateaction` | Corporate action on an equity position, such
            as a split, merger or spin-off. The `subtype` names the action. |

            | `tradecorrection` | Correction of an earlier trade. |

            | `flexlinetransfer` | Flexline loan funds transfer. The `subtype`
            gives the side of the transfer. |

            | `flexlineinterest` | Flexline loan interest. |

            | `subscription` | Subscription. |

            | `fcm` | Futures commission merchant entry, such as a fee,
            commission or settlement. |

            | `krakcard` | Kraken card transaction. |

            | `bundletransfer` | Bundle transfer. |

            | `hybridearndeposit` | Deposit associated with Earn. |

            | `hybridearnwithdrawal` | Withdrawal associated with Earn. |

            | `externalcustodydelegation` | External custody funds delegation. |

            | `externalcustodysettlement` | External custody settlement. |

            | `pay` | Kraken Pay transaction. |

            | `externalprop` | External prop trading entry. |

            | `collateralconversion` | Collateral conversion, such as a
            liquidation routed through KRD. |

            | `dextradewithdrawal` | DEX trading withdrawal. |

            | `dextradedeposit` | DEX trading deposit. |

            | `defiearnborrowwithdrawal` | DeFi Earn borrow withdrawal. |

            | `defiearnborrowdeposit` | DeFi Earn borrow deposit. |

            | `consumerborrowwithdrawal` | External payout funded through
            Consumer Borrow. |

            | `dualcurrencyinvestment` | Dual currency investment money flow. |

            | `credittransfer` | Credit line transfer. |

            | `creditrepayment` | Repayment of drawn credit, booked when a
            credit line is downsized or closed. |

            | `creditinterest` | Interest charged on drawn credit. |

            | `consumerpredictionmarkets` | Client fund movement from Consumer
            Prediction Markets. |

            | `derivatives*` | Futures wallet entries: `derivativesdeposit`,
            `derivativeswithdrawal`, `derivativesadmintransfer`,
            `derivativestransfer`, `derivativessubaccounttransfer`,
            `derivativescrossexchangetransfer`,
            `derivativescrossexchangetransferfailed`, `derivativessettlement`,
            `derivativesfuturestrade`, `derivativespositiontransfer`,
            `derivativesportfolioauctioning`, `derivativesflexconversion`,
            `derivativesfeecredit`, `derivativesreferral`,
            `derivativeskfeeapplied`, `derivativesspottrade`,
            `derivativesspotfeecredit`, `derivativesinterestpayment`,
            `derivativesinterestpaymentcredit`, `derivativesfundingratechange`,
            `derivativesfuturesliquidation`, `derivativescoveredliquidation`,
            `derivativesfuturesassignor`, `derivativesfuturesassignee`,
            `derivativesfuturesunwind`, `derivativesfuturesunwindbankrupt`,
            `derivativesfuturesunwindcounterparty`, `derivativesloantransfer`,
            `derivativesexternalcustodydelegation`,
            `derivativesexternalcustodyundelegation`,
            `derivativesexternalcustodyunbind`, `derivativestaxwithheld`,
            `derivativestaxrefund`, `derivativestaxconversion`,
            `derivativestransfersfee`, `derivativeslegacy`,
            `derivativesfuturesassignment`, `derivativesrevenueshare`,
            `derivativesmargintrade`, `derivativesconversioncredit`,
            `derivativesmarginpositionsettlement`, `derivativesoptionstrade`,
            `derivativeshedgetrade`, `derivativesrfqtrade`,
            `derivativesfuturespartialliquidation`,
            `derivativescorporateaction`. |
          type: string
          enum:
            - none
            - trade
            - deposit
            - withdrawal
            - transfer
            - margin
            - adjustment
            - rollover
            - spend
            - receive
            - settled
            - credit
            - staking
            - reward
            - dividend
            - conversion
            - nfttrade
            - nftcreatorfee
            - nftrebate
            - custodytransfer
            - marginconversion
            - reserve
            - blocktrade
            - interest
            - custodystaking
            - equityfee
            - corporateaction
            - tradecorrection
            - flexlinetransfer
            - flexlineinterest
            - subscription
            - fcm
            - krakcard
            - bundletransfer
            - hybridearndeposit
            - hybridearnwithdrawal
            - externalcustodydelegation
            - externalcustodysettlement
            - pay
            - externalprop
            - collateralconversion
            - dextradewithdrawal
            - dextradedeposit
            - defiearnborrowwithdrawal
            - defiearnborrowdeposit
            - consumerborrowwithdrawal
            - dualcurrencyinvestment
            - credittransfer
            - creditrepayment
            - creditinterest
            - consumerpredictionmarkets
            - derivativesdeposit
            - derivativeswithdrawal
            - derivativesadmintransfer
            - derivativestransfer
            - derivativessubaccounttransfer
            - derivativescrossexchangetransfer
            - derivativescrossexchangetransferfailed
            - derivativessettlement
            - derivativesfuturestrade
            - derivativespositiontransfer
            - derivativesportfolioauctioning
            - derivativesflexconversion
            - derivativesfeecredit
            - derivativesreferral
            - derivativeskfeeapplied
            - derivativesspottrade
            - derivativesspotfeecredit
            - derivativesinterestpayment
            - derivativesinterestpaymentcredit
            - derivativesfundingratechange
            - derivativesfuturesliquidation
            - derivativescoveredliquidation
            - derivativesfuturesassignor
            - derivativesfuturesassignee
            - derivativesfuturesunwind
            - derivativesfuturesunwindbankrupt
            - derivativesfuturesunwindcounterparty
            - derivativesloantransfer
            - derivativesexternalcustodydelegation
            - derivativesexternalcustodyundelegation
            - derivativesexternalcustodyunbind
            - derivativestaxwithheld
            - derivativestaxrefund
            - derivativestaxconversion
            - derivativestransfersfee
            - derivativeslegacy
            - derivativesfuturesassignment
            - derivativesrevenueshare
            - derivativesmargintrade
            - derivativesconversioncredit
            - derivativesmarginpositionsettlement
            - derivativesoptionstrade
            - derivativeshedgetrade
            - derivativesrfqtrade
            - derivativesfuturespartialliquidation
            - derivativescorporateaction
        subtype:
          description: >
            Additional info relating to the ledger entry type, empty when there
            is none. The set is open, so accept values not listed here.


            | Type | Subtypes |

            |------|----------|

            | `transfer` | `spotfromfutures`, `spottofutures`,
            `spotfromstaking`, `spottostaking`, `stakingfromspot`,
            `stakingtospot`, `domain`, `transferpeertopeer`,
            `useraccounttransfer`, `internalorganizationtransfer`,
            `tokenizedipoallocation`, `tokenizedxpodistribution`,
            `krakenlaunchallocation`, `krakenlaunchdeallocation`,
            `proptradingplanpurchase`, `proptradingplanrefund`,
            `proptradingprofitpayout`, `delistingconversion`, `airdrop`,
            `autoallocation`, `migration` |

            | `staking` | `airdrop` |

            | `trade` | `tradespot`, `tradeequities`, `tradefcm`,
            `tradeexternal` |

            | `adjustment` | `equityacats`, `equityjournal`,
            `equityroundingissue` |

            | `spend`, `receive` | `dustsweeping`, `kardconversion` |

            | `reward` | `bonus`, `invitebonus`, `welcomebonus`, `equityfpsl` |

            | `dividend` | `cashdividend`, `stockdividend`, `airdrop` |

            | `equityfee` | `regulatoryfee`, `tradingactivityfee`,
            `consolidatedaudittrailfee`, `americandepositaryreceiptsfee`,
            `margininterest`, `voluntarycorporateactionfee`, `acatsfee` |

            | `corporateaction` | `cashmerger`, `cusipnamechange`,
            `forwardsplit`, `reorgassettransfer`, `reversesplit`,
            `stockcashmerger`, `stockmerger`, `stockspinoff`,
            `symbolcusipnamechange`, `symbolnamechange`, `unitsplit`,
            `voluntaryactiongenericevent`,
            `voluntaryactionrightsoffercontrasecurityevent`,
            `voluntaryactionrightsofferrightsexercise`,
            `voluntaryactionrightsoffersharesallocation`,
            `voluntaryactionrightsoffersharessubmission`, `worthlessremoval`,
            `unknown` |

            | `custodytransfer` | `spottovault`, `tradingtovault`,
            `vaulttospot`, `vaulttotrading`, `vaulttovault`,
            `vaultcollateralliquidation` |

            | `custodystaking` | `custodystakingallocation`,
            `custodystakingdeallocation`, `custodystakingmigration`,
            `custodystakingrewardcompound`, `custodystakingrewardpayout`,
            `custodystakingslashing`, `custodystakingclaim`,
            `custodystakingcorrection` |

            | `krakcard` | `spend`, `refund`, `chargeback`, `collateral`,
            `cashbackreward`, `newcardfee`, `partnerpayment`,
            `disputeprovisionalcredit`, `disputeprovisionalreversal`,
            `disputefinalcredit`, `disputeautocredit` |

            | `flexlinetransfer` | `flexlinetransferborrower`,
            `flexlinetransferlender` |

            | `flexlineinterest` | `flexlineinterestcharge`,
            `flexlineinterestearlyterminationfee` |

            | `bundletransfer` | `dissolvefrombundle`, `dissolvetospot` |

            | `pay` | `salaryreward`, `payrollcashadvance` |

            | `externalprop` | `externalpropmargintrade`,
            `externalpropconsumermargintrade`, `externalproppaperdeposit`,
            `externalproprealdeposit`, `externalproprealpayout`,
            `externalproprollover` |

            | `dualcurrencyinvestment` | `dualcurrencyconversion`,
            `dualcurrencyinvestment`, `dualcurrencypremium`,
            `dualcurrencysettlement` |

            | `fcm` | `accountclosurefee`, `automaticreconciliation`,
            `brokeragefee`, `cancelledpairedtrade`, `cashsettlement`,
            `clearingfee`, `commission`, `courtesy`, `debit`, `dormantfee`,
            `entitlementsubscription`, `escheatment`, `exchangefee`,
            `fxconversion`, `fxconversionfee`, `fcmpromo`, `fundtransactionfee`,
            `fundingrate`, `goodwillcredit`, `ipfee`, `inactivityfee`,
            `liquidationfee`, `manualadjustment`, `nfafee`, `optionstrade`,
            `orderroutingfee`, `seatleasepayment`, `swaptrade`, `thirdpartyfee`,
            `tradepaired`, `tradovatesubscription` |
          type: string
        aclass:
          description: Asset class
          type: string
        asset:
          description: Asset
          type: string
        amount:
          description: Transaction amount
          type: string
        fee:
          description: Transaction fee
          type: string
        balance:
          description: Resulting balance
          type: string
    cursor:
      title: Cursor
      description: >-
        Pagination cursor. Only present when `with_cursor` is `true` and more
        results are available.
      type: object
      nullable: true
      properties:
        next:
          description: Pass as `cursor` in the next request to fetch the following page.
          type: string
          nullable: true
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
