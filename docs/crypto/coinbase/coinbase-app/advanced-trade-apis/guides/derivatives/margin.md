---
exchange: coinbase
source_url: https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/guides/derivatives/margin
api_type: Guide
updated_at: 2026-12-24 19:02:23.621991
---

# Spot Margin API Guide

Borrow against your collateral to trade spot on Advanced Trade with the Global Derivatives JSON-RPC API.

Spot margin lets you buy or sell a spot pair for more than your balance covers. The gateway opens a loan for the shortfall in the same call that places the order. This guide walks through the flow: check what you can borrow, check your buying power, preview and place an order, then track your loans. The calls are JSON-RPC 2.0 requests, as described in the [Technical Guide](/coinbase-app/advanced-trade-apis/guides/derivatives/technical).

## How it works

  * Loans are available only on the cross-collateral margin model (`cross_sm`) and only for USDC spot pairs whose base currency can be borrowed, for example `BTC_USDC`.
  * Your account must be a Coinbase retail account with a lending entity. If it is not eligible, loan calls fail with `margin_loan_ineligible` (13044).
  * Each currency has an hourly `interest_rate`. Interest accrues every hour as balance × rate.
  * Each currency has a maximum borrow cap (`max_borrow_amount`): the most you can owe in that currency at any time.
  * Lending can be switched off for a currency or for your lending entity. The `lending_disabled` flag shows this.

## Check what you can borrow

Call [`private/get_currencies`](/api-reference/account-management/private-get_currencies) or [`private/get_margin_loan_terms`](/api-reference/margin/private-get_margin_loan_terms) to see the interest rate and cap for each currency you can borrow.
    
    
    {
      "jsonrpc": "2.0",
      "id": 1,
      "method": "private/get_margin_loan_terms",
      "params": {}
    }
    

Omit `currency` to get every currency you can borrow, or pass one (for example `"currency": "BTC"`) to get a single object.
    
    
    [
      {
        "currency": "ADA",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "BTC",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "DOGE",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "ETH",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "HBAR",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "HYPE",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "LINK",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "SOL",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "USDC",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "XRP",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      }
    ]
    

`max_borrow_amount` is the maximum borrow cap, not considering current margin balances. It is not what you can borrow right now. To find that, use `private/get_max_buying_power`.

## Check your max buying power

[`private/get_max_buying_power`](/api-reference/margin/private-get_max_buying_power) returns how much you can buy or sell right now. Each side is split into what needs a loan and what does not.
    
    
    {
      "jsonrpc": "2.0",
      "id": 2,
      "method": "private/get_max_buying_power",
      "params": { "instrument_name": "BTC_USDC" }
    }
    
    
    
    {
      "instrument_name": "BTC_USDC",
      "max_buy": {
        "quote_amount": 5000.0,
        "quote_amount_without_borrow": 3000.0,
        "limited_by": "max_outstanding_loan_amount_per_currency_exceeded"
      },
      "max_sell": {
        "base_amount": 0.08,
        "base_amount_without_borrow": 0.05,
        "limited_by": "not_enough_margin"
      },
      "timestamp": 1761500000000
    }
    

The borrowed part is `quote_amount` minus `quote_amount_without_borrow` for buys, and `base_amount` minus `base_amount_without_borrow` for sells. The values are estimates and slightly conservative. Pass `currency` instead of `instrument_name` to get the most of that currency you can borrow. Send exactly one of the two. `limited_by` names the limit that stopped a larger amount:

Value| Meaning  
---|---  
`not_enough_margin`| Your collateral and margin stop a bigger amount.  
`max_outstanding_loan_amount_per_currency_exceeded`| Your per-currency cap binds.  
`max_outstanding_loan_amount_usd_exceeded`| Your total USD cap binds.  
`pool_balance_insufficient`| The lending pool has less room than your caps allow.  
`max_loan_count_exceeded`| You already have the maximum number of open loans.  
`margin_loan_lending_disabled`| Lending is switched off, so nothing can be borrowed.  
`spot_open_orders_limit`| Your spot open-order limits cap the amount.  
`risk_reducing_allowance`| The amount is the spot risk-reducing allowance.  
`""`| No named limit applies.  
  
The rate limit is 10 requests per minute. For continuous updates, subscribe to `user.max_buying_power.(instrument_name)` instead of polling.

## Preview an order

[`private/get_margins`](/api-reference/trading/private-get_margins) returns the fees, the base size, how much would be borrowed and the margin needed for a spot order, without placing it.

## Place a spot order

[`private/buy`](/api-reference/trading/private-buy) and [`private/sell`](/api-reference/trading/private-sell) take the same parameters. The method sets the direction. For spot, the fields you need are:

Field| Type| Description  
---|---|---  
`instrument_name`| string, required| Spot pair, for example `BTC_USDC`.  
`amount`| number| Order size in the base currency.  
`type`| string| `limit` (default), `market` or `stop_limit`.  
`price`| number| Limit price. Not used for market orders.  
`time_in_force`| string| `good_til_cancelled` (default), `good_til_day`, `fill_or_kill` or `immediate_or_cancel`.  
`post_only`, `reject_post_only`| boolean| Maker-only order. On spot, send `post_only` together with `reject_post_only: true`.  
`label`| string| Your own tag for the order, up to 64 characters.  
`margin_allowed`| boolean| Borrow the shortfall if your balance does not cover the order. See Place a loan-backed order.  
      
    
    {
      "jsonrpc": "2.0",
      "id": 3,
      "method": "private/sell",
      "params": {
        "instrument_name": "BTC_USDC",
        "amount": 0.1,
        "type": "limit",
        "price": 66000
      }
    }
    

