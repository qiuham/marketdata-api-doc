---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/en/otc
api_type: REST
updated_at: 2026-12-24 19:03:28.893990
---

# OTC

Check the response code for bank account errors. All times are in UTC.

code | Error identifier | Action  
---|---|---  
71101801 | BANK_LIMIT_TOTAL_REACHED | The lifetime bank account limit has been reached. This code takes precedence when both limits are reached.  
71101802 | BANK_LIMIT_ACTIVE_REACHED | The active bank account limit has been reached. Free a slot first.  
71101803 | BANK_COOLING_OFF | Wait until data.cooling_off_expire_at or switch accounts. remaining_seconds is the time left in seconds. duration_hours is the full period (24 hours for matching names, 48 otherwise).  
71101804 | BANK_SUPPLEMENT_EXPIRED | The deadline has passed or the submission was rejected for expiry. Link a new account. The deadline data.deadline_at may be null and the link update_url may be empty.  
71101805 | BANK_ALREADY_REPLACED | The account was replaced. Refresh and reselect using data.current_bank_id (string). Do not retry automatically.  
71101806 | BANK_COUNTRY_NOT_SUPPORTED | Select a supported bank country or region.  
  
##  Fiat and stablecoin quote🔒 Authenticated

POST`/otc/quote`

POST `/otc/quote`

_Fiat and stablecoin quote_

Get a fiat or stablecoin quote. Supports PAY and GET. When Global compliance is enabled, a fiat quote checks the bank account only if create_quote_token=1 and the settlement method requires a bank account. If bank_id is omitted or set to 0, the server may check the default bank account it selects.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcQuoteRequest | Required | none  
side | body | string | Required | PAY: specify the payment amount (`pay_amount` is required); GET: specify the receive amount (`get_amount` is required).  
pay_coin | body | string | Required | Payment currency. Supported currencies are available on the OTC web quote page.  
get_coin | body | string | Required | Receive currency. Supported currencies are available on the OTC web quote page.  
pay_amount | body | string | Optional | User payment currency amount  
get_amount | body | string | Optional | Amount of currency received by the user  
create_quote_token | body | string | Optional | Create quote token: 0: quote preview only; 1: generate quote token for order placement.  
promotion_code | body | string | Optional | Promotion code  
  
####  Request Body Schema

Fiat and Stablecoin Quote Request Body

Request Body SchemaType | Constraints  
---|---  
OtcQuoteRequest | required: ["side","pay_coin","get_coin"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
side | string | Required |  | PAY: specify the payment amount (`pay_amount` is required); GET: specify the receive amount (`get_amount` is required).  
pay_coin | string | Required |  | Payment currency. Supported currencies are available on the OTC web quote page.  
get_coin | string | Required |  | Receive currency. Supported currencies are available on the OTC web quote page.  
pay_amount | string | Optional |  | User payment currency amount  
get_amount | string | Optional |  | Amount of currency received by the user  
create_quote_token | string | Optional |  | Create quote token: 0: quote preview only; 1: generate quote token for order placement.  
promotion_code | string | Optional |  | Promotion code  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. | OtcQuoteResponse  
  
### Response Schema

Status Code **200**

OtcQuoteResponse

Type | Constraints  
---|---  
OtcQuoteResponse | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"] |   
timestamp | integer | Required |  | Server Unix timestamp in seconds  
  
**data**

OtcQuoteResult

Type | Constraints  
---|---  
object | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
type | string | Required |  | BUY (on-ramp) or SELL (off-ramp)  
pay_coin | string | Required |  | Payment currency  
get_coin | string | Required |  | Currency  
pay_amount | string | Required |  | Payment amount  
get_amount | string | Required |  | Redemption Amount  
rate | string | Required |  | Exchange rate  
rate_reci | string | Required |  | Reciprocal of the exchange rate  
promotion_code | string | Required |  | Promotion code  
side | string | Required |  | Quote method  
order_type | string | Required |  | Order type: FIAT (fiat) / STABLE (stablecoin)  
quote_token | string | Required |  | Quote token required when placing an order  
validity_period | string | Optional |  | Quote validity period (seconds)  
refresh_limit | integer | Optional |  | Quote refresh limit  
refresh_limit_msg | string | Optional |  | Quote refresh limit message  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/quote'
    query_param = ''
    body='{"side":"PAY","pay_coin":"USDT","get_coin":"USD","pay_amount":"30000","get_amount":"30000","create_quote_token":"0","promotion_code":""}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/quote"
    query_param=""
    body_param='{"side":"PAY","pay_coin":"USDT","get_coin":"USD","pay_amount":"30000","get_amount":"30000","create_quote_token":"0","promotion_code":""}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "side": "PAY",
      "pay_coin": "USDT",
      "get_coin": "USD",
      "pay_amount": "30000",
      "get_amount": "30000",
      "create_quote_token": "0",
      "promotion_code": ""
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "type": "BUY",
        "pay_coin": "USD",
        "get_coin": "USDT",
        "pay_amount": "30000.00",
        "get_amount": "29891.00",
        "rate": "1.0036",
        "rate_reci": "0.9964",
        "promotion_code": "",
        "side": "PAY",
        "validity_period": "300",
        "order_type": "FIAT",
        "quote_token": "",
        "refresh_limit": 20,
        "refresh_limit_msg": ""
      },
      "timestamp": 1752051076
    }
    

##  Create fiat order🔒 Authenticated

POST`/otc/order/create`

POST `/otc/order/create`

_Create fiat order_

