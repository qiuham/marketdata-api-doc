---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/zh_CN/otc
api_type: REST
updated_at: 2026-12-25 19:03:09.982567
---

# OTC

银行卡业务错误以 code 为准，时间均为 UTC。

code | 错误标识 | 处理方式  
---|---|---  
71101801 | BANK_LIMIT_TOTAL_REACHED | 累计绑卡数已达上限。两项额度同时用完时优先返回此码。  
71101802 | BANK_LIMIT_ACTIVE_REACHED | 同时有效的银行卡数已达上限。请先释放名额。  
71101803 | BANK_COOLING_OFF | 冷静期至 data.cooling_off_expire_at，可换卡交易。remaining_seconds 为剩余秒数，duration_hours 为总时长（同名 24、非同名 48 小时）。  
71101804 | BANK_SUPPLEMENT_EXPIRED | 补提逾期或因逾期被拒，请重新绑卡。截止时间 data.deadline_at 可为 null，绑卡链接 update_url 可为空。  
71101805 | BANK_ALREADY_REPLACED | 旧卡已替换。根据 data.current_bank_id（字符串）刷新并重选，勿自动重试。  
71101806 | BANK_COUNTRY_NOT_SUPPORTED | 请选择支持的银行所在国家或地区。  
  
##  法币和稳定币询价🔒 需要认证

POST`/otc/quote`

POST `/otc/quote`

_法币和稳定币询价_

查询法币或稳定币报价，支持 PAY 和 GET。Global 合规开启时，仅在法币询价设置 create_quote_token=1 且交收方式需要银行卡时校验银行卡。bank_id 省略或为 0 时，可校验服务端选取的默认卡。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcQuoteRequest | 是 |   
side | body | string | 是 | PAY：输入支付数量（pay_amount 必传）；GET：输入获得数量（get_amount 必传）  
pay_coin | body | string | 是 | 支付币种，支持币种从 OTC web 询价页查询  
get_coin | body | string | 是 | 获得币种，支持币种从 OTC web 询价页查询  
pay_amount | body | string | 否 | 用户支付币种数量  
get_amount | body | string | 否 | 用户兑换币种数量  
create_quote_token | body | string | 否 | 创建询价token 0:询价预览 1:创建询价token 用于下单  
promotion_code | body | string | 否 | 优惠码  
  
####  请求体结构

法币和稳定币询价请求体

请求体结构类型 | 约束  
---|---  
OtcQuoteRequest | required: ["side","pay_coin","get_coin"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
side | string | Required |  | PAY：输入支付数量（pay_amount 必传）；GET：输入获得数量（get_amount 必传）  
pay_coin | string | Required |  | 支付币种，支持币种从 OTC web 询价页查询  
get_coin | string | Required |  | 获得币种，支持币种从 OTC web 询价页查询  
pay_amount | string | Optional |  | 用户支付币种数量  
get_amount | string | Optional |  | 用户兑换币种数量  
create_quote_token | string | Optional |  | 创建询价token 0:询价预览 1:创建询价token 用于下单  
promotion_code | string | Optional |  | 优惠码  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。需银行卡时可能返回 71101803、71101804、71101805。 | OtcQuoteResponse  
  
### 返回格式

状态码 **200**

OtcQuoteResponse

类型 | 约束  
---|---  
OtcQuoteResponse | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"] |   
timestamp | integer | Required |  | 服务端秒级时间戳  
  
**data**

OtcQuoteResult

类型 | 约束  
---|---  
object | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Required |  | BUY 入金 SELL 出金  
pay_coin | string | Required |  | 支付币种  
get_coin | string | Required |  | 兑换币种  
pay_amount | string | Required |  | 支付金额  
get_amount | string | Required |  | 兑换金额  
rate | string | Required |  | 汇率  
rate_reci | string | Required |  | 汇率倒数  
promotion_code | string | Required |  | 优惠码  
side | string | Required |  | 询价方式  
order_type | string | Required |  | 订单类型 FIAT 法币 /STABLE 稳定币  
quote_token | string | Required |  | 下单时需要用到的询价token  
validity_period | string | Optional |  | 报价有效期（秒）  
refresh_limit | integer | Optional |  | 报价刷新次数限制  
refresh_limit_msg | string | Optional |  | 刷新限制提示文案  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "side": "PAY",
      "pay_coin": "USDT",
      "get_coin": "USD",
      "pay_amount": "30000",
      "get_amount": "30000",
      "create_quote_token": "0",
      "promotion_code": ""
    }
    

> 返回示例

> 200 返回
    
    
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
    

##  法币下单🔒 需要认证

POST`/otc/order/create`

POST `/otc/order/create`

_法币下单_

创建法币订单，支持 BUY 入金和 SELL 出金。 可传入 `merchant_order_id`。商户订单号区分大小写，同一用户的法币订单和稳定币订单分别保证唯一，两类订单可以使用相同单号。省略该字段时沿用原下单流程，显式传入空值或非法字符返回 `10010400`。 网络超时后可按商户订单号查询详情，或使用原单号及相同交易参数重试，包括原 `quote_token` 和金额字符串。已建单时返回首次创建的 `data`，最新状态请查询详情。 `71100049` 表示处理中或请求过于频繁，请稍后查询。换汇确认超时后请使用原单号查询，结果未明时请勿换号重下。在同一订单类型下复用单号并更改交易参数会返回 `71100051`。 需卡时重新校验，换卡后银行信息未变可沿用旧 ID，信息有变须重新选卡询价。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcOrderRequest | 是 |   
type | body | string | 是 | BUY 入金 SELL 出金  
side | body | string | 是 | 询价接口返回的 side（下单校验用）。兼容历史传参 `FIAT`/`CRYPTO` 或 `PAY`/`GET`；新接入请与询价响应保持一致。  
  
crypto_currency | body | string | 是 | 数字货币币种 支持币种从otc web 法币 询价页面查询  
fiat_currency | body | string | 是 | 法币币种 支持币种从otc web 法币询价页面查询  
crypto_amount | body | string | 是 | 数字货币数量  
fiat_amount | body | string | 是 | 法币数量  
promotion_code | body | string | 否 | 优惠码  
quote_token | body | string | 是 | 询价接口返回参数  
bank_id | body | string | 是 | 下单使用的银行卡 ID；请从 `GET /otc/bank/list`返回列表中选取，默认卡对应 `is_default=1`  
receive_type | body | string | 否 | 汇款名义，可选。传入时，请按账户类型选择：  
企业账户：`YOU`（以本公司名义汇款）、`GATE`（以 Gate 名义汇款）、`RECIPIENT`（以收款人名义汇款）或 `VA`（通过虚拟账户汇款）。  
个人账户：`GATE`（以 Gate 名义汇款）、`PERSON`（以本人名义汇款）或 `VA`（通过虚拟账户汇款）。  
  
merchant_order_id | body | string | 否 | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
  
####  详细描述

** side**: 询价接口返回的 side（下单校验用）。兼容历史传参 `FIAT`/`CRYPTO` 或 `PAY`/`GET`；新接入请与询价响应保持一致。  

** receive_type**: 汇款名义，可选。传入时，请按账户类型选择：  
企业账户：`YOU`（以本公司名义汇款）、`GATE`（以 Gate 名义汇款）、`RECIPIENT`（以收款人名义汇款）或 `VA`（通过虚拟账户汇款）。  
个人账户：`GATE`（以 Gate 名义汇款）、`PERSON`（以本人名义汇款）或 `VA`（通过虚拟账户汇款）。  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
receive_type | YOU  
receive_type | GATE  
receive_type | RECIPIENT  
receive_type | PERSON  
receive_type | VA  
  
####  请求体结构

法币下单请求体