The response has an `order` object (`order_id`, `order_state`, `amount`, `filled_amount`, `average_price`, `label` and more) and a `trades` array of immediate fills. Spot fills arrive asynchronously, so subscribe to the `user.trades` channel to receive them. To check an order later, call [`private/get_order_state`](/api-reference/trading/private-get_order_state).

## Place a loan-backed order

Add `margin_allowed: true` to `private/buy` or `private/sell`. If your balance is short, the gateway borrows the shortfall first. If nothing is short, no loan is created.

You do not set a limit on the amount borrowed. A `margin_allowed: true` order can open a loan of any size, up to your account and lending pool limits, and interest accrues once the loan exists. Before you place the order, call [`private/get_max_buying_power`](/api-reference/margin/private-get_max_buying_power) or [`private/get_margins`](/api-reference/trading/private-get_margins) to see how much would be borrowed.
    
    
    {
      "jsonrpc": "2.0",
      "id": 4,
      "method": "private/buy",
      "params": {
        "instrument_name": "BTC_USDC",
        "amount": 0.1,
        "type": "limit",Global Derivatives & Margin
    
    # Spot Margin API Guide
    
    Borrow against your collateral to trade spot on Advanced Trade with the Global Derivatives JSON-RPC API.
    
    Spot margin lets you buy or sell a spot pair for more than your balance covers. The gateway opens a loan for the shortfall in the same call that places the order.
    This guide walks through the flow: check what you can borrow, check your buying power, preview and place an order, then track your loans. The calls are JSON-RPC 2.0 requests, as described in the [Technical Guide](/coinbase-app/advanced-trade-apis/guides/derivatives/technical).
    
    
    ## How it works
    
    
    
    
    
    
        * Loans are available only on the cross-collateral margin model (cross_sm) and only for USDC spot pairs whose base currency can be borrowed, for example BTC_USDC.
    
    
        * Your account must be a Coinbase retail account with a lending entity. If it is not eligible, loan calls fail with margin_loan_ineligible (13044).
    
    
        * Each currency has an hourly interest_rate. Interest accrues every hour as balance × rate.
    
    
        * Each currency has a maximum borrow cap (max_borrow_amount): the most you can owe in that currency at any time.
    
    
        * Lending can be switched off for a currency or for your lending entity. The lending_disabled flag shows this.
    
    
    
    
    
    ## Check what you can borrow
    
    
    Call [private/get_currencies](/api-reference/account-management/private-get_currencies) or [private/get_margin_loan_terms](/api-reference/margin/private-get_margin_loan_terms) to see the interest rate and cap for each currency you can borrow.
    
    
    
    {
      "jsonrpc": "2.0",
      "id": 1,
      "method": "private/get_margin_loan_terms",
      "params": {}
    }
    

Omit `currency` to get every currency you can borrow, or pass one (for example `"currency": "BTC"`) to get a single object.
    
    
    [
      {
        "currency": "ADA",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "BTC",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "DOGE",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "ETH",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "HBAR",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "HYPE",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "LINK",
        "interest_rate": 0.00002,
        "lending_disabled": false,
        "max_borrow_amount": 1.0
      },
      {
        "currency": "SOL"
        "price": 65000,
        "margin_allowed": true
      }
    }
    

  * `margin_allowed` is not supported for algo or linked (OTO/OCO) orders.
  * You cannot edit an order that was placed with `margin_allowed=true`.
  * If the order is rejected after the loan was issued, the loan is automatically paid back.
  * If the order took a loan, the `order` in the response includes `margin_loan_id`. It matches `loan_id` in `private/get_margin_loan_history`.

### Rejections

Reason| Code| Meaning  
---|---|---  
`margin_loan_ineligible`| 13044| Account is not allowed to borrow.  
`margin_loan_lending_disabled`| 14047| Lending is off for the currency or your lending entity.  
`not_enough_margin`| 14040| Not enough collateral to carry the loan.  
`max_outstanding_loan_amount_per_currency_exceeded`| 14042| Would pass your per-currency cap.  
`max_outstanding_loan_amount_usd_exceeded`| 14029| Would pass your total USD cap.  
`max_loan_count_exceeded`| 14028| Too many open loans.  
`pool_balance_insufficient`| 14039| The lending pool lacks funds.  
`pool_request_expired`| 14044| The loan request waited more than 10 seconds for the pool.  
`index_price_unavailable`| 14030| No index price to size a market-order loan.  
`loan_currency_not_cross`| 14041| The loan currency is not a cross-collateral currency.  
  
## Track your loans

  * [`private/get_margin_loans`](/api-reference/margin/private-get_margin_loans) returns a per-currency summary of your active loans. Pass `currency` to filter.
  * [`private/get_margin_loan_history`](/api-reference/margin/private-get_margin_loan_history) lists individual loans, active, closed or both, newest first, with currency and time filters and paging.
  * `private/get_account_summary` and `private/get_account_summaries` return your total `outstanding_loan_amount`.

## WebSocket channels

Subscribe with `private/subscribe` after `public/auth`.

  * [`user.margin_loans.(currency)`](/api-reference/coinbase-deribit-app-api/websocket/user/usermargin_loanscurrency) pushes changes to your loans.
  * [`user.max_buying_power.(instrument_name)`](/api-reference/coinbase-deribit-app-api/websocket/user/usermax_buying_powerinstrument_name) pushes your max buying power.