Create a fiat order. Use BUY for deposits and SELL for withdrawals. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. If FX confirmation times out, look up the order using the original ID. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`. Bank eligibility is checked again when required. If the account has been replaced and the bank details are unchanged, you can still use the previous ID. Otherwise, select the account again and request a new quote.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcOrderRequest | Required | none  
type | body | string | Required | BUY for on-ramp, SELL for off-ramp  
side | body | string | Required | The side returned by the quote endpoint (used for order validation). For backward compatibility, `FIAT`/`CRYPTO` or `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
crypto_currency | body | string | Required | Cryptocurrency (supported currencies can be queried from the OTC web fiat quote page)  
fiat_currency | body | string | Required | Fiat currency (supported currencies can be queried from the OTC web fiat quote page)  
crypto_amount | body | string | Required | Amount of cryptocurrency  
fiat_amount | body | string | Required | Fiat amount  
promotion_code | body | string | Optional | Promotion code  
quote_token | body | string | Required | Parameter returned by the quote API  
bank_id | body | string | Required | Bank card ID used to place the order. Select one from the list returned by `GET /otc/bank/list`; the default card has `is_default=1`.  
receive_type | body | string | Optional | Optional remittance designation. If provided, choose a value for your account type:  
Corporate accounts: `YOU` (remit in your company's name), `GATE` (remit in Gate's name), `RECIPIENT` (remit in the recipient's name), or `VA` (remit via a virtual account).  
Individual accounts: `GATE` (remit in Gate's name), `PERSON` (remit in your own name), or `VA` (remit via a virtual account).  
merchant_order_id | body | string | Optional | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
  
####  Detailed descriptions

** receive_type**: Optional remittance designation. If provided, choose a value for your account type:  
Corporate accounts: `YOU` (remit in your company's name), `GATE` (remit in Gate's name), `RECIPIENT` (remit in the recipient's name), or `VA` (remit via a virtual account).  
Individual accounts: `GATE` (remit in Gate's name), `PERSON` (remit in your own name), or `VA` (remit via a virtual account).

####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
receive_type | YOU  
receive_type | GATE  
receive_type | RECIPIENT  
receive_type | PERSON  
receive_type | VA  
  
####  Request Body Schema

Fiat Order Request Body

Request Body SchemaType | Constraints  
---|---  
OtcOrderRequest | required: ["type","side","crypto_currency","fiat_currency","crypto_amount","fiat_amount","quote_token","bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
type | string | Required |  | BUY for on-ramp, SELL for off-ramp  
side | string | Required |  | The side returned by the quote endpoint (used for order validation). For backward compatibility, `FIAT`/`CRYPTO` or `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
crypto_currency | string | Required |  | Cryptocurrency (supported currencies can be queried from the OTC web fiat quote page)  
fiat_currency | string | Required |  | Fiat currency (supported currencies can be queried from the OTC web fiat quote page)  
crypto_amount | string | Required |  | Amount of cryptocurrency  
fiat_amount | string | Required |  | Fiat amount  
promotion_code | string | Optional |  | Promotion code  
quote_token | string | Required |  | Parameter returned by the quote API  
bank_id | string | Required |  | Bank card ID used to place the order. Select one from the list returned by `GET /otc/bank/list`; the default card has `is_default=1`.  
receive_type | string | Optional | enum: ["YOU","GATE","RECIPIENT","PERSON","VA"] | Optional remittance designation. If provided, choose a value for your account type:  
Corporate accounts: `YOU` (remit in your company's name), `GATE` (remit in Gate's name), `RECIPIENT` (remit in the recipient's name), or `VA` (remit via a virtual account).  
Individual accounts: `GATE` (remit in Gate's name), `PERSON` (remit in your own name), or `VA` (remit via a virtual account).  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. | OtcOrderCreateResponse  
  
### Response Schema

Status Code **200**

OtcOrderCreateResponse

Type | Constraints  
---|---  
OtcOrderCreateResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | Business code. 0 indicates success.  
message | string | Required |  | Message  
data | OtcOrderCreateData | Optional | required: ["order_id"] | Fiat order creation result  
timestamp | integer | Required |  | Server Unix timestamp in seconds  
  
**data**

OtcOrderCreateData

Fiat order creation result

Type | Constraints  
---|---  
OtcOrderCreateData | required: ["order_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | integer(int64) | Required |  | Platform order ID  
merchant_order_id | string | Optional |  | Merchant order ID supplied at creation. Omitted if none was supplied.  
status | string | Optional |  | Order status at creation  
client_order_id | string | Optional |  | Business reference ID, independent of the merchant order ID  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/order/create'
    query_param = ''
    body='{"type":"BUY","side":"FIAT","crypto_currency":"USDT","fiat_currency":"USD","crypto_amount":"299700","fiat_amount":"300000","bank_id":"2","quote_token":"YOUR_QUOTE_TOKEN","merchant_order_id":"FIAT-265"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/order/create"
    query_param=""
    body_param='{"type":"BUY","side":"FIAT","crypto_currency":"USDT","fiat_currency":"USD","crypto_amount":"299700","fiat_amount":"300000","bank_id":"2","quote_token":"YOUR_QUOTE_TOKEN","merchant_order_id":"FIAT-265"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "type": "BUY",
      "side": "FIAT",
      "crypto_currency": "USDT",
      "fiat_currency": "USD",
      "crypto_amount": "299700",
      "fiat_amount": "300000",
      "bank_id": "2",
      "quote_token": "YOUR_QUOTE_TOKEN",
      "merchant_order_id": "FIAT-265"
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "order_id": 265,
        "merchant_order_id": "FIAT-265",
        "status": "PROCESSING"
      },
      "timestamp": 1752051076
    }
    

##  Create stablecoin order🔒 Authenticated

POST`/otc/stable_coin/order/create`

POST `/otc/stable_coin/order/create`

_Create stablecoin order_

Create a stablecoin order. All request body fields except `promotion_code` and `merchant_order_id` are required. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcStableCoinOrderRequest | Required | none  
pay_coin | body | string | Required | Currency paid by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
get_coin | body | string | Required | Currency to be received by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
pay_amount | body | string | Required | User payment currency amount  
get_amount | body | string | Required | Amount of currency received by the user  
side | body | string | Required | The side returned by the quote endpoint (used for order validation). For backward compatibility, `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
promotion_code | body | string | Optional | Promotion code (optional)  
quote_token | body | string | Required | Parameter returned by the quote API  
merchant_order_id | body | string | Optional | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
  
####  Request Body Schema

Stablecoin Order Request Body

Request Body SchemaType | Constraints  
---|---  
OtcStableCoinOrderRequest | required: ["pay_coin","get_coin","pay_amount","get_amount","side","quote_token"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
pay_coin | string | Required |  | Currency paid by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
get_coin | string | Required |  | Currency to be received by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
pay_amount | string | Required |  | User payment currency amount  
get_amount | string | Required |  | Amount of currency received by the user  
side | string | Required |  | The side returned by the quote endpoint (used for order validation). For backward compatibility, `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
promotion_code | string | Optional |  | Promotion code (optional)  
quote_token | string | Required |  | Parameter returned by the quote API  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Stablecoin order created successfully | OtcStableCoinOrderCreateResponse  
  
### Response Schema

Status Code **200**

OtcStableCoinOrderCreateResponse

Type | Constraints  
---|---  
OtcStableCoinOrderCreateResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | Business code; 0 indicates success  
message | string | Required |  | Message  
timestamp | integer | Required |  | Server Unix timestamp in seconds  
data | OtcStableCoinOrderCreateData | Optional | required: ["order_id"] | Stablecoin order creation result  
  
**data**

OtcStableCoinOrderCreateData

Stablecoin order creation result

Type | Constraints  
---|---  
OtcStableCoinOrderCreateData | required: ["order_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | integer(int64) | Required |  | Platform order ID  
merchant_order_id | string | Optional |  | Merchant order ID supplied at creation. Omitted if none was supplied.  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/stable_coin/order/create'
    query_param = ''
    body='{"pay_coin":"USDT","get_coin":"USDC","pay_amount":"1000","get_amount":"999","side":"PAY","quote_token":"YOUR_QUOTE_TOKEN","merchant_order_id":"SC-82"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/stable_coin/order/create"
    query_param=""
    body_param='{"pay_coin":"USDT","get_coin":"USDC","pay_amount":"1000","get_amount":"999","side":"PAY","quote_token":"YOUR_QUOTE_TOKEN","merchant_order_id":"SC-82"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "pay_coin": "USDT",
      "get_coin": "USDC",
      "pay_amount": "1000",
      "get_amount": "999",
      "side": "PAY",
      "quote_token": "YOUR_QUOTE_TOKEN",
      "merchant_order_id": "SC-82"
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "order_id": 82,
        "merchant_order_id": "SC-82"
      },
      "timestamp": 1752051076
    }
    

##  Get user bank card list🔒 Authenticated

GET`/otc/bank/list`

GET `/otc/bank/list`

_Get user bank card list_

List the bank cards you can select when placing an order. The list includes review status, available actions and limits. Query the bank account details to view attachments. Filter by full IBAN or bank name. If you specify both, a card must match both filters. Blank values are ignored. If no cards match, `data.lists` is an empty array. Use `is_same_name_account` to filter by whether the account holder name matches. **Default card** : The `is_default` field identifies the default card (1). No separate call to the deprecated default card endpoint is needed.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
iban | query | string | Optional | Full IBAN, up to 128 bytes. Matching ignores whitespace and case.  
bank_name | query | string | Optional | Bank name substring, up to 255 characters. Matching ignores case and leading or trailing whitespace.  
is_same_name_account | query | integer | Optional | 0=non-same-name only; 1=same-name only; omitted=all.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
is_same_name_account | 0  
is_same_name_account | 1  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | OtcBankListResponse  
  
### Response Schema

Status Code **200**

OtcBankListResponse

Type | Constraints  
---|---  
OtcBankListResponse | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["lists"] |   
timestamp | integer | Required |  |   
  
**data**

OtcBankListResult

Type | Constraints  
---|---  
object | required: ["lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
lists | array | Required |  | Bank card list  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
total_count | integer | Optional | minimum: 0 | Number of matching current banks.  
  
**data / lists**

Bank card list

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcBankListItem

Type | Constraints  
---|---  
object | required: ["id","bank_account_name","bank_name"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | string | Required |  | Bank card ID (used when placing an order; the synonymous `bank_id` field has been consolidated into `id`)  
bank_account_name | string | Required |  | Bank account name  
bank_name | string | Required |  | Bank name  
bank_country | string | Optional |  | Bank country  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
swift | string | Optional |  | SWIFT code  
remittance_line_number | string | Optional |  | Remittance routing number  
agent_bank_name | string | Optional |  | Correspondent bank name  
agent_bank_swift | string | Optional |  | Correspondent bank SWIFT code  
submit_time | string | Optional |  | Submission time  
update_time | string | Optional |  | Update time  
status | string | Optional |  | String status: 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional |  | Whether it is the default bank card. 1 - Yes, 0 - No  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_country_name | string | Optional |  | Bank country or region name.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
  
**data / lists / items / allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**data / lists / items / allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/list'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/bank/list"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "lists": [
          {
            "id": "1001",
            "bank_id": "1001",
            "current_bank_id": "1001",
            "bank_account_name": "Example Person",
            "bank_name": "Example Bank",
            "bank_country": "71",
            "iban": "EXAM********0001",
            "iban_masked": "EXAM********0001",
            "status": "1",
            "is_default": 1,
            "is_same_name_account": 1,
            "is_corporate": 0,
            "compliance_status": "pass",
            "channel_status": "pass",
            "supplement_source": "legacy_rollout",
            "supplement_status": "to_submit",
            "deadline_at": "2027-01-31T00:00:00Z",
            "supplement_overdue": false,
            "cooling_off_remaining_seconds": 0,
            "can_order": true,
            "can_delete": true,
            "allowed_actions": [
              "delete",
              "supplement"
            ]
          }
        ],
        "quota": {
          "owner_uid": "88000001",
          "total_limit": 10,
          "total_occupied_count": 1,
          "active_limit": 5,
          "active_count": 1,
          "total_remaining": 9,
          "active_remaining": 4
        },
        "total_count": 1
      },
      "timestamp": 1797206400
    }
    

##  Create bank card🔒 Authenticated

POST`/otc/bank/create`

POST `/otc/bank/create`

_Create bank card_

Same-name accounts require proof of account opening and statements for the last three months. API linking requires no proof of address or liveness check. Omit agreement fields when the placeholder requires no confirmation.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankCreateRequest | Required | none  
bank_account_name | body | string | Required | Bank account holder name in plain UTF-8.  
bank_name | body | string | Required | Bank name  
bank_country | body | string | Required | Bank country or region identifier.  
bank_address | body | string | Required | Bank address  
iban | body | string | Required | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | body | string | Required | Bank SWIFT/BIC.  
remittance_line_number | body | string|null | Optional | Routing number; may be empty.  
agent_bank_name | body | string|null | Optional | Intermediary bank name; may be empty.  
agent_bank_swift | body | string|null | Optional | Intermediary bank SWIFT; may be empty.  
request_id | body | string | Optional | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | body | integer | Optional | 2=categorized material schema.  
bank_materials | body | OtcBankMaterials | Optional | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
» proof_account_opening | body | array | Optional | Proof of account opening or a bank card photo containing the holder name and account number.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» bank_statement | body | array | Optional | Bank statements for the past three months, separate from proof of account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» address_proof | body | array | Optional | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» certificate | body | array | Optional | Business activity or company registration certificate, not proof of bank account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_incorporation_certificate | body | array | Optional | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holders | body | array | Optional | Evidence identifying company directors and shareholders.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_annual_return | body | array | Optional | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» passport | body | array | Optional | Identity documents for directors and shareholders; passports are recommended.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holding_structure | body | array | Optional | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» additional | body | array | Optional | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
binding_reason | body | string | Optional | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | body | string | Optional | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | body | string | Optional | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | body | boolean | Optional | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  Request Body Schema

**application/json**

OtcBankCreateRequest

Provide the documents listed in requirements. KYC, country restrictions and limits still apply. Omit liveness_verification_id.

Request Body SchemaType | Constraints  
---|---  
OtcBankCreateRequest | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_account_name | string | Required |  | Bank account holder name in plain UTF-8.  
bank_name | string | Required |  | Bank name  
bank_country | string | Required |  | Bank country or region identifier.  
bank_address | string | Required |  | Bank address  
iban | string | Required | minLength: 8  
pattern: "^[^*•]{8,}$" | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | string | Required |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**multipart/form-data**

Form request for adding a bank account. In the compliance flow, send bank_materials as a serialized JSON object in a single form field. When submitting proof of account opening in the legacy flow, upload documentation_file directly or submit both documentation_file_key and file_type from the pre-upload flow. API bank creation is exempt from address-proof and liveness checks.

Request Body SchemaType | Constraints  
---|---  
OtcBankCreateMultipartRequest | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_account_name | string | Required |  | Bank account holder name in plain UTF-8.  
bank_name | string | Required |  |   
bank_country | string | Required |  |   
bank_address | string | Required |  |   
iban | string | Required |  |   
swift | string | Required |  |   
remittance_line_number | string | Optional |  |   
agent_bank_name | string | Optional |  |   
agent_bank_swift | string | Optional |  |   
documentation_file | string | Optional |  | Multipart direct upload; mutually exclusive with documentation_file_key  
documentation_file_key | string | Optional |  | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted)  
file_type | string | Optional |  | Required when using documentation_file_key; plaintext MIME or its base64  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | string | Optional |  | JSON object text containing categorized key/file_type references. An empty object does not clear all categories.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Limit errors return 71101801 or 71101802. Unsupported bank regions return 71101806. | OtcBankCreateResponse  
  
### Response Schema

Status Code **200**

On success, bank_id is an integer. New same-name accounts start with compliance pending, channel approved and status 2. For validation error 71100100, see data.errors.

Type | Constraints  
---|---  
OtcBankCreateResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required |  | When code=0, contains integer bank_id and integer status. On business failure, returns error_key, errors or other failure context; do not decode it as a successful creation result.  
timestamp | integer | Optional |  |   
  
**data**

OtcBankCreateResult

When code=0, contains integer bank_id and integer status. On business failure, returns error_key, errors or other failure context; do not decode it as a successful creation result.

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | integer(int64) | Optional |  | New bank ID as a JSON integer, consistent across legacy and compliance flows.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
error_key | string | Optional |  | Business error identifier.  
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/create'
    query_param = ''
    body='{"request_id":"example-create-bank-001","bank_account_name":"Example Person","bank_name":"Example Bank","bank_country":"71","bank_address":"1 Example Road","iban":"EXAMPLEACCOUNT000001","swift":"EXAMPLEXXX","material_schema_version":2,"bank_materials":{"proof_account_opening":[{"key":"otc_temp/88000001/bank/example-proof_account_opening.pdf","file_type":"application/pdf"}],"bank_statement":[{"key":"otc_temp/88000001/bank/example-bank_statement.pdf","file_type":"application/pdf"}]}}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/create"
    query_param=""
    body_param='{"request_id":"example-create-bank-001","bank_account_name":"Example Person","bank_name":"Example Bank","bank_country":"71","bank_address":"1 Example Road","iban":"EXAMPLEACCOUNT000001","swift":"EXAMPLEXXX","material_schema_version":2,"bank_materials":{"proof_account_opening":[{"key":"otc_temp/88000001/bank/example-proof_account_opening.pdf","file_type":"application/pdf"}],"bank_statement":[{"key":"otc_temp/88000001/bank/example-bank_statement.pdf","file_type":"application/pdf"}]}}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "request_id": "example-create-bank-001",
      "bank_account_name": "Example Person",
      "bank_name": "Example Bank",
      "bank_country": "71",
      "bank_address": "1 Example Road",
      "iban": "EXAMPLEACCOUNT000001",
      "swift": "EXAMPLEXXX",
      "material_schema_version": 2,
      "bank_materials": {
        "proof_account_opening": [
          {
            "key": "otc_temp/88000001/bank/example-proof_account_opening.pdf",
            "file_type": "application/pdf"
          }
        ],
        "bank_statement": [
          {
            "key": "otc_temp/88000001/bank/example-bank_statement.pdf",
            "file_type": "application/pdf"
          }
        ]
      }
    }
    
    
    
    request_id: example-create-bank-001
    bank_account_name: Example Person
    bank_name: Example Bank
    bank_country: '71'
    bank_address: 1 Example Road
    iban: EXAMPLEACCOUNT000001
    swift: EXAMPLEXXX
    material_schema_version: 2
    bank_materials:
      proof_account_opening:
        - key: otc_temp/88000001/bank/example-proof_account_opening.pdf
          file_type: application/pdf
      bank_statement:
        - key: otc_temp/88000001/bank/example-bank_statement.pdf
          file_type: application/pdf
    
    

> Example responses

> On success, code is 0. Limit errors return 71101801 or 71101802. Unsupported bank regions return 71101806.
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "bank_id": 1001,
        "status": 2,
        "submission_version": 1
      }
    }
    
    
    
    {
      "code": 71101806,
      "message": "Bank country is not supported",
      "data": {
        "error_key": "BANK_COUNTRY_NOT_SUPPORTED"
      }
    }
    
    
    
    {
      "code": 71100100,
      "message": "Required bank explanation is missing",
      "data": {
        "errors": {
          "binding_reason": "Required bank explanation is missing"
        }
      }
    }
    
    
    
    {
      "code": 71100100,
      "message": "Required bank explanation is missing",
      "data": {
        "errors": {
          "withdrawal_relationship": "Required bank explanation is missing"
        }
      }
    }
    
    
    
    {
      "code": 71100100,
      "message": "Personal users cannot link a bank account in another name. Please use a bank account in your own name.",
      "data": {
        "errors": {
          "bank_account_name": "Personal users cannot link a bank account in another name. Please use a bank account in your own name."
        }
      }
    }
    
    
    
    {
      "code": 10010502,
      "message": "The declaration is not ready. Please try again later.",
      "data": {}
    }
    

##  Delete bank card🔒 Authenticated

POST`/otc/bank/delete`

POST `/otc/bank/delete`

_Delete bank card_

Delete a bank account when permitted, including the default account.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankIdRequest | Required | none  
bank_id | body | string | Required | Bank card ID  
  
####  Request Body Schema

Request Body SchemaType | Constraints  
---|---  
OtcBankIdRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required |  | Bank card ID  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Deleting a replaced account returns 71101805. | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/delete'
    query_param = ''
    body='{"bank_id":"string"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/delete"
    query_param=""
    body_param='{"bank_id":"string"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "bank_id": "string"
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    

##  Set default bank card🔒 Authenticated

POST`/otc/bank/set_default`

POST `/otc/bank/set_default`

_Set default bank card_

Set a bank account as the default if allowed_actions includes set_default.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankIdRequest | Required | none  
bank_id | body | string | Required | Bank card ID  
  
####  Request Body Schema

Request Body SchemaType | Constraints  
---|---  
OtcBankIdRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required |  | Bank card ID  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Set successfully | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/set_default'
    query_param = ''
    body='{"bank_id":"string"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/set_default"
    query_param=""
    body_param='{"bank_id":"string"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "bank_id": "string"
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    

##  Query the checklist of materials to supplement for a bank card🔒 Authenticated

GET`/otc/bank/bank_supplement_checklist`

GET `/otc/bank/bank_supplement_checklist`

_Query the checklist of materials to supplement for a bank card_

Get the required documents by original bank_id. Use user_type to select the personal or enterprise endpoint.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
bank_id | query | string | Required | ID of the original bank account, from the id field in the bank account list.  
supplement_type | query | string | Optional | none  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Expired compliance supplements return 71101804. | OtcBankSupplementChecklistResponse  
  
### Response Schema

Status Code **200**

OtcBankSupplementChecklistResponse

Type | Constraints  
---|---  
OtcBankSupplementChecklistResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["user_type","items"] |   
timestamp | integer | Optional |  |   
  
**data**

Type | Constraints  
---|---  
object | required: ["user_type","items"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_type | string | Required | enum: ["personal","enterprise"] | personal=individual; enterprise=enterprise.  
items | array | Required |  |   
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=non-same-name; 1=same-name; null=no holder-name context.  
material_rule_version | string|null | Optional | nullable: true | Current material-rule version. A fallback version does not establish submission readiness.  
skip_material_page | boolean | Optional |  | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false.  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | Pending dependencies. items=[] does not mean that no materials are required.  
kyc_pending_items | array | Optional |  | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
**data / items**

Type | Constraints  
---|---  
array |   
  
**data / items / items**

Supplementary document item

Type | Constraints  
---|---  
OtcBankSupplementChecklistItem |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
description | string | Optional |  | Supplementary document submission description  
code | string | Optional | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional","id_document_front","id_document_back","funds_statement"] | Checklist category: proof_account_opening = proof of bank account opening; bank_statement = bank statements for the last three months; address_proof = proof of address; certificate = business or registration evidence; hk_incorporation_certificate = Hong Kong Certificate of Incorporation; share_holders = director and shareholder evidence; hk_annual_return = Hong Kong NAR1 or NNC1; passport = director and shareholder identity evidence; share_holding_structure = ownership chart; additional = additional evidence; id_document_front = legacy identity document front; id_document_back = legacy identity document back; funds_statement = legacy funds evidence. Do not automatically map the last three legacy categories to compliance categories.  
required | boolean | Optional |  | true=required; false=optional; an omitted field means applicability is unresolved and must not be treated as false.  
scope | string | Optional | enum: ["bank","company","account"] | bank=current bank; company=company; account=account identity.  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | Minimum number of files; null when applicability is unresolved.  
max_files | integer | Optional | enum: [5] | At most 5 files per category.  
min_file_bytes | integer | Optional | enum: [1] | At least 1 byte per file.  
max_file_bytes | integer | Optional | enum: [10485760] | At most 10485760 bytes (10MB) per file.  
allowed_file_types | array | Optional |  | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=reusable; unavailable=not reusable; pending=reuse evidence is pending.  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | Reason for reuse availability or unavailability.  
zh | string | Optional |  | Chinese label for a legacy checklist item  
en | string | Optional |  | English label for a legacy checklist item  
  
**data / items / items / allowed_file_types**

File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.

Type | Constraints  
---|---  
array |   
  
**data / items / items / allowed_file_types / items**

File MIME type, such as application/pdf.

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**data / items / items / reusable_files**

Type | Constraints  
---|---  
array |   
  
**data / items / items / reusable_files / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / material_reuse**

OtcBankMaterialReuse

Type | Constraints  
---|---  
OtcBankMaterialReuse |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
available | boolean | Optional |  | Approved documents meeting current requirements can be reused for the same user, entity and company account name. Channel review still applies.  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Source bank ID; null when no source is available.  
  
**data / agreement**

OtcBankAgreement

Type | Constraints  
---|---  
OtcBankAgreement |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
version | string|null | Optional | nullable: true | Null if no agreement applies. If corporate-declaration-placeholder-v1 has no text, omit agreement fields when linking an account or submitting supplements.  
title | string | Optional |  | Agreement title in the current language; empty when configuration or translation is incomplete.  
content | array | Optional |  | Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.  
requires_confirmation | boolean|null | Optional | nullable: true | A value of true means the user must explicitly accept the current agreement. A value of false means the agreement cannot be accepted now. Check pending_dependencies to distinguish a placeholder agreement whose fields may be omitted from a formal agreement that is pending. A value of null means no agreement applies.  
pending_dependencies | array | Optional |  | An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.  
  
**data / agreement / content**

Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.

Type | Constraints  
---|---  
array |   
  
**data / agreement / content / items**

Type | Constraints  
---|---  
string |   
  
**data / agreement / pending_dependencies**

An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.

Type | Constraints  
---|---  
array |   
  
**data / agreement / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**data / readiness**

OtcBankReadiness

Type | Constraints  
---|---  
OtcBankReadiness |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
kyc | boolean | Optional |  | Readiness marker for new KYC dependencies. false does not require API users to perform address-proof or liveness verification.  
material_rules | boolean | Optional |  | Whether the material-rule context is ready; final submission revalidates configuration.  
  
**data / pending_dependencies**

Pending dependencies. items=[] does not mean that no materials are required.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**data / kyc_pending_items**

Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.

Type | Constraints  
---|---  
array |   
  
**data / kyc_pending_items / items**

Type | Constraints  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

Type | Constraints  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_country_name | string | Optional |  | Bank country or region name.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional | enum: [0,1] | 0=not default; 1=default.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
  
**data / bank / allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**data / bank / allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank / bank_materials**

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional |  | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional |  | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional |  | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional |  | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional |  | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional |  | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional |  | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional |  | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional |  | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional |  | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**data / bank / bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / address_proof / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / share_holders / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / passport / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / additional / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/bank_supplement_checklist'
    query_param = 'bank_id=string'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/bank/bank_supplement_checklist"
    query_param="bank_id=string"
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url?$query_param"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "user_type": "personal",
        "items": [
          {}
        ],
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "is_same_name_account": 0,
        "material_rule_version": "string",
        "skip_material_page": true,
        "material_reuse": {
          "available": true,
          "source_bank_id": "1001"
        },
        "agreement": {
          "version": "string",
          "title": "string",
          "content": [],
          "requires_confirmation": true,
          "pending_dependencies": []
        },
        "readiness": {
          "kyc": true,
          "material_rules": true
        },
        "pending_dependencies": [
          "string"
        ],
        "kyc_pending_items": [
          "string"
        ],
        "bank": {
          "bank_id": "1001",
          "current_bank_id": "1001",
          "bank_account_name": "string",
          "bank_name": "string",
          "bank_country": "string",
          "bank_country_name": "string",
          "bank_address": "string",
          "iban": "string",
          "iban_masked": "string",
          "swift": "string",
          "remittance_line_number": "string",
          "agent_bank_name": "string",
          "agent_bank_swift": "string",
          "status": 1,
          "is_default": 0,
          "is_same_name_account": 0,
          "is_corporate": 0,
          "compliance_status": "pending",
          "channel_status": "pending",
          "channel_pending_reason": "to_authenticate",
          "supplement_status": "none",
          "review_version": 0,
          "submission_version": 0,
          "allowed_actions": [],
          "binding_reason": "string",
          "withdrawal_relationship": "string",
          "bank_materials": {},
          "quota": {},
          "original_bank_id": "1001",
          "active_supplement_bank_id": "1001",
          "replaced_by_bank_id": "1001",
          "compliance_memo": "string",
          "channel_memo": "string",
          "reject_reason": "string",
          "supplement_reject_reason": "string",
          "approved_at": "2026-12-24T08:55:03Z",
          "first_approved_at": "2026-12-24T08:55:03Z",
          "cooling_off_expire_at": "2026-12-24T08:55:03Z",
          "deadline_at": "2026-12-24T08:55:03Z",
          "cooling_off_remaining_seconds": 0,
          "can_order": true,
          "can_delete": true,
          "activation_pending": true,
          "supplement_overdue": true,
          "activation_block_reason": "string",
          "trade_block_reason": "string",
          "supplement_source": "none",
          "lifecycle_reject_reason": "supplement_expired"
        },
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "current_bank_id": "1001",
        "supplement_type": "material_supplement"
      },
      "timestamp": 0
    }
    

##  Submit Bank Card Supplement Materials (Personal)🔒 Authenticated

POST`/otc/bank/personal/bank_supplement`

POST `/otc/bank/personal/bank_supplement`

_Submit Bank Card Supplement Materials (Personal)_

Submit documents for a personal bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankLegacyComplianceSupplementRequest | Required | none  
request_id | body | string | Optional | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | body | integer | Optional | 2=categorized material schema.  
bank_materials | body | OtcBankMaterials | Optional | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
» proof_account_opening | body | array | Optional | Proof of account opening or a bank card photo containing the holder name and account number.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» bank_statement | body | array | Optional | Bank statements for the past three months, separate from proof of account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» address_proof | body | array | Optional | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» certificate | body | array | Optional | Business activity or company registration certificate, not proof of bank account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_incorporation_certificate | body | array | Optional | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holders | body | array | Optional | Evidence identifying company directors and shareholders.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_annual_return | body | array | Optional | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» passport | body | array | Optional | Identity documents for directors and shareholders; passports are recommended.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holding_structure | body | array | Optional | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» additional | body | array | Optional | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
binding_reason | body | string | Optional | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | body | string | Optional | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | body | string | Optional | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | body | boolean | Optional | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_id | body | integer(int64) | Required | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation.  
supplement_type | body | string | Optional | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
####  Request Body Schema

**application/json**

OtcBankLegacyComplianceSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

Request Body SchemaType | Constraints  
---|---  
OtcBankLegacyComplianceSupplementRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_id | integer(int64) | Required | minimum: 1 | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**multipart/form-data**

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.

Request Body SchemaType | Constraints  
---|---  
OtcBankPersonalSupplementMultipartRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required |  |   
id_document_front | string | Optional |  | ID document front-side file content (multipart file field, binary/Base64)  
id_document_back | string | Optional |  | ID document back-side file content (multipart file field, binary/Base64)  
address_proof | string | Optional |  | Proof-of-address file content (multipart file field, binary/Base64)  
relationship_proof | string | Optional |  | Optional. JSON string of relationship_proof.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_materials | string | Optional |  | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Expired compliance supplements return 71101804. | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/personal/bank_supplement'
    query_param = ''
    body='{"bank_id":1001,"supplement_type":"compliance_supplement","request_id":"example-compliance-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]}}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/personal/bank_supplement"
    query_param=""
    body_param='{"bank_id":1001,"supplement_type":"compliance_supplement","request_id":"example-compliance-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]}}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "bank_id": 1001,
      "supplement_type": "compliance_supplement",
      "request_id": "example-compliance-001",
      "material_schema_version": 2,
      "bank_materials": {
        "bank_statement": [
          {
            "key": "otc_temp/88000001/bank/example-statement.pdf",
            "file_type": "application/pdf"
          }
        ]
      }
    }
    
    
    
    bank_id: 1001
    supplement_type: compliance_supplement
    request_id: example-compliance-001
    material_schema_version: 2
    bank_materials:
      bank_statement:
        - key: otc_temp/88000001/bank/example-statement.pdf
          file_type: application/pdf
    
    

> Example responses

> On success, code is 0. Expired compliance supplements return 71101804.
    
    
    {
      "code": 0,
      "message": "success",
      "data": {},
      "timestamp": 1700000000
    }
    
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "bank_id": "1002",
        "original_bank_id": "1001",
        "current_bank_id": "1001",
        "status": 2,
        "supplement_status": "reviewing",
        "supplement_type": "compliance_supplement",
        "submission_version": 1
      },
      "timestamp": 1700000000
    }
    

##  Submit Bank Card Supplement Materials (Enterprise)🔒 Authenticated

POST`/otc/bank/enterprise/bank_supplement`

POST `/otc/bank/enterprise/bank_supplement`

_Submit Bank Card Supplement Materials (Enterprise)_

Submit documents for an enterprise bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankLegacyComplianceSupplementRequest | Required | none  
request_id | body | string | Optional | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | body | integer | Optional | 2=categorized material schema.  
bank_materials | body | OtcBankMaterials | Optional | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
» proof_account_opening | body | array | Optional | Proof of account opening or a bank card photo containing the holder name and account number.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» bank_statement | body | array | Optional | Bank statements for the past three months, separate from proof of account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» address_proof | body | array | Optional | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» certificate | body | array | Optional | Business activity or company registration certificate, not proof of bank account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_incorporation_certificate | body | array | Optional | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holders | body | array | Optional | Evidence identifying company directors and shareholders.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_annual_return | body | array | Optional | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» passport | body | array | Optional | Identity documents for directors and shareholders; passports are recommended.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holding_structure | body | array | Optional | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» additional | body | array | Optional | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
binding_reason | body | string | Optional | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | body | string | Optional | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | body | string | Optional | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | body | boolean | Optional | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_id | body | integer(int64) | Required | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation.  
supplement_type | body | string | Optional | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
####  Request Body Schema

**application/json**

OtcBankLegacyComplianceSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

Request Body SchemaType | Constraints  
---|---  
OtcBankLegacyComplianceSupplementRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_id | integer(int64) | Required | minimum: 1 | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**multipart/form-data**

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.

Request Body SchemaType | Constraints  
---|---  
OtcBankEnterpriseSupplementMultipartRequest | required: ["bank_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
uid | string | Optional |  |   
bank_id | string | Required |  |   
certificate | string | Optional |  | Business license / registration certificate file content (multipart file field, binary/Base64)  
share_holders | string | Optional |  | Register of shareholders file content (multipart file field, binary/Base64)  
passport | string | Optional |  | Legal representative / shareholder passport file content (multipart file field, binary/Base64)  
share_holding_structure | string | Optional |  | Ownership structure chart file content (multipart file field, binary/Base64)  
funds_statement | string | Optional |  | Proof-of-funds file content (multipart file field, binary/Base64, optional)  
additional | string | Optional |  | Other supplementary material file content (multipart file field, binary/Base64, optional)  
relationship_proof | string | Optional |  | Optional. JSON string of relationship_proof.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_materials | string | Optional |  | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Expired compliance supplements return 71101804. | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/enterprise/bank_supplement'
    query_param = ''
    body='{"bank_id":1001,"supplement_type":"compliance_supplement","request_id":"example-compliance-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]},"binding_reason":"Example group settlement","withdrawal_relationship":"Example subsidiary collection"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/enterprise/bank_supplement"
    query_param=""
    body_param='{"bank_id":1001,"supplement_type":"compliance_supplement","request_id":"example-compliance-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]},"binding_reason":"Example group settlement","withdrawal_relationship":"Example subsidiary collection"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "bank_id": 1001,
      "supplement_type": "compliance_supplement",
      "request_id": "example-compliance-001",
      "material_schema_version": 2,
      "bank_materials": {
        "bank_statement": [
          {
            "key": "otc_temp/88000001/bank/example-statement.pdf",
            "file_type": "application/pdf"
          }
        ]
      },
      "binding_reason": "Example group settlement",
      "withdrawal_relationship": "Example subsidiary collection"
    }
    
    
    
    bank_id: 1001
    supplement_type: compliance_supplement
    request_id: example-compliance-001
    material_schema_version: 2
    bank_materials:
      bank_statement:
        - key: otc_temp/88000001/bank/example-statement.pdf
          file_type: application/pdf
    binding_reason: Example group settlement
    withdrawal_relationship: Example subsidiary collection
    
    

> Example responses

> On success, code is 0. Expired compliance supplements return 71101804.
    
    
    {
      "code": 0,
      "message": "success",
      "data": {},
      "timestamp": 1700000000
    }
    
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "bank_id": "1002",
        "original_bank_id": "1001",
        "current_bank_id": "1001",
        "status": 2,
        "supplement_status": "reviewing",
        "supplement_type": "compliance_supplement",
        "submission_version": 1
      },
      "timestamp": 1700000000
    }
    

##  Query bank compliance requirements and quota🔒 Authenticated

GET`/otc/bank/requirements`

GET `/otc/bank/requirements`

_Query bank compliance requirements and quota_

When adding a bank account, first call this endpoint without parameters to check your quota. An empty data.items array at this step does not mean that no documents are required. Then pass the account holder name in plain UTF-8 text as bank_account_name to retrieve the required documents and agreement. To supplement an existing account, pass its bank_id to retrieve the documents already on file.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
bank_id | query | string | Optional | Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account.  
bank_account_name | query | string | Optional | Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. New account limits return 71101801 or 71101802. Existing account queries remain available. | OtcBankRequirementsResponse  
  
### Response Schema

Status Code **200**

OtcBankRequirementsResponse

Type | Constraints  
---|---  
OtcBankRequirementsResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankRequirementsData | Required |  | bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.  
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankRequirementsData

bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.

Type | Constraints  
---|---  
OtcBankRequirementsData |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_type | string | Optional | enum: ["personal","enterprise"] | personal=individual; enterprise=enterprise.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
items | array | Optional |  |   
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=non-same-name; 1=same-name; null=no holder-name context.  
material_rule_version | string|null | Optional | nullable: true | Current material-rule version. A fallback version does not establish submission readiness.  
skip_material_page | boolean | Optional |  | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false.  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED = account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED = personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING = non-placeholder agreement unavailable.  
kyc_pending_items | array | Optional |  | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / items**

Type | Constraints  
---|---  
array |   
  
**data / items / items**

OtcBankMaterialRequirement

Type | Constraints  
---|---  
OtcBankMaterialRequirement | required: ["code"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | string | Required | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional"] | Material category: proof_account_opening=Proof of account opening or a bank card photo containing the holder name and account number.; bank_statement=Bank statements for the past three months, separate from proof of account opening.; address_proof=Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.; certificate=Business activity or company registration certificate, not proof of bank account opening.; hk_incorporation_certificate=Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.; share_holders=Evidence identifying company directors and shareholders.; hk_annual_return=Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.; passport=Identity documents for directors and shareholders; passports are recommended.; share_holding_structure=Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.; additional=Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
required | boolean | Optional |  | true=required; false=optional; an omitted field means applicability is unresolved and must not be treated as false.  
scope | string | Optional | enum: ["bank","company","account"] | bank=current bank; company=company; account=account identity.  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | Minimum number of files; null when applicability is unresolved.  
max_files | integer | Optional | enum: [5] | At most 5 files per category.  
min_file_bytes | integer | Optional | enum: [1] | At least 1 byte per file.  
max_file_bytes | integer | Optional | enum: [10485760] | At most 10485760 bytes (10MB) per file.  
allowed_file_types | array | Optional |  | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=reusable; unavailable=not reusable; pending=reuse evidence is pending.  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | Reason for reuse availability or unavailability.  
  
**data / items / items / allowed_file_types**

File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.

Type | Constraints  
---|---  
array |   
  
**data / items / items / allowed_file_types / items**

File MIME type, such as application/pdf.

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**data / items / items / reusable_files**

Type | Constraints  
---|---  
array |   
  
**data / items / items / reusable_files / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / material_reuse**

OtcBankMaterialReuse

Type | Constraints  
---|---  
OtcBankMaterialReuse |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
available | boolean | Optional |  | Approved documents meeting current requirements can be reused for the same user, entity and company account name. Channel review still applies.  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Source bank ID; null when no source is available.  
  
**data / agreement**

OtcBankAgreement

Type | Constraints  
---|---  
OtcBankAgreement |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
version | string|null | Optional | nullable: true | Null if no agreement applies. If corporate-declaration-placeholder-v1 has no text, omit agreement fields when linking an account or submitting supplements.  
title | string | Optional |  | Agreement title in the current language; empty when configuration or translation is incomplete.  
content | array | Optional |  | Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.  
requires_confirmation | boolean|null | Optional | nullable: true | A value of true means the user must explicitly accept the current agreement. A value of false means the agreement cannot be accepted now. Check pending_dependencies to distinguish a placeholder agreement whose fields may be omitted from a formal agreement that is pending. A value of null means no agreement applies.  
pending_dependencies | array | Optional |  | An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.  
  
**data / agreement / content**

Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.

Type | Constraints  
---|---  
array |   
  
**data / agreement / content / items**

Type | Constraints  
---|---  
string |   
  
**data / agreement / pending_dependencies**

An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.

Type | Constraints  
---|---  
array |   
  
**data / agreement / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**data / readiness**

OtcBankReadiness

Type | Constraints  
---|---  
OtcBankReadiness |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
kyc | boolean | Optional |  | Readiness marker for new KYC dependencies. false does not require API users to perform address-proof or liveness verification.  
material_rules | boolean | Optional |  | Whether the material-rule context is ready; final submission revalidates configuration.  
  
**data / pending_dependencies**

BANK_ACCOUNT_NAME_CONTEXT_REQUIRED = account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED = personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING = non-placeholder agreement unavailable.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**data / kyc_pending_items**

Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.

Type | Constraints  
---|---  
array |   
  
**data / kyc_pending_items / items**

Type | Constraints  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

Type | Constraints  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_country_name | string | Optional |  | Bank country or region name.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional | enum: [0,1] | 0=not default; 1=default.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
  
**data / bank / allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**data / bank / allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank / bank_materials**

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional |  | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional |  | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional |  | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional |  | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional |  | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional |  | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional |  | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional |  | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional |  | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional |  | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**data / bank / bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / address_proof / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / share_holders / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / passport / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Type | Constraints  
---|---  
array |   
  
**data / bank / bank_materials / additional / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/requirements'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/bank/requirements"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> On success, code is 0. New account limits return 71101801 or 71101802. Existing account queries remain available.
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "user_type": "personal",
        "quota": {
          "owner_uid": "88000001",
          "total_limit": 10,
          "total_occupied_count": 1,
          "active_limit": 5,
          "active_count": 1,
          "total_remaining": 9,
          "active_remaining": 4
        },
        "items": [],
        "is_same_name_account": null,
        "material_rule_version": null,
        "skip_material_page": false,
        "material_reuse": {
          "available": false,
          "source_bank_id": null
        },
        "readiness": {
          "kyc": false,
          "material_rules": false
        },
        "pending_dependencies": [
          "BANK_ACCOUNT_NAME_CONTEXT_REQUIRED",
          "K01",
          "K02",
          "K03"
        ],
        "agreement": {
          "version": null,
          "title": "",
          "content": [],
          "requires_confirmation": null
        },
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": null,
          "message_key": null,
          "message_params": {}
        }
      }
    }
    
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "user_type": "enterprise",
        "is_same_name_account": 0,
        "agreement": {
          "version": "corporate-declaration-placeholder-v1",
          "title": "",
          "content": [],
          "requires_confirmation": false,
          "pending_dependencies": []
        },
        "pending_dependencies": [
          "K01",
          "K02",
          "K03"
        ]
      }
    }
    
    
    
    {
      "code": 71101801,
      "message": "当前账户仅支持累计绑定 10 个银行账户，如需提升，请联系OTC客服",
      "data": {
        "error_key": "BANK_LIMIT_TOTAL_REACHED",
        "message_key": "account_bank_limit",
        "message_params": {
          "limit": 10
        },
        "limit": 10,
        "add_bank_permission": {
          "can_add_bank": false,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "account_bank_limit",
          "message_params": {
            "limit": 10
          }
        }
      }
    }
    
    
    
    {
      "code": 71101802,
      "message": "当前账户仅支持同时绑定 5 个银行账户，如需提升，请联系OTC客服",
      "data": {
        "error_key": "BANK_LIMIT_ACTIVE_REACHED",
        "message_key": "account_bank_concurrent",
        "message_params": {
          "limit": 5
        },
        "limit": 5,
        "add_bank_permission": {
          "can_add_bank": false,
          "block_reason": "BANK_LIMIT_ACTIVE_REACHED",
          "message_key": "account_bank_concurrent",
          "message_params": {
            "limit": 5
          }
        }
      }
    }
    
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "quota": {
          "owner_uid": "88000001",
          "total_limit": 10,
          "total_occupied_count": 1,
          "active_limit": 5,
          "active_count": 1,
          "total_remaining": 9,
          "active_remaining": 4
        },
        "items": [],
        "bank": {
          "bank_id": "1001",
          "status": 1,
          "is_default": 0,
          "bank_account_name": "Example Trading Ltd",
          "bank_name": "Example Bank",
          "bank_country": "71",
          "bank_address": "1 Example Road",
          "iban": "EXAM********0001",
          "swift": "EXAMPLEXXX",
          "binding_reason": "Example purchase settlement",
          "withdrawal_relationship": "Example supplier relationship",
          "bank_materials": {
            "proof_account_opening": [],
            "bank_statement": [],
            "address_proof": [],
            "certificate": [
              {
                "key": "otc_service/global/bank/88000001/example-certificate.pdf|s3-payments",
                "file_type": "application/pdf",
                "name": "certificate",
                "file_name": "example-certificate.pdf",
                "url": "https://files.example.invalid/certificate.pdf"
              }
            ],
            "hk_incorporation_certificate": [],
            "share_holders": [
              {
                "key": "otc_service/global/bank/88000001/example-share_holders.pdf|s3-payments",
                "file_type": "application/pdf",
                "name": "share_holders",
                "file_name": "example-share_holders.pdf",
                "url": "https://files.example.invalid/share_holders.pdf"
              }
            ],
            "hk_annual_return": [],
            "passport": [
              {
                "key": "otc_service/global/bank/88000001/example-passport.pdf|s3-payments",
                "file_type": "application/pdf",
                "name": "passport",
                "file_name": "example-passport.pdf",
                "url": "https://files.example.invalid/passport.pdf"
              }
            ],
            "share_holding_structure": [
              {
                "key": "otc_service/global/bank/88000001/example-share_holding_structure.pdf|s3-payments",
                "file_type": "application/pdf",
                "name": "share_holding_structure",
                "file_name": "example-share_holding_structure.pdf",
                "url": "https://files.example.invalid/share_holding_structure.pdf"
              }
            ],
            "additional": [
              {
                "key": "otc_service/global/bank/88000001/example-additional.pdf|s3-payments",
                "file_type": "application/pdf",
                "name": "additional",
                "file_name": "example-additional.pdf",
                "url": "https://files.example.invalid/additional.pdf"
              }
            ]
          }
        }
      }
    }
    

##  Query bank details and categorized materials🔒 Authenticated

GET`/otc/bank/detail`

GET `/otc/bank/detail`

_Query bank details and categorized materials_

Get bank details and documents by category. Account fields are returned directly in data.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
bank_id | query | string | Required | ID of the bank account to retrieve, from the id field in the bank account list.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | OTC business response. Inspect code; HTTP 200 does not imply business success. | OtcBankDetailResponse  
  
### Response Schema

Status Code **200**

OtcBankDetailResponse

Type | Constraints  
---|---  
OtcBankDetailResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankDetailData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankDetailData

Type | Constraints  
---|---  
OtcBankDetailData |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_country_name | string | Optional |  | Bank country or region name.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional | enum: [0,1] | 0=not default; 1=default.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
  
**data / allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**data / allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank_materials**

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional |  | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional |  | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional |  | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional |  | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional |  | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional |  | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional |  | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional |  | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional |  | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional |  | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**data / bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / address_proof / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / share_holders / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / passport / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Type | Constraints  
---|---  
array |   
  
**data / bank_materials / additional / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**data / pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/detail'
    query_param = 'bank_id=1001'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/bank/detail"
    query_param="bank_id=1001"
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url?$query_param"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": "1001",
        "current_bank_id": "1001",
        "bank_account_name": "string",
        "bank_name": "string",
        "bank_country": "string",
        "bank_country_name": "string",
        "bank_address": "string",
        "iban": "string",
        "iban_masked": "string",
        "swift": "string",
        "remittance_line_number": "string",
        "agent_bank_name": "string",
        "agent_bank_swift": "string",
        "status": 1,
        "is_default": 0,
        "is_same_name_account": 0,
        "is_corporate": 0,
        "compliance_status": "pending",
        "channel_status": "pending",
        "channel_pending_reason": "to_authenticate",
        "supplement_status": "none",
        "review_version": 0,
        "submission_version": 0,
        "allowed_actions": [
          "delete"
        ],
        "binding_reason": "string",
        "withdrawal_relationship": "string",
        "bank_materials": {
          "proof_account_opening": [],
          "bank_statement": [],
          "address_proof": [],
          "certificate": [],
          "hk_incorporation_certificate": [],
          "share_holders": [],
          "hk_annual_return": [],
          "passport": [],
          "share_holding_structure": [],
          "additional": []
        },
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "original_bank_id": "1001",
        "active_supplement_bank_id": "1001",
        "replaced_by_bank_id": "1001",
        "compliance_memo": "string",
        "channel_memo": "string",
        "reject_reason": "string",
        "supplement_reject_reason": "string",
        "approved_at": "2026-12-24T08:55:03Z",
        "first_approved_at": "2026-12-24T08:55:03Z",
        "cooling_off_expire_at": "2026-12-24T08:55:03Z",
        "deadline_at": "2026-12-24T08:55:03Z",
        "cooling_off_remaining_seconds": 0,
        "can_order": true,
        "can_delete": true,
        "activation_pending": true,
        "supplement_overdue": true,
        "activation_block_reason": "string",
        "trade_block_reason": "string",
        "supplement_source": "none",
        "lifecycle_reject_reason": "supplement_expired",
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "pending_dependencies": [
          "string"
        ]
      },
      "timestamp": 0
    }
    

##  Query pending bank supplementation🔒 Authenticated

GET`/otc/bank/supplement_summary`

GET `/otc/bank/supplement_summary`

_Query pending bank supplementation_

Get the count and deadline for bank accounts awaiting additional information from the user. Applications under review are excluded. Read data.has_pending only when code=0. A value of false means no records currently require additional information.

### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | OTC business response. Inspect code; HTTP 200 does not imply business success. | OtcBankSupplementSummaryResponse  
  
### Response Schema

Status Code **200**

OtcBankSupplementSummaryResponse

Type | Constraints  
---|---  
OtcBankSupplementSummaryResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankSupplementSummaryData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankSupplementSummaryData

Type | Constraints  
---|---  
OtcBankSupplementSummaryData |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
has_pending | boolean | Optional |  | Whether supplementation currently requires user action.  
count | integer | Optional | minimum: 0 | Number requiring user action.  
pending_count | integer | Optional | minimum: 0 | Compatibility pending count from the same source as count.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
update_url | string|null | Optional | nullable: true | Bank management or supplementation entry; may be empty if not configured.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**data / pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/supplement_summary'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/bank/supplement_summary"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> OTC business response. Inspect code; HTTP 200 does not imply business success.
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "has_pending": true,
        "count": 1,
        "pending_count": 1,
        "deadline_at": "2027-01-31T00:00:00Z",
        "update_url": "https://example.invalid/otc/bank"
      }
    }
    
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "has_pending": false,
        "count": 0,
        "pending_count": 0,
        "deadline_at": null,
        "update_url": ""
      }
    }
    
    
    
    {
      "code": 10010502,
      "message": "Bank compliance is not enabled",
      "data": {
        "error_key": "BANK_COMPLIANCE_NOT_ENABLED"
      }
    }
    

##  Submit bank compliance supplementation🔒 Authenticated

POST`/otc/bank/supplement`

POST `/otc/bank/supplement`

_Submit bank compliance supplementation_

Pass the original bank account ID as original_bank_id to submit supporting documents and explanations. You cannot change the bank details. The new account replaces the original one after both compliance and channel approval.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankSupplementRequest | Required | none  
original_bank_id | body | string | Required | Current original bank ID, not the rejected application ID.  
request_id | body | string | Required | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | body | integer | Optional | 2=categorized material schema.  
bank_materials | body | OtcBankMaterials | Optional | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
» proof_account_opening | body | array | Optional | Proof of account opening or a bank card photo containing the holder name and account number.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» bank_statement | body | array | Optional | Bank statements for the past three months, separate from proof of account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» address_proof | body | array | Optional | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» certificate | body | array | Optional | Business activity or company registration certificate, not proof of bank account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_incorporation_certificate | body | array | Optional | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holders | body | array | Optional | Evidence identifying company directors and shareholders.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_annual_return | body | array | Optional | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» passport | body | array | Optional | Identity documents for directors and shareholders; passports are recommended.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holding_structure | body | array | Optional | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» additional | body | array | Optional | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
binding_reason | body | string | Optional | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | body | string | Optional | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | body | string | Optional | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | body | boolean | Optional | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  Request Body Schema

OtcBankSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

Request Body SchemaType | Constraints  
---|---  
OtcBankSupplementRequest | required: ["original_bank_id","request_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
original_bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Current original bank ID, not the rejected application ID.  
request_id | string | Required | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Expired compliance supplements return 71101804. | OtcBankMutationResponse  
  
### Response Schema

Status Code **200**

OtcBankMutationResponse

Type | Constraints  
---|---  
OtcBankMutationResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankMutationData

Type | Constraints  
---|---  
OtcBankMutationData |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Previous record replaced by an ordinary rejected-bank resubmission.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Default bank ID after the operation; null if absent.  
has_default_bank | boolean | Optional |  | Whether a default bank exists after the operation.  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=current bank; application=supplement application; replaced_alias=replaced old bank.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**data / pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/supplement'
    query_param = ''
    body='{"original_bank_id":"1001","request_id":"example-supplement-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]}}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/supplement"
    query_param=""
    body_param='{"original_bank_id":"1001","request_id":"example-supplement-001","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-statement.pdf","file_type":"application/pdf"}]}}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "original_bank_id": "1001",
      "request_id": "example-supplement-001",
      "material_schema_version": 2,
      "bank_materials": {
        "bank_statement": [
          {
            "key": "otc_temp/88000001/bank/example-statement.pdf",
            "file_type": "application/pdf"
          }
        ]
      }
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": "1001",
        "original_bank_id": "1001",
        "current_bank_id": "1001",
        "previous_bank_id": "1001",
        "status": 1,
        "submission_version": 0,
        "supplement_status": "none",
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "activation_pending": true,
        "activation_block_reason": "string",
        "default_bank_id": "1001",
        "has_default_bank": true,
        "delete_target": "current_bank",
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "pending_dependencies": [
          "string"
        ]
      },
      "timestamp": 0
    }
    

##  Resubmit a rejected bank application🔒 Authenticated

POST`/otc/bank/resubmit`

POST `/otc/bank/resubmit`

_Resubmit a rejected bank application_

Pass the bank_id of the rejected application and the latest review_version. If a request for additional documents was rejected, use the ID of that rejected submission. Omit iban if the account number is unchanged. Otherwise, provide the full account number.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcBankResubmitRequest | Required | none  
bank_id | body | string | Required | Rejected record ID; use the rejected child application ID for a rejected supplement.  
review_version | body | integer(int64) | Required | Latest version of the rejected application for resubmission; do not increment it locally.  
bank_account_name | body | string | Optional | Bank account holder name in plain UTF-8.  
bank_name | body | string | Optional | Bank name  
bank_country | body | string | Optional | Bank country or region identifier.  
bank_address | body | string | Optional | Bank address  
iban | body | string | Optional | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | body | string | Optional | Bank SWIFT/BIC.  
remittance_line_number | body | string|null | Optional | Routing number; may be empty.  
agent_bank_name | body | string|null | Optional | Intermediary bank name; may be empty.  
agent_bank_swift | body | string|null | Optional | Intermediary bank SWIFT; may be empty.  
request_id | body | string | Required | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | body | integer | Optional | 2=categorized material schema.  
bank_materials | body | OtcBankMaterials | Optional | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
» proof_account_opening | body | array | Optional | Proof of account opening or a bank card photo containing the holder name and account number.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» bank_statement | body | array | Optional | Bank statements for the past three months, separate from proof of account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» address_proof | body | array | Optional | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» certificate | body | array | Optional | Business activity or company registration certificate, not proof of bank account opening.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_incorporation_certificate | body | array | Optional | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holders | body | array | Optional | Evidence identifying company directors and shareholders.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» hk_annual_return | body | array | Optional | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» passport | body | array | Optional | Identity documents for directors and shareholders; passports are recommended.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» share_holding_structure | body | array | Optional | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
» additional | body | array | Optional | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
»» key | body | string | Required | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
»» file_type | body | string | Required | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
binding_reason | body | string | Optional | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | body | string | Optional | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | body | string | Optional | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | body | boolean | Optional | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  Request Body Schema

OtcBankResubmitRequest

Omit unchanged bank fields so the server retains them. Never send a masked IBAN; provide the full value when changing it. Resubmission creates a new review round without reopening a terminal record.

Request Body SchemaType | Constraints  
---|---  
OtcBankResubmitRequest | required: ["bank_id","review_version","request_id"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Rejected record ID; use the rejected child application ID for a rejected supplement.  
review_version | integer(int64) | Required | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional | minLength: 8  
pattern: "^[^*•]{8,}$" | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
request_id | string | Required | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**bank_materials / proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / certificate**

Business activity or company registration certificate, not proof of bank account opening.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holders**

Evidence identifying company directors and shareholders.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / passport**

Identity documents for directors and shareholders; passports are recommended.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
**bank_materials / additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Request Body SchemaType | Constraints  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

Request Body SchemaType | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | On success, code is 0. Expired compliance supplements return 71101804. | OtcBankMutationResponse  
  
### Response Schema

Status Code **200**

OtcBankMutationResponse

Type | Constraints  
---|---  
OtcBankMutationResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankMutationData

Type | Constraints  
---|---  
OtcBankMutationData |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Previous record replaced by an ordinary rejected-bank resubmission.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Default bank ID after the operation; null if absent.  
has_default_bank | boolean | Optional |  | Whether a default bank exists after the operation.  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=current bank; application=supplement application; replaced_alias=replaced old bank.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**data / pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/bank/resubmit'
    query_param = ''
    body='{"bank_id":"1002","review_version":1,"request_id":"example-resubmit-001","bank_name":"Example Updated Bank","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-updated-statement.pdf","file_type":"application/pdf"}]}}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/bank/resubmit"
    query_param=""
    body_param='{"bank_id":"1002","review_version":1,"request_id":"example-resubmit-001","bank_name":"Example Updated Bank","material_schema_version":2,"bank_materials":{"bank_statement":[{"key":"otc_temp/88000001/bank/example-updated-statement.pdf","file_type":"application/pdf"}]}}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "bank_id": "1002",
      "review_version": 1,
      "request_id": "example-resubmit-001",
      "bank_name": "Example Updated Bank",
      "material_schema_version": 2,
      "bank_materials": {
        "bank_statement": [
          {
            "key": "otc_temp/88000001/bank/example-updated-statement.pdf",
            "file_type": "application/pdf"
          }
        ]
      }
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": "1001",
        "original_bank_id": "1001",
        "current_bank_id": "1001",
        "previous_bank_id": "1001",
        "status": 1,
        "submission_version": 0,
        "supplement_status": "none",
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "activation_pending": true,
        "activation_block_reason": "string",
        "default_bank_id": "1001",
        "has_default_bank": true,
        "delete_target": "current_bank",
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "pending_dependencies": [
          "string"
        ]
      },
      "timestamp": 0
    }
    

##  Pre-upload file (temporary bucket)🔒 Authenticated

POST`/otc/upload/pre_upload`

POST `/otc/upload/pre_upload`

_Pre-upload file (temporary bucket)_

Get temporary upload credentials. Post fields unchanged to url, add file last (1 byte to 10 MB), then submit the business request after upload.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcUploadPreUploadRequest | Required | none  
content_type | body | string | Required | **Base64** of the file MIME type, required. Only image/png, image/jpeg, image/jpg, and application/pdf are supported.  
scene | body | string | Optional | general = payment receipt (default), bank = bank documents, assessment = professional verification, credit = limit increase.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
content_type | aW1hZ2UvcG5n  
content_type | aW1hZ2UvanBlZw==  
content_type | aW1hZ2UvanBn  
content_type | YXBwbGljYXRpb24vcGRm  
scene | general  
scene | bank  
scene | assessment  
scene | credit  
  
####  Request Body Schema

File pre-upload request body

Request Body SchemaType | Constraints  
---|---  
OtcUploadPreUploadRequest | required: ["content_type"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
content_type | string | Required | enum: ["aW1hZ2UvcG5n","aW1hZ2UvanBlZw==","aW1hZ2UvanBn","YXBwbGljYXRpb24vcGRm"] | **Base64** of the file MIME type, required. Only image/png, image/jpeg, image/jpg, and application/pdf are supported.  
scene | string | Optional | enum: ["general","bank","assessment","credit"]  
default: "general" | general = payment receipt (default), bank = bank documents, assessment = professional verification, credit = limit increase.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Pre-upload credentials issued successfully | OtcUploadPreUploadResponse  
  
### Response Schema

Status Code **200**

OtcUploadPreUploadResponse

Type | Constraints  
---|---  
OtcUploadPreUploadResponse | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0 success; 10010400 parameter error  
message | string | Required |  | Response message  
data | OtcUploadPreUploadData | Required | required: ["file_key","url","fields","expires_in"] | Pre-upload credentials and S3 direct-upload parameters  
timestamp | integer | Required |  | Response timestamp (in seconds)  
  
**data**

Pre-upload credentials and S3 direct-upload parameters

Type | Constraints  
---|---  
OtcUploadPreUploadData | required: ["file_key","url","fields","expires_in"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
file_key | string | Required |  | Base64 file path. Pass it unchanged for payment receipts. Decode once for the key in bank_materials and relationship_proof.  
url | string | Required |  | S3 direct upload URL  
fields | OtcUploadPreUploadPolicyFields | Required | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"] | S3 POST Policy signature fields; send unchanged as form-data during direct upload  
expires_in | integer | Required |  | Policy validity period in seconds; currently 5400 (90 minutes); aligns with `expiration` in `fields.Policy`; call this endpoint again after expiry  
  
**data / fields**

S3 POST Policy signature fields; send unchanged as form-data during direct upload

Type | Constraints  
---|---  
OtcUploadPreUploadPolicyFields | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required |  | Plaintext temporary object path, identical to base64_decode(file_key)  
Content-Type | string | Required |  | Must match the decoded content_type from the pre-upload request  
X-Amz-Credential | string | Required |  | AWS temporary credential and scope; submit them unchanged during direct upload  
X-Amz-Algorithm | string | Required |  | AWS signing algorithm; submit it unchanged during direct upload  
X-Amz-Date | string | Required |  | AWS signing timestamp; submit it unchanged during direct upload  
Policy | string | Required |  | Base64-encoded S3 POST Policy; submit it unchanged during direct upload  
X-Amz-Signature | string | Required |  | S3 POST Policy signature; submit it unchanged during direct upload  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/upload/pre_upload'
    query_param = ''
    body='{"content_type":"aW1hZ2UvcG5n","scene":"bank"}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/upload/pre_upload"
    query_param=""
    body_param='{"content_type":"aW1hZ2UvcG5n","scene":"bank"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "content_type": "aW1hZ2UvcG5n",
      "scene": "bank"
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "file_key": "b3RjX3RlbXAvMTIzNDU2Nzg5MC9iYW5rLzIwMjYwODMxMDc1MTI1MjgyMjMzOTQ1OS5wbmc=",
        "url": "https://example-bucket.s3.us-east-2.amazonaws.com",
        "fields": {
          "key": "otc_temp/1234567890/bank/202608310751252822339459.png",
          "Content-Type": "image/png",
          "X-Amz-Credential": "AKIAEXAMPLE/20260831/us-east-2/s3/aws4_request",
          "X-Amz-Algorithm": "AWS4-HMAC-SHA256",
          "X-Amz-Date": "20260831T075125Z",
          "Policy": "eyJleHBpcmF0aW9uIjoiMjAyNi0wOC0zMVQwOToyMToyNVoiLCJjb25kaXRpb25zIjpbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsMSwxMDQ4NTc2MF1dfQ==",
          "X-Amz-Signature": "EXAMPLE_SIGNATURE"
        },
        "expires_in": 5400
      },
      "timestamp": 1788162685
    }
    

##  Mark fiat order as paid (deposit confirmation)🔒 Authenticated

POST`/otc/order/paid`

POST `/otc/order/paid`

_Mark fiat order as paid (deposit confirmation)_

Mark a fiat buy order as paid (deposit confirmation). **A user payment receipt must be uploaded** : `payment_receipt_file_key` is required; supported formats are jpg / jpeg / png / pdf, with a maximum size of 10 MB per file (validated jointly by the service and gateway). The compatible field name `payment_receipt` depends on the gateway and production contract. The persisted field is `otc_trade_record.payment_receipt_file_key`. The Pay Inner path is `POST .../pay/order_set_paid` (which commonly identifies orders by `client_order_id`); the Inner path corresponding to this OpenAPI operation, `POST /order/paid`, still primarily uses `order_id`. If the gateway standardizes on the merchant order ID, follow the gateway documentation.

**Recommended pre-upload flow** : first call `POST /otc/upload/pre_upload` (`scene=general`) and upload directly to the temporary bucket, then pass the returned **base64`file_key` unchanged** (do not decode) to this endpoint. The service validates the uid and object existence before moving the object to the production bucket. A cross-user key returns `Invalid parameters file_key`; an object that has not been uploaded returns `Invalid parameters file not uploaded`. The legacy flow using a base64 key for an object uploaded directly to the production bucket remains supported.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
body | body | OtcMarkOrderPaidRequest | Required | none  
order_id | body | string | Required | Order ID  
client_order_id | body | string | Optional | Client order ID (used by some gateway/Inner Pay paths, optional)  
payment_receipt_file_key | body | string | Required | User payment receipt: **required**. Recommended: call `POST /otc/upload/pre_upload` (`scene=general`) to upload to the temporary bucket, then pass the returned **base64 file_key unchanged** (do not decode); the server moves to the production bucket and persists. Still compatible with legacy production-bucket base64 keys. Single file; jpg/jpeg/png/pdf; ≤10MB.  
payment_receipt | body | string | Optional | Alias compatible with `payment_receipt_file_key` (depends on the gateway's external field name)  
  
####  Request Body Schema

Request body for marking a fiat order as paid (deposit confirmation). Must include the user's payment receipt (consistent with §3.2). **`payment_receipt_file_key` is required**; the order primary key for this path is `order_id`. When accessed via the Pay gateway using `client_order_id`, the gateway's rewritten field prevails.

Request Body SchemaType | Constraints  
---|---  
OtcMarkOrderPaidRequest | required: ["order_id","payment_receipt_file_key"]  
  
**Properties**

Request Body SchemaName | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
client_order_id | string | Optional |  | Client order ID (used by some gateway/Inner Pay paths, optional)  
payment_receipt_file_key | string | Required |  | User payment receipt: **required**. Recommended: call `POST /otc/upload/pre_upload` (`scene=general`) to upload to the temporary bucket, then pass the returned **base64 file_key unchanged** (do not decode); the server moves to the production bucket and persists. Still compatible with legacy production-bucket base64 keys. Single file; jpg/jpeg/png/pdf; ≤10MB.  
payment_receipt | string | Optional |  | Alias compatible with `payment_receipt_file_key` (depends on the gateway's external field name)  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | The order has been marked as paid | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/order/paid'
    query_param = ''
    body='{"order_id":"203","client_order_id":"","payment_receipt_file_key":"b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==","payment_receipt":""}'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/order/paid"
    query_param=""
    body_param='{"order_id":"203","client_order_id":"","payment_receipt_file_key":"b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==","payment_receipt":""}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Body parameter
    
    
    {
      "order_id": "203",
      "client_order_id": "",
      "payment_receipt_file_key": "b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==",
      "payment_receipt": ""
    }
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "timestamp": 1752051076
    }
    

##  Fiat order cancellation🔒 Authenticated

POST`/otc/order/cancel`

POST `/otc/order/cancel`

_Fiat order cancellation_

Cancel fiat order

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
order_id | query | string | Required | Order ID  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Order cancelled successfully | OtcActionResponse  
  
### Response Schema

Status Code **200**

OtcActionResponse

Type | Constraints  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/order/cancel'
    query_param = 'order_id=string'
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('POST', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('POST', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="POST"
    url="/otc/order/cancel"
    query_param="order_id=string"
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url?$query_param"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "timestamp": 1752051076
    }
    

##  Fiat order list🔒 Authenticated

GET`/otc/order/list`

GET `/otc/order/list`

_Fiat order list_

Query the fiat order list with filters such as type, currency, time range, and status

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
type | query | string | Optional | BUY for on-ramp, SELL for off-ramp  
fiat_currency | query | string | Optional | Fiat currency  
crypto_currency | query | string | Optional | Digital currency  
start_time | query | string | Optional | starttime for example : 2025-09-09  
end_time | query | string | Optional | endtime for example :2025-09-09  
status | query | string | Optional | DONE: completed  
CANCEL: canceled  
PROCESSING: in progress  
DISBURSED: disbursed  
pn | query | string | Optional | Page number  
ps | query | string | Optional | Number of items per page  
  
####  Detailed descriptions

**status** : DONE: completed  
CANCEL: canceled  
PROCESSING: in progress  
DISBURSED: disbursed

### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | OtcOrderListResponse  
  
### Response Schema

Status Code **200**

OtcOrderListResponse

Type | Constraints  
---|---  
OtcOrderListResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["pn","ps","total_pn","count","lists"] |   
  
**data**

OtcOrderListResult

Type | Constraints  
---|---  
object | required: ["pn","ps","total_pn","count","lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
pn | integer | Required |  |   
ps | integer | Required |  |   
total_pn | integer | Required |  |   
count | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcOrderListItem

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
time | string | Optional |  | Current time  
timestamp | integer | Optional |  | Current timestamp  
order_id | string | Optional |  | orderId  
trade_no | string | Optional |  | Trade number  
type | string | Optional |  | BUY deposit / SELL withdrawal  
status | string | Optional |  | Order status  
fiat_currency | string | Optional |  | Fiat currency  
fiat_currency_info | object | Optional | required: ["name","icon"] |   
fiat_amount | string | Optional |  | Fiat amount  
crypto_currency | string | Optional |  | Digital currency  
crypto_currency_info | object | Optional | required: ["name","icon"] |   
crypto_amount | string | Optional |  | Cryptocurrency amount  
rate | string | Optional |  | Exchange rate  
promotion_code | string | Optional |  | Promotion code  
  
**data / lists / items / fiat_currency_info**

OtcOrderListFiatCurrencyInfo

Type | Constraints  
---|---  
object | required: ["name","icon"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
name | string | Required |  | Name  
icon | string | Required |  | Image  
  
**data / lists / items / crypto_currency_info**

OtcOrderListCryptoCurrencyInfo

Type | Constraints  
---|---  
object | required: ["name","icon"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
name | string | Required |  |   
icon | string | Required |  |   
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/order/list'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/order/list"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "Success",
      "data": {
        "pn": 1,
        "ps": 10,
        "total_pn": 1,
        "count": 2,
        "lists": [
          {
            "time": "2025-02-11 07:45:06",
            "timestamp": 1739000013,
            "order_id": "41",
            "trade_no": "20250207043457590939",
            "type": "SELL",
            "status": "PROCESSING",
            "fiat_currency": "USD",
            "fiat_currency_info": {
              "name": "USD",
              "icon": "http://icon.url"
            },
            "fiat_amount": "199600",
            "crypto_currency": "USDT",
            "crypto_currency_info": {
              "name": "USDT",
              "icon": "http://icon.url"
            },
            "crypto_amount": "200000",
            "rate": "0.998000",
            "promotion_code": ""
          }
        ]
      }
    }
    

##  Stablecoin order list🔒 Authenticated

GET`/otc/stable_coin/order/list`

GET `/otc/stable_coin/order/list`

_Stablecoin order list_

Query stablecoin order list with filtering by currency, time range, status, etc.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
page_size | query | string | Optional | Number of records per page  
page_number | query | string | Optional | Page number  
coin_name | query | string | Optional | ordercurrency  
start_time | query | string | Optional | Start Time  
end_time | query | string | Optional | End time  
status | query | string | Optional | Status: PROCESSING: in progress / DONE：completed / FAILED: failed  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | OtcStableCoinOrderListResponse  
  
### Response Schema

Status Code **200**

OtcStableCoinOrderListResponse

Type | Constraints  
---|---  
OtcStableCoinOrderListResponse | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["total","page_size","page_number","total_page","lists"] |   
  
**data**

OtcStableCoinOrderListResult

Type | Constraints  
---|---  
object | required: ["total","page_size","page_number","total_page","lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
total | integer | Required |  |   
page_size | integer | Required |  |   
page_number | integer | Required |  |   
total_page | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcStableCoinOrderListItem

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | integer | Optional |  | Order ID  
trade_no | string | Optional |  | Transaction reference number  
pay_coin | string | Optional |  | Payment currency  
pay_icon | string | Optional |  | Payment currency icon  
pay_amount | string | Optional |  | Payment amount  
get_coin | string | Optional |  | Received currency  
get_icon | string | Optional |  | Received currency icon  
get_amount | string | Optional |  | Received amount  
rate | string | Optional |  | Exchange rate  
rate_reci | string | Optional |  | Reciprocal of the exchange rate  
status | string | Optional |  | PROCESSING: in progress / DONE: completed / FAILED: failed  
create_timest | integer | Optional |  | Created time  
create_time | string | Optional |  | Created time  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    # coding: utf-8
    import requests
    import time
    import hashlib
    import hmac
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/otc/stable_coin/order/list'
    query_param = ''
    # for `gen_sign` implementation, refer to section `Authentication` above
    sign_headers = gen_sign('GET', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="GET"
    url="/otc/stable_coin/order/list"
    query_param=""
    body_param=''
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "total": 20,
        "page_size": 10,
        "page_number": 1,
        "total_page": 10,
        "lists": [
          {
            "id": 1,
            "trade_no": "89875324974",
            "pay_coin": "USDT",
            "pay_icon": "https://icon.com",
            "pay_amount": "30000.00",
            "get_coin": "JDUSD",
            "get_icon": "https://icon.com",
            "get_amount": "20000.00",
            "rate": "1.5",
            "rate_reci": "0.6667",
            "status": "PROCESSING",
            "create_timest": 17878979789,
            "create_time": "2025-09-09 10:00:00"
          }
        ]
      }
    }
    

##  Stablecoin order details🔒 Authenticated

GET`/otc/stable_coin/order/detail`

GET `/otc/stable_coin/order/detail`

_Stablecoin order details_

Retrieve one online stablecoin order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. For example, if the creation response was lost, use `GET /otc/stable_coin/order/detail?merchant_order_id=SC-82`. The Flash Swap ID, `client_order_id`, cannot be used for this query. The strings `pay_amount`, `get_amount`, `actual_get_amount` and `rate` are scaled by 10^8. Divide each by 10^8 for the actual value. The order list returns display values. Before funds are issued, `actual_get_amount` may be null. No conversion is needed in that case. A response with `code=0` indicates a successful query. The order status is `PROCESSING` (in progress), `DONE` (completed) or `FAILED` (failed). The `transfer_status` field retains the raw transfer status.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
order_id | query | integer(int64) | Optional | Platform order ID from data.order_id in the creation response or data.lists[].id in the order list. Specify this or merchant_order_id.  
merchant_order_id | query | string | Optional | Merchant order ID supplied at creation. Specify this or order_id.  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | OtcStableCoinOrderDetailResponse  
  
### Response Schema

Status Code **200**

OtcStableCoinOrderDetailResponse

Type | Constraints  
---|---  
OtcStableCoinOrderDetailResponse | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0 means success, 10010400 means an invalid parameter, and 71100008 means the order lookup failed  
message | string | Required |  | Response message  
data | OtcStableCoinOrderDetail | Required | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"] | Online stablecoin order details with amounts and exchange rate scaled by 10^8  
timestamp | integer(int64) | Required |  | Response timestamp (in seconds)  
  
**data**

OtcStableCoinOrderDetail

Online stablecoin order details with amounts and exchange rate scaled by 10^8

Type | Constraints  
---|---  
OtcStableCoinOrderDetail | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | integer(int64) | Required |  | Order ID  
uid | integer(int64) | Optional |  | User ID  
trade_no | string | Required |  | Transaction reference number  
source | string | Optional |  | Order Origin  
pay_coin | string | Required |  | Payment currency  
get_coin | string | Required |  | Received currency  
pay_amount | string | Required |  | Payment amount as a string scaled by 10^8  
get_amount | string | Required |  | Receive amount as a string scaled by 10^8  
actual_get_amount | string|null | Optional | nullable: true | Actual amount delivered as a string scaled by 10^8. May be null before delivery.  
rate | string | Required |  | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount.  
status | string | Required | enum: ["PROCESSING","DONE","FAILED"] | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed)  
transfer_status | string|null | Optional | nullable: true | Raw transfer status, such as DONE or TRANSFER_REFUND  
client_order_id | string|null | Optional | nullable: true | Conversion order ID  
paid_time | string|null | Optional | nullable: true | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment.  
create_time | string | Required |  | Creation time in YYYY-MM-DD HH:mm:ss format  
update_time | string|null | Optional | nullable: true | Last update time in YYYY-MM-DD HH:mm:ss format. May be null.  
order_type | string | Required | enum: ["1"] | Order type. Always the string 1 for online orders.  
order_type_text | string | Required | enum: ["Online"] | Order type label. Always Online for online orders.  
merchant_order_id | string | Optional |  | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted.  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    import requests
    
    # Use gen_sign from Authentication. Sign the same query you send.
    path = '/api/v4/otc/stable_coin/order/detail'
    query = 'merchant_order_id=SC-82'
    headers = gen_sign('GET', path, query)
    response = requests.get('https://api.gateio.ws' + path + '?' + query, headers=headers, timeout=10)
    response.raise_for_status()
    print(response.json())
    
    
    
    
    path='/api/v4/otc/stable_coin/order/detail'
    query='merchant_order_id=SC-82'
    timestamp=$(date +%s)
    body_hash=$(printf '' | openssl sha512 | awk '{print $NF}')
    sign=$(printf 'GET\n%s\n%s\n%s\n%s' "$path" "$query" "$body_hash" "$timestamp" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    curl -H "KEY: $key" -H "Timestamp: $timestamp" -H "SIGN: $sign" "https://api.gateio.ws$path?$query"
    
    

> Example responses

> 200 Response
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "merchant_order_id": "SC-82",
        "id": 82,
        "uid": 123456,
        "trade_no": "20261202000000000001",
        "source": "global",
        "pay_coin": "USDT",
        "get_coin": "USDC",
        "pay_amount": "100000000000",
        "get_amount": "99900000000",
        "actual_get_amount": "99900000000",
        "rate": "100100100",
        "status": "DONE",
        "transfer_status": "DONE",
        "client_order_id": "example-convert-order-1",
        "paid_time": "2026-12-02 08:00:01",
        "create_time": "2026-12-02 08:00:00",
        "update_time": "2026-12-02 08:00:02",
        "order_type": "1",
        "order_type_text": "Online"
      },
      "timestamp": 1796198402
    }
    

##  Fiat order details🔒 Authenticated

GET`/otc/order/detail`

GET `/otc/order/detail`

_Fiat order details_

Retrieve a fiat order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. Only online orders support lookup by merchant order ID, for example `GET /otc/order/detail?merchant_order_id=FIAT-265`. Omit `order_type` or set it to `1` for this lookup.

### Parameters

ParametersName | In | Type | Required | Description  
---|---|---|---|---  
order_id | query | string | Optional | Platform order ID. Specify this or merchant_order_id.  
merchant_order_id | query | string | Optional | Merchant order ID supplied at creation. Specify this or order_id.  
order_type | query | integer | Optional | Order type. 1 for online, 2 for offline. When querying by merchant order ID, omit this parameter or use 1.  
  
####  Enumerated Values

Enumerated ValuesParameter | Value  
---|---  
order_type | 1  
order_type | 2  
  
### Responses

ResponsesStatus | Meaning | Description | Schema  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Query successful | OtcOrderDetailResponse  
  
### Response Schema

Status Code **200**

OtcOrderDetailResponse

Type | Constraints  
---|---  
OtcOrderDetailResponse | required: ["message","code","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
message | string | Required |  |   
code | integer | Required |  |   
data | object | Required | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"] |   
  
**data**

OtcOrderDetail

Type | Constraints  
---|---  
object | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
uid | string | Required |  | User ID  
type | string | Required |  | Order Type  
fiat_currency | string | Required |  | Fiat currency  
fiat_amount | string | Required |  | Fiat amount  
crypto_currency | string | Required |  | Digital currency  
crypto_amount | string | Required |  | Cryptocurrency amount  
rate | string | Required |  | Exchange rate  
bank_account_name | string | Optional |  | User payment/receiving name  
bank_name | string | Optional |  | User payment/receiving bank name  
bank_country | string | Optional |  | User payment/receiving bank country  
bank_address | string | Optional |  | User payment/receiving bank address  
bank_account_number_iban | string | Optional |  | User payment/receiving bank account number/IBAN  
swift_code | string | Optional |  | User payment/receiving bank SWIFT code  
intermediate_bank_name | string | Optional |  | User payment/receiving intermediary bank name  
intermediary_bank_swift_code | string | Optional |  | User payment/receiving intermediary bank SWIFT code  
gate_bank_account_name | string | Optional |  | Gate beneficiary name, shown for BUY only  
gate_bank_name | string | Optional |  | Gate beneficiary bank name, shown for BUY only  
gate_bank_country | string | Optional |  | Gate beneficiary bank country, shown for BUY only  
gate_bank_address | string | Optional |  | Gate beneficiary bank address, shown for BUY only  
gate_bank_account_number_iban | string | Optional |  | Gate beneficiary bank account number/IBAN, shown for BUY only  
gate_swift_code | string | Optional |  | Gate beneficiary bank SWIFT code, shown for BUY only  
gate_intermediary_bank_name | string | Optional |  | Gate beneficiary intermediary bank name, shown for BUY only  
gate_intermediary_bank_swift_code | string | Optional |  | Gate beneficiary intermediary bank SWIFT code, shown for BUY only  
gate_transfer_remark | string | Optional |  | Transfer remark (mutually exclusive with `gate_reference_code`; empty when a BUY deposit order has a reference code), shown for BUY only  
gate_reference_code | string | Optional |  | Be sure to include the reference code when making the transfer so that your order can be processed promptly. (Mutually exclusive with `gate_transfer_remark`.)  
status | string | Required |  | Status  
create_time | string | Required |  | Created time  
merchant_order_id | string | Optional |  | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted.  
  
WARNING

To perform this operation, you must be authenticated by API key and secret

Code samples
    
    
    import requests
    
    # Use gen_sign from Authentication. Sign the same query you send.
    path = '/api/v4/otc/order/detail'
    query = 'merchant_order_id=FIAT-265'
    headers = gen_sign('GET', path, query)
    response = requests.get('https://api.gateio.ws' + path + '?' + query, headers=headers, timeout=10)
    response.raise_for_status()
    print(response.json())
    
    
    
    
    path='/api/v4/otc/order/detail'
    query='merchant_order_id=FIAT-265'
    timestamp=$(date +%s)
    body_hash=$(printf '' | openssl sha512 | awk '{print $NF}')
    sign=$(printf 'GET\n%s\n%s\n%s\n%s' "$path" "$query" "$body_hash" "$timestamp" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    curl -H "KEY: $key" -H "Timestamp: $timestamp" -H "SIGN: $sign" "https://api.gateio.ws$path?$query"
    
    

> Example responses

> 200 Response
    
    
    {
      "message": "成功",
      "code": 0,
      "data": {
        "merchant_order_id": "FIAT-265",
        "order_id": "265",
        "uid": "2124269088",
        "type": "BUY",
        "fiat_currency": "USD",
        "fiat_amount": "300000",
        "crypto_currency": "USDT",
        "crypto_amount": "299700",
        "rate": "1.001001",
        "bank_account_name": "",
        "bank_name": "",
        "bank_country": "",
        "bank_address": "",
        "bank_account_number_iban": "",
        "swift_code": "",
        "intermediate_bank_name": "",
        "intermediary_bank_swift_code": "",
        "gate_bank_account_name": "",
        "gate_bank_name": "",
        "gate_bank_country": "",
        "gate_bank_address": "",
        "gate_bank_account_number_iban": "",
        "gate_swift_code": "",
        "gate_intermediary_bank_name": "",
        "gate_intermediary_bank_swift_code": "",
        "gate_transfer_remark": "",
        "gate_reference_code": "OTIK7M39QF42",
        "status": "PROCESSING",
        "create_time": "2025-03-07 07:51:52"
      },
      "timestamp": 1752051076
    }
    

#  Schemas

##  OtcUploadPreUploadRequest

File pre-upload request body

Type | Constraints  
---|---  
object | required: ["content_type"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
content_type | string | Required | enum: ["aW1hZ2UvcG5n","aW1hZ2UvanBlZw==","aW1hZ2UvanBn","YXBwbGljYXRpb24vcGRm"] | **Base64** of the file MIME type, required. Only image/png, image/jpeg, image/jpg, and application/pdf are supported.  
scene | string | Optional | enum: ["general","bank","assessment","credit"]  
default: "general" | general = payment receipt (default), bank = bank documents, assessment = professional verification, credit = limit increase.  
      
    
    {
      "content_type": "aW1hZ2UvcG5n",
      "scene": "bank"
    }
    
    

##  OtcBankResubmitRequest

OtcBankResubmitRequest

Omit unchanged bank fields so the server retains them. Never send a masked IBAN; provide the full value when changing it. Resubmission creates a new review round without reopening a terminal record.

Type | Constraints  
---|---  
object | required: ["bank_id","review_version","request_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Rejected record ID; use the rejected child application ID for a rejected supplement.  
review_version | integer(int64) | Required | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional | minLength: 8  
pattern: "^[^*•]{8,}$" | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
request_id | string | Required | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
      
    
    {
      "bank_id": "1001",
      "review_version": 0,
      "bank_account_name": "string",
      "bank_name": "string",
      "bank_country": "string",
      "bank_address": "string",
      "iban": "stringst",
      "swift": "string",
      "remittance_line_number": "string",
      "agent_bank_name": "string",
      "agent_bank_swift": "string",
      "request_id": "string",
      "material_schema_version": 2,
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true
    }
    
    

##  OtcBankSupplementChecklistResponse

OtcBankSupplementChecklistResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["user_type","items"] |   
timestamp | integer | Optional |  |   
  
**data**

Type | Constraints  
---|---  
object | required: ["user_type","items"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_type | string | Required | enum: ["personal","enterprise"] | personal=individual; enterprise=enterprise.  
items | array | Required |  |   
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=non-same-name; 1=same-name; null=no holder-name context.  
material_rule_version | string|null | Optional | nullable: true | Current material-rule version. A fallback version does not establish submission readiness.  
skip_material_page | boolean | Optional |  | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false.  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | Pending dependencies. items=[] does not mean that no materials are required.  
kyc_pending_items | array | Optional |  | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
**data / items**

Type | Constraints  
---|---  
array |   
  
**data / items / items**

Supplementary document item

Type | Constraints  
---|---  
OtcBankSupplementChecklistItem |   
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**data / material_reuse**

OtcBankMaterialReuse

Type | Constraints  
---|---  
OtcBankMaterialReuse |   
  
**data / agreement**

OtcBankAgreement

Type | Constraints  
---|---  
OtcBankAgreement |   
  
**data / readiness**

OtcBankReadiness

Type | Constraints  
---|---  
OtcBankReadiness |   
  
**data / pending_dependencies**

Pending dependencies. items=[] does not mean that no materials are required.

Type | Constraints  
---|---  
array |   
  
**data / pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**data / kyc_pending_items**

Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.

Type | Constraints  
---|---  
array |   
  
**data / kyc_pending_items / items**

Type | Constraints  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

Type | Constraints  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**data / message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**data / add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "user_type": "personal",
        "items": [
          {}
        ],
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "is_same_name_account": 0,
        "material_rule_version": "string",
        "skip_material_page": true,
        "material_reuse": {
          "available": true,
          "source_bank_id": "1001"
        },
        "agreement": {
          "version": "string",
          "title": "string",
          "content": [],
          "requires_confirmation": true,
          "pending_dependencies": []
        },
        "readiness": {
          "kyc": true,
          "material_rules": true
        },
        "pending_dependencies": [
          "string"
        ],
        "kyc_pending_items": [
          "string"
        ],
        "bank": {
          "bank_id": "1001",
          "current_bank_id": "1001",
          "bank_account_name": "string",
          "bank_name": "string",
          "bank_country": "string",
          "bank_country_name": "string",
          "bank_address": "string",
          "iban": "string",
          "iban_masked": "string",
          "swift": "string",
          "remittance_line_number": "string",
          "agent_bank_name": "string",
          "agent_bank_swift": "string",
          "status": 1,
          "is_default": 0,
          "is_same_name_account": 0,
          "is_corporate": 0,
          "compliance_status": "pending",
          "channel_status": "pending",
          "channel_pending_reason": "to_authenticate",
          "supplement_status": "none",
          "review_version": 0,
          "submission_version": 0,
          "allowed_actions": [],
          "binding_reason": "string",
          "withdrawal_relationship": "string",
          "bank_materials": {},
          "quota": {},
          "original_bank_id": "1001",
          "active_supplement_bank_id": "1001",
          "replaced_by_bank_id": "1001",
          "compliance_memo": "string",
          "channel_memo": "string",
          "reject_reason": "string",
          "supplement_reject_reason": "string",
          "approved_at": "2026-12-24T08:55:03Z",
          "first_approved_at": "2026-12-24T08:55:03Z",
          "cooling_off_expire_at": "2026-12-24T08:55:03Z",
          "deadline_at": "2026-12-24T08:55:03Z",
          "cooling_off_remaining_seconds": 0,
          "can_order": true,
          "can_delete": true,
          "activation_pending": true,
          "supplement_overdue": true,
          "activation_block_reason": "string",
          "trade_block_reason": "string",
          "supplement_source": "none",
          "lifecycle_reject_reason": "supplement_expired"
        },
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "current_bank_id": "1001",
        "supplement_type": "material_supplement"
      },
      "timestamp": 0
    }
    
    

##  OtcBankCreateMultipartRequest

Form request for adding a bank account. In the compliance flow, send bank_materials as a serialized JSON object in a single form field. When submitting proof of account opening in the legacy flow, upload documentation_file directly or submit both documentation_file_key and file_type from the pre-upload flow. API bank creation is exempt from address-proof and liveness checks.

Type | Constraints  
---|---  
object | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_account_name | string | Required |  | Bank account holder name in plain UTF-8.  
bank_name | string | Required |  |   
bank_country | string | Required |  |   
bank_address | string | Required |  |   
iban | string | Required |  |   
swift | string | Required |  |   
remittance_line_number | string | Optional |  |   
agent_bank_name | string | Optional |  |   
agent_bank_swift | string | Optional |  |   
documentation_file | string | Optional |  | Multipart direct upload; mutually exclusive with documentation_file_key  
documentation_file_key | string | Optional |  | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted)  
file_type | string | Optional |  | Required when using documentation_file_key; plaintext MIME or its base64  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | string | Optional |  | JSON object text containing categorized key/file_type references. An empty object does not clear all categories.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
      
    
    {
      "bank_account_name": "string",
      "bank_name": "string",
      "bank_country": "string",
      "bank_address": "string",
      "iban": "string",
      "swift": "string",
      "remittance_line_number": "string",
      "agent_bank_name": "string",
      "agent_bank_swift": "string",
      "documentation_file": "string",
      "documentation_file_key": "string",
      "file_type": "string",
      "request_id": "string",
      "material_schema_version": 2,
      "bank_materials": "string",
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true
    }
    
    

##  OtcBankPersonalSupplementMultipartRequest

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.

Type | Constraints  
---|---  
object | required: ["bank_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required |  |   
id_document_front | string | Optional |  | ID document front-side file content (multipart file field, binary/Base64)  
id_document_back | string | Optional |  | ID document back-side file content (multipart file field, binary/Base64)  
address_proof | string | Optional |  | Proof-of-address file content (multipart file field, binary/Base64)  
relationship_proof | string | Optional |  | Optional. JSON string of relationship_proof.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_materials | string | Optional |  | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.  
      
    
    {
      "bank_id": "string",
      "id_document_front": "string",
      "id_document_back": "string",
      "address_proof": "string",
      "relationship_proof": "string",
      "supplement_type": "material_supplement",
      "request_id": "string",
      "material_schema_version": 2,
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true,
      "bank_materials": "{\"bank_statement\":[]}"
    }
    
    

##  OtcStableCoinOrderListResponse

OtcStableCoinOrderListResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["total","page_size","page_number","total_page","lists"] |   
  
**data**

OtcStableCoinOrderListResult

Type | Constraints  
---|---  
object | required: ["total","page_size","page_number","total_page","lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
total | integer | Required |  |   
page_size | integer | Required |  |   
page_number | integer | Required |  |   
total_page | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcStableCoinOrderListItem

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | integer | Optional |  | Order ID  
trade_no | string | Optional |  | Transaction reference number  
pay_coin | string | Optional |  | Payment currency  
pay_icon | string | Optional |  | Payment currency icon  
pay_amount | string | Optional |  | Payment amount  
get_coin | string | Optional |  | Received currency  
get_icon | string | Optional |  | Received currency icon  
get_amount | string | Optional |  | Received amount  
rate | string | Optional |  | Exchange rate  
rate_reci | string | Optional |  | Reciprocal of the exchange rate  
status | string | Optional |  | PROCESSING: in progress / DONE: completed / FAILED: failed  
create_timest | integer | Optional |  | Created time  
create_time | string | Optional |  | Created time  
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "total": 0,
        "page_size": 0,
        "page_number": 0,
        "total_page": 0,
        "lists": [
          {}
        ]
      }
    }
    
    

##  OtcUploadPreUploadResponse

OtcUploadPreUploadResponse

Type | Constraints  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0 success; 10010400 parameter error  
message | string | Required |  | Response message  
data | OtcUploadPreUploadData | Required | required: ["file_key","url","fields","expires_in"] | Pre-upload credentials and S3 direct-upload parameters  
timestamp | integer | Required |  | Response timestamp (in seconds)  
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "file_key": "string",
        "url": "string",
        "fields": {
          "key": "string",
          "Content-Type": "string",
          "X-Amz-Credential": "string",
          "X-Amz-Algorithm": "string",
          "X-Amz-Date": "string",
          "Policy": "string",
          "X-Amz-Signature": "string"
        },
        "expires_in": 0
      },
      "timestamp": 0
    }
    
    

##  OtcBankLegacyComplianceSupplementRequest

OtcBankLegacyComplianceSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

Type | Constraints  
---|---  
object | required: ["bank_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_id | integer(int64) | Required | minimum: 1 | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
      
    
    {
      "request_id": "string",
      "material_schema_version": 2,
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true,
      "bank_id": 1001,
      "supplement_type": "material_supplement"
    }
    
    

##  OtcBankMaterialReuse

OtcBankMaterialReuse

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
available | boolean | Optional |  | Approved documents meeting current requirements can be reused for the same user, entity and company account name. Channel review still applies.  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Source bank ID; null when no source is available.  
      
    
    {
      "available": true,
      "source_bank_id": "1001"
    }
    
    

##  OtcQuoteRequest

Fiat and Stablecoin Quote Request Body

Type | Constraints  
---|---  
object | required: ["side","pay_coin","get_coin"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
side | string | Required |  | PAY: specify the payment amount (`pay_amount` is required); GET: specify the receive amount (`get_amount` is required).  
pay_coin | string | Required |  | Payment currency. Supported currencies are available on the OTC web quote page.  
get_coin | string | Required |  | Receive currency. Supported currencies are available on the OTC web quote page.  
pay_amount | string | Optional |  | User payment currency amount  
get_amount | string | Optional |  | Amount of currency received by the user  
create_quote_token | string | Optional |  | Create quote token: 0: quote preview only; 1: generate quote token for order placement.  
promotion_code | string | Optional |  | Promotion code  
      
    
    {
      "side": "PAY",
      "pay_coin": "USDT",
      "get_coin": "USD",
      "pay_amount": "30000",
      "get_amount": "30000",
      "create_quote_token": "0",
      "promotion_code": ""
    }
    
    

##  OtcBankAgreement

OtcBankAgreement

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
version | string|null | Optional | nullable: true | Null if no agreement applies. If corporate-declaration-placeholder-v1 has no text, omit agreement fields when linking an account or submitting supplements.  
title | string | Optional |  | Agreement title in the current language; empty when configuration or translation is incomplete.  
content | array | Optional |  | Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.  
requires_confirmation | boolean|null | Optional | nullable: true | A value of true means the user must explicitly accept the current agreement. A value of false means the agreement cannot be accepted now. Check pending_dependencies to distinguish a placeholder agreement whose fields may be omitted from a formal agreement that is pending. A value of null means no agreement applies.  
pending_dependencies | array | Optional |  | An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.  
  
**content**

Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed.

Type | Constraints  
---|---  
array |   
  
**content / items**

Type | Constraints  
---|---  
string |   
  
**pending_dependencies**

An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502.

Type | Constraints  
---|---  
array |   
  
**pending_dependencies / items**

Type | Constraints  
---|---  
string |   
      
    
    {
      "version": "string",
      "title": "string",
      "content": [
        "string"
      ],
      "requires_confirmation": true,
      "pending_dependencies": [
        "string"
      ]
    }
    
    

##  OtcQuoteResponse

OtcQuoteResponse

Type | Constraints  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"] |   
timestamp | integer | Required |  | Server Unix timestamp in seconds  
  
**data**

OtcQuoteResult

Type | Constraints  
---|---  
object | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
type | string | Required |  | BUY (on-ramp) or SELL (off-ramp)  
pay_coin | string | Required |  | Payment currency  
get_coin | string | Required |  | Currency  
pay_amount | string | Required |  | Payment amount  
get_amount | string | Required |  | Redemption Amount  
rate | string | Required |  | Exchange rate  
rate_reci | string | Required |  | Reciprocal of the exchange rate  
promotion_code | string | Required |  | Promotion code  
side | string | Required |  | Quote method  
order_type | string | Required |  | Order type: FIAT (fiat) / STABLE (stablecoin)  
quote_token | string | Required |  | Quote token required when placing an order  
validity_period | string | Optional |  | Quote validity period (seconds)  
refresh_limit | integer | Optional |  | Quote refresh limit  
refresh_limit_msg | string | Optional |  | Quote refresh limit message  
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "type": "string",
        "pay_coin": "string",
        "get_coin": "string",
        "pay_amount": "string",
        "get_amount": "string",
        "rate": "string",
        "rate_reci": "string",
        "promotion_code": "string",
        "side": "string",
        "order_type": "string",
        "quote_token": "string",
        "validity_period": "string",
        "refresh_limit": 0,
        "refresh_limit_msg": "string"
      },
      "timestamp": 0
    }
    
    

##  OtcMarkOrderPaidRequest

Request body for marking a fiat order as paid (deposit confirmation). Must include the user's payment receipt (consistent with §3.2). **`payment_receipt_file_key` is required**; the order primary key for this path is `order_id`. When accessed via the Pay gateway using `client_order_id`, the gateway's rewritten field prevails.

Type | Constraints  
---|---  
object | required: ["order_id","payment_receipt_file_key"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
client_order_id | string | Optional |  | Client order ID (used by some gateway/Inner Pay paths, optional)  
payment_receipt_file_key | string | Required |  | User payment receipt: **required**. Recommended: call `POST /otc/upload/pre_upload` (`scene=general`) to upload to the temporary bucket, then pass the returned **base64 file_key unchanged** (do not decode); the server moves to the production bucket and persists. Still compatible with legacy production-bucket base64 keys. Single file; jpg/jpeg/png/pdf; ≤10MB.  
payment_receipt | string | Optional |  | Alias compatible with `payment_receipt_file_key` (depends on the gateway's external field name)  
      
    
    {
      "order_id": "203",
      "client_order_id": "",
      "payment_receipt_file_key": "b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==",
      "payment_receipt": ""
    }
    
    

##  OtcOrderListResponse

OtcOrderListResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["pn","ps","total_pn","count","lists"] |   
  
**data**

OtcOrderListResult

Type | Constraints  
---|---  
object | required: ["pn","ps","total_pn","count","lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
pn | integer | Required |  |   
ps | integer | Required |  |   
total_pn | integer | Required |  |   
count | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcOrderListItem

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
time | string | Optional |  | Current time  
timestamp | integer | Optional |  | Current timestamp  
order_id | string | Optional |  | orderId  
trade_no | string | Optional |  | Trade number  
type | string | Optional |  | BUY deposit / SELL withdrawal  
status | string | Optional |  | Order status  
fiat_currency | string | Optional |  | Fiat currency  
fiat_currency_info | object | Optional | required: ["name","icon"] |   
fiat_amount | string | Optional |  | Fiat amount  
crypto_currency | string | Optional |  | Digital currency  
crypto_currency_info | object | Optional | required: ["name","icon"] |   
crypto_amount | string | Optional |  | Cryptocurrency amount  
rate | string | Optional |  | Exchange rate  
promotion_code | string | Optional |  | Promotion code  
  
**data / lists / items / fiat_currency_info**

OtcOrderListFiatCurrencyInfo

Type | Constraints  
---|---  
object | required: ["name","icon"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
name | string | Required |  | Name  
icon | string | Required |  | Image  
  
**data / lists / items / crypto_currency_info**

OtcOrderListCryptoCurrencyInfo

Type | Constraints  
---|---  
object | required: ["name","icon"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
name | string | Required |  |   
icon | string | Required |  |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "pn": 0,
        "ps": 0,
        "total_pn": 0,
        "count": 0,
        "lists": [
          {}
        ]
      }
    }
    
    

##  OtcStableCoinOrderDetailResponse

OtcStableCoinOrderDetailResponse

Type | Constraints  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0 means success, 10010400 means an invalid parameter, and 71100008 means the order lookup failed  
message | string | Required |  | Response message  
data | OtcStableCoinOrderDetail | Required | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"] | Online stablecoin order details with amounts and exchange rate scaled by 10^8  
timestamp | integer(int64) | Required |  | Response timestamp (in seconds)  
  
**data**

OtcStableCoinOrderDetail

Online stablecoin order details with amounts and exchange rate scaled by 10^8

Type | Constraints  
---|---  
OtcStableCoinOrderDetail | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"]  
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "id": 0,
        "uid": 0,
        "trade_no": "string",
        "source": "string",
        "pay_coin": "string",
        "get_coin": "string",
        "pay_amount": "string",
        "get_amount": "string",
        "actual_get_amount": "string",
        "rate": "string",
        "status": "PROCESSING",
        "transfer_status": "string",
        "client_order_id": "string",
        "paid_time": "string",
        "create_time": "string",
        "update_time": "string",
        "order_type": "1",
        "order_type_text": "Online",
        "merchant_order_id": "string"
      },
      "timestamp": 0
    }
    
    

##  OtcBankMutationResponse

OtcBankMutationResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankMutationData

Type | Constraints  
---|---  
OtcBankMutationData |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": "1001",
        "original_bank_id": "1001",
        "current_bank_id": "1001",
        "previous_bank_id": "1001",
        "status": 1,
        "submission_version": 0,
        "supplement_status": "none",
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "activation_pending": true,
        "activation_block_reason": "string",
        "default_bank_id": "1001",
        "has_default_bank": true,
        "delete_target": "current_bank",
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "pending_dependencies": [
          "string"
        ]
      },
      "timestamp": 0
    }
    
    

##  OtcOrderRequest

Fiat Order Request Body

Type | Constraints  
---|---  
object | required: ["type","side","crypto_currency","fiat_currency","crypto_amount","fiat_amount","quote_token","bank_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
type | string | Required |  | BUY for on-ramp, SELL for off-ramp  
side | string | Required |  | The side returned by the quote endpoint (used for order validation). For backward compatibility, `FIAT`/`CRYPTO` or `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
crypto_currency | string | Required |  | Cryptocurrency (supported currencies can be queried from the OTC web fiat quote page)  
fiat_currency | string | Required |  | Fiat currency (supported currencies can be queried from the OTC web fiat quote page)  
crypto_amount | string | Required |  | Amount of cryptocurrency  
fiat_amount | string | Required |  | Fiat amount  
promotion_code | string | Optional |  | Promotion code  
quote_token | string | Required |  | Parameter returned by the quote API  
bank_id | string | Required |  | Bank card ID used to place the order. Select one from the list returned by `GET /otc/bank/list`; the default card has `is_default=1`.  
receive_type | string | Optional | enum: ["YOU","GATE","RECIPIENT","PERSON","VA"] | Optional remittance designation. If provided, choose a value for your account type:  
Corporate accounts: `YOU` (remit in your company's name), `GATE` (remit in Gate's name), `RECIPIENT` (remit in the recipient's name), or `VA` (remit via a virtual account).  
Individual accounts: `GATE` (remit in Gate's name), `PERSON` (remit in your own name), or `VA` (remit via a virtual account).  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
      
    
    {
      "type": "BUY",
      "side": "FIAT",
      "crypto_currency": "USDT",
      "fiat_currency": "USD",
      "crypto_amount": "30000",
      "fiat_amount": "30000",
      "promotion_code": "",
      "quote_token": "",
      "bank_id": "2",
      "receive_type": "GATE",
      "merchant_order_id": "FIAT-265"
    }
    
    

##  OtcBankAddPermission

OtcBankAddPermission

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | Whether adding a bank is allowed; this does not approve materials or other admission checks.  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=cumulative limit; BANK_LIMIT_ACTIVE_REACHED=concurrent limit; null=no quota block.  
message_key | string|null | Optional | nullable: true | account_bank_limit=cumulative-limit translation key; account_bank_concurrent=concurrent-limit translation key; null when not blocked.  
message_params | OtcBankMessageParams | Optional |  |   
  
**message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
      
    
    {
      "can_add_bank": true,
      "block_reason": "BANK_LIMIT_TOTAL_REACHED",
      "message_key": "string",
      "message_params": {
        "limit": 1
      }
    }
    
    

##  OtcStableCoinOrderRequest

Stablecoin Order Request Body

Type | Constraints  
---|---  
object | required: ["pay_coin","get_coin","pay_amount","get_amount","side","quote_token"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
pay_coin | string | Required |  | Currency paid by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
get_coin | string | Required |  | Currency to be received by the user. Supported currencies can be queried from the OTC web stablecoin quote page.  
pay_amount | string | Required |  | User payment currency amount  
get_amount | string | Required |  | Amount of currency received by the user  
side | string | Required |  | The side returned by the quote endpoint (used for order validation). For backward compatibility, `PAY`/`GET` are accepted; new integrations should use the value returned by the quote response.  
promotion_code | string | Optional |  | Promotion code (optional)  
quote_token | string | Required |  | Parameter returned by the quote API  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | Optional case-sensitive merchant order ID of 1 to 64 letters (A-Z or a-z), digits, periods, underscores or hyphens. A user cannot reuse an ID for a new order in the same category.  
      
    
    {
      "pay_coin": "USDC",
      "get_coin": "USDT",
      "pay_amount": "30000",
      "get_amount": "20000",
      "side": "PAY",
      "promotion_code": "",
      "quote_token": "dsafjkdshfjdsjkfah",
      "merchant_order_id": "SC-82"
    }
    
    

##  OtcOrderCreateResponse

OtcOrderCreateResponse

Type | Constraints  
---|---  
object | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | Business code. 0 indicates success.  
message | string | Required |  | Message  
data | OtcOrderCreateData | Optional | required: ["order_id"] | Fiat order creation result  
timestamp | integer | Required |  | Server Unix timestamp in seconds  
  
**data**

OtcOrderCreateData

Fiat order creation result

Type | Constraints  
---|---  
OtcOrderCreateData | required: ["order_id"]  
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "order_id": 0,
        "merchant_order_id": "string",
        "status": "string",
        "client_order_id": "string"
      },
      "timestamp": 0
    }
    
    

##  OtcBankMessageParams

OtcBankMessageParams

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | Effective limit for this restriction.  
      
    
    {
      "limit": 1
    }
    
    

##  OtcOrderCreateData

OtcOrderCreateData

Fiat order creation result

Type | Constraints  
---|---  
object | required: ["order_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | integer(int64) | Required |  | Platform order ID  
merchant_order_id | string | Optional |  | Merchant order ID supplied at creation. Omitted if none was supplied.  
status | string | Optional |  | Order status at creation  
client_order_id | string | Optional |  | Business reference ID, independent of the merchant order ID  
      
    
    {
      "order_id": 0,
      "merchant_order_id": "string",
      "status": "string",
      "client_order_id": "string"
    }
    
    

##  OtcBankQuota

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
owner_uid | string | Optional |  | Original user UID owning the quota; it is not a client-selectable request parameter.  
total_limit | integer | Optional | minimum: 0 | Cumulative bank limit.  
total_occupied_count | integer | Optional | minimum: 0 | Cumulative occupied count, including occupied pending review groups.  
active_limit | integer | Optional | minimum: 0 | Concurrent approved-bank limit.  
active_count | integer | Optional | minimum: 0 | Current number of approved logical bank groups.  
total_remaining | integer | Optional | minimum: 0 | Remaining cumulative capacity.  
active_remaining | integer | Optional | minimum: 0 | Remaining concurrent capacity.  
      
    
    {
      "owner_uid": "string",
      "total_limit": 0,
      "total_occupied_count": 0,
      "active_limit": 0,
      "active_count": 0,
      "total_remaining": 0,
      "active_remaining": 0
    }
    
    

##  OtcBankSupplementSummaryResponse

OtcBankSupplementSummaryResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankSupplementSummaryData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankSupplementSummaryData

Type | Constraints  
---|---  
OtcBankSupplementSummaryData |   
      
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "has_pending": true,
        "count": 1,
        "pending_count": 1,
        "deadline_at": "2027-01-31T00:00:00Z",
        "update_url": "https://example.invalid/otc/bank"
      }
    }
    
    

##  OtcBankListResponse

OtcBankListResponse

Type | Constraints  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["lists"] |   
timestamp | integer | Required |  |   
  
**data**

OtcBankListResult

Type | Constraints  
---|---  
object | required: ["lists"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
lists | array | Required |  | Bank card list  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
total_count | integer | Optional | minimum: 0 | Number of matching current banks.  
  
**data / lists**

Bank card list

Type | Constraints  
---|---  
array |   
  
**data / lists / items**

OtcBankListItem

Type | Constraints  
---|---  
object | required: ["id","bank_account_name","bank_name"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | string | Required |  | Bank card ID (used when placing an order; the synonymous `bank_id` field has been consolidated into `id`)  
bank_account_name | string | Required |  | Bank account name  
bank_name | string | Required |  | Bank name  
bank_country | string | Optional |  | Bank country  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
swift | string | Optional |  | SWIFT code  
remittance_line_number | string | Optional |  | Remittance routing number  
agent_bank_name | string | Optional |  | Correspondent bank name  
agent_bank_swift | string | Optional |  | Correspondent bank SWIFT code  
submit_time | string | Optional |  | Submission time  
update_time | string | Optional |  | Update time  
status | string | Optional |  | String status: 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional |  | Whether it is the default bank card. 1 - Yes, 0 - No  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_country_name | string | Optional |  | Bank country or region name.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
  
**data / lists / items / allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**data / lists / items / allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
      
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "lists": [
          {
            "id": "1001",
            "bank_id": "1001",
            "current_bank_id": "1001",
            "bank_account_name": "Example Person",
            "bank_name": "Example Bank",
            "bank_country": "71",
            "iban": "EXAM********0001",
            "iban_masked": "EXAM********0001",
            "status": "1",
            "is_default": 1,
            "is_same_name_account": 1,
            "is_corporate": 0,
            "compliance_status": "pass",
            "channel_status": "pass",
            "supplement_source": "legacy_rollout",
            "supplement_status": "to_submit",
            "deadline_at": "2027-01-31T00:00:00Z",
            "supplement_overdue": false,
            "cooling_off_remaining_seconds": 0,
            "can_order": true,
            "can_delete": true,
            "allowed_actions": [
              "delete",
              "supplement"
            ]
          }
        ],
        "quota": {
          "owner_uid": "88000001",
          "total_limit": 10,
          "total_occupied_count": 1,
          "active_limit": 5,
          "active_count": 1,
          "total_remaining": 9,
          "active_remaining": 4
        },
        "total_count": 1
      },
      "timestamp": 1797206400
    }
    
    

##  OtcBankCreateResponse

On success, bank_id is an integer. New same-name accounts start with compliance pending, channel approved and status 2. For validation error 71100100, see data.errors.

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required |  | When code=0, contains integer bank_id and integer status. On business failure, returns error_key, errors or other failure context; do not decode it as a successful creation result.  
timestamp | integer | Optional |  |   
  
**data**

OtcBankCreateResult

When code=0, contains integer bank_id and integer status. On business failure, returns error_key, errors or other failure context; do not decode it as a successful creation result.

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | integer(int64) | Optional |  | New bank ID as a JSON integer, consistent across legacy and compliance flows.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
error_key | string | Optional |  | Business error identifier.  
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
  
**data / quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**data / errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**data / errors / additionalProperties**

Type | Constraints  
---|---  
string |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": 1001,
        "status": 1,
        "submission_version": 0,
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "error_key": "string",
        "errors": {
          "property1": "string",
          "property2": "string"
        }
      },
      "timestamp": 0
    }
    
    

##  OtcBankDetailResponse

OtcBankDetailResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankDetailData | Required |  |   
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankDetailData

Type | Constraints  
---|---  
OtcBankDetailData |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "bank_id": "1001",
        "current_bank_id": "1001",
        "bank_account_name": "string",
        "bank_name": "string",
        "bank_country": "string",
        "bank_country_name": "string",
        "bank_address": "string",
        "iban": "string",
        "iban_masked": "string",
        "swift": "string",
        "remittance_line_number": "string",
        "agent_bank_name": "string",
        "agent_bank_swift": "string",
        "status": 1,
        "is_default": 0,
        "is_same_name_account": 0,
        "is_corporate": 0,
        "compliance_status": "pending",
        "channel_status": "pending",
        "channel_pending_reason": "to_authenticate",
        "supplement_status": "none",
        "review_version": 0,
        "submission_version": 0,
        "allowed_actions": [
          "delete"
        ],
        "binding_reason": "string",
        "withdrawal_relationship": "string",
        "bank_materials": {
          "proof_account_opening": [],
          "bank_statement": [],
          "address_proof": [],
          "certificate": [],
          "hk_incorporation_certificate": [],
          "share_holders": [],
          "hk_annual_return": [],
          "passport": [],
          "share_holding_structure": [],
          "additional": []
        },
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "original_bank_id": "1001",
        "active_supplement_bank_id": "1001",
        "replaced_by_bank_id": "1001",
        "compliance_memo": "string",
        "channel_memo": "string",
        "reject_reason": "string",
        "supplement_reject_reason": "string",
        "approved_at": "2026-12-24T08:55:03Z",
        "first_approved_at": "2026-12-24T08:55:03Z",
        "cooling_off_expire_at": "2026-12-24T08:55:03Z",
        "deadline_at": "2026-12-24T08:55:03Z",
        "cooling_off_remaining_seconds": 0,
        "can_order": true,
        "can_delete": true,
        "activation_pending": true,
        "supplement_overdue": true,
        "activation_block_reason": "string",
        "trade_block_reason": "string",
        "supplement_source": "none",
        "lifecycle_reject_reason": "supplement_expired",
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "pending_dependencies": [
          "string"
        ]
      },
      "timestamp": 0
    }
    
    

##  OtcBankSupplementRequest

OtcBankSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

Type | Constraints  
---|---  
object | required: ["original_bank_id","request_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
original_bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Current original bank ID, not the rejected application ID.  
request_id | string | Required | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
      
    
    {
      "original_bank_id": "1001",
      "request_id": "string",
      "material_schema_version": 2,
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true
    }
    
    

##  OtcStableCoinOrderCreateResponse

OtcStableCoinOrderCreateResponse

Type | Constraints  
---|---  
object | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | Business code; 0 indicates success  
message | string | Required |  | Message  
timestamp | integer | Required |  | Server Unix timestamp in seconds  
data | OtcStableCoinOrderCreateData | Optional | required: ["order_id"] | Stablecoin order creation result  
  
**data**

OtcStableCoinOrderCreateData

Stablecoin order creation result

Type | Constraints  
---|---  
OtcStableCoinOrderCreateData | required: ["order_id"]  
      
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0,
      "data": {
        "order_id": 0,
        "merchant_order_id": "string"
      }
    }
    
    

##  OtcOrderDetailResponse

OtcOrderDetailResponse

Type | Constraints  
---|---  
object | required: ["message","code","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
message | string | Required |  |   
code | integer | Required |  |   
data | object | Required | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"] |   
  
**data**

OtcOrderDetail

Type | Constraints  
---|---  
object | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | string | Required |  | Order ID  
uid | string | Required |  | User ID  
type | string | Required |  | Order Type  
fiat_currency | string | Required |  | Fiat currency  
fiat_amount | string | Required |  | Fiat amount  
crypto_currency | string | Required |  | Digital currency  
crypto_amount | string | Required |  | Cryptocurrency amount  
rate | string | Required |  | Exchange rate  
bank_account_name | string | Optional |  | User payment/receiving name  
bank_name | string | Optional |  | User payment/receiving bank name  
bank_country | string | Optional |  | User payment/receiving bank country  
bank_address | string | Optional |  | User payment/receiving bank address  
bank_account_number_iban | string | Optional |  | User payment/receiving bank account number/IBAN  
swift_code | string | Optional |  | User payment/receiving bank SWIFT code  
intermediate_bank_name | string | Optional |  | User payment/receiving intermediary bank name  
intermediary_bank_swift_code | string | Optional |  | User payment/receiving intermediary bank SWIFT code  
gate_bank_account_name | string | Optional |  | Gate beneficiary name, shown for BUY only  
gate_bank_name | string | Optional |  | Gate beneficiary bank name, shown for BUY only  
gate_bank_country | string | Optional |  | Gate beneficiary bank country, shown for BUY only  
gate_bank_address | string | Optional |  | Gate beneficiary bank address, shown for BUY only  
gate_bank_account_number_iban | string | Optional |  | Gate beneficiary bank account number/IBAN, shown for BUY only  
gate_swift_code | string | Optional |  | Gate beneficiary bank SWIFT code, shown for BUY only  
gate_intermediary_bank_name | string | Optional |  | Gate beneficiary intermediary bank name, shown for BUY only  
gate_intermediary_bank_swift_code | string | Optional |  | Gate beneficiary intermediary bank SWIFT code, shown for BUY only  
gate_transfer_remark | string | Optional |  | Transfer remark (mutually exclusive with `gate_reference_code`; empty when a BUY deposit order has a reference code), shown for BUY only  
gate_reference_code | string | Optional |  | Be sure to include the reference code when making the transfer so that your order can be processed promptly. (Mutually exclusive with `gate_transfer_remark`.)  
status | string | Required |  | Status  
create_time | string | Required |  | Created time  
merchant_order_id | string | Optional |  | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted.  
      
    
    {
      "message": "string",
      "code": 0,
      "data": {
        "order_id": "string",
        "uid": "string",
        "type": "string",
        "fiat_currency": "string",
        "fiat_amount": "string",
        "crypto_currency": "string",
        "crypto_amount": "string",
        "rate": "string",
        "bank_account_name": "string",
        "bank_name": "string",
        "bank_country": "string",
        "bank_address": "string",
        "bank_account_number_iban": "string",
        "swift_code": "string",
        "intermediate_bank_name": "string",
        "intermediary_bank_swift_code": "string",
        "gate_bank_account_name": "string",
        "gate_bank_name": "string",
        "gate_bank_country": "string",
        "gate_bank_address": "string",
        "gate_bank_account_number_iban": "string",
        "gate_swift_code": "string",
        "gate_intermediary_bank_name": "string",
        "gate_intermediary_bank_swift_code": "string",
        "gate_transfer_remark": "string",
        "gate_reference_code": "string",
        "status": "string",
        "create_time": "string",
        "merchant_order_id": "string"
      }
    }
    
    

##  OtcBankMaterials

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
object | additionalProperties: false  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional | maxItems: 5 | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional | maxItems: 5 | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional | maxItems: 5 | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional | maxItems: 5 | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional | maxItems: 5 | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional | maxItems: 5 | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional | maxItems: 5 | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional | maxItems: 5 | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional | maxItems: 5 | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**proof_account_opening / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**bank_statement / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**address_proof / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**certificate**

Business activity or company registration certificate, not proof of bank account opening.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**certificate / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**hk_incorporation_certificate / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**share_holders**

Evidence identifying company directors and shareholders.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**share_holders / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**hk_annual_return / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**passport**

Identity documents for directors and shareholders; passports are recommended.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**passport / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**share_holding_structure / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Type | Constraints  
---|---  
array | maxItems: 5  
  
**additional / items**

OtcBankMaterialFile

Type | Constraints  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
      
    
    {
      "proof_account_opening": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "bank_statement": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "address_proof": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "certificate": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "hk_incorporation_certificate": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "share_holders": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "hk_annual_return": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "passport": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "share_holding_structure": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ],
      "additional": [
        {
          "key": "otc_temp/88000001/bank/example-opening.pdf",
          "file_type": "image/jpeg"
        }
      ]
    }
    
    

##  OtcStableCoinOrderCreateData

OtcStableCoinOrderCreateData

Stablecoin order creation result

Type | Constraints  
---|---  
object | required: ["order_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
order_id | integer(int64) | Required |  | Platform order ID  
merchant_order_id | string | Optional |  | Merchant order ID supplied at creation. Omitted if none was supplied.  
      
    
    {
      "order_id": 0,
      "merchant_order_id": "string"
    }
    
    

##  OtcBankComplianceDetail

OtcBankComplianceDetail

Type | Constraints  
---|---  
object | required: ["bank_id","status"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_country_name | string | Optional |  | Bank country or region name.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional | enum: [0,1] | 0=not default; 1=default.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
  
**allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**bank_materials**

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
      
    
    {
      "bank_id": "1001",
      "current_bank_id": "1001",
      "bank_account_name": "string",
      "bank_name": "string",
      "bank_country": "string",
      "bank_country_name": "string",
      "bank_address": "string",
      "iban": "string",
      "iban_masked": "string",
      "swift": "string",
      "remittance_line_number": "string",
      "agent_bank_name": "string",
      "agent_bank_swift": "string",
      "status": 1,
      "is_default": 0,
      "is_same_name_account": 0,
      "is_corporate": 0,
      "compliance_status": "pending",
      "channel_status": "pending",
      "channel_pending_reason": "to_authenticate",
      "supplement_status": "none",
      "review_version": 0,
      "submission_version": 0,
      "allowed_actions": [
        "delete"
      ],
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "quota": {
        "owner_uid": "string",
        "total_limit": 0,
        "total_occupied_count": 0,
        "active_limit": 0,
        "active_count": 0,
        "total_remaining": 0,
        "active_remaining": 0
      },
      "original_bank_id": "1001",
      "active_supplement_bank_id": "1001",
      "replaced_by_bank_id": "1001",
      "compliance_memo": "string",
      "channel_memo": "string",
      "reject_reason": "string",
      "supplement_reject_reason": "string",
      "approved_at": "2026-12-24T08:55:03Z",
      "first_approved_at": "2026-12-24T08:55:03Z",
      "cooling_off_expire_at": "2026-12-24T08:55:03Z",
      "deadline_at": "2026-12-24T08:55:03Z",
      "cooling_off_remaining_seconds": 0,
      "can_order": true,
      "can_delete": true,
      "activation_pending": true,
      "supplement_overdue": true,
      "activation_block_reason": "string",
      "trade_block_reason": "string",
      "supplement_source": "none",
      "lifecycle_reject_reason": "supplement_expired"
    }
    
    

##  OtcStableCoinOrderDetail

OtcStableCoinOrderDetail

Online stablecoin order details with amounts and exchange rate scaled by 10^8

Type | Constraints  
---|---  
object | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
id | integer(int64) | Required |  | Order ID  
uid | integer(int64) | Optional |  | User ID  
trade_no | string | Required |  | Transaction reference number  
source | string | Optional |  | Order Origin  
pay_coin | string | Required |  | Payment currency  
get_coin | string | Required |  | Received currency  
pay_amount | string | Required |  | Payment amount as a string scaled by 10^8  
get_amount | string | Required |  | Receive amount as a string scaled by 10^8  
actual_get_amount | string|null | Optional | nullable: true | Actual amount delivered as a string scaled by 10^8. May be null before delivery.  
rate | string | Required |  | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount.  
status | string | Required | enum: ["PROCESSING","DONE","FAILED"] | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed)  
transfer_status | string|null | Optional | nullable: true | Raw transfer status, such as DONE or TRANSFER_REFUND  
client_order_id | string|null | Optional | nullable: true | Conversion order ID  
paid_time | string|null | Optional | nullable: true | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment.  
create_time | string | Required |  | Creation time in YYYY-MM-DD HH:mm:ss format  
update_time | string|null | Optional | nullable: true | Last update time in YYYY-MM-DD HH:mm:ss format. May be null.  
order_type | string | Required | enum: ["1"] | Order type. Always the string 1 for online orders.  
order_type_text | string | Required | enum: ["Online"] | Order type label. Always Online for online orders.  
merchant_order_id | string | Optional |  | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted.  
      
    
    {
      "id": 0,
      "uid": 0,
      "trade_no": "string",
      "source": "string",
      "pay_coin": "string",
      "get_coin": "string",
      "pay_amount": "string",
      "get_amount": "string",
      "actual_get_amount": "string",
      "rate": "string",
      "status": "PROCESSING",
      "transfer_status": "string",
      "client_order_id": "string",
      "paid_time": "string",
      "create_time": "string",
      "update_time": "string",
      "order_type": "1",
      "order_type_text": "Online",
      "merchant_order_id": "string"
    }
    
    

##  OtcBankSupplementChecklistItem

Supplementary document item

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
description | string | Optional |  | Supplementary document submission description  
code | string | Optional | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional","id_document_front","id_document_back","funds_statement"] | Checklist category: proof_account_opening = proof of bank account opening; bank_statement = bank statements for the last three months; address_proof = proof of address; certificate = business or registration evidence; hk_incorporation_certificate = Hong Kong Certificate of Incorporation; share_holders = director and shareholder evidence; hk_annual_return = Hong Kong NAR1 or NNC1; passport = director and shareholder identity evidence; share_holding_structure = ownership chart; additional = additional evidence; id_document_front = legacy identity document front; id_document_back = legacy identity document back; funds_statement = legacy funds evidence. Do not automatically map the last three legacy categories to compliance categories.  
required | boolean | Optional |  | true=required; false=optional; an omitted field means applicability is unresolved and must not be treated as false.  
scope | string | Optional | enum: ["bank","company","account"] | bank=current bank; company=company; account=account identity.  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | Minimum number of files; null when applicability is unresolved.  
max_files | integer | Optional | enum: [5] | At most 5 files per category.  
min_file_bytes | integer | Optional | enum: [1] | At least 1 byte per file.  
max_file_bytes | integer | Optional | enum: [10485760] | At most 10485760 bytes (10MB) per file.  
allowed_file_types | array | Optional |  | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=reusable; unavailable=not reusable; pending=reuse evidence is pending.  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | Reason for reuse availability or unavailability.  
zh | string | Optional |  | Chinese label for a legacy checklist item  
en | string | Optional |  | English label for a legacy checklist item  
  
**allowed_file_types**

File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.

Type | Constraints  
---|---  
array |   
  
**allowed_file_types / items**

File MIME type, such as application/pdf.

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**reusable_files**

Type | Constraints  
---|---  
array |   
  
**reusable_files / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
      
    
    {
      "description": "string",
      "code": "proof_account_opening",
      "required": true,
      "scope": "bank",
      "min_files": 0,
      "max_files": 5,
      "min_file_bytes": 1,
      "max_file_bytes": 10485760,
      "allowed_file_types": [
        "image/jpeg"
      ],
      "reuse_status": "available",
      "reusable_files": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "reuse_reason": "string",
      "zh": "string",
      "en": "string"
    }
    
    

##  OtcBankRequirementsResponse

OtcBankRequirementsResponse

Type | Constraints  
---|---  
object | required: ["code","message","data"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  | 0=business success; nonzero=business failure. Always inspect code first.  
message | string | Required |  | Message in the current language.  
data | OtcBankRequirementsData | Required |  | bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.  
timestamp | integer | Optional |  | Optional timestamp from compatibility endpoints; not guaranteed for new queries.  
  
**data**

OtcBankRequirementsData

bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.

Type | Constraints  
---|---  
OtcBankRequirementsData |   
      
    
    {
      "code": 0,
      "message": "string",
      "data": {
        "user_type": "personal",
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "items": [
          {}
        ],
        "is_same_name_account": 0,
        "material_rule_version": "string",
        "skip_material_page": true,
        "material_reuse": {
          "available": true,
          "source_bank_id": "1001"
        },
        "agreement": {
          "version": "string",
          "title": "string",
          "content": [],
          "requires_confirmation": true,
          "pending_dependencies": []
        },
        "readiness": {
          "kyc": true,
          "material_rules": true
        },
        "pending_dependencies": [
          "string"
        ],
        "kyc_pending_items": [
          "string"
        ],
        "bank": {
          "bank_id": "1001",
          "current_bank_id": "1001",
          "bank_account_name": "string",
          "bank_name": "string",
          "bank_country": "string",
          "bank_country_name": "string",
          "bank_address": "string",
          "iban": "string",
          "iban_masked": "string",
          "swift": "string",
          "remittance_line_number": "string",
          "agent_bank_name": "string",
          "agent_bank_swift": "string",
          "status": 1,
          "is_default": 0,
          "is_same_name_account": 0,
          "is_corporate": 0,
          "compliance_status": "pending",
          "channel_status": "pending",
          "channel_pending_reason": "to_authenticate",
          "supplement_status": "none",
          "review_version": 0,
          "submission_version": 0,
          "allowed_actions": [],
          "binding_reason": "string",
          "withdrawal_relationship": "string",
          "bank_materials": {},
          "quota": {},
          "original_bank_id": "1001",
          "active_supplement_bank_id": "1001",
          "replaced_by_bank_id": "1001",
          "compliance_memo": "string",
          "channel_memo": "string",
          "reject_reason": "string",
          "supplement_reject_reason": "string",
          "approved_at": "2026-12-24T08:55:03Z",
          "first_approved_at": "2026-12-24T08:55:03Z",
          "cooling_off_expire_at": "2026-12-24T08:55:03Z",
          "deadline_at": "2026-12-24T08:55:03Z",
          "cooling_off_remaining_seconds": 0,
          "can_order": true,
          "can_delete": true,
          "activation_pending": true,
          "supplement_overdue": true,
          "activation_block_reason": "string",
          "trade_block_reason": "string",
          "supplement_source": "none",
          "lifecycle_reject_reason": "supplement_expired"
        },
        "error_key": "string",
        "message_key": "string",
        "message_params": {
          "limit": 1
        },
        "limit": 0,
        "add_bank_permission": {
          "can_add_bank": true,
          "block_reason": "BANK_LIMIT_TOTAL_REACHED",
          "message_key": "string",
          "message_params": {}
        },
        "errors": {
          "property1": "string",
          "property2": "string"
        },
        "current_bank_id": "1001"
      },
      "timestamp": 0
    }
    
    

##  OtcBankCreateRequest

OtcBankCreateRequest

Provide the documents listed in requirements. KYC, country restrictions and limits still apply. Omit liveness_verification_id.

Type | Constraints  
---|---  
object | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_account_name | string | Required |  | Bank account holder name in plain UTF-8.  
bank_name | string | Required |  | Bank name  
bank_country | string | Required |  | Bank country or region identifier.  
bank_address | string | Required |  | Bank address  
iban | string | Required | minLength: 8  
pattern: "^[^*•]{8,}$" | Full account number or IBAN, at least 8 characters; masked values are rejected.  
swift | string | Required |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
  
**bank_materials**

OtcBankMaterials

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterials | additionalProperties: false  
      
    
    {
      "bank_account_name": "string",
      "bank_name": "string",
      "bank_country": "string",
      "bank_address": "string",
      "iban": "stringst",
      "swift": "string",
      "remittance_line_number": "string",
      "agent_bank_name": "string",
      "agent_bank_swift": "string",
      "request_id": "string",
      "material_schema_version": 2,
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true
    }
    
    

##  OtcActionResponse

OtcActionResponse

Type | Constraints  
---|---  
object | required: ["code","message","timestamp"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
      
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    
    

##  OtcBankIdRequest

Type | Constraints  
---|---  
object | required: ["bank_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Required |  | Bank card ID  
      
    
    {
      "bank_id": "string"
    }
    
    

##  OtcBankSupplementSummaryData

OtcBankSupplementSummaryData

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
has_pending | boolean | Optional |  | Whether supplementation currently requires user action.  
count | integer | Optional | minimum: 0 | Number requiring user action.  
pending_count | integer | Optional | minimum: 0 | Compatibility pending count from the same source as count.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
update_url | string|null | Optional | nullable: true | Bank management or supplementation entry; may be empty if not configured.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
  
**message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**pending_dependencies / items**

Type | Constraints  
---|---  
string |   
      
    
    {
      "has_pending": true,
      "count": 1,
      "pending_count": 1,
      "deadline_at": "2027-01-31T00:00:00Z",
      "update_url": "https://example.invalid/otc/bank"
    }
    
    

##  OtcBankMaterialFile

OtcBankMaterialFile

Type | Constraints  
---|---  
object | required: ["key","file_type"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required | minLength: 1 | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL.  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf.  
      
    
    {
      "key": "otc_temp/88000001/bank/example-opening.pdf",
      "file_type": "image/jpeg"
    }
    
    

##  OtcBankEnterpriseSupplementMultipartRequest

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.

Type | Constraints  
---|---  
object | required: ["bank_id"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
uid | string | Optional |  |   
bank_id | string | Required |  |   
certificate | string | Optional |  | Business license / registration certificate file content (multipart file field, binary/Base64)  
share_holders | string | Optional |  | Register of shareholders file content (multipart file field, binary/Base64)  
passport | string | Optional |  | Legal representative / shareholder passport file content (multipart file field, binary/Base64)  
share_holding_structure | string | Optional |  | Ownership structure chart file content (multipart file field, binary/Base64)  
funds_statement | string | Optional |  | Proof-of-funds file content (multipart file field, binary/Base64, optional)  
additional | string | Optional |  | Other supplementary material file content (multipart file field, binary/Base64, optional)  
relationship_proof | string | Optional |  | Optional. JSON string of relationship_proof.  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.  
request_id | string | Optional | minLength: 1  
maxLength: 64 | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.  
material_schema_version | integer | Optional | enum: [2] | 2=categorized material schema.  
binding_reason | string | Optional | maxLength: 500 | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.  
agreement_version | string | Optional | maxLength: 64 | Send agreement.version only when requires_confirmation=true.  
agreement_accepted | boolean | Optional |  | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.  
bank_materials | string | Optional |  | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.  
      
    
    {
      "uid": "string",
      "bank_id": "string",
      "certificate": "string",
      "share_holders": "string",
      "passport": "string",
      "share_holding_structure": "string",
      "funds_statement": "string",
      "additional": "string",
      "relationship_proof": "string",
      "supplement_type": "material_supplement",
      "request_id": "string",
      "material_schema_version": 2,
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "agreement_version": "string",
      "agreement_accepted": true,
      "bank_materials": "{\"bank_statement\":[]}"
    }
    
    

##  OtcUploadPreUploadData

Pre-upload credentials and S3 direct-upload parameters

Type | Constraints  
---|---  
object | required: ["file_key","url","fields","expires_in"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
file_key | string | Required |  | Base64 file path. Pass it unchanged for payment receipts. Decode once for the key in bank_materials and relationship_proof.  
url | string | Required |  | S3 direct upload URL  
fields | OtcUploadPreUploadPolicyFields | Required | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"] | S3 POST Policy signature fields; send unchanged as form-data during direct upload  
expires_in | integer | Required |  | Policy validity period in seconds; currently 5400 (90 minutes); aligns with `expiration` in `fields.Policy`; call this endpoint again after expiry  
      
    
    {
      "file_key": "string",
      "url": "string",
      "fields": {
        "key": "string",
        "Content-Type": "string",
        "X-Amz-Credential": "string",
        "X-Amz-Algorithm": "string",
        "X-Amz-Date": "string",
        "Policy": "string",
        "X-Amz-Signature": "string"
      },
      "expires_in": 0
    }
    
    

##  OtcBankMaterialViews

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
object | additionalProperties: false  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
proof_account_opening | array | Optional |  | Proof of account opening or a bank card photo containing the holder name and account number.  
bank_statement | array | Optional |  | Bank statements for the past three months, separate from proof of account opening.  
address_proof | array | Optional |  | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.  
certificate | array | Optional |  | Business activity or company registration certificate, not proof of bank account opening.  
hk_incorporation_certificate | array | Optional |  | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.  
share_holders | array | Optional |  | Evidence identifying company directors and shareholders.  
hk_annual_return | array | Optional |  | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.  
passport | array | Optional |  | Identity documents for directors and shareholders; passports are recommended.  
share_holding_structure | array | Optional |  | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.  
additional | array | Optional |  | Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
  
**proof_account_opening**

Proof of account opening or a bank card photo containing the holder name and account number.

Type | Constraints  
---|---  
array |   
  
**proof_account_opening / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**bank_statement**

Bank statements for the past three months, separate from proof of account opening.

Type | Constraints  
---|---  
array |   
  
**bank_statement / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**address_proof**

Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.

Type | Constraints  
---|---  
array |   
  
**address_proof / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**certificate**

Business activity or company registration certificate, not proof of bank account opening.

Type | Constraints  
---|---  
array |   
  
**certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**hk_incorporation_certificate**

Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.

Type | Constraints  
---|---  
array |   
  
**hk_incorporation_certificate / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**share_holders**

Evidence identifying company directors and shareholders.

Type | Constraints  
---|---  
array |   
  
**share_holders / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**hk_annual_return**

Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.

Type | Constraints  
---|---  
array |   
  
**hk_annual_return / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**passport**

Identity documents for directors and shareholders; passports are recommended.

Type | Constraints  
---|---  
array |   
  
**passport / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**share_holding_structure**

Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.

Type | Constraints  
---|---  
array |   
  
**share_holding_structure / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
  
**additional**

Additional documents. Historical funds_statement files are displayed here and are not bank statements.

Type | Constraints  
---|---  
array |   
  
**additional / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
      
    
    {
      "proof_account_opening": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "bank_statement": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "address_proof": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "certificate": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "hk_incorporation_certificate": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "share_holders": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "hk_annual_return": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "passport": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "share_holding_structure": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "additional": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ]
    }
    
    

##  OtcBankDetailData

OtcBankDetailData

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Current effective bank ID after a successful replacement.  
bank_account_name | string | Optional |  | Bank account holder name in plain UTF-8.  
bank_name | string | Optional |  | Bank name  
bank_country | string | Optional |  | Bank country or region identifier.  
bank_country_name | string | Optional |  | Bank country or region name.  
bank_address | string | Optional |  | Bank address  
iban | string | Optional |  | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed.  
iban_masked | string | Optional |  | Masked account number, displayed consistently with iban.  
swift | string | Optional |  | Bank SWIFT/BIC.  
remittance_line_number | string|null | Optional | nullable: true | Routing number; may be empty.  
agent_bank_name | string|null | Optional | nullable: true | Intermediary bank name; may be empty.  
agent_bank_swift | string|null | Optional | nullable: true | Intermediary bank SWIFT; may be empty.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
is_default | integer | Optional | enum: [0,1] | 0=not default; 1=default.  
is_same_name_account | integer | Optional | enum: [0,1] | 0=non-same-name; 1=same-name, determined by the server.  
is_corporate | integer | Optional | enum: [0,1] | 0=individual bank; 1=corporate bank.  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | Compliance review: pending=awaiting review; pass=approved; reject=rejected.  
channel_status | string | Optional | enum: ["pending","pass","reject"] | Channel review: pending=awaiting review; pass=approved; reject=rejected.  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=awaiting authentication; reviewing=channel review in progress; null=no applicable detail.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
review_version | integer(int64) | Optional | minimum: 0 | Latest version of the rejected application for resubmission; do not increment it locally.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
allowed_actions | array | Optional |  | Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.  
binding_reason | string | Optional | maxLength: 500 | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable.  
withdrawal_relationship | string | Optional | maxLength: 500 | Withdrawal relationship explanation, at most 500 characters; empty if unavailable.  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
compliance_memo | string|null | Optional | nullable: true | Compliance review notes.  
channel_memo | string|null | Optional | nullable: true | Channel review notes.  
reject_reason | string|null | Optional | nullable: true | Current rejection reason.  
supplement_reject_reason | string|null | Optional | nullable: true | Supplement rejection reason.  
approved_at | string(date-time)|null | Optional | nullable: true | Approval time for the current application. UTC.  
first_approved_at | string(date-time)|null | Optional | nullable: true | First approval time. UTC.  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC.  
deadline_at | string(date-time)|null | Optional | nullable: true | Deadline of an active supplementation campaign; null if not configured. UTC.  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | Remaining cooling-off seconds.  
can_order | boolean | Optional |  | Whether bank lifecycle conditions allow orders; other trading admission checks still apply.  
can_delete | boolean | Optional |  | Whether deletion is currently allowed.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
supplement_overdue | boolean | Optional |  | Whether supplementation is overdue.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=cooling-off period; BANK_SUPPLEMENT_EXPIRED=overdue supplementation; null when not blocked.  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=none; legacy_rollout=historical migration; missing_statement=missing bank statement.  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=rejected for overdue supplementation; otherwise null.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
  
**allowed_actions**

Server-authorized actions: delete=delete; view=details; supplement=supplement; resubmit=resubmit rejection; set_default=set default; bind_new=add a new bank.

Type | Constraints  
---|---  
array |   
  
**allowed_actions / items**

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**bank_materials**

OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.

Type | Constraints  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**pending_dependencies / items**

Type | Constraints  
---|---  
string |   
      
    
    {
      "bank_id": "1001",
      "current_bank_id": "1001",
      "bank_account_name": "string",
      "bank_name": "string",
      "bank_country": "string",
      "bank_country_name": "string",
      "bank_address": "string",
      "iban": "string",
      "iban_masked": "string",
      "swift": "string",
      "remittance_line_number": "string",
      "agent_bank_name": "string",
      "agent_bank_swift": "string",
      "status": 1,
      "is_default": 0,
      "is_same_name_account": 0,
      "is_corporate": 0,
      "compliance_status": "pending",
      "channel_status": "pending",
      "channel_pending_reason": "to_authenticate",
      "supplement_status": "none",
      "review_version": 0,
      "submission_version": 0,
      "allowed_actions": [
        "delete"
      ],
      "binding_reason": "string",
      "withdrawal_relationship": "string",
      "bank_materials": {
        "proof_account_opening": [
          {}
        ],
        "bank_statement": [
          {}
        ],
        "address_proof": [
          {}
        ],
        "certificate": [
          {}
        ],
        "hk_incorporation_certificate": [
          {}
        ],
        "share_holders": [
          {}
        ],
        "hk_annual_return": [
          {}
        ],
        "passport": [
          {}
        ],
        "share_holding_structure": [
          {}
        ],
        "additional": [
          {}
        ]
      },
      "quota": {
        "owner_uid": "string",
        "total_limit": 0,
        "total_occupied_count": 0,
        "active_limit": 0,
        "active_count": 0,
        "total_remaining": 0,
        "active_remaining": 0
      },
      "original_bank_id": "1001",
      "active_supplement_bank_id": "1001",
      "replaced_by_bank_id": "1001",
      "compliance_memo": "string",
      "channel_memo": "string",
      "reject_reason": "string",
      "supplement_reject_reason": "string",
      "approved_at": "2026-12-24T08:55:03Z",
      "first_approved_at": "2026-12-24T08:55:03Z",
      "cooling_off_expire_at": "2026-12-24T08:55:03Z",
      "deadline_at": "2026-12-24T08:55:03Z",
      "cooling_off_remaining_seconds": 0,
      "can_order": true,
      "can_delete": true,
      "activation_pending": true,
      "supplement_overdue": true,
      "activation_block_reason": "string",
      "trade_block_reason": "string",
      "supplement_source": "none",
      "lifecycle_reject_reason": "supplement_expired",
      "error_key": "string",
      "message_key": "string",
      "message_params": {
        "limit": 1
      },
      "limit": 0,
      "add_bank_permission": {
        "can_add_bank": true,
        "block_reason": "BANK_LIMIT_TOTAL_REACHED",
        "message_key": "string",
        "message_params": {
          "limit": 1
        }
      },
      "errors": {
        "property1": "string",
        "property2": "string"
      },
      "pending_dependencies": [
        "string"
      ]
    }
    
    

##  OtcBankMutationData

OtcBankMutationData

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Previous record replaced by an ordinary rejected-bank resubmission.  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=approved; 2=pending; 3=editing; 90=invalid; 99=rejected or an old replaced record; 100=deleted.  
submission_version | integer | Optional | minimum: 0 | Server-side submission round.  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=not required; to_submit=awaiting submission; reviewing=under review; reject=rejected; pass=approved.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
activation_pending | boolean | Optional |  | Whether both reviews passed but quota activation is pending.  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=concurrent capacity is exhausted; null when not blocked.  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | Default bank ID after the operation; null if absent.  
has_default_bank | boolean | Optional |  | Whether a default bank exists after the operation.  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=current bank; application=supplement application; replaced_alias=replaced old bank.  
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
pending_dependencies | array | Optional |  | Dependencies that are not ready.  
  
**quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**errors / additionalProperties**

Type | Constraints  
---|---  
string |   
  
**pending_dependencies**

Dependencies that are not ready.

Type | Constraints  
---|---  
array |   
  
**pending_dependencies / items**

Type | Constraints  
---|---  
string |   
      
    
    {
      "bank_id": "1001",
      "original_bank_id": "1001",
      "current_bank_id": "1001",
      "previous_bank_id": "1001",
      "status": 1,
      "submission_version": 0,
      "supplement_status": "none",
      "quota": {
        "owner_uid": "string",
        "total_limit": 0,
        "total_occupied_count": 0,
        "active_limit": 0,
        "active_count": 0,
        "total_remaining": 0,
        "active_remaining": 0
      },
      "activation_pending": true,
      "activation_block_reason": "string",
      "default_bank_id": "1001",
      "has_default_bank": true,
      "delete_target": "current_bank",
      "error_key": "string",
      "message_key": "string",
      "message_params": {
        "limit": 1
      },
      "limit": 0,
      "add_bank_permission": {
        "can_add_bank": true,
        "block_reason": "BANK_LIMIT_TOTAL_REACHED",
        "message_key": "string",
        "message_params": {
          "limit": 1
        }
      },
      "errors": {
        "property1": "string",
        "property2": "string"
      },
      "pending_dependencies": [
        "string"
      ]
    }
    
    

##  OtcBankReadiness

OtcBankReadiness

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
kyc | boolean | Optional |  | Readiness marker for new KYC dependencies. false does not require API users to perform address-proof or liveness verification.  
material_rules | boolean | Optional |  | Whether the material-rule context is ready; final submission revalidates configuration.  
      
    
    {
      "kyc": true,
      "material_rules": true
    }
    
    

##  OtcBankMaterialViewFile

OtcBankMaterialViewFile

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Optional |  | Controlled reference that may only be submitted within the server-authorized scope.  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted.  
name | string | Optional |  | Material category name.  
file_name | string | Optional |  | Display filename; historical files may use the object basename.  
url | string | Optional |  | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable.  
      
    
    {
      "key": "string",
      "file_type": "image/jpeg",
      "name": "string",
      "file_name": "string",
      "url": "string"
    }
    
    

##  OtcUploadPreUploadPolicyFields

S3 POST Policy signature fields; send unchanged as form-data during direct upload

Type | Constraints  
---|---  
object | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
key | string | Required |  | Plaintext temporary object path, identical to base64_decode(file_key)  
Content-Type | string | Required |  | Must match the decoded content_type from the pre-upload request  
X-Amz-Credential | string | Required |  | AWS temporary credential and scope; submit them unchanged during direct upload  
X-Amz-Algorithm | string | Required |  | AWS signing algorithm; submit it unchanged during direct upload  
X-Amz-Date | string | Required |  | AWS signing timestamp; submit it unchanged during direct upload  
Policy | string | Required |  | Base64-encoded S3 POST Policy; submit it unchanged during direct upload  
X-Amz-Signature | string | Required |  | S3 POST Policy signature; submit it unchanged during direct upload  
      
    
    {
      "key": "string",
      "Content-Type": "string",
      "X-Amz-Credential": "string",
      "X-Amz-Algorithm": "string",
      "X-Amz-Date": "string",
      "Policy": "string",
      "X-Amz-Signature": "string"
    }
    
    

##  OtcBankRequirementsData

OtcBankRequirementsData

bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.

Type | Constraints  
---|---  
object |   
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
user_type | string | Optional | enum: ["personal","enterprise"] | personal=individual; enterprise=enterprise.  
quota | OtcBankQuota | Optional |  | Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.  
items | array | Optional |  |   
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=non-same-name; 1=same-name; null=no holder-name context.  
material_rule_version | string|null | Optional | nullable: true | Current material-rule version. A fallback version does not establish submission readiness.  
skip_material_page | boolean | Optional |  | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false.  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED = account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED = personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING = non-placeholder agreement unavailable.  
kyc_pending_items | array | Optional |  | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | Business error identifier.  
message_key | string | Optional |  | Translation key.  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | Effective limit.  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | Bank ID as a decimal string.  
  
**quota**

OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

Type | Constraints  
---|---  
OtcBankQuota |   
  
**items**

Type | Constraints  
---|---  
array |   
  
**items / items**

OtcBankMaterialRequirement

Type | Constraints  
---|---  
OtcBankMaterialRequirement | required: ["code"]  
  
**material_reuse**

OtcBankMaterialReuse

Type | Constraints  
---|---  
OtcBankMaterialReuse |   
  
**agreement**

OtcBankAgreement

Type | Constraints  
---|---  
OtcBankAgreement |   
  
**readiness**

OtcBankReadiness

Type | Constraints  
---|---  
OtcBankReadiness |   
  
**pending_dependencies**

BANK_ACCOUNT_NAME_CONTEXT_REQUIRED = account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED = personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING = non-placeholder agreement unavailable.

Type | Constraints  
---|---  
array |   
  
**pending_dependencies / items**

Type | Constraints  
---|---  
string |   
  
**kyc_pending_items**

Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness.

Type | Constraints  
---|---  
array |   
  
**kyc_pending_items / items**

Type | Constraints  
---|---  
string |   
  
**bank**

OtcBankComplianceDetail

Type | Constraints  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**message_params**

OtcBankMessageParams

Type | Constraints  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

Type | Constraints  
---|---  
OtcBankAddPermission |   
  
**errors**

Mapping from field paths to errors, such as bank_materials.bank_statement.0.key.

Type | Constraints  
---|---  
object |   
  
**errors / additionalProperties**

Type | Constraints  
---|---  
string |   
      
    
    {
      "user_type": "personal",
      "quota": {
        "owner_uid": "string",
        "total_limit": 0,
        "total_occupied_count": 0,
        "active_limit": 0,
        "active_count": 0,
        "total_remaining": 0,
        "active_remaining": 0
      },
      "items": [
        {
          "code": "proof_account_opening",
          "required": true,
          "scope": "bank",
          "min_files": 0,
          "max_files": 5,
          "min_file_bytes": 1,
          "max_file_bytes": 10485760,
          "allowed_file_types": [],
          "reuse_status": "available",
          "reusable_files": [],
          "reuse_reason": "string"
        }
      ],
      "is_same_name_account": 0,
      "material_rule_version": "string",
      "skip_material_page": true,
      "material_reuse": {
        "available": true,
        "source_bank_id": "1001"
      },
      "agreement": {
        "version": "string",
        "title": "string",
        "content": [
          "string"
        ],
        "requires_confirmation": true,
        "pending_dependencies": [
          "string"
        ]
      },
      "readiness": {
        "kyc": true,
        "material_rules": true
      },
      "pending_dependencies": [
        "string"
      ],
      "kyc_pending_items": [
        "string"
      ],
      "bank": {
        "bank_id": "1001",
        "current_bank_id": "1001",
        "bank_account_name": "string",
        "bank_name": "string",
        "bank_country": "string",
        "bank_country_name": "string",
        "bank_address": "string",
        "iban": "string",
        "iban_masked": "string",
        "swift": "string",
        "remittance_line_number": "string",
        "agent_bank_name": "string",
        "agent_bank_swift": "string",
        "status": 1,
        "is_default": 0,
        "is_same_name_account": 0,
        "is_corporate": 0,
        "compliance_status": "pending",
        "channel_status": "pending",
        "channel_pending_reason": "to_authenticate",
        "supplement_status": "none",
        "review_version": 0,
        "submission_version": 0,
        "allowed_actions": [
          "delete"
        ],
        "binding_reason": "string",
        "withdrawal_relationship": "string",
        "bank_materials": {
          "proof_account_opening": [],
          "bank_statement": [],
          "address_proof": [],
          "certificate": [],
          "hk_incorporation_certificate": [],
          "share_holders": [],
          "hk_annual_return": [],
          "passport": [],
          "share_holding_structure": [],
          "additional": []
        },
        "quota": {
          "owner_uid": "string",
          "total_limit": 0,
          "total_occupied_count": 0,
          "active_limit": 0,
          "active_count": 0,
          "total_remaining": 0,
          "active_remaining": 0
        },
        "original_bank_id": "1001",
        "active_supplement_bank_id": "1001",
        "replaced_by_bank_id": "1001",
        "compliance_memo": "string",
        "channel_memo": "string",
        "reject_reason": "string",
        "supplement_reject_reason": "string",
        "approved_at": "2026-12-24T08:55:03Z",
        "first_approved_at": "2026-12-24T08:55:03Z",
        "cooling_off_expire_at": "2026-12-24T08:55:03Z",
        "deadline_at": "2026-12-24T08:55:03Z",
        "cooling_off_remaining_seconds": 0,
        "can_order": true,
        "can_delete": true,
        "activation_pending": true,
        "supplement_overdue": true,
        "activation_block_reason": "string",
        "trade_block_reason": "string",
        "supplement_source": "none",
        "lifecycle_reject_reason": "supplement_expired"
      },
      "error_key": "string",
      "message_key": "string",
      "message_params": {
        "limit": 1
      },
      "limit": 0,
      "add_bank_permission": {
        "can_add_bank": true,
        "block_reason": "BANK_LIMIT_TOTAL_REACHED",
        "message_key": "string",
        "message_params": {
          "limit": 1
        }
      },
      "errors": {
        "property1": "string",
        "property2": "string"
      },
      "current_bank_id": "1001"
    }
    
    

##  OtcBankMaterialRequirement

OtcBankMaterialRequirement

Type | Constraints  
---|---  
object | required: ["code"]  
  
**Properties**

Name | Type | Required | Constraints | Description  
---|---|---|---|---  
code | string | Required | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional"] | Material category: proof_account_opening=Proof of account opening or a bank card photo containing the holder name and account number.; bank_statement=Bank statements for the past three months, separate from proof of account opening.; address_proof=Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.; certificate=Business activity or company registration certificate, not proof of bank account opening.; hk_incorporation_certificate=Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.; share_holders=Evidence identifying company directors and shareholders.; hk_annual_return=Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.; passport=Identity documents for directors and shareholders; passports are recommended.; share_holding_structure=Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.; additional=Additional documents. Historical funds_statement files are displayed here and are not bank statements.  
required | boolean | Optional |  | true=required; false=optional; an omitted field means applicability is unresolved and must not be treated as false.  
scope | string | Optional | enum: ["bank","company","account"] | bank=current bank; company=company; account=account identity.  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | Minimum number of files; null when applicability is unresolved.  
max_files | integer | Optional | enum: [5] | At most 5 files per category.  
min_file_bytes | integer | Optional | enum: [1] | At least 1 byte per file.  
max_file_bytes | integer | Optional | enum: [10485760] | At most 10485760 bytes (10MB) per file.  
allowed_file_types | array | Optional |  | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=reusable; unavailable=not reusable; pending=reuse evidence is pending.  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | Reason for reuse availability or unavailability.  
  
**allowed_file_types**

File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type.

Type | Constraints  
---|---  
array |   
  
**allowed_file_types / items**

File MIME type, such as application/pdf.

Type | Constraints  
---|---  
string |   
  
**Enumerated Values**

Value  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**reusable_files**

Type | Constraints  
---|---  
array |   
  
**reusable_files / items**

OtcBankMaterialViewFile

Type | Constraints  
---|---  
OtcBankMaterialViewFile |   
      
    
    {
      "code": "proof_account_opening",
      "required": true,
      "scope": "bank",
      "min_files": 0,
      "max_files": 5,
      "min_file_bytes": 1,
      "max_file_bytes": 10485760,
      "allowed_file_types": [
        "image/jpeg"
      ],
      "reuse_status": "available",
      "reusable_files": [
        {
          "key": "string",
          "file_type": "image/jpeg",
          "name": "string",
          "file_name": "string",
          "url": "string"
        }
      ],
      "reuse_reason": "string"
    }