请求体结构类型 | 约束  
---|---  
OtcOrderRequest | required: ["type","side","crypto_currency","fiat_currency","crypto_amount","fiat_amount","quote_token","bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Required |  | BUY 入金 SELL 出金  
side | string | Required |  | 询价接口返回的 side（下单校验用）。兼容历史传参 `FIAT`/`CRYPTO` 或 `PAY`/`GET`；新接入请与询价响应保持一致。  
crypto_currency | string | Required |  | 数字货币币种 支持币种从otc web 法币 询价页面查询  
fiat_currency | string | Required |  | 法币币种 支持币种从otc web 法币询价页面查询  
crypto_amount | string | Required |  | 数字货币数量  
fiat_amount | string | Required |  | 法币数量  
promotion_code | string | Optional |  | 优惠码  
quote_token | string | Required |  | 询价接口返回参数  
bank_id | string | Required |  | 下单使用的银行卡 ID；请从 `GET /otc/bank/list`返回列表中选取，默认卡对应 `is_default=1`  
receive_type | string | Optional | enum: ["YOU","GATE","RECIPIENT","PERSON","VA"] | 汇款名义，可选。传入时，请按账户类型选择：  
企业账户：`YOU`（以本公司名义汇款）、`GATE`（以 Gate 名义汇款）、`RECIPIENT`（以收款人名义汇款）或 `VA`（通过虚拟账户汇款）。  
个人账户：`GATE`（以 Gate 名义汇款）、`PERSON`（以本人名义汇款）或 `VA`（通过虚拟账户汇款）。  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。需银行卡时可能返回 71101803、71101804、71101805。 | OtcOrderCreateResponse  
  
### 返回格式

状态码 **200**

OtcOrderCreateResponse

类型 | 约束  
---|---  
OtcOrderCreateResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 业务码，0 表示成功  
message | string | Required |  | 提示信息  
data | OtcOrderCreateData | Optional | required: ["order_id"] | 法币订单创建结果  
timestamp | integer | Required |  | 服务端秒级时间戳  
  
**data**

OtcOrderCreateData

法币订单创建结果

类型 | 约束  
---|---  
OtcOrderCreateData | required: ["order_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | integer(int64) | Required |  | 平台订单 ID  
merchant_order_id | string | Optional |  | 下单时传入的商户订单号，未传时不返回  
status | string | Optional |  | 创建时的订单状态  
client_order_id | string | Optional |  | 业务关联单号，与商户订单号相互独立  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    

> 返回示例

> 200 返回
    
    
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
    

##  稳定币下单🔒 需要认证

POST`/otc/stable_coin/order/create`

POST `/otc/stable_coin/order/create`

_稳定币下单_

创建稳定币订单。`promotion_code` 和 `merchant_order_id` 可选，其余字段必填。 可传入 `merchant_order_id`。商户订单号区分大小写，同一用户的法币订单和稳定币订单分别保证唯一，两类订单可以使用相同单号。省略该字段时沿用原下单流程，显式传入空值或非法字符返回 `10010400`。 网络超时后可按商户订单号查询详情，或使用原单号及相同交易参数重试，包括原 `quote_token` 和金额字符串。已建单时返回首次创建的 `data`，最新状态请查询详情。 `71100049` 表示处理中或请求过于频繁，请稍后查询。结果未明时请勿换号重下。在同一订单类型下复用单号并更改交易参数会返回 `71100051`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcStableCoinOrderRequest | 是 |   
pay_coin | body | string | 是 | 用户支付币种 支持币种 从otc web 稳定币询价页面查询  
get_coin | body | string | 是 | 用户兑换币种 支持币种 从otc web 稳定币询价页面查询  
pay_amount | body | string | 是 | 用户支付币种数量  
get_amount | body | string | 是 | 用户兑换币种数量  
side | body | string | 是 | 询价接口返回的 side（下单校验用）。兼容历史传参 `PAY`/`GET`；新接入请与询价响应保持一致。  
  
promotion_code | body | string | 否 | 优惠码（选填）  
quote_token | body | string | 是 | 询价接口返回参数  
merchant_order_id | body | string | 否 | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
  
####  详细描述

** side**: 询价接口返回的 side（下单校验用）。兼容历史传参 `PAY`/`GET`；新接入请与询价响应保持一致。  

####  请求体结构

稳定币下单请求体

请求体结构类型 | 约束  
---|---  
OtcStableCoinOrderRequest | required: ["pay_coin","get_coin","pay_amount","get_amount","side","quote_token"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
pay_coin | string | Required |  | 用户支付币种 支持币种 从otc web 稳定币询价页面查询  
get_coin | string | Required |  | 用户兑换币种 支持币种 从otc web 稳定币询价页面查询  
pay_amount | string | Required |  | 用户支付币种数量  
get_amount | string | Required |  | 用户兑换币种数量  
side | string | Required |  | 询价接口返回的 side（下单校验用）。兼容历史传参 `PAY`/`GET`；新接入请与询价响应保持一致。  
promotion_code | string | Optional |  | 优惠码（选填）  
quote_token | string | Required |  | 询价接口返回参数  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 稳定币订单创建成功 | OtcStableCoinOrderCreateResponse  
  
### 返回格式

状态码 **200**

OtcStableCoinOrderCreateResponse

类型 | 约束  
---|---  
OtcStableCoinOrderCreateResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 业务码，0 成功  
message | string | Required |  | 提示信息  
timestamp | integer | Required |  | 服务端秒级时间戳  
data | OtcStableCoinOrderCreateData | Optional | required: ["order_id"] | 稳定币订单创建结果  
  
**data**

OtcStableCoinOrderCreateData

稳定币订单创建结果

类型 | 约束  
---|---  
OtcStableCoinOrderCreateData | required: ["order_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | integer(int64) | Required |  | 平台订单 ID  
merchant_order_id | string | Optional |  | 下单时传入的商户订单号，未传时不返回  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "pay_coin": "USDT",
      "get_coin": "USDC",
      "pay_amount": "1000",
      "get_amount": "999",
      "side": "PAY",
      "quote_token": "YOUR_QUOTE_TOKEN",
      "merchant_order_id": "SC-82"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "code": 0,
      "message": "success",
      "data": {
        "order_id": 82,
        "merchant_order_id": "SC-82"
      },
      "timestamp": 1752051076
    }
    

##  获取用户银行卡列表🔒 需要认证

GET`/otc/bank/list`

GET `/otc/bank/list`

_获取用户银行卡列表_

获取用户银行卡列表，用于下单时选择银行卡。 列表包含审核状态、可用操作和额度。查看附件请查询银行卡详情。 可按完整 IBAN 或银行名称筛选。两项同时传入时需全部匹配。空白值不参与筛选，无匹配时返回空数组 `data.lists`。 可用 `is_same_name_account` 筛选同名或非同名银行卡。 **默认卡** ：以列表项字段 `is_default`（1=默认）为准，无需再调用已弃用的「默认银行卡」单独接口。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
iban | 请求参数 | string | 否 | 完整 IBAN，忽略空白字符和大小写，输入最多 128 字节  
bank_name | 请求参数 | string | 否 | 银行名称包含的文字，忽略首尾空白和大小写，最多 255 个字符  
is_same_name_account | 请求参数 | integer | 否 | 0=仅非同名；1=仅同名；省略为全部  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
is_same_name_account | 0  
is_same_name_account | 1  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | OtcBankListResponse  
  
### 返回格式

状态码 **200**

OtcBankListResponse

类型 | 约束  
---|---  
OtcBankListResponse | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["lists"] |   
timestamp | integer | Required |  |   
  
**data**

OtcBankListResult

类型 | 约束  
---|---  
object | required: ["lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
lists | array | Required |  | 银行卡列表  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
total_count | integer | Optional | minimum: 0 | 符合条件的当前卡数量  
  
**data / lists**

银行卡列表

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcBankListItem

类型 | 约束  
---|---  
object | required: ["id","bank_account_name","bank_name"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required |  | 银行卡 ID（下单时使用；与 `bank_id` 同义字段已收敛为 `id`）  
bank_account_name | string | Required |  | 银行账户名称  
bank_name | string | Required |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
swift | string | Optional |  | SWIFT代码  
remittance_line_number | string | Optional |  | 汇款路线号  
agent_bank_name | string | Optional |  | 代理银行名称  
agent_bank_swift | string | Optional |  | 代理银行SWIFT代码  
submit_time | string | Optional |  | 提交时间  
update_time | string | Optional |  | 更新时间  
status | string | Optional |  | 字符串状态：1=通过；2=待审；3=编辑中；90=无效；99=拒绝或旧替换记录；100=删除  
is_default | integer | Optional |  | 是否默认银行卡 1是 0否  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
  
**data / lists / items / allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**data / lists / items / allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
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
    

##  创建银行卡🔒 需要认证

POST`/otc/bank/create`

POST `/otc/bank/create`

_创建银行卡_

同名卡需开户证明和近三个月流水。API 新绑无需地址证明或活体认证。协议占位且无需确认时可省略协议字段。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankCreateRequest | 是 |   
bank_account_name | body | string | 是 | 银行户名，明文 UTF-8  
bank_name | body | string | 是 | 银行名称  
bank_country | body | string | 是 | 银行所在国家或地区编号  
bank_address | body | string | 是 | 银行地址  
iban | body | string | 是 | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | body | string | 是 | 银行 SWIFT/BIC  
remittance_line_number | body | string|null | 否 | Routing Number，可为空  
agent_bank_name | body | string|null | 否 | 中间行名称，可为空  
agent_bank_swift | body | string|null | 否 | 中间行 SWIFT，可为空  
request_id | body | string | 否 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | body | integer | 否 | 2=分类材料协议  
bank_materials | body | OtcBankMaterials | 否 | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
» proof_account_opening | body | array | 否 | 银行开户证明或包含户名和账号的银行卡照片  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» bank_statement | body | array | 否 | 近三个月银行流水；独立于开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» address_proof | body | array | 否 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» certificate | body | array | 否 | 企业经营活动或注册证明，不是银行开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_incorporation_certificate | body | array | 否 | 香港公司注册证书 CI；按适用材料规则要求  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holders | body | array | 否 | 董事和股东信息证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_annual_return | body | array | 否 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» passport | body | array | 否 | 董事和股东身份证明，建议护照  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holding_structure | body | array | 否 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» additional | body | array | 否 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
binding_reason | body | string | 否 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | body | string | 否 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | body | string | 否 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | body | boolean | 否 | 仅需确认且用户明确同意后传 true，否则省略  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  请求体结构

**application/json**

OtcBankCreateRequest

按 requirements 提供材料。仍校验 KYC、限制国和额度，无需传 liveness_verification_id。

请求体结构类型 | 约束  
---|---  
OtcBankCreateRequest | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_account_name | string | Required |  | 银行户名，明文 UTF-8  
bank_name | string | Required |  | 银行名称  
bank_country | string | Required |  | 银行所在国家或地区编号  
bank_address | string | Required |  | 银行地址  
iban | string | Required | minLength: 8  
pattern: "^[^*•]{8,}$" | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | string | Required |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

请求体结构类型 | 约束  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holders**

董事和股东信息证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / passport**

董事和股东身份证明，建议护照

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**multipart/form-data**

创建银行卡的表单请求。合规流程将 bank_materials 作为 JSON 对象字符串放在单个表单字段中。旧流程如需提交开户证明，选择 documentation_file 直传，或同时提交预上传凭据 documentation_file_key 和 file_type。API 新绑豁免地址证明和活体。

请求体结构类型 | 约束  
---|---  
OtcBankCreateMultipartRequest | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_account_name | string | Required |  | 银行户名，明文 UTF-8  
bank_name | string | Required |  |   
bank_country | string | Required |  |   
bank_address | string | Required |  |   
iban | string | Required |  |   
swift | string | Required |  |   
remittance_line_number | string | Optional |  |   
agent_bank_name | string | Optional |  |   
agent_bank_swift | string | Optional |  |   
documentation_file | string | Optional |  | multipart 直传方式；与 documentation_file_key 二选一  
documentation_file_key | string | Optional |  | 预上传方式；pre_upload 返回的 file_key（明文或 base64 均可识别）  
file_type | string | Optional |  | 使用 documentation_file_key 时必填；明文 MIME 或其 base64  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | string | Optional |  | 分类材料 JSON 对象文本，文件项为 key/file_type；空对象不等于清空全部  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。额度已满返回 71101801 或 71101802，银行所在地区不支持返回 71101806。 | OtcBankCreateResponse  
  
### 返回格式

状态码 **200**

成功时 bank_id 为整数。同名新卡默认合规待审、渠道通过，总状态为 2。字段校验失败返回 71100100，详见 data.errors。

类型 | 约束  
---|---  
OtcBankCreateResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required |  | code=0 时包含整数 bank_id 和整数 status；业务失败时返回 error_key、errors 或其他错误上下文，不能按成功字段解码。  
timestamp | integer | Optional |  |   
  
**data**

OtcBankCreateResult

code=0 时包含整数 bank_id 和整数 status；业务失败时返回 error_key、errors 或其他错误上下文，不能按成功字段解码。

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | integer(int64) | Optional |  | 新绑银行卡 ID，JSON 整数；旧流程与合规流程一致  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
error_key | string | Optional |  | 业务错误标识  
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    
    

> 返回示例

> 成功时 code 为 0。额度已满返回 71101801 或 71101802，银行所在地区不支持返回 71101806。
    
    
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
    

##  删除银行卡🔒 需要认证

POST`/otc/bank/delete`

POST `/otc/bank/delete`

_删除银行卡_

按 allowed_actions 删除银行卡，默认卡也可删除。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankIdRequest | 是 |   
bank_id | body | string | 是 | 银行卡 ID  
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
OtcBankIdRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required |  | 银行卡 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。删除已替换的旧卡返回 71101805。 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "bank_id": "string"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    

##  设置默认银行卡🔒 需要认证

POST`/otc/bank/set_default`

POST `/otc/bank/set_default`

_设置默认银行卡_

将 allowed_actions 包含 set_default 的银行卡设为默认卡。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankIdRequest | 是 |   
bank_id | body | string | 是 | 银行卡 ID  
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
OtcBankIdRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required |  | 银行卡 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 设置成功 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "bank_id": "string"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    

##  查询银行卡待补充资料清单🔒 需要认证

GET`/otc/bank/bank_supplement_checklist`

GET `/otc/bank/bank_supplement_checklist`

_查询银行卡待补充资料清单_

按原卡 bank_id 查询待补材料。根据 user_type 选择个人或企业补件接口。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
bank_id | 请求参数 | string | 是 | 当前原卡的银行卡 ID，取自银行卡列表中的 id。  
supplement_type | 请求参数 | string | 否 |   
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。合规补提逾期返回 71101804。 | OtcBankSupplementChecklistResponse  
  
### 返回格式

状态码 **200**

OtcBankSupplementChecklistResponse

类型 | 约束  
---|---  
OtcBankSupplementChecklistResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["user_type","items"] |   
timestamp | integer | Optional |  |   
  
**data**

类型 | 约束  
---|---  
object | required: ["user_type","items"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_type | string | Required | enum: ["personal","enterprise"] | personal=个人；enterprise=企业  
items | array | Required |  |   
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=非同名；1=同名；null=尚无户名上下文  
material_rule_version | string|null | Optional | nullable: true | 当前材料规则版本；占位版本不代表最终可提交  
skip_material_page | boolean | Optional |  | 是否可跳过材料填写。企业非同名卡即使复用材料，仍需填写两项说明，此值为 false。  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | 未就绪依赖；items=[] 不代表无需材料  
kyc_pending_items | array | Optional |  | 新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
**data / items**

类型 | 约束  
---|---  
array |   
  
**data / items / items**

待补充资料项

类型 | 约束  
---|---  
OtcBankSupplementChecklistItem |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
description | string | Optional |  | 提交补件描述  
code | string | Optional | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional","id_document_front","id_document_back","funds_statement"] | 清单分类：proof_account_opening=银行开户证明；bank_statement=近三个月银行流水；address_proof=地址证明；certificate=企业经营或注册证明；hk_incorporation_certificate=香港注册证书 CI；share_holders=董事及股东证明；hk_annual_return=香港年报 NAR1 或成立表 NNC1；passport=董事及股东身份证明；share_holding_structure=股权结构图；additional=附加材料；id_document_front=旧身份证明正面；id_document_back=旧身份证明背面；funds_statement=旧资金证明。后三项普通补件分类不得自动映射为合规分类。  
required | boolean | Optional |  | true=本次必填；false=选填；字段省略=适用条件未确定，不能按 false 推断  
scope | string | Optional | enum: ["bank","company","account"] | bank=当前银行卡；company=公司；account=账户身份  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | 最少文件数量；条件未定为 null  
max_files | integer | Optional | enum: [5] | 每类最多 5 份  
min_file_bytes | integer | Optional | enum: [1] | 单文件至少 1 字节  
max_file_bytes | integer | Optional | enum: [10485760] | 单文件最多 10485760 字节，即 10MB  
allowed_file_types | array | Optional |  | 当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=可沿用；unavailable=不可沿用；pending=复用证据待定  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | 材料沿用或不可复用原因，供展示参考  
zh | string | Optional |  | 普通补件资料项的中文名称  
en | string | Optional |  | 普通补件资料项的英文名称  
  
**data / items / items / allowed_file_types**

当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。

类型 | 约束  
---|---  
array |   
  
**data / items / items / allowed_file_types / items**

文件 MIME 类型，例如 application/pdf。

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**data / items / items / reusable_files**

类型 | 约束  
---|---  
array |   
  
**data / items / items / reusable_files / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / material_reuse**

OtcBankMaterialReuse

类型 | 约束  
---|---  
OtcBankMaterialReuse |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
available | boolean | Optional |  | 同一用户、主体和公司户名下，已批准且符合当前要求的资料可复用。渠道仍需审核。  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 复用来源卡 ID；无来源为 null  
  
**data / agreement**

OtcBankAgreement

类型 | 约束  
---|---  
OtcBankAgreement |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
version | string|null | Optional | nullable: true | 无适用协议时为 null。corporate-declaration-placeholder-v1 缺少文案时，绑卡和补提均可省略协议字段。  
title | string | Optional |  | 当前语言的协议标题；未配置或翻译不完整时为空  
content | array | Optional |  | 协议正文段落，按顺序展示；空数组不能当成已展示协议  
requires_confirmation | boolean|null | Optional | nullable: true | true 表示须明确同意当前协议。false 表示当前不可确认，请检查 pending_dependencies 区分可省略协议字段的占位协议和未就绪的正式协议。null 表示无适用协议。  
pending_dependencies | array | Optional |  | 占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。  
  
**data / agreement / content**

协议正文段落，按顺序展示；空数组不能当成已展示协议

类型 | 约束  
---|---  
array |   
  
**data / agreement / content / items**

类型 | 约束  
---|---  
string |   
  
**data / agreement / pending_dependencies**

占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。

类型 | 约束  
---|---  
array |   
  
**data / agreement / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**data / readiness**

OtcBankReadiness

类型 | 约束  
---|---  
OtcBankReadiness |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
kyc | boolean | Optional |  | 新增 KYC 依赖的就绪占位；false 不表示 API 用户必须做地址证明或活体  
material_rules | boolean | Optional |  | 材料规则上下文是否已就绪；最终提交仍会重新校验配置  
  
**data / pending_dependencies**

未就绪依赖；items=[] 不代表无需材料

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**data / kyc_pending_items**

新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免

类型 | 约束  
---|---  
array |   
  
**data / kyc_pending_items / items**

类型 | 约束  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

类型 | 约束  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
is_default | integer | Optional | enum: [0,1] | 0=非默认；1=默认  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
  
**data / bank / allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**data / bank / allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank / bank_materials**

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional |  | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional |  | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional |  | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional |  | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional |  | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional |  | 董事和股东信息证明  
hk_annual_return | array | Optional |  | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional |  | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional |  | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional |  | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**data / bank / bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / address_proof / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / share_holders**

董事和股东信息证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / share_holders / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / passport**

董事和股东身份证明，建议护照

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / passport / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / additional / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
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
          "approved_at": "2026-12-24T08:54:54Z",
          "first_approved_at": "2026-12-24T08:54:54Z",
          "cooling_off_expire_at": "2026-12-24T08:54:54Z",
          "deadline_at": "2026-12-24T08:54:54Z",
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
    

##  提交银行卡补充材料（个人）🔒 需要认证

POST`/otc/bank/personal/bank_supplement`

POST `/otc/bank/personal/bank_supplement`

_提交银行卡补充材料（个人）_

按清单提交个人银行卡材料。普通补件用 relationship_proof，合规补提用 bank_materials。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankLegacyComplianceSupplementRequest | 是 |   
request_id | body | string | 否 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | body | integer | 否 | 2=分类材料协议  
bank_materials | body | OtcBankMaterials | 否 | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
» proof_account_opening | body | array | 否 | 银行开户证明或包含户名和账号的银行卡照片  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» bank_statement | body | array | 否 | 近三个月银行流水；独立于开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» address_proof | body | array | 否 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» certificate | body | array | 否 | 企业经营活动或注册证明，不是银行开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_incorporation_certificate | body | array | 否 | 香港公司注册证书 CI；按适用材料规则要求  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holders | body | array | 否 | 董事和股东信息证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_annual_return | body | array | 否 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» passport | body | array | 否 | 董事和股东身份证明，建议护照  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holding_structure | body | array | 否 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» additional | body | array | 否 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
binding_reason | body | string | 否 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | body | string | 否 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | body | string | 否 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | body | boolean | 否 | 仅需确认且用户明确同意后传 true，否则省略  
bank_id | body | integer(int64) | 是 | 当前原卡 ID；不是被拒绝子申请 ID。multipart 表单使用十进制字符串。  
supplement_type | body | string | 否 | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
####  请求体结构

**application/json**

OtcBankLegacyComplianceSupplementRequest

仅补资料，银行基础信息只读；必须省略户名、IBAN 和其他银行字段。

请求体结构类型 | 约束  
---|---  
OtcBankLegacyComplianceSupplementRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_id | integer(int64) | Required | minimum: 1 | 当前原卡 ID；不是被拒绝子申请 ID。multipart 表单使用十进制字符串。  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

请求体结构类型 | 约束  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holders**

董事和股东信息证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / passport**

董事和股东身份证明，建议护照

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**multipart/form-data**

普通补件保留下述旧文件字段或 relationship_proof；合规补提按动态清单选择材料，不要求提交旧分类。bank_materials 为 JSON 对象字符串，可省略或传 {} 沿用原材料；文件直传按分类名或分类名[] 命名，每类总数最多 5。

请求体结构类型 | 约束  
---|---  
OtcBankPersonalSupplementMultipartRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required |  |   
id_document_front | string | Optional |  | 身份证明正面文件内容（multipart 文件字段，二进制/Base64）  
id_document_back | string | Optional |  | 身份证明背面文件内容（multipart 文件字段，二进制/Base64）  
address_proof | string | Optional |  | 地址证明文件内容（multipart 文件字段，二进制/Base64）  
relationship_proof | string | Optional |  | 可选，relationship_proof 的 JSON 字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_materials | string | Optional |  | 合规分类材料的 JSON 对象字符串；分类、文件引用与空数组含义同 OtcBankMaterials。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。合规补提逾期返回 71101804。 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    
    

> 返回示例

> 成功时 code 为 0。合规补提逾期返回 71101804。
    
    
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
    

##  提交银行卡补充材料（企业）🔒 需要认证

POST`/otc/bank/enterprise/bank_supplement`

POST `/otc/bank/enterprise/bank_supplement`

_提交银行卡补充材料（企业）_

按清单提交企业银行卡材料。普通补件用 relationship_proof，合规补提用 bank_materials。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankLegacyComplianceSupplementRequest | 是 |   
request_id | body | string | 否 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | body | integer | 否 | 2=分类材料协议  
bank_materials | body | OtcBankMaterials | 否 | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
» proof_account_opening | body | array | 否 | 银行开户证明或包含户名和账号的银行卡照片  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» bank_statement | body | array | 否 | 近三个月银行流水；独立于开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» address_proof | body | array | 否 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» certificate | body | array | 否 | 企业经营活动或注册证明，不是银行开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_incorporation_certificate | body | array | 否 | 香港公司注册证书 CI；按适用材料规则要求  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holders | body | array | 否 | 董事和股东信息证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_annual_return | body | array | 否 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» passport | body | array | 否 | 董事和股东身份证明，建议护照  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holding_structure | body | array | 否 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» additional | body | array | 否 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
binding_reason | body | string | 否 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | body | string | 否 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | body | string | 否 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | body | boolean | 否 | 仅需确认且用户明确同意后传 true，否则省略  
bank_id | body | integer(int64) | 是 | 当前原卡 ID；不是被拒绝子申请 ID。multipart 表单使用十进制字符串。  
supplement_type | body | string | 否 | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
supplement_type | material_supplement  
supplement_type | compliance_supplement  
  
####  请求体结构

**application/json**

OtcBankLegacyComplianceSupplementRequest

仅补资料，银行基础信息只读；必须省略户名、IBAN 和其他银行字段。

请求体结构类型 | 约束  
---|---  
OtcBankLegacyComplianceSupplementRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_id | integer(int64) | Required | minimum: 1 | 当前原卡 ID；不是被拒绝子申请 ID。multipart 表单使用十进制字符串。  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

请求体结构类型 | 约束  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holders**

董事和股东信息证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / passport**

董事和股东身份证明，建议护照

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**multipart/form-data**

普通补件保留下述旧文件字段或 relationship_proof；合规补提按动态清单选择材料，不要求提交旧分类。bank_materials 为 JSON 对象字符串，可省略或传 {} 沿用原材料；文件直传按分类名或分类名[] 命名，每类总数最多 5。

请求体结构类型 | 约束  
---|---  
OtcBankEnterpriseSupplementMultipartRequest | required: ["bank_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
uid | string | Optional |  |   
bank_id | string | Required |  |   
certificate | string | Optional |  | 营业执照/注册证书文件内容（multipart 文件字段，二进制/Base64）  
share_holders | string | Optional |  | 股东名册文件内容（multipart 文件字段，二进制/Base64）  
passport | string | Optional |  | 法人/股东护照文件内容（multipart 文件字段，二进制/Base64）  
share_holding_structure | string | Optional |  | 股权结构图文件内容（multipart 文件字段，二进制/Base64）  
funds_statement | string | Optional |  | 资金证明文件内容（multipart 文件字段，二进制/Base64，可选）  
additional | string | Optional |  | 其他补充材料文件内容（multipart 文件字段，二进制/Base64，可选）  
relationship_proof | string | Optional |  | 可选，relationship_proof 的 JSON 字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_materials | string | Optional |  | 合规分类材料的 JSON 对象字符串；分类、文件引用与空数组含义同 OtcBankMaterials。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。合规补提逾期返回 71101804。 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    
    

> 返回示例

> 成功时 code 为 0。合规补提逾期返回 71101804。
    
    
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
    

##  查询银行卡合规材料和额度🔒 需要认证

GET`/otc/bank/requirements`

GET `/otc/bank/requirements`

_查询银行卡合规材料和额度_

新增银行卡时，先不传参数查询额度。此时 data.items 为空不表示免交材料。再传明文 UTF-8 户名 bank_account_name 查询材料和协议。补提时传原卡 bank_id，可同时查看已有资料。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
bank_id | 请求参数 | string | 否 | 新增银行卡时省略。补提时传当前原卡的 ID。  
bank_account_name | 请求参数 | string | 否 | 当前户名，使用明文 UTF-8。仅查新增额度时省略。重提被拒申请时，如需更改户名，可同时传入 bank_id 和新户名。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。新增额度已满返回 71101801 或 71101802，查询已有卡不受此限制。 | OtcBankRequirementsResponse  
  
### 返回格式

状态码 **200**

OtcBankRequirementsResponse

类型 | 约束  
---|---  
OtcBankRequirementsResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankRequirementsData | Required |  | 传 bank_id 时可返回 bank。历史 funds_statement 回显在 additional，已提交的同类资料优先，包括空数组。  
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankRequirementsData

传 bank_id 时可返回 bank。历史 funds_statement 回显在 additional，已提交的同类资料优先，包括空数组。

类型 | 约束  
---|---  
OtcBankRequirementsData |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_type | string | Optional | enum: ["personal","enterprise"] | personal=个人；enterprise=企业  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
items | array | Optional |  |   
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=非同名；1=同名；null=尚无户名上下文  
material_rule_version | string|null | Optional | nullable: true | 当前材料规则版本；占位版本不代表最终可提交  
skip_material_page | boolean | Optional |  | 是否可跳过材料填写。企业非同名卡即使复用材料，仍需填写两项说明，此值为 false。  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED=缺少户名，NON_SAME_NAME_PERSONAL_NOT_SUPPORTED=个人仅限同名卡，BANK_AGREEMENT_CONTENT_PENDING=正式协议未就绪。  
kyc_pending_items | array | Optional |  | 新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / items**

类型 | 约束  
---|---  
array |   
  
**data / items / items**

OtcBankMaterialRequirement

类型 | 约束  
---|---  
OtcBankMaterialRequirement | required: ["code"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | string | Required | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional"] | 材料分类：proof_account_opening=银行开户证明或包含户名和账号的银行卡照片；bank_statement=近三个月银行流水；独立于开户证明；address_proof=地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类；certificate=企业经营活动或注册证明，不是银行开户证明；hk_incorporation_certificate=香港公司注册证书 CI；按适用材料规则要求；share_holders=董事和股东信息证明；hk_annual_return=香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用；passport=董事和股东身份证明，建议护照；share_holding_structure=股权结构图，需董事签字、公章及适用的最终受益人信息；additional=其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
required | boolean | Optional |  | true=本次必填；false=选填；字段省略=适用条件未确定，不能按 false 推断  
scope | string | Optional | enum: ["bank","company","account"] | bank=当前银行卡；company=公司；account=账户身份  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | 最少文件数量；条件未定为 null  
max_files | integer | Optional | enum: [5] | 每类最多 5 份  
min_file_bytes | integer | Optional | enum: [1] | 单文件至少 1 字节  
max_file_bytes | integer | Optional | enum: [10485760] | 单文件最多 10485760 字节，即 10MB  
allowed_file_types | array | Optional |  | 当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=可沿用；unavailable=不可沿用；pending=复用证据待定  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | 材料沿用或不可复用原因，供展示参考  
  
**data / items / items / allowed_file_types**

当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。

类型 | 约束  
---|---  
array |   
  
**data / items / items / allowed_file_types / items**

文件 MIME 类型，例如 application/pdf。

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**data / items / items / reusable_files**

类型 | 约束  
---|---  
array |   
  
**data / items / items / reusable_files / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / material_reuse**

OtcBankMaterialReuse

类型 | 约束  
---|---  
OtcBankMaterialReuse |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
available | boolean | Optional |  | 同一用户、主体和公司户名下，已批准且符合当前要求的资料可复用。渠道仍需审核。  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 复用来源卡 ID；无来源为 null  
  
**data / agreement**

OtcBankAgreement

类型 | 约束  
---|---  
OtcBankAgreement |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
version | string|null | Optional | nullable: true | 无适用协议时为 null。corporate-declaration-placeholder-v1 缺少文案时，绑卡和补提均可省略协议字段。  
title | string | Optional |  | 当前语言的协议标题；未配置或翻译不完整时为空  
content | array | Optional |  | 协议正文段落，按顺序展示；空数组不能当成已展示协议  
requires_confirmation | boolean|null | Optional | nullable: true | true 表示须明确同意当前协议。false 表示当前不可确认，请检查 pending_dependencies 区分可省略协议字段的占位协议和未就绪的正式协议。null 表示无适用协议。  
pending_dependencies | array | Optional |  | 占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。  
  
**data / agreement / content**

协议正文段落，按顺序展示；空数组不能当成已展示协议

类型 | 约束  
---|---  
array |   
  
**data / agreement / content / items**

类型 | 约束  
---|---  
string |   
  
**data / agreement / pending_dependencies**

占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。

类型 | 约束  
---|---  
array |   
  
**data / agreement / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**data / readiness**

OtcBankReadiness

类型 | 约束  
---|---  
OtcBankReadiness |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
kyc | boolean | Optional |  | 新增 KYC 依赖的就绪占位；false 不表示 API 用户必须做地址证明或活体  
material_rules | boolean | Optional |  | 材料规则上下文是否已就绪；最终提交仍会重新校验配置  
  
**data / pending_dependencies**

BANK_ACCOUNT_NAME_CONTEXT_REQUIRED=缺少户名，NON_SAME_NAME_PERSONAL_NOT_SUPPORTED=个人仅限同名卡，BANK_AGREEMENT_CONTENT_PENDING=正式协议未就绪。

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**data / kyc_pending_items**

新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免

类型 | 约束  
---|---  
array |   
  
**data / kyc_pending_items / items**

类型 | 约束  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

类型 | 约束  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
is_default | integer | Optional | enum: [0,1] | 0=非默认；1=默认  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
  
**data / bank / allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**data / bank / allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank / bank_materials**

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional |  | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional |  | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional |  | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional |  | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional |  | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional |  | 董事和股东信息证明  
hk_annual_return | array | Optional |  | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional |  | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional |  | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional |  | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**data / bank / bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / address_proof / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / share_holders**

董事和股东信息证明

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / share_holders / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / passport**

董事和股东身份证明，建议护照

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / passport / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

类型 | 约束  
---|---  
array |   
  
**data / bank / bank_materials / additional / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 成功时 code 为 0。新增额度已满返回 71101801 或 71101802，查询已有卡不受此限制。
    
    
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
    

##  查询银行卡详情和分类材料🔒 需要认证

GET`/otc/bank/detail`

GET `/otc/bank/detail`

_查询银行卡详情和分类材料_

查询银行卡详情和分类附件。银行卡信息直接返回在 data 中。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
bank_id | 请求参数 | string | 是 | 要查询的银行卡 ID，取自银行卡列表中的 id。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | OTC 业务响应，先判断 code；HTTP 200 不等于业务成功 | OtcBankDetailResponse  
  
### 返回格式

状态码 **200**

OtcBankDetailResponse

类型 | 约束  
---|---  
OtcBankDetailResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankDetailData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankDetailData

类型 | 约束  
---|---  
OtcBankDetailData |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
is_default | integer | Optional | enum: [0,1] | 0=非默认；1=默认  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
  
**data / allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**data / allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / bank_materials**

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional |  | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional |  | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional |  | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional |  | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional |  | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional |  | 董事和股东信息证明  
hk_annual_return | array | Optional |  | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional |  | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional |  | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional |  | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**data / bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / proof_account_opening / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / bank_statement / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / address_proof / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / share_holders**

董事和股东信息证明

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / share_holders / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / hk_annual_return / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / passport**

董事和股东身份证明，建议护照

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / passport / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / share_holding_structure / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

类型 | 约束  
---|---  
array |   
  
**data / bank_materials / additional / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**data / pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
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
        "approved_at": "2026-12-24T08:54:54Z",
        "first_approved_at": "2026-12-24T08:54:54Z",
        "cooling_off_expire_at": "2026-12-24T08:54:54Z",
        "deadline_at": "2026-12-24T08:54:54Z",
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
    

##  查询银行卡待补提汇总🔒 需要认证

GET`/otc/bank/supplement_summary`

GET `/otc/bank/supplement_summary`

_查询银行卡待补提汇总_

查询待用户补充资料的银行卡数量及截止时间，不计审核中的申请。仅在 code=0 时读取 data.has_pending，false 表示当前无待补提记录。

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | OTC 业务响应，先判断 code；HTTP 200 不等于业务成功 | OtcBankSupplementSummaryResponse  
  
### 返回格式

状态码 **200**

OtcBankSupplementSummaryResponse

类型 | 约束  
---|---  
OtcBankSupplementSummaryResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankSupplementSummaryData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankSupplementSummaryData

类型 | 约束  
---|---  
OtcBankSupplementSummaryData |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
has_pending | boolean | Optional |  | 是否存在当前需用户处理的补提  
count | integer | Optional | minimum: 0 | 待用户处理数量  
pending_count | integer | Optional | minimum: 0 | 兼容的待处理数量，与 count 同源  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
update_url | string|null | Optional | nullable: true | 银行账户管理或补提入口；未配置可为空  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**data / pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> OTC 业务响应，先判断 code；HTTP 200 不等于业务成功
    
    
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
    

##  提交银行卡合规补提🔒 需要认证

POST`/otc/bank/supplement`

POST `/otc/bank/supplement`

_提交银行卡合规补提_

将当前原卡的 ID 填入 original_bank_id，提交材料和说明。不能修改银行信息。合规和渠道审核均通过后，新卡替换原卡。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankSupplementRequest | 是 |   
original_bank_id | body | string | 是 | 当前原卡 ID，不是被拒绝子申请 ID  
request_id | body | string | 是 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | body | integer | 否 | 2=分类材料协议  
bank_materials | body | OtcBankMaterials | 否 | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
» proof_account_opening | body | array | 否 | 银行开户证明或包含户名和账号的银行卡照片  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» bank_statement | body | array | 否 | 近三个月银行流水；独立于开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» address_proof | body | array | 否 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» certificate | body | array | 否 | 企业经营活动或注册证明，不是银行开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_incorporation_certificate | body | array | 否 | 香港公司注册证书 CI；按适用材料规则要求  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holders | body | array | 否 | 董事和股东信息证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_annual_return | body | array | 否 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» passport | body | array | 否 | 董事和股东身份证明，建议护照  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holding_structure | body | array | 否 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» additional | body | array | 否 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
binding_reason | body | string | 否 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | body | string | 否 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | body | string | 否 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | body | boolean | 否 | 仅需确认且用户明确同意后传 true，否则省略  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  请求体结构

OtcBankSupplementRequest

仅补资料，银行基础信息只读；必须省略户名、IBAN 和其他银行字段。

请求体结构类型 | 约束  
---|---  
OtcBankSupplementRequest | required: ["original_bank_id","request_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
original_bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 当前原卡 ID，不是被拒绝子申请 ID  
request_id | string | Required | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

请求体结构类型 | 约束  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holders**

董事和股东信息证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / passport**

董事和股东身份证明，建议护照

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。合规补提逾期返回 71101804。 | OtcBankMutationResponse  
  
### 返回格式

状态码 **200**

OtcBankMutationResponse

类型 | 约束  
---|---  
OtcBankMutationResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankMutationData

类型 | 约束  
---|---  
OtcBankMutationData |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 普通拒绝重提被替换的旧记录 ID  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 操作后的默认卡 ID；无默认为 null  
has_default_bank | boolean | Optional |  | 操作后是否存在默认卡  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=当前卡；application=补提申请；replaced_alias=已替换旧卡  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**data / pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    

> 返回示例

> 200 返回
    
    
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
    

##  重提被拒绝的银行卡申请🔒 需要认证

POST`/otc/bank/resubmit`

POST `/otc/bank/resubmit`

_重提被拒绝的银行卡申请_

传入被拒申请的 bank_id 和最新 review_version。若补提被拒，使用被拒的补提申请 ID。账号未改时省略 iban，修改时提交完整账号。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcBankResubmitRequest | 是 |   
bank_id | body | string | 是 | 被拒绝记录 ID；补提拒绝时使用被拒绝子申请 ID  
review_version | body | integer(int64) | 是 | 重提使用当前拒绝申请的最新版本，不能自行递增  
bank_account_name | body | string | 否 | 银行户名，明文 UTF-8  
bank_name | body | string | 否 | 银行名称  
bank_country | body | string | 否 | 银行所在国家或地区编号  
bank_address | body | string | 否 | 银行地址  
iban | body | string | 否 | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | body | string | 否 | 银行 SWIFT/BIC  
remittance_line_number | body | string|null | 否 | Routing Number，可为空  
agent_bank_name | body | string|null | 否 | 中间行名称，可为空  
agent_bank_swift | body | string|null | 否 | 中间行 SWIFT，可为空  
request_id | body | string | 是 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | body | integer | 否 | 2=分类材料协议  
bank_materials | body | OtcBankMaterials | 否 | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
» proof_account_opening | body | array | 否 | 银行开户证明或包含户名和账号的银行卡照片  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» bank_statement | body | array | 否 | 近三个月银行流水；独立于开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» address_proof | body | array | 否 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» certificate | body | array | 否 | 企业经营活动或注册证明，不是银行开户证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_incorporation_certificate | body | array | 否 | 香港公司注册证书 CI；按适用材料规则要求  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holders | body | array | 否 | 董事和股东信息证明  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» hk_annual_return | body | array | 否 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» passport | body | array | 否 | 董事和股东身份证明，建议护照  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» share_holding_structure | body | array | 否 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
» additional | body | array | 否 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
»» key | body | string | 是 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
»» file_type | body | string | 是 | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
binding_reason | body | string | 否 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | body | string | 否 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | body | string | 否 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | body | boolean | 否 | 仅需确认且用户明确同意后传 true，否则省略  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
material_schema_version | 2  
»» file_type | image/jpeg  
»» file_type | image/png  
»» file_type | application/pdf  
  
####  请求体结构

OtcBankResubmitRequest

未修改的银行字段省略并由服务端保留。特别是脱敏 IBAN 不得回传；修改账号时须完整值。重提建立新审核轮次，不重新打开旧终态。

请求体结构类型 | 约束  
---|---  
OtcBankResubmitRequest | required: ["bank_id","review_version","request_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 被拒绝记录 ID；补提拒绝时使用被拒绝子申请 ID  
review_version | integer(int64) | Required | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional | minLength: 8  
pattern: "^[^*•]{8,}$" | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
request_id | string | Required | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

请求体结构类型 | 约束  
---|---  
OtcBankMaterials | additionalProperties: false  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**bank_materials / proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / proof_account_opening / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / bank_statement**

近三个月银行流水；独立于开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / bank_statement / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / address_proof / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / certificate**

企业经营活动或注册证明，不是银行开户证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_incorporation_certificate / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holders**

董事和股东信息证明

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holders / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / hk_annual_return / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / passport**

董事和股东身份证明，建议护照

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / passport / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / share_holding_structure / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
**bank_materials / additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

请求体结构类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_materials / additional / items**

OtcBankMaterialFile

请求体结构类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功时 code 为 0。合规补提逾期返回 71101804。 | OtcBankMutationResponse  
  
### 返回格式

状态码 **200**

OtcBankMutationResponse

类型 | 约束  
---|---  
OtcBankMutationResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankMutationData

类型 | 约束  
---|---  
OtcBankMutationData |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 普通拒绝重提被替换的旧记录 ID  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 操作后的默认卡 ID；无默认为 null  
has_default_bank | boolean | Optional |  | 操作后是否存在默认卡  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=当前卡；application=补提申请；replaced_alias=已替换旧卡  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**data / add_bank_permission / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**data / pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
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
    

> 返回示例

> 200 返回
    
    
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
    

##  文件预上传（临时桶）🔒 需要认证

POST`/otc/upload/pre_upload`

POST `/otc/upload/pre_upload`

_文件预上传（临时桶）_

获取临时上传凭证。向 url 原样提交 fields，最后附上 file（1 字节至 10 MB），上传完成后再提交业务请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcUploadPreUploadRequest | 是 |   
content_type | body | string | 是 | 文件 MIME 类型的 **base64** ，必填。仅支持 image/png、image/jpeg、image/jpg、application/pdf。  
  
scene | body | string | 否 | general=付款凭证（默认），bank=银行卡材料，assessment=专业认证，credit=提额申请。  
  
####  详细描述

** content_type**: 文件 MIME 类型的 **base64** ，必填。仅支持 image/png、image/jpeg、image/jpg、application/pdf。  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
content_type | aW1hZ2UvcG5n  
content_type | aW1hZ2UvanBlZw==  
content_type | aW1hZ2UvanBn  
content_type | YXBwbGljYXRpb24vcGRm  
scene | general  
scene | bank  
scene | assessment  
scene | credit  
  
####  请求体结构

文件预上传请求体

请求体结构类型 | 约束  
---|---  
OtcUploadPreUploadRequest | required: ["content_type"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
content_type | string | Required | enum: ["aW1hZ2UvcG5n","aW1hZ2UvanBlZw==","aW1hZ2UvanBn","YXBwbGljYXRpb24vcGRm"] | 文件 MIME 类型的 **base64** ，必填。仅支持 image/png、image/jpeg、image/jpg、application/pdf。  
scene | string | Optional | enum: ["general","bank","assessment","credit"]  
default: "general" | general=付款凭证（默认），bank=银行卡材料，assessment=专业认证，credit=提额申请。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 预上传凭证签发成功 | OtcUploadPreUploadResponse  
  
### 返回格式

状态码 **200**

OtcUploadPreUploadResponse

类型 | 约束  
---|---  
OtcUploadPreUploadResponse | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0 成功；10010400 参数错误  
message | string | Required |  | 响应消息  
data | OtcUploadPreUploadData | Required | required: ["file_key","url","fields","expires_in"] | 预上传凭证与 S3 直传参数  
timestamp | integer | Required |  | 响应时间戳（秒）  
  
**data**

预上传凭证与 S3 直传参数

类型 | 约束  
---|---  
OtcUploadPreUploadData | required: ["file_key","url","fields","expires_in"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
file_key | string | Required |  | Base64 文件路径。付款凭证原样提交，bank_materials 和 relationship_proof 的 key 需解码一次。  
url | string | Required |  | S3 直传地址  
fields | OtcUploadPreUploadPolicyFields | Required | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"] | S3 POST Policy 签名字段，直传时作为 form-data 原样发送  
expires_in | integer | Required |  | Policy 有效期（秒），当前为 5400（90 分钟）；与 `fields.Policy` 内 `expiration` 对齐，过期后须重新调用本接口  
  
**data / fields**

S3 POST Policy 签名字段，直传时作为 form-data 原样发送

类型 | 约束  
---|---  
OtcUploadPreUploadPolicyFields | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required |  | 临时 object 明文路径，与 base64_decode(file_key) 一致  
Content-Type | string | Required |  | 须与预上传请求的 content_type 解码后一致  
X-Amz-Credential | string | Required |  | AWS 临时凭证与作用域，直传时原样提交  
X-Amz-Algorithm | string | Required |  | AWS 签名算法，直传时原样提交  
X-Amz-Date | string | Required |  | AWS 签名时间，直传时原样提交  
Policy | string | Required |  | base64 编码的 S3 POST Policy，直传时原样提交  
X-Amz-Signature | string | Required |  | S3 POST Policy 签名，直传时原样提交  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "content_type": "aW1hZ2UvcG5n",
      "scene": "bank"
    }
    

> 返回示例

> 200 返回
    
    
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
    

##  法币订单设置已付款（入金确认）🔒 需要认证

POST`/otc/order/paid`

POST `/otc/order/paid`

_法币订单设置已付款（入金确认）_

标记法币买单为已付款（入金确认）。**须上传用户付款回执** ：`payment_receipt_file_key` 必填；文件格式 jpg / jpeg / png / pdf，单文件不超过 10MB（服务端与网关协同校验）。 兼容字段名 `payment_receipt` 以网关/现网为准。持久化字段见 `otc_trade_record.payment_receipt_file_key`。 Pay Inner 路径为 `POST .../pay/order_set_paid`（常以 `client_order_id` 关联订单）；本 OpenAPI 路径对应 Inner `POST /order/paid` 仍以 `order_id` 为主——若网关统一为商户订单号，以网关文档为准。

**推荐预上传流程** ：先 `POST /otc/upload/pre_upload`（`scene=general`）直传临时桶，再在本接口传返回的 **base64`file_key` 原值**（不要解码）；服务端校验 uid 与对象存在后搬迁至正式桶。跨用户 key 返回 `Invalid parameters file_key`，未直传返回 `Invalid parameters file not uploaded`。仍兼容旧链路直传正式桶的 base64 key。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | OtcMarkOrderPaidRequest | 是 |   
order_id | body | string | 是 | 订单 ID  
client_order_id | body | string | 否 | 客户端订单号（部分网关/Inner Pay 路径使用，可选）  
payment_receipt_file_key | body | string | 是 | 用户付款回执：**必填** 。推荐先 `POST /otc/upload/pre_upload`（`scene=general`）直传临时桶，再传返回的 **base64 file_key 原值** （不要解码）；服务端搬迁至正式桶后落库。仍兼容旧链路直传正式桶的 base64 key。单文件；jpg/jpeg/png/pdf；≤10MB。  
  
payment_receipt | body | string | 否 | 与 `payment_receipt_file_key` 兼容的别名（视网关对外字段名）  
  
####  详细描述

** payment_receipt_file_key**: 用户付款回执：**必填** 。推荐先 `POST /otc/upload/pre_upload`（`scene=general`）直传临时桶，再传返回的 **base64 file_key 原值** （不要解码）；服务端搬迁至正式桶后落库。仍兼容旧链路直传正式桶的 base64 key。单文件；jpg/jpeg/png/pdf；≤10MB。  

####  请求体结构

法币订单设置已付款（入金确认）请求体。须包含用户付款回执（与 §3.2 一致）。 **`payment_receipt_file_key` 必填**；订单主键在此路径为 `order_id`。经 Pay 网关访问时若使用 `client_order_id`，以网关转写字段为准。

请求体结构类型 | 约束  
---|---  
OtcMarkOrderPaidRequest | required: ["order_id","payment_receipt_file_key"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单 ID  
client_order_id | string | Optional |  | 客户端订单号（部分网关/Inner Pay 路径使用，可选）  
payment_receipt_file_key | string | Required |  | 用户付款回执：**必填** 。推荐先 `POST /otc/upload/pre_upload`（`scene=general`）直传临时桶，再传返回的 **base64 file_key 原值** （不要解码）；服务端搬迁至正式桶后落库。仍兼容旧链路直传正式桶的 base64 key。单文件；jpg/jpeg/png/pdf；≤10MB。  
payment_receipt | string | Optional |  | 与 `payment_receipt_file_key` 兼容的别名（视网关对外字段名）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 订单已标记为已付款 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 请求体示例
    
    
    {
      "order_id": "203",
      "client_order_id": "",
      "payment_receipt_file_key": "b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==",
      "payment_receipt": ""
    }
    

> 返回示例

> 200 返回
    
    
    {
      "code": 0,
      "message": "success",
      "timestamp": 1752051076
    }
    

##  法币订单取消🔒 需要认证

POST`/otc/order/cancel`

POST `/otc/order/cancel`

_法币订单取消_

取消法币订单

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | 请求参数 | string | 是 | 订单ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 订单取消成功 | OtcActionResponse  
  
### 返回格式

状态码 **200**

OtcActionResponse

类型 | 约束  
---|---  
OtcActionResponse | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
    {
      "code": 0,
      "message": "success",
      "timestamp": 1752051076
    }
    

##  法币订单列表🔒 需要认证

GET`/otc/order/list`

GET `/otc/order/list`

_法币订单列表_

查询法币订单列表，支持按类型、币种、时间范围、状态等条件筛选

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
type | 请求参数 | string | 否 | BUY 入金 SELL 出金  
fiat_currency | 请求参数 | string | 否 | 法币币种  
crypto_currency | 请求参数 | string | 否 | 数字货币币种  
start_time | 请求参数 | string | 否 | 开始时间 for example : 2025-09-09  
end_time | 请求参数 | string | 否 | 结束时间 for example :2025-09-09  
status | 请求参数 | string | 否 | DONE：完成  
CANCEL：取消  
PROCESSING：进行中  
DISBURSED：已出款  
  
pn | 请求参数 | string | 否 | 分页第几页  
ps | 请求参数 | string | 否 | 分页每页显示数量  
  
####  详细描述

**status** : DONE：完成  
CANCEL：取消  
PROCESSING：进行中  
DISBURSED：已出款  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | OtcOrderListResponse  
  
### 返回格式

状态码 **200**

OtcOrderListResponse

类型 | 约束  
---|---  
OtcOrderListResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["pn","ps","total_pn","count","lists"] |   
  
**data**

OtcOrderListResult

类型 | 约束  
---|---  
object | required: ["pn","ps","total_pn","count","lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
pn | integer | Required |  |   
ps | integer | Required |  |   
total_pn | integer | Required |  |   
count | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcOrderListItem

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
time | string | Optional |  | 当前时间  
timestamp | integer | Optional |  | 当前时间戳  
order_id | string | Optional |  | 订单Id  
trade_no | string | Optional |  | 交易号  
type | string | Optional |  | BUY 入金 / SELL 出金  
status | string | Optional |  | 订单状态  
fiat_currency | string | Optional |  | 法币币种  
fiat_currency_info | object | Optional | required: ["name","icon"] |   
fiat_amount | string | Optional |  | 法币金额  
crypto_currency | string | Optional |  | 数字货币币种  
crypto_currency_info | object | Optional | required: ["name","icon"] |   
crypto_amount | string | Optional |  | 数字货币金额  
rate | string | Optional |  | 汇率  
promotion_code | string | Optional |  | 优惠码  
  
**data / lists / items / fiat_currency_info**

OtcOrderListFiatCurrencyInfo

类型 | 约束  
---|---  
object | required: ["name","icon"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Required |  | 名称  
icon | string | Required |  | 图片  
  
**data / lists / items / crypto_currency_info**

OtcOrderListCryptoCurrencyInfo

类型 | 约束  
---|---  
object | required: ["name","icon"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Required |  |   
icon | string | Required |  |   
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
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
    

##  稳定币订单列表🔒 需要认证

GET`/otc/stable_coin/order/list`

GET `/otc/stable_coin/order/list`

_稳定币订单列表_

查询稳定币订单列表，支持按币种、时间范围、状态等条件筛选

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page_size | 请求参数 | string | 否 | 分页 每页显示数量  
page_number | 请求参数 | string | 否 | 分页 第几页  
coin_name | 请求参数 | string | 否 | 订单币种  
start_time | 请求参数 | string | 否 | 开始时间  
end_time | 请求参数 | string | 否 | 结束时间  
status | 请求参数 | string | 否 | 状态 PROCESSING 进行中 / DONE 完成 / FAILED 失败  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | OtcStableCoinOrderListResponse  
  
### 返回格式

状态码 **200**

OtcStableCoinOrderListResponse

类型 | 约束  
---|---  
OtcStableCoinOrderListResponse | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["total","page_size","page_number","total_page","lists"] |   
  
**data**

OtcStableCoinOrderListResult

类型 | 约束  
---|---  
object | required: ["total","page_size","page_number","total_page","lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
total | integer | Required |  |   
page_size | integer | Required |  |   
page_number | integer | Required |  |   
total_page | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcStableCoinOrderListItem

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer | Optional |  | 订单ID  
trade_no | string | Optional |  | 交易流水号  
pay_coin | string | Optional |  | 支付币种  
pay_icon | string | Optional |  | 支付币种图标  
pay_amount | string | Optional |  | 支付金额  
get_coin | string | Optional |  | 获得币种  
get_icon | string | Optional |  | 获得币种图标  
get_amount | string | Optional |  | 获得金额  
rate | string | Optional |  | 汇率  
rate_reci | string | Optional |  | 汇率倒数  
status | string | Optional |  | PROCESSING 进行中/ DONE 完成 / FAILED失败  
create_timest | integer | Optional |  | 创建时间戳  
create_time | string | Optional |  | 创建时间  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    # `gen_sign` 的实现参考认证一章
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
    
    

> 返回示例

> 200 返回
    
    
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
    

##  稳定币订单详情🔒 需要认证

GET`/otc/stable_coin/order/detail`

GET `/otc/stable_coin/order/detail`

_稳定币订单详情_

查询当前用户的单笔线上稳定币订单。`order_id` 与 `merchant_order_id` 必须且只能传一个。 线上订单已绑定商户订单号时，按任一单号查询均返回已保存的 `merchant_order_id`。未绑定时省略该字段。 例如，下单后未收到响应，可用 `GET /otc/stable_coin/order/detail?merchant_order_id=SC-82` 查询。`client_order_id` 是闪兑单号，不能用于此查询。 `pay_amount`、`get_amount`、`actual_get_amount` 和 `rate` 返回放大 10^8 倍的字符串。读取详情时除以 10^8 得到实际值。订单列表返回展示值。 未发放时 `actual_get_amount` 可为 null，此时无需进行数值换算。 查询是否成功以响应 `code` 为准，`code=0` 表示查询成功。`status` 为订单展示状态。`PROCESSING` 表示进行中，`DONE` 表示已完成，`FAILED` 表示失败。`transfer_status` 为划转状态原值。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | 请求参数 | integer(int64) | 否 | 平台订单 ID，取自下单响应的 data.order_id 或列表的 data.lists[].id，与 merchant_order_id 二选一  
merchant_order_id | 请求参数 | string | 否 | 下单时传入的商户订单号，与 order_id 二选一  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | OtcStableCoinOrderDetailResponse  
  
### 返回格式

状态码 **200**

OtcStableCoinOrderDetailResponse

类型 | 约束  
---|---  
OtcStableCoinOrderDetailResponse | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0 成功；10010400 参数错误；71100008 查询订单失败  
message | string | Required |  | 响应消息  
data | OtcStableCoinOrderDetail | Required | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"] | 线上稳定币订单详情，金额和汇率保留内部 10^8 精度  
timestamp | integer(int64) | Required |  | 响应时间戳（秒）  
  
**data**

OtcStableCoinOrderDetail

线上稳定币订单详情，金额和汇率保留内部 10^8 精度

类型 | 约束  
---|---  
OtcStableCoinOrderDetail | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Required |  | 订单ID  
uid | integer(int64) | Optional |  | 用户ID  
trade_no | string | Required |  | 交易流水号  
source | string | Optional |  | 订单来源  
pay_coin | string | Required |  | 支付币种  
get_coin | string | Required |  | 获得币种  
pay_amount | string | Required |  | 支付数量的内部精度字符串，实际值乘以 10^8  
get_amount | string | Required |  | 获得数量的内部精度字符串，实际值乘以 10^8  
actual_get_amount | string|null | Optional | nullable: true | 实际发放数量的内部精度字符串，实际值乘以 10^8，未发放时可为空  
rate | string | Required |  | 汇率的内部精度字符串，实际值乘以 10^8，方向为 pay_amount / get_amount  
status | string | Required | enum: ["PROCESSING","DONE","FAILED"] | PROCESSING 进行中 / DONE 完成 / FAILED 失败  
transfer_status | string|null | Optional | nullable: true | 划转状态，保留原始值，例如 DONE 或 TRANSFER_REFUND  
client_order_id | string|null | Optional | nullable: true | 中台换币订单ID  
paid_time | string|null | Optional | nullable: true | 用户付款时间，格式 YYYY-MM-DD HH:mm:ss，未付款时可为空  
create_time | string | Required |  | 创建时间，格式 YYYY-MM-DD HH:mm:ss  
update_time | string|null | Optional | nullable: true | 更新时间，格式 YYYY-MM-DD HH:mm:ss  
order_type | string | Required | enum: ["1"] | 订单类型，线上订单固定返回字符串 1  
order_type_text | string | Required | enum: ["Online"] | 订单类型文案，线上订单固定返回 Online  
merchant_order_id | string | Optional |  | 线上订单已绑定的商户订单号。按任一单号查询均返回，未绑定时省略。  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    
    

> 返回示例

> 200 返回
    
    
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
    

##  法币订单详情🔒 需要认证

GET`/otc/order/detail`

GET `/otc/order/detail`

_法币订单详情_

查询当前用户的法币订单。`order_id` 与 `merchant_order_id` 必须且只能传一个。 线上订单已绑定商户订单号时，按任一单号查询均返回已保存的 `merchant_order_id`。未绑定时省略该字段。 仅线上订单支持按商户订单号查询，例如 `GET /otc/order/detail?merchant_order_id=FIAT-265`。此时 `order_type` 请省略或传 `1`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | 请求参数 | string | 否 | 平台订单 ID，与 merchant_order_id 二选一  
merchant_order_id | 请求参数 | string | 否 | 下单时传入的商户订单号，与 order_id 二选一  
order_type | 请求参数 | integer | 否 | 订单类型，1 为线上，2 为线下。按商户订单号查询时只能传 1 或省略此参数。  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
order_type | 1  
order_type | 2  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | OtcOrderDetailResponse  
  
### 返回格式

状态码 **200**

OtcOrderDetailResponse

类型 | 约束  
---|---  
OtcOrderDetailResponse | required: ["message","code","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
message | string | Required |  |   
code | integer | Required |  |   
data | object | Required | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"] |   
  
**data**

OtcOrderDetail

类型 | 约束  
---|---  
object | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单ID  
uid | string | Required |  | 用户ID  
type | string | Required |  | 订单类型  
fiat_currency | string | Required |  | 法币币种  
fiat_amount | string | Required |  | 法币金额  
crypto_currency | string | Required |  | 数字货币币种  
crypto_amount | string | Required |  | 数字货币金额  
rate | string | Required |  | 汇率  
bank_account_name | string | Optional |  | 用户付款/收款名称  
bank_name | string | Optional |  | 用户付款/收款银行名称  
bank_country | string | Optional |  | 用户付款/收款银行所在国家  
bank_address | string | Optional |  | 用户付款/收款银行地址  
bank_account_number_iban | string | Optional |  | 用户付款/收款银行账户号码/IBAN  
swift_code | string | Optional |  | 用户付款/收款银行 SWIFT  
intermediate_bank_name | string | Optional |  | 用户付款/收款银行中间行名称  
intermediary_bank_swift_code | string | Optional |  | 用户付款/收款银行中间行 SWIFT  
gate_bank_account_name | string | Optional |  | Gate 收款名称，仅 BUY 展示  
gate_bank_name | string | Optional |  | Gate 收款银行名称，仅 BUY 展示  
gate_bank_country | string | Optional |  | Gate 收款银行所在国家，仅 BUY 展示  
gate_bank_address | string | Optional |  | Gate 收款银行地址，仅 BUY 展示  
gate_bank_account_number_iban | string | Optional |  | Gate 收款银行账户号码/IBAN，仅 BUY 展示  
gate_swift_code | string | Optional |  | Gate 收款银行 SWIFT，仅 BUY 展示  
gate_intermediary_bank_name | string | Optional |  | Gate 收款银行中间行名称，仅 BUY 展示  
gate_intermediary_bank_swift_code | string | Optional |  | Gate 收款银行中间行 SWIFT，仅 BUY 展示  
gate_transfer_remark | string | Optional |  | 转账备注（与 gate_reference_code 互斥；入金买单有参考码时为空），仅 BUY 展示  
gate_reference_code | string | Optional |  | 汇款时请务必填写参考代码，以确保您的订单及时处理。（与 gate_transfer_remark 互斥）  
status | string | Required |  | 状态  
create_time | string | Required |  | 创建时间  
merchant_order_id | string | Optional |  | 线上订单已绑定的商户订单号。按任一单号查询均返回，未绑定时省略。  
  
WARNING

该请求需要 API key 和 secret 认证

示例代码
    
    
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
    
    

> 返回示例

> 200 返回
    
    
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
    

#  模型

##  OtcOrderListResponse

OtcOrderListResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["pn","ps","total_pn","count","lists"] |   
  
**data**

OtcOrderListResult

类型 | 约束  
---|---  
object | required: ["pn","ps","total_pn","count","lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
pn | integer | Required |  |   
ps | integer | Required |  |   
total_pn | integer | Required |  |   
count | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcOrderListItem

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
time | string | Optional |  | 当前时间  
timestamp | integer | Optional |  | 当前时间戳  
order_id | string | Optional |  | 订单Id  
trade_no | string | Optional |  | 交易号  
type | string | Optional |  | BUY 入金 / SELL 出金  
status | string | Optional |  | 订单状态  
fiat_currency | string | Optional |  | 法币币种  
fiat_currency_info | object | Optional | required: ["name","icon"] |   
fiat_amount | string | Optional |  | 法币金额  
crypto_currency | string | Optional |  | 数字货币币种  
crypto_currency_info | object | Optional | required: ["name","icon"] |   
crypto_amount | string | Optional |  | 数字货币金额  
rate | string | Optional |  | 汇率  
promotion_code | string | Optional |  | 优惠码  
  
**data / lists / items / fiat_currency_info**

OtcOrderListFiatCurrencyInfo

类型 | 约束  
---|---  
object | required: ["name","icon"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Required |  | 名称  
icon | string | Required |  | 图片  
  
**data / lists / items / crypto_currency_info**

OtcOrderListCryptoCurrencyInfo

类型 | 约束  
---|---  
object | required: ["name","icon"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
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
    
    

##  OtcMarkOrderPaidRequest

法币订单设置已付款（入金确认）请求体。须包含用户付款回执（与 §3.2 一致）。 **`payment_receipt_file_key` 必填**；订单主键在此路径为 `order_id`。经 Pay 网关访问时若使用 `client_order_id`，以网关转写字段为准。

类型 | 约束  
---|---  
object | required: ["order_id","payment_receipt_file_key"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单 ID  
client_order_id | string | Optional |  | 客户端订单号（部分网关/Inner Pay 路径使用，可选）  
payment_receipt_file_key | string | Required |  | 用户付款回执：**必填** 。推荐先 `POST /otc/upload/pre_upload`（`scene=general`）直传临时桶，再传返回的 **base64 file_key 原值** （不要解码）；服务端搬迁至正式桶后落库。仍兼容旧链路直传正式桶的 base64 key。单文件；jpg/jpeg/png/pdf；≤10MB。  
payment_receipt | string | Optional |  | 与 `payment_receipt_file_key` 兼容的别名（视网关对外字段名）  
      
    
    {
      "order_id": "203",
      "client_order_id": "",
      "payment_receipt_file_key": "b3RjX3RlbXAvMTIzNDU2Nzg5MC9nZW5lcmFsLzIwMjYwODMxMjEwMDEyMzQ1Njc4LnBuZw==",
      "payment_receipt": ""
    }
    
    

##  OtcQuoteResponse

OtcQuoteResponse

类型 | 约束  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"] |   
timestamp | integer | Required |  | 服务端秒级时间戳  
  
**data**

OtcQuoteResult

类型 | 约束  
---|---  
object | required: ["type","pay_coin","get_coin","pay_amount","get_amount","rate","rate_reci","promotion_code","side","order_type","quote_token"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Required |  | BUY 入金 SELL 出金  
pay_coin | string | Required |  | 支付币种  
get_coin | string | Required |  | 兑换币种  
pay_amount | string | Required |  | 支付金额  
get_amount | string | Required |  | 兑换金额  
rate | string | Required |  | 汇率  
rate_reci | string | Required |  | 汇率倒数  
promotion_code | string | Required |  | 优惠码  
side | string | Required |  | 询价方式  
order_type | string | Required |  | 订单类型 FIAT 法币 /STABLE 稳定币  
quote_token | string | Required |  | 下单时需要用到的询价token  
validity_period | string | Optional |  | 报价有效期（秒）  
refresh_limit | integer | Optional |  | 报价刷新次数限制  
refresh_limit_msg | string | Optional |  | 刷新限制提示文案  
      
    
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
    
    

##  OtcBankLegacyComplianceSupplementRequest

OtcBankLegacyComplianceSupplementRequest

仅补资料，银行基础信息只读；必须省略户名、IBAN 和其他银行字段。

类型 | 约束  
---|---  
object | required: ["bank_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_id | integer(int64) | Required | minimum: 1 | 当前原卡 ID；不是被拒绝子申请 ID。multipart 表单使用十进制字符串。  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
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
    
    

##  OtcBankListResponse

OtcBankListResponse

类型 | 约束  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["lists"] |   
timestamp | integer | Required |  |   
  
**data**

OtcBankListResult

类型 | 约束  
---|---  
object | required: ["lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
lists | array | Required |  | 银行卡列表  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
total_count | integer | Optional | minimum: 0 | 符合条件的当前卡数量  
  
**data / lists**

银行卡列表

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcBankListItem

类型 | 约束  
---|---  
object | required: ["id","bank_account_name","bank_name"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required |  | 银行卡 ID（下单时使用；与 `bank_id` 同义字段已收敛为 `id`）  
bank_account_name | string | Required |  | 银行账户名称  
bank_name | string | Required |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
swift | string | Optional |  | SWIFT代码  
remittance_line_number | string | Optional |  | 汇款路线号  
agent_bank_name | string | Optional |  | 代理银行名称  
agent_bank_swift | string | Optional |  | 代理银行SWIFT代码  
submit_time | string | Optional |  | 提交时间  
update_time | string | Optional |  | 更新时间  
status | string | Optional |  | 字符串状态：1=通过；2=待审；3=编辑中；90=无效；99=拒绝或旧替换记录；100=删除  
is_default | integer | Optional |  | 是否默认银行卡 1是 0否  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
  
**data / lists / items / allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**data / lists / items / allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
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
    
    

##  OtcBankPersonalSupplementMultipartRequest

普通补件保留下述旧文件字段或 relationship_proof；合规补提按动态清单选择材料，不要求提交旧分类。bank_materials 为 JSON 对象字符串，可省略或传 {} 沿用原材料；文件直传按分类名或分类名[] 命名，每类总数最多 5。

类型 | 约束  
---|---  
object | required: ["bank_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required |  |   
id_document_front | string | Optional |  | 身份证明正面文件内容（multipart 文件字段，二进制/Base64）  
id_document_back | string | Optional |  | 身份证明背面文件内容（multipart 文件字段，二进制/Base64）  
address_proof | string | Optional |  | 地址证明文件内容（multipart 文件字段，二进制/Base64）  
relationship_proof | string | Optional |  | 可选，relationship_proof 的 JSON 字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_materials | string | Optional |  | 合规分类材料的 JSON 对象字符串；分类、文件引用与空数组含义同 OtcBankMaterials。  
      
    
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
    
    

##  OtcBankEnterpriseSupplementMultipartRequest

普通补件保留下述旧文件字段或 relationship_proof；合规补提按动态清单选择材料，不要求提交旧分类。bank_materials 为 JSON 对象字符串，可省略或传 {} 沿用原材料；文件直传按分类名或分类名[] 命名，每类总数最多 5。

类型 | 约束  
---|---  
object | required: ["bank_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
uid | string | Optional |  |   
bank_id | string | Required |  |   
certificate | string | Optional |  | 营业执照/注册证书文件内容（multipart 文件字段，二进制/Base64）  
share_holders | string | Optional |  | 股东名册文件内容（multipart 文件字段，二进制/Base64）  
passport | string | Optional |  | 法人/股东护照文件内容（multipart 文件字段，二进制/Base64）  
share_holding_structure | string | Optional |  | 股权结构图文件内容（multipart 文件字段，二进制/Base64）  
funds_statement | string | Optional |  | 资金证明文件内容（multipart 文件字段，二进制/Base64，可选）  
additional | string | Optional |  | 其他补充材料文件内容（multipart 文件字段，二进制/Base64，可选）  
relationship_proof | string | Optional |  | 可选，relationship_proof 的 JSON 字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 建议显式提供 1~64 字符幂等键；省略时仅生成本次动作标识，不保证跨请求重放。  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
bank_materials | string | Optional |  | 合规分类材料的 JSON 对象字符串；分类、文件引用与空数组含义同 OtcBankMaterials。  
      
    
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
    
    

##  OtcBankMaterials

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
object | additionalProperties: false  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional | maxItems: 5 | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional | maxItems: 5 | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional | maxItems: 5 | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional | maxItems: 5 | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional | maxItems: 5 | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional | maxItems: 5 | 董事和股东信息证明  
hk_annual_return | array | Optional | maxItems: 5 | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional | maxItems: 5 | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional | maxItems: 5 | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional | maxItems: 5 | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

类型 | 约束  
---|---  
array | maxItems: 5  
  
**proof_account_opening / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**bank_statement**

近三个月银行流水；独立于开户证明

类型 | 约束  
---|---  
array | maxItems: 5  
  
**bank_statement / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

类型 | 约束  
---|---  
array | maxItems: 5  
  
**address_proof / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**certificate**

企业经营活动或注册证明，不是银行开户证明

类型 | 约束  
---|---  
array | maxItems: 5  
  
**certificate / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

类型 | 约束  
---|---  
array | maxItems: 5  
  
**hk_incorporation_certificate / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**share_holders**

董事和股东信息证明

类型 | 约束  
---|---  
array | maxItems: 5  
  
**share_holders / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

类型 | 约束  
---|---  
array | maxItems: 5  
  
**hk_annual_return / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**passport**

董事和股东身份证明，建议护照

类型 | 约束  
---|---  
array | maxItems: 5  
  
**passport / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

类型 | 约束  
---|---  
array | maxItems: 5  
  
**share_holding_structure / items**

OtcBankMaterialFile

类型 | 约束  
---|---  
OtcBankMaterialFile | required: ["key","file_type"]  
  
**additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

类型 | 约束  
---|---  
array | maxItems: 5  
  
**additional / items**

OtcBankMaterialFile

类型 | 约束  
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
    
    

##  OtcBankSupplementSummaryResponse

OtcBankSupplementSummaryResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankSupplementSummaryData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankSupplementSummaryData

类型 | 约束  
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
    
    

##  OtcActionResponse

OtcActionResponse

类型 | 约束  
---|---  
object | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
timestamp | integer | Required |  |   
      
    
    {
      "code": 0,
      "message": "string",
      "timestamp": 0
    }
    
    

##  OtcBankResubmitRequest

OtcBankResubmitRequest

未修改的银行字段省略并由服务端保留。特别是脱敏 IBAN 不得回传；修改账号时须完整值。重提建立新审核轮次，不重新打开旧终态。

类型 | 约束  
---|---  
object | required: ["bank_id","review_version","request_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 被拒绝记录 ID；补提拒绝时使用被拒绝子申请 ID  
review_version | integer(int64) | Required | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional | minLength: 8  
pattern: "^[^*•]{8,}$" | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
request_id | string | Required | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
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
    
    

##  OtcStableCoinOrderDetailResponse

OtcStableCoinOrderDetailResponse

类型 | 约束  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0 成功；10010400 参数错误；71100008 查询订单失败  
message | string | Required |  | 响应消息  
data | OtcStableCoinOrderDetail | Required | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"] | 线上稳定币订单详情，金额和汇率保留内部 10^8 精度  
timestamp | integer(int64) | Required |  | 响应时间戳（秒）  
  
**data**

OtcStableCoinOrderDetail

线上稳定币订单详情，金额和汇率保留内部 10^8 精度

类型 | 约束  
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
    
    

##  OtcOrderCreateResponse

OtcOrderCreateResponse

类型 | 约束  
---|---  
object | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 业务码，0 表示成功  
message | string | Required |  | 提示信息  
data | OtcOrderCreateData | Optional | required: ["order_id"] | 法币订单创建结果  
timestamp | integer | Required |  | 服务端秒级时间戳  
  
**data**

OtcOrderCreateData

法币订单创建结果

类型 | 约束  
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
    
    

##  OtcStableCoinOrderListResponse

OtcStableCoinOrderListResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["total","page_size","page_number","total_page","lists"] |   
  
**data**

OtcStableCoinOrderListResult

类型 | 约束  
---|---  
object | required: ["total","page_size","page_number","total_page","lists"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
total | integer | Required |  |   
page_size | integer | Required |  |   
page_number | integer | Required |  |   
total_page | integer | Required |  |   
lists | array | Required |  |   
  
**data / lists**

类型 | 约束  
---|---  
array |   
  
**data / lists / items**

OtcStableCoinOrderListItem

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer | Optional |  | 订单ID  
trade_no | string | Optional |  | 交易流水号  
pay_coin | string | Optional |  | 支付币种  
pay_icon | string | Optional |  | 支付币种图标  
pay_amount | string | Optional |  | 支付金额  
get_coin | string | Optional |  | 获得币种  
get_icon | string | Optional |  | 获得币种图标  
get_amount | string | Optional |  | 获得金额  
rate | string | Optional |  | 汇率  
rate_reci | string | Optional |  | 汇率倒数  
status | string | Optional |  | PROCESSING 进行中/ DONE 完成 / FAILED失败  
create_timest | integer | Optional |  | 创建时间戳  
create_time | string | Optional |  | 创建时间  
      
    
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
    
    

##  OtcBankMutationResponse

OtcBankMutationResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankMutationData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankMutationData

类型 | 约束  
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
    
    

##  OtcBankQuota

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
owner_uid | string | Optional |  | 额度归属原用户 UID；不是可指定的请求参数  
total_limit | integer | Optional | minimum: 0 | 累计绑卡上限  
total_occupied_count | integer | Optional | minimum: 0 | 当前累计占用数，含已占用的待审逻辑组  
active_limit | integer | Optional | minimum: 0 | 同时通过上限  
active_count | integer | Optional | minimum: 0 | 当前已通过逻辑组数量  
total_remaining | integer | Optional | minimum: 0 | 剩余累计名额  
active_remaining | integer | Optional | minimum: 0 | 剩余同时通过名额  
      
    
    {
      "owner_uid": "string",
      "total_limit": 0,
      "total_occupied_count": 0,
      "active_limit": 0,
      "active_count": 0,
      "total_remaining": 0,
      "active_remaining": 0
    }
    
    

##  OtcBankDetailResponse

OtcBankDetailResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankDetailData | Required |  |   
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankDetailData

类型 | 约束  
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
        "approved_at": "2026-12-24T08:54:54Z",
        "first_approved_at": "2026-12-24T08:54:54Z",
        "cooling_off_expire_at": "2026-12-24T08:54:54Z",
        "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankMaterialFile

OtcBankMaterialFile

类型 | 约束  
---|---  
object | required: ["key","file_type"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required | minLength: 1 | 受控文件引用；预上传 file_key 解码一次得到明文路径，不传预览 URL  
file_type | string | Required | enum: ["image/jpeg","image/png","application/pdf"] | 当前文件的明文 MIME 类型。按该材料分类返回的 allowed_file_types 选择，如 image/jpeg、image/png 或 application/pdf。  
      
    
    {
      "key": "otc_temp/88000001/bank/example-opening.pdf",
      "file_type": "image/jpeg"
    }
    
    

##  OtcOrderCreateData

OtcOrderCreateData

法币订单创建结果

类型 | 约束  
---|---  
object | required: ["order_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | integer(int64) | Required |  | 平台订单 ID  
merchant_order_id | string | Optional |  | 下单时传入的商户订单号，未传时不返回  
status | string | Optional |  | 创建时的订单状态  
client_order_id | string | Optional |  | 业务关联单号，与商户订单号相互独立  
      
    
    {
      "order_id": 0,
      "merchant_order_id": "string",
      "status": "string",
      "client_order_id": "string"
    }
    
    

##  OtcBankCreateResponse

成功时 bank_id 为整数。同名新卡默认合规待审、渠道通过，总状态为 2。字段校验失败返回 71100100，详见 data.errors。

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required |  | code=0 时包含整数 bank_id 和整数 status；业务失败时返回 error_key、errors 或其他错误上下文，不能按成功字段解码。  
timestamp | integer | Optional |  |   
  
**data**

OtcBankCreateResult

code=0 时包含整数 bank_id 和整数 status；业务失败时返回 error_key、errors 或其他错误上下文，不能按成功字段解码。

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | integer(int64) | Optional |  | 新绑银行卡 ID，JSON 整数；旧流程与合规流程一致  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
error_key | string | Optional |  | 业务错误标识  
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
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
    
    

##  OtcStableCoinOrderDetail

OtcStableCoinOrderDetail

线上稳定币订单详情，金额和汇率保留内部 10^8 精度

类型 | 约束  
---|---  
object | required: ["id","trade_no","pay_coin","get_coin","pay_amount","get_amount","rate","status","create_time","order_type","order_type_text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Required |  | 订单ID  
uid | integer(int64) | Optional |  | 用户ID  
trade_no | string | Required |  | 交易流水号  
source | string | Optional |  | 订单来源  
pay_coin | string | Required |  | 支付币种  
get_coin | string | Required |  | 获得币种  
pay_amount | string | Required |  | 支付数量的内部精度字符串，实际值乘以 10^8  
get_amount | string | Required |  | 获得数量的内部精度字符串，实际值乘以 10^8  
actual_get_amount | string|null | Optional | nullable: true | 实际发放数量的内部精度字符串，实际值乘以 10^8，未发放时可为空  
rate | string | Required |  | 汇率的内部精度字符串，实际值乘以 10^8，方向为 pay_amount / get_amount  
status | string | Required | enum: ["PROCESSING","DONE","FAILED"] | PROCESSING 进行中 / DONE 完成 / FAILED 失败  
transfer_status | string|null | Optional | nullable: true | 划转状态，保留原始值，例如 DONE 或 TRANSFER_REFUND  
client_order_id | string|null | Optional | nullable: true | 中台换币订单ID  
paid_time | string|null | Optional | nullable: true | 用户付款时间，格式 YYYY-MM-DD HH:mm:ss，未付款时可为空  
create_time | string | Required |  | 创建时间，格式 YYYY-MM-DD HH:mm:ss  
update_time | string|null | Optional | nullable: true | 更新时间，格式 YYYY-MM-DD HH:mm:ss  
order_type | string | Required | enum: ["1"] | 订单类型，线上订单固定返回字符串 1  
order_type_text | string | Required | enum: ["Online"] | 订单类型文案，线上订单固定返回 Online  
merchant_order_id | string | Optional |  | 线上订单已绑定的商户订单号。按任一单号查询均返回，未绑定时省略。  
      
    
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
    
    

##  OtcBankSupplementChecklistResponse

OtcBankSupplementChecklistResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  |   
message | string | Required |  |   
data | object | Required | required: ["user_type","items"] |   
timestamp | integer | Optional |  |   
  
**data**

类型 | 约束  
---|---  
object | required: ["user_type","items"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_type | string | Required | enum: ["personal","enterprise"] | personal=个人；enterprise=企业  
items | array | Required |  |   
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=非同名；1=同名；null=尚无户名上下文  
material_rule_version | string|null | Optional | nullable: true | 当前材料规则版本；占位版本不代表最终可提交  
skip_material_page | boolean | Optional |  | 是否可跳过材料填写。企业非同名卡即使复用材料，仍需填写两项说明，此值为 false。  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | 未就绪依赖；items=[] 不代表无需材料  
kyc_pending_items | array | Optional |  | 新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
supplement_type | string | Optional | enum: ["material_supplement","compliance_supplement"] | material_supplement=普通补件；compliance_supplement=存量卡合规补提。省略时默认普通补件，但原卡服务端补提标记为 1 或 2 时自动进入合规补提。  
  
**data / items**

类型 | 约束  
---|---  
array |   
  
**data / items / items**

待补充资料项

类型 | 约束  
---|---  
OtcBankSupplementChecklistItem |   
  
**data / quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**data / material_reuse**

OtcBankMaterialReuse

类型 | 约束  
---|---  
OtcBankMaterialReuse |   
  
**data / agreement**

OtcBankAgreement

类型 | 约束  
---|---  
OtcBankAgreement |   
  
**data / readiness**

OtcBankReadiness

类型 | 约束  
---|---  
OtcBankReadiness |   
  
**data / pending_dependencies**

未就绪依赖；items=[] 不代表无需材料

类型 | 约束  
---|---  
array |   
  
**data / pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**data / kyc_pending_items**

新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免

类型 | 约束  
---|---  
array |   
  
**data / kyc_pending_items / items**

类型 | 约束  
---|---  
string |   
  
**data / bank**

OtcBankComplianceDetail

类型 | 约束  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**data / message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**data / add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**data / errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**data / errors / additionalProperties**

类型 | 约束  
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
          "approved_at": "2026-12-24T08:54:54Z",
          "first_approved_at": "2026-12-24T08:54:54Z",
          "cooling_off_expire_at": "2026-12-24T08:54:54Z",
          "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankSupplementRequest

OtcBankSupplementRequest

仅补资料，银行基础信息只读；必须省略户名、IBAN 和其他银行字段。

类型 | 约束  
---|---  
object | required: ["original_bank_id","request_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
original_bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 当前原卡 ID，不是被拒绝子申请 ID  
request_id | string | Required | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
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
    
    

##  OtcQuoteRequest

法币和稳定币询价请求体

类型 | 约束  
---|---  
object | required: ["side","pay_coin","get_coin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
side | string | Required |  | PAY：输入支付数量（pay_amount 必传）；GET：输入获得数量（get_amount 必传）  
pay_coin | string | Required |  | 支付币种，支持币种从 OTC web 询价页查询  
get_coin | string | Required |  | 获得币种，支持币种从 OTC web 询价页查询  
pay_amount | string | Optional |  | 用户支付币种数量  
get_amount | string | Optional |  | 用户兑换币种数量  
create_quote_token | string | Optional |  | 创建询价token 0:询价预览 1:创建询价token 用于下单  
promotion_code | string | Optional |  | 优惠码  
      
    
    {
      "side": "PAY",
      "pay_coin": "USDT",
      "get_coin": "USD",
      "pay_amount": "30000",
      "get_amount": "30000",
      "create_quote_token": "0",
      "promotion_code": ""
    }
    
    

##  OtcBankCreateMultipartRequest

创建银行卡的表单请求。合规流程将 bank_materials 作为 JSON 对象字符串放在单个表单字段中。旧流程如需提交开户证明，选择 documentation_file 直传，或同时提交预上传凭据 documentation_file_key 和 file_type。API 新绑豁免地址证明和活体。

类型 | 约束  
---|---  
object | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_account_name | string | Required |  | 银行户名，明文 UTF-8  
bank_name | string | Required |  |   
bank_country | string | Required |  |   
bank_address | string | Required |  |   
iban | string | Required |  |   
swift | string | Required |  |   
remittance_line_number | string | Optional |  |   
agent_bank_name | string | Optional |  |   
agent_bank_swift | string | Optional |  |   
documentation_file | string | Optional |  | multipart 直传方式；与 documentation_file_key 二选一  
documentation_file_key | string | Optional |  | 预上传方式；pre_upload 返回的 file_key（明文或 base64 均可识别）  
file_type | string | Optional |  | 使用 documentation_file_key 时必填；明文 MIME 或其 base64  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | string | Optional |  | 分类材料 JSON 对象文本，文件项为 key/file_type；空对象不等于清空全部  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
      
    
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
    
    

##  OtcBankCreateRequest

OtcBankCreateRequest

按 requirements 提供材料。仍校验 KYC、限制国和额度，无需传 liveness_verification_id。

类型 | 约束  
---|---  
object | required: ["bank_account_name","bank_name","bank_country","bank_address","iban","swift"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_account_name | string | Required |  | 银行户名，明文 UTF-8  
bank_name | string | Required |  | 银行名称  
bank_country | string | Required |  | 银行所在国家或地区编号  
bank_address | string | Required |  | 银行地址  
iban | string | Required | minLength: 8  
pattern: "^[^*•]{8,}$" | 完整账号或 IBAN，至少 8 字符；不接受脱敏值  
swift | string | Required |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
request_id | string | Optional | minLength: 1  
maxLength: 64 | 动作幂等键；同键同载荷重放，不同载荷冲突  
material_schema_version | integer | Optional | enum: [2] | 2=分类材料协议  
bank_materials | OtcBankMaterials | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
binding_reason | string | Optional | maxLength: 500 | 绑卡原因；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.binding_reason。  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明；企业非同名卡固定必填，其他场景按材料规则。UTF-8 字符串，最多 500 字符；必填时省略、空串或纯空白返回 71100100/data.errors.withdrawal_relationship。  
agreement_version | string | Optional | maxLength: 64 | 仅 requires_confirmation=true 时传 agreement.version  
agreement_accepted | boolean | Optional |  | 仅需确认且用户明确同意后传 true，否则省略  
  
**bank_materials**

OtcBankMaterials

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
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
    
    

##  OtcUploadPreUploadResponse

OtcUploadPreUploadResponse

类型 | 约束  
---|---  
object | required: ["code","message","data","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0 成功；10010400 参数错误  
message | string | Required |  | 响应消息  
data | OtcUploadPreUploadData | Required | required: ["file_key","url","fields","expires_in"] | 预上传凭证与 S3 直传参数  
timestamp | integer | Required |  | 响应时间戳（秒）  
      
    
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
    
    

##  OtcBankRequirementsResponse

OtcBankRequirementsResponse

类型 | 约束  
---|---  
object | required: ["code","message","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 0=业务成功；非 0=业务失败，须先判断 code  
message | string | Required |  | 当前语言提示  
data | OtcBankRequirementsData | Required |  | 传 bank_id 时可返回 bank。历史 funds_statement 回显在 additional，已提交的同类资料优先，包括空数组。  
timestamp | integer | Optional |  | 兼容接口可返回的时间戳；新增查询不保证返回  
  
**data**

OtcBankRequirementsData

传 bank_id 时可返回 bank。历史 funds_statement 回显在 additional，已提交的同类资料优先，包括空数组。

类型 | 约束  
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
          "approved_at": "2026-12-24T08:54:54Z",
          "first_approved_at": "2026-12-24T08:54:54Z",
          "cooling_off_expire_at": "2026-12-24T08:54:54Z",
          "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankMutationData

OtcBankMutationData

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
previous_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 普通拒绝重提被替换的旧记录 ID  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
default_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 操作后的默认卡 ID；无默认为 null  
has_default_bank | boolean | Optional |  | 操作后是否存在默认卡  
delete_target | string | Optional | enum: ["current_bank","application","replaced_alias"] | current_bank=当前卡；application=补提申请；replaced_alias=已替换旧卡  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
  
**quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**pending_dependencies / items**

类型 | 约束  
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
    
    

##  OtcBankAddPermission

OtcBankAddPermission

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
can_add_bank | boolean | Optional |  | 是否可新增；不代表材料或其他准入已通过  
block_reason | string|null | Optional | enum: ["BANK_LIMIT_TOTAL_REACHED","BANK_LIMIT_ACTIVE_REACHED"]  
nullable: true | BANK_LIMIT_TOTAL_REACHED=累计满；BANK_LIMIT_ACTIVE_REACHED=同时满；null=无额度阻断  
message_key | string|null | Optional | nullable: true | account_bank_limit=累计限制翻译键；account_bank_concurrent=同时限制翻译键；无阻断为 null  
message_params | OtcBankMessageParams | Optional |  |   
  
**message_params**

OtcBankMessageParams

类型 | 约束  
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
    
    

##  OtcBankMessageParams

OtcBankMessageParams

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
limit | integer | Optional | minimum: 1 | 本次限制的实际数量  
      
    
    {
      "limit": 1
    }
    
    

##  OtcBankRequirementsData

OtcBankRequirementsData

传 bank_id 时可返回 bank。历史 funds_statement 回显在 additional，已提交的同类资料优先，包括空数组。

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_type | string | Optional | enum: ["personal","enterprise"] | personal=个人；enterprise=企业  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
items | array | Optional |  |   
is_same_name_account | integer|null | Optional | enum: [0,1]  
nullable: true | 0=非同名；1=同名；null=尚无户名上下文  
material_rule_version | string|null | Optional | nullable: true | 当前材料规则版本；占位版本不代表最终可提交  
skip_material_page | boolean | Optional |  | 是否可跳过材料填写。企业非同名卡即使复用材料，仍需填写两项说明，此值为 false。  
material_reuse | OtcBankMaterialReuse | Optional |  |   
agreement | OtcBankAgreement | Optional |  |   
readiness | OtcBankReadiness | Optional |  |   
pending_dependencies | array | Optional |  | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED=缺少户名，NON_SAME_NAME_PERSONAL_NOT_SUPPORTED=个人仅限同名卡，BANK_AGREEMENT_CONTENT_PENDING=正式协议未就绪。  
kyc_pending_items | array | Optional |  | 新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免  
bank | OtcBankComplianceDetail | Optional | required: ["bank_id","status"] |   
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
  
**quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**items**

类型 | 约束  
---|---  
array |   
  
**items / items**

OtcBankMaterialRequirement

类型 | 约束  
---|---  
OtcBankMaterialRequirement | required: ["code"]  
  
**material_reuse**

OtcBankMaterialReuse

类型 | 约束  
---|---  
OtcBankMaterialReuse |   
  
**agreement**

OtcBankAgreement

类型 | 约束  
---|---  
OtcBankAgreement |   
  
**readiness**

OtcBankReadiness

类型 | 约束  
---|---  
OtcBankReadiness |   
  
**pending_dependencies**

BANK_ACCOUNT_NAME_CONTEXT_REQUIRED=缺少户名，NON_SAME_NAME_PERSONAL_NOT_SUPPORTED=个人仅限同名卡，BANK_AGREEMENT_CONTENT_PENDING=正式协议未就绪。

类型 | 约束  
---|---  
array |   
  
**pending_dependencies / items**

类型 | 约束  
---|---  
string |   
  
**kyc_pending_items**

新增 KYC 依赖占位，不改变 API 新绑的地址证明及活体豁免

类型 | 约束  
---|---  
array |   
  
**kyc_pending_items / items**

类型 | 约束  
---|---  
string |   
  
**bank**

OtcBankComplianceDetail

类型 | 约束  
---|---  
OtcBankComplianceDetail | required: ["bank_id","status"]  
  
**message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**errors / additionalProperties**

类型 | 约束  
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
        "approved_at": "2026-12-24T08:54:54Z",
        "first_approved_at": "2026-12-24T08:54:54Z",
        "cooling_off_expire_at": "2026-12-24T08:54:54Z",
        "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankSupplementChecklistItem

待补充资料项

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
description | string | Optional |  | 提交补件描述  
code | string | Optional | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional","id_document_front","id_document_back","funds_statement"] | 清单分类：proof_account_opening=银行开户证明；bank_statement=近三个月银行流水；address_proof=地址证明；certificate=企业经营或注册证明；hk_incorporation_certificate=香港注册证书 CI；share_holders=董事及股东证明；hk_annual_return=香港年报 NAR1 或成立表 NNC1；passport=董事及股东身份证明；share_holding_structure=股权结构图；additional=附加材料；id_document_front=旧身份证明正面；id_document_back=旧身份证明背面；funds_statement=旧资金证明。后三项普通补件分类不得自动映射为合规分类。  
required | boolean | Optional |  | true=本次必填；false=选填；字段省略=适用条件未确定，不能按 false 推断  
scope | string | Optional | enum: ["bank","company","account"] | bank=当前银行卡；company=公司；account=账户身份  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | 最少文件数量；条件未定为 null  
max_files | integer | Optional | enum: [5] | 每类最多 5 份  
min_file_bytes | integer | Optional | enum: [1] | 单文件至少 1 字节  
max_file_bytes | integer | Optional | enum: [10485760] | 单文件最多 10485760 字节，即 10MB  
allowed_file_types | array | Optional |  | 当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=可沿用；unavailable=不可沿用；pending=复用证据待定  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | 材料沿用或不可复用原因，供展示参考  
zh | string | Optional |  | 普通补件资料项的中文名称  
en | string | Optional |  | 普通补件资料项的英文名称  
  
**allowed_file_types**

当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。

类型 | 约束  
---|---  
array |   
  
**allowed_file_types / items**

文件 MIME 类型，例如 application/pdf。

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**reusable_files**

类型 | 约束  
---|---  
array |   
  
**reusable_files / items**

OtcBankMaterialViewFile

类型 | 约束  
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
    
    

##  OtcStableCoinOrderRequest

稳定币下单请求体

类型 | 约束  
---|---  
object | required: ["pay_coin","get_coin","pay_amount","get_amount","side","quote_token"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
pay_coin | string | Required |  | 用户支付币种 支持币种 从otc web 稳定币询价页面查询  
get_coin | string | Required |  | 用户兑换币种 支持币种 从otc web 稳定币询价页面查询  
pay_amount | string | Required |  | 用户支付币种数量  
get_amount | string | Required |  | 用户兑换币种数量  
side | string | Required |  | 询价接口返回的 side（下单校验用）。兼容历史传参 `PAY`/`GET`；新接入请与询价响应保持一致。  
promotion_code | string | Optional |  | 优惠码（选填）  
quote_token | string | Required |  | 询价接口返回参数  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
      
    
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
    
    

##  OtcOrderDetailResponse

OtcOrderDetailResponse

类型 | 约束  
---|---  
object | required: ["message","code","data"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
message | string | Required |  |   
code | integer | Required |  |   
data | object | Required | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"] |   
  
**data**

OtcOrderDetail

类型 | 约束  
---|---  
object | required: ["order_id","uid","type","fiat_currency","fiat_amount","crypto_currency","crypto_amount","rate","status","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单ID  
uid | string | Required |  | 用户ID  
type | string | Required |  | 订单类型  
fiat_currency | string | Required |  | 法币币种  
fiat_amount | string | Required |  | 法币金额  
crypto_currency | string | Required |  | 数字货币币种  
crypto_amount | string | Required |  | 数字货币金额  
rate | string | Required |  | 汇率  
bank_account_name | string | Optional |  | 用户付款/收款名称  
bank_name | string | Optional |  | 用户付款/收款银行名称  
bank_country | string | Optional |  | 用户付款/收款银行所在国家  
bank_address | string | Optional |  | 用户付款/收款银行地址  
bank_account_number_iban | string | Optional |  | 用户付款/收款银行账户号码/IBAN  
swift_code | string | Optional |  | 用户付款/收款银行 SWIFT  
intermediate_bank_name | string | Optional |  | 用户付款/收款银行中间行名称  
intermediary_bank_swift_code | string | Optional |  | 用户付款/收款银行中间行 SWIFT  
gate_bank_account_name | string | Optional |  | Gate 收款名称，仅 BUY 展示  
gate_bank_name | string | Optional |  | Gate 收款银行名称，仅 BUY 展示  
gate_bank_country | string | Optional |  | Gate 收款银行所在国家，仅 BUY 展示  
gate_bank_address | string | Optional |  | Gate 收款银行地址，仅 BUY 展示  
gate_bank_account_number_iban | string | Optional |  | Gate 收款银行账户号码/IBAN，仅 BUY 展示  
gate_swift_code | string | Optional |  | Gate 收款银行 SWIFT，仅 BUY 展示  
gate_intermediary_bank_name | string | Optional |  | Gate 收款银行中间行名称，仅 BUY 展示  
gate_intermediary_bank_swift_code | string | Optional |  | Gate 收款银行中间行 SWIFT，仅 BUY 展示  
gate_transfer_remark | string | Optional |  | 转账备注（与 gate_reference_code 互斥；入金买单有参考码时为空），仅 BUY 展示  
gate_reference_code | string | Optional |  | 汇款时请务必填写参考代码，以确保您的订单及时处理。（与 gate_transfer_remark 互斥）  
status | string | Required |  | 状态  
create_time | string | Required |  | 创建时间  
merchant_order_id | string | Optional |  | 线上订单已绑定的商户订单号。按任一单号查询均返回，未绑定时省略。  
      
    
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
    
    

##  OtcStableCoinOrderCreateResponse

OtcStableCoinOrderCreateResponse

类型 | 约束  
---|---  
object | required: ["code","message","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | integer | Required |  | 业务码，0 成功  
message | string | Required |  | 提示信息  
timestamp | integer | Required |  | 服务端秒级时间戳  
data | OtcStableCoinOrderCreateData | Optional | required: ["order_id"] | 稳定币订单创建结果  
  
**data**

OtcStableCoinOrderCreateData

稳定币订单创建结果

类型 | 约束  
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
    
    

##  OtcBankSupplementSummaryData

OtcBankSupplementSummaryData

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
has_pending | boolean | Optional |  | 是否存在当前需用户处理的补提  
count | integer | Optional | minimum: 0 | 待用户处理数量  
pending_count | integer | Optional | minimum: 0 | 兼容的待处理数量，与 count 同源  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
update_url | string|null | Optional | nullable: true | 银行账户管理或补提入口；未配置可为空  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
  
**message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**pending_dependencies / items**

类型 | 约束  
---|---  
string |   
      
    
    {
      "has_pending": true,
      "count": 1,
      "pending_count": 1,
      "deadline_at": "2027-01-31T00:00:00Z",
      "update_url": "https://example.invalid/otc/bank"
    }
    
    

##  OtcOrderRequest

法币下单请求体

类型 | 约束  
---|---  
object | required: ["type","side","crypto_currency","fiat_currency","crypto_amount","fiat_amount","quote_token","bank_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Required |  | BUY 入金 SELL 出金  
side | string | Required |  | 询价接口返回的 side（下单校验用）。兼容历史传参 `FIAT`/`CRYPTO` 或 `PAY`/`GET`；新接入请与询价响应保持一致。  
crypto_currency | string | Required |  | 数字货币币种 支持币种从otc web 法币 询价页面查询  
fiat_currency | string | Required |  | 法币币种 支持币种从otc web 法币询价页面查询  
crypto_amount | string | Required |  | 数字货币数量  
fiat_amount | string | Required |  | 法币数量  
promotion_code | string | Optional |  | 优惠码  
quote_token | string | Required |  | 询价接口返回参数  
bank_id | string | Required |  | 下单使用的银行卡 ID；请从 `GET /otc/bank/list`返回列表中选取，默认卡对应 `is_default=1`  
receive_type | string | Optional | enum: ["YOU","GATE","RECIPIENT","PERSON","VA"] | 汇款名义，可选。传入时，请按账户类型选择：  
企业账户：`YOU`（以本公司名义汇款）、`GATE`（以 Gate 名义汇款）、`RECIPIENT`（以收款人名义汇款）或 `VA`（通过虚拟账户汇款）。  
个人账户：`GATE`（以 Gate 名义汇款）、`PERSON`（以本人名义汇款）或 `VA`（通过虚拟账户汇款）。  
merchant_order_id | string | Optional | minLength: 1  
maxLength: 64  
pattern: "^[A-Za-z0-9._-]+$" | 商户订单号，可选。限 1 至 64 位英文字母、数字、点、下划线或连字符，区分大小写。同一用户在同一订单类型下不可重复使用该单号创建新订单。  
      
    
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
    
    

##  OtcBankIdRequest

类型 | 约束  
---|---  
object | required: ["bank_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required |  | 银行卡 ID  
      
    
    {
      "bank_id": "string"
    }
    
    

##  OtcUploadPreUploadRequest

文件预上传请求体

类型 | 约束  
---|---  
object | required: ["content_type"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
content_type | string | Required | enum: ["aW1hZ2UvcG5n","aW1hZ2UvanBlZw==","aW1hZ2UvanBn","YXBwbGljYXRpb24vcGRm"] | 文件 MIME 类型的 **base64** ，必填。仅支持 image/png、image/jpeg、image/jpg、application/pdf。  
scene | string | Optional | enum: ["general","bank","assessment","credit"]  
default: "general" | general=付款凭证（默认），bank=银行卡材料，assessment=专业认证，credit=提额申请。  
      
    
    {
      "content_type": "aW1hZ2UvcG5n",
      "scene": "bank"
    }
    
    

##  OtcBankReadiness

OtcBankReadiness

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
kyc | boolean | Optional |  | 新增 KYC 依赖的就绪占位；false 不表示 API 用户必须做地址证明或活体  
material_rules | boolean | Optional |  | 材料规则上下文是否已就绪；最终提交仍会重新校验配置  
      
    
    {
      "kyc": true,
      "material_rules": true
    }
    
    

##  OtcBankMaterialViewFile

OtcBankMaterialViewFile

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Optional |  | 文件受控引用；只可在服务端授权范围内用于提交  
file_type | string | Optional | enum: ["image/jpeg","image/png","application/pdf",""] | 文件 MIME；空字符串表示历史类型未知，不可直接提交  
name | string | Optional |  | 材料分类名称  
file_name | string | Optional |  | 展示文件名，历史文件可由对象名兜底  
url | string | Optional |  | 临时预览或下载 URL；不可作为提交 key，空值时不可预览  
      
    
    {
      "key": "string",
      "file_type": "image/jpeg",
      "name": "string",
      "file_name": "string",
      "url": "string"
    }
    
    

##  OtcUploadPreUploadData

预上传凭证与 S3 直传参数

类型 | 约束  
---|---  
object | required: ["file_key","url","fields","expires_in"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
file_key | string | Required |  | Base64 文件路径。付款凭证原样提交，bank_materials 和 relationship_proof 的 key 需解码一次。  
url | string | Required |  | S3 直传地址  
fields | OtcUploadPreUploadPolicyFields | Required | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"] | S3 POST Policy 签名字段，直传时作为 form-data 原样发送  
expires_in | integer | Required |  | Policy 有效期（秒），当前为 5400（90 分钟）；与 `fields.Policy` 内 `expiration` 对齐，过期后须重新调用本接口  
      
    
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
    
    

##  OtcBankComplianceDetail

OtcBankComplianceDetail

类型 | 约束  
---|---  
object | required: ["bank_id","status"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Required | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
status | integer | Required | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
is_default | integer | Optional | enum: [0,1] | 0=非默认；1=默认  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
  
**allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**bank_materials**

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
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
      "approved_at": "2026-12-24T08:54:54Z",
      "first_approved_at": "2026-12-24T08:54:54Z",
      "cooling_off_expire_at": "2026-12-24T08:54:54Z",
      "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankDetailData

OtcBankDetailData

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
current_bank_id | string | Optional | pattern: "^[1-9][0-9]*$" | 当前有效卡 ID；旧卡成功替换后指向当前卡  
bank_account_name | string | Optional |  | 银行户名，明文 UTF-8  
bank_name | string | Optional |  | 银行名称  
bank_country | string | Optional |  | 银行所在国家或地区编号  
bank_country_name | string | Optional |  | 银行所在国家或地区名称  
bank_address | string | Optional |  | 银行地址  
iban | string | Optional |  | 脱敏账号或 IBAN；未修改时重提应省略，修改时提交完整账号  
iban_masked | string | Optional |  | 脱敏账号，与 iban 展示一致  
swift | string | Optional |  | 银行 SWIFT/BIC  
remittance_line_number | string|null | Optional | nullable: true | Routing Number，可为空  
agent_bank_name | string|null | Optional | nullable: true | 中间行名称，可为空  
agent_bank_swift | string|null | Optional | nullable: true | 中间行 SWIFT，可为空  
status | integer | Optional | enum: [1,2,3,90,99,100] | 1=通过；2=待审；3=编辑中；90=无效；99=拒绝或成功替换的旧记录；100=已删除  
is_default | integer | Optional | enum: [0,1] | 0=非默认；1=默认  
is_same_name_account | integer | Optional | enum: [0,1] | 0=非同名；1=同名，由服务端计算  
is_corporate | integer | Optional | enum: [0,1] | 0=个人卡；1=企业卡  
compliance_status | string | Optional | enum: ["pending","pass","reject"] | 合规审核：pending=待审；pass=通过；reject=拒绝  
channel_status | string | Optional | enum: ["pending","pass","reject"] | 渠道审核：pending=待审；pass=通过；reject=拒绝  
channel_pending_reason | string|null | Optional | enum: ["to_authenticate","reviewing"]  
nullable: true | to_authenticate=待认证；reviewing=渠道审核中；null=无适用细分  
supplement_status | string | Optional | enum: ["none","to_submit","reviewing","reject","pass"] | none=无需补提；to_submit=待提交；reviewing=补提审核中；reject=补提拒绝；pass=补提通过  
review_version | integer(int64) | Optional | minimum: 0 | 重提使用当前拒绝申请的最新版本，不能自行递增  
submission_version | integer | Optional | minimum: 0 | 服务端提交轮次  
allowed_actions | array | Optional |  | 服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增  
binding_reason | string | Optional | maxLength: 500 | 非同名绑卡原因，最多 500 字符；无历史值为空  
withdrawal_relationship | string | Optional | maxLength: 500 | 出金关系说明，最多 500 字符；无历史值为空  
bank_materials | OtcBankMaterialViews | Optional | additionalProperties: false | 分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。  
quota | OtcBankQuota | Optional |  | 默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。  
original_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
active_supplement_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
replaced_by_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 银行卡 ID，十进制字符串  
compliance_memo | string|null | Optional | nullable: true | 合规审核备注  
channel_memo | string|null | Optional | nullable: true | 渠道审核备注  
reject_reason | string|null | Optional | nullable: true | 当前拒绝原因  
supplement_reject_reason | string|null | Optional | nullable: true | 补提拒绝原因  
approved_at | string(date-time)|null | Optional | nullable: true | 本次通过时间，UTC 时间  
first_approved_at | string(date-time)|null | Optional | nullable: true | 首次通过时间，UTC 时间  
cooling_off_expire_at | string(date-time)|null | Optional | nullable: true | 冷静期截止；同名新卡通常 24 小时、非同名 48 小时，以服务端策略为准，UTC 时间  
deadline_at | string(date-time)|null | Optional | nullable: true | 已生效补提活动截止时间；未配置为 null，UTC 时间  
cooling_off_remaining_seconds | integer | Optional | minimum: 0 | 剩余冷静期秒数  
can_order | boolean | Optional |  | 是否满足银行卡生命周期下单条件；仍须其他交易准入  
can_delete | boolean | Optional |  | 当前是否允许删除  
activation_pending | boolean | Optional |  | 是否双通过但仍待额度激活  
supplement_overdue | boolean | Optional |  | 是否补提逾期  
activation_block_reason | string|null | Optional | nullable: true | BANK_LIMIT_ACTIVE_REACHED=同时名额不足；无阻断为 null  
trade_block_reason | string|null | Optional | nullable: true | BANK_COOLING_OFF=冷静期；BANK_SUPPLEMENT_EXPIRED=补提逾期；无阻断为 null  
supplement_source | string | Optional | enum: ["none","legacy_rollout","missing_statement"] | none=无；legacy_rollout=存量迁移；missing_statement=缺流水  
lifecycle_reject_reason | string|null | Optional | enum: ["supplement_expired"]  
nullable: true | supplement_expired=补提逾期拒绝；其余为 null  
error_key | string | Optional |  | 业务错误标识  
message_key | string | Optional |  | 多语言文案键  
message_params | OtcBankMessageParams | Optional |  |   
limit | integer | Optional |  | 实际限制数量  
add_bank_permission | OtcBankAddPermission | Optional |  |   
errors | object | Optional |  | 字段路径到错误说明，例如 bank_materials.bank_statement.0.key  
pending_dependencies | array | Optional |  | 尚未就绪依赖  
  
**allowed_actions**

服务端当前允许动作：delete=删除；view=详情；supplement=补提；resubmit=拒绝重提；set_default=设默认；bind_new=重新新增

类型 | 约束  
---|---  
array |   
  
**allowed_actions / items**

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"delete"  
"view"  
"supplement"  
"resubmit"  
"set_default"  
"bind_new"  
  
**bank_materials**

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
OtcBankMaterialViews | additionalProperties: false  
  
**quota**

OtcBankQuota

默认个人累计 10、同时 5；企业累计 40、同时 20，实际以上限配置为准。合法存量补提沿原逻辑组，不新增累计占用。

类型 | 约束  
---|---  
OtcBankQuota |   
  
**message_params**

OtcBankMessageParams

类型 | 约束  
---|---  
OtcBankMessageParams |   
  
**add_bank_permission**

OtcBankAddPermission

类型 | 约束  
---|---  
OtcBankAddPermission |   
  
**errors**

字段路径到错误说明，例如 bank_materials.bank_statement.0.key

类型 | 约束  
---|---  
object |   
  
**errors / additionalProperties**

类型 | 约束  
---|---  
string |   
  
**pending_dependencies**

尚未就绪依赖

类型 | 约束  
---|---  
array |   
  
**pending_dependencies / items**

类型 | 约束  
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
      "approved_at": "2026-12-24T08:54:54Z",
      "first_approved_at": "2026-12-24T08:54:54Z",
      "cooling_off_expire_at": "2026-12-24T08:54:54Z",
      "deadline_at": "2026-12-24T08:54:54Z",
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
    
    

##  OtcBankAgreement

OtcBankAgreement

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
version | string|null | Optional | nullable: true | 无适用协议时为 null。corporate-declaration-placeholder-v1 缺少文案时，绑卡和补提均可省略协议字段。  
title | string | Optional |  | 当前语言的协议标题；未配置或翻译不完整时为空  
content | array | Optional |  | 协议正文段落，按顺序展示；空数组不能当成已展示协议  
requires_confirmation | boolean|null | Optional | nullable: true | true 表示须明确同意当前协议。false 表示当前不可确认，请检查 pending_dependencies 区分可省略协议字段的占位协议和未就绪的正式协议。null 表示无适用协议。  
pending_dependencies | array | Optional |  | 占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。  
  
**content**

协议正文段落，按顺序展示；空数组不能当成已展示协议

类型 | 约束  
---|---  
array |   
  
**content / items**

类型 | 约束  
---|---  
string |   
  
**pending_dependencies**

占位协议缺文案时为 []。包含 BANK_AGREEMENT_CONTENT_PENDING 时，正式协议尚未就绪，提交会返回 10010502。

类型 | 约束  
---|---  
array |   
  
**pending_dependencies / items**

类型 | 约束  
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
    
    

##  OtcBankMaterialReuse

OtcBankMaterialReuse

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
available | boolean | Optional |  | 同一用户、主体和公司户名下，已批准且符合当前要求的资料可复用。渠道仍需审核。  
source_bank_id | string|null | Optional | nullable: true  
pattern: "^[1-9][0-9]*$" | 复用来源卡 ID；无来源为 null  
      
    
    {
      "available": true,
      "source_bank_id": "1001"
    }
    
    

##  OtcStableCoinOrderCreateData

OtcStableCoinOrderCreateData

稳定币订单创建结果

类型 | 约束  
---|---  
object | required: ["order_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | integer(int64) | Required |  | 平台订单 ID  
merchant_order_id | string | Optional |  | 下单时传入的商户订单号，未传时不返回  
      
    
    {
      "order_id": 0,
      "merchant_order_id": "string"
    }
    
    

##  OtcBankMaterialRequirement

OtcBankMaterialRequirement

类型 | 约束  
---|---  
object | required: ["code"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
code | string | Required | enum: ["proof_account_opening","bank_statement","address_proof","certificate","hk_incorporation_certificate","share_holders","hk_annual_return","passport","share_holding_structure","additional"] | 材料分类：proof_account_opening=银行开户证明或包含户名和账号的银行卡照片；bank_statement=近三个月银行流水；独立于开户证明；address_proof=地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类；certificate=企业经营活动或注册证明，不是银行开户证明；hk_incorporation_certificate=香港公司注册证书 CI；按适用材料规则要求；share_holders=董事和股东信息证明；hk_annual_return=香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用；passport=董事和股东身份证明，建议护照；share_holding_structure=股权结构图，需董事签字、公章及适用的最终受益人信息；additional=其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
required | boolean | Optional |  | true=本次必填；false=选填；字段省略=适用条件未确定，不能按 false 推断  
scope | string | Optional | enum: ["bank","company","account"] | bank=当前银行卡；company=公司；account=账户身份  
min_files | integer|null | Optional | nullable: true  
minimum: 0 | 最少文件数量；条件未定为 null  
max_files | integer | Optional | enum: [5] | 每类最多 5 份  
min_file_bytes | integer | Optional | enum: [1] | 单文件至少 1 字节  
max_file_bytes | integer | Optional | enum: [10485760] | 单文件最多 10485760 字节，即 10MB  
allowed_file_types | array | Optional |  | 当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。  
reuse_status | string | Optional | enum: ["available","unavailable","pending"] | available=可沿用；unavailable=不可沿用；pending=复用证据待定  
reusable_files | array | Optional |  |   
reuse_reason | string | Optional |  | 材料沿用或不可复用原因，供展示参考  
  
**allowed_file_types**

当前材料分类允许的文件 MIME 类型。提交该分类材料时，file_type 使用这里返回的明文值。

类型 | 约束  
---|---  
array |   
  
**allowed_file_types / items**

文件 MIME 类型，例如 application/pdf。

类型 | 约束  
---|---  
string |   
  
**枚举值列表**

值  
---  
"image/jpeg"  
"image/png"  
"application/pdf"  
  
**reusable_files**

类型 | 约束  
---|---  
array |   
  
**reusable_files / items**

OtcBankMaterialViewFile

类型 | 约束  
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
    
    

##  OtcBankMaterialViews

OtcBankMaterialViews

分类文件集合。提交时每类最多 5 份，每份 1-10485760 字节；JPEG、PNG、PDF。省略分类保留授权材料，[] 清空该类，非空数组完整替换；必填分类清空且无有效替代会拒绝。回显有文件不等于允许跨卡复用。

类型 | 约束  
---|---  
object | additionalProperties: false  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
proof_account_opening | array | Optional |  | 银行开户证明或包含户名和账号的银行卡照片  
bank_statement | array | Optional |  | 近三个月银行流水；独立于开户证明  
address_proof | array | Optional |  | 地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类  
certificate | array | Optional |  | 企业经营活动或注册证明，不是银行开户证明  
hk_incorporation_certificate | array | Optional |  | 香港公司注册证书 CI；按适用材料规则要求  
share_holders | array | Optional |  | 董事和股东信息证明  
hk_annual_return | array | Optional |  | 香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用  
passport | array | Optional |  | 董事和股东身份证明，建议护照  
share_holding_structure | array | Optional |  | 股权结构图，需董事签字、公章及适用的最终受益人信息  
additional | array | Optional |  | 其他补充材料；历史 funds_statement 归入此类，不等同银行流水  
  
**proof_account_opening**

银行开户证明或包含户名和账号的银行卡照片

类型 | 约束  
---|---  
array |   
  
**proof_account_opening / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**bank_statement**

近三个月银行流水；独立于开户证明

类型 | 约束  
---|---  
array |   
  
**bank_statement / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**address_proof**

地址证明兼容分类；API 新增银行卡豁免地址证明校验，不要求提交此分类

类型 | 约束  
---|---  
array |   
  
**address_proof / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**certificate**

企业经营活动或注册证明，不是银行开户证明

类型 | 约束  
---|---  
array |   
  
**certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**hk_incorporation_certificate**

香港公司注册证书 CI；按适用材料规则要求

类型 | 约束  
---|---  
array |   
  
**hk_incorporation_certificate / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**share_holders**

董事和股东信息证明

类型 | 约束  
---|---  
array |   
  
**share_holders / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**hk_annual_return**

香港公司年报 NAR1 或法团成立表 NNC1；按公司情况适用

类型 | 约束  
---|---  
array |   
  
**hk_annual_return / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**passport**

董事和股东身份证明，建议护照

类型 | 约束  
---|---  
array |   
  
**passport / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**share_holding_structure**

股权结构图，需董事签字、公章及适用的最终受益人信息

类型 | 约束  
---|---  
array |   
  
**share_holding_structure / items**

OtcBankMaterialViewFile

类型 | 约束  
---|---  
OtcBankMaterialViewFile |   
  
**additional**

其他补充材料；历史 funds_statement 归入此类，不等同银行流水

类型 | 约束  
---|---  
array |   
  
**additional / items**

OtcBankMaterialViewFile

类型 | 约束  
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
    
    

##  OtcUploadPreUploadPolicyFields

S3 POST Policy 签名字段，直传时作为 form-data 原样发送

类型 | 约束  
---|---  
object | required: ["key","Content-Type","X-Amz-Credential","X-Amz-Algorithm","X-Amz-Date","Policy","X-Amz-Signature"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
key | string | Required |  | 临时 object 明文路径，与 base64_decode(file_key) 一致  
Content-Type | string | Required |  | 须与预上传请求的 content_type 解码后一致  
X-Amz-Credential | string | Required |  | AWS 临时凭证与作用域，直传时原样提交  
X-Amz-Algorithm | string | Required |  | AWS 签名算法，直传时原样提交  
X-Amz-Date | string | Required |  | AWS 签名时间，直传时原样提交  
Policy | string | Required |  | base64 编码的 S3 POST Policy，直传时原样提交  
X-Amz-Signature | string | Required |  | S3 POST Policy 签名，直传时原样提交  
      
    
    {
      "key": "string",
      "Content-Type": "string",
      "X-Amz-Credential": "string",
      "X-Amz-Algorithm": "string",
      "X-Amz-Date": "string",
      "Policy": "string",
      "X-Amz-Signature": "string"
    }