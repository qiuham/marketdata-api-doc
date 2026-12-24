---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/zh_CN/crossexprediction
api_type: Trading
updated_at: 2026-12-24 19:04:00.607770
---

# CrossExPrediction

预测市场以 USDC 计价。先查询交易规则，使用 symbol 选择市场，使用 outcome 选择结果，再用 side 指定买入或卖出。 例如，买入 NO 表示买入 no_outcome 对应的份额，卖出 YES 表示卖出已持有的 yes_outcome 份额。

##  查询预测市场交易规则🔒 需要认证

GET`/crossex/prediction/rule/symbols`

GET `/crossex/prediction/rule/symbols`

_查询预测市场交易规则_

返回市场问题、结果名称、资产 ID、交易精度和最小委托要求。下单时请使用返回的完整 symbol。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 市场标识列表，多个标识用英文逗号分隔。省略时返回全部市场。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionSymbolInfo]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionSymbolInfo

类型 | 约束  
---|---  
CrossexPredictionSymbolInfo |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Optional |  | 市场标识  
exchange_type | string | Optional |  | 交易所  
market_id | string | Optional |  | 市场ID  
title | string | Optional |  | 事件标题  
question | string | Optional |  | 市场问题  
slug | string | Optional |  | 市场短链接标识  
yes_outcome | string | Optional |  | YES对应的结果名称  
no_outcome | string | Optional |  | NO对应的结果名称  
yes_asset_id | string | Optional |  | YES对应的资产ID  
no_asset_id | string | Optional |  | NO对应的资产ID  
state | string | Optional |  | 市场状态  
min_size | string | Optional |  | 最小委托份额  
min_notional | string | Optional |  | 最小委托金额（USDC）  
lot_size | string | Optional |  | 数量步长  
tick_size | string | Optional |  | 价格步长  
taker_rate | string | Optional |  | 吃单费率  
maker_rate | string | Optional |  | 挂单返佣率  
fee_type | string | Optional |  | 费用类型  
start_time | integer(int64) | Optional |  | 市场开始时间（毫秒）  
end_time | integer(int64) | Optional |  | 市场结束时间（毫秒）  
  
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
    
    url = '/crossex/prediction/rule/symbols'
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
    url="/crossex/prediction/rule/symbols"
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
    
    
    [
      {
        "symbol": "POLYMARKET_123456",
        "exchange_type": "POLYMARKET",
        "market_id": "123456",
        "title": "Bitcoin price prediction",
        "question": "Will Bitcoin exceed $100,000 before the specified date?",
        "slug": "btc-above-100000",
        "yes_outcome": "Yes",
        "no_outcome": "No",
        "yes_asset_id": "12345678901",
        "no_asset_id": "12345678902",
        "state": "live",
        "min_size": "5",
        "min_notional": "1",
        "lot_size": "0.01",
        "tick_size": "0.01",
        "taker_rate": "0.03",
        "maker_rate": "0",
        "fee_type": "crypto",
        "start_time": 1796083200000,
        "end_time": 1798761600000
      }
    ]
    

##  查询预测市场账户🔒 需要认证

GET`/crossex/fund_accounts`

GET `/crossex/fund_accounts`

_查询预测市场账户_

查询当前账户各币种的总余额和可用余额。限频：每 10 秒 200 次请求。

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | CrossexFundAccount  
  
### 返回格式

状态码 **200**

CrossexFundAccount

类型 | 约束  
---|---  
CrossexFundAccount |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
assets | array | Optional |  |   
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
**assets**

类型 | 约束  
---|---  
array |   
  
**assets / items**

CrossexFundAsset

类型 | 约束  
---|---  
CrossexFundAsset |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
coin | string | Optional |  | 币种  
available_balance | string | Optional |  | 可用余额  
balance | string | Optional |  | 总余额  
  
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
    
    url = '/crossex/fund_accounts'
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
    url="/crossex/fund_accounts"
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
      "user_id": 10001,
      "assets": [
        {
          "user_id": 10001,
          "coin": "USDC",
          "available_balance": "94.8",
          "balance": "94.8"
        }
      ],
      "create_time": 1797292800000,
      "update_time": 1797292801000
    }
    

##  预测市场下单🔒 需要认证

POST`/crossex/prediction/orders`

POST `/crossex/prediction/orders`

_预测市场下单_

限价单须指定 qty 和 price，委托金额不得小于 min_notional。市价买单使用 quote_qty 指定 USDC 金额，市价卖单使用 qty 指定份额。返回订单号后，可查询订单确认成交状态。限频：每 10 秒 100 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexPredictionOrderRequest | 是 |   
symbol | body | string | 是 | 预测市场标识，通过查询预测市场交易规则获取。  
outcome | body | string | 是 | 结果方向。YES 和 NO 分别对应交易规则中的 yes_outcome 和 no_outcome。  
side | body | string | 是 | 买卖方向。BUY 买入，SELL 卖出。  
type | body | string | 否 | 订单类型。LIMIT 限价单，MARKET 市价单。  
time_in_force | body | string | 是 | 限价单支持 GTC（持续有效）和 POC（只做挂单）。市价单支持 IOC（立即成交并取消剩余部分）和 FOK（全部成交或取消）。  
qty | body | string | 否 | 委托份额。限价单和市价卖单必填，须大于 0 且不超过 1000000，满足 min_size 和 lot_size。市价买单忽略此字段。  
quote_qty | body | string | 否 | 市价买单必填，单位为 USDC。金额不超过 1000000，向下截断至一位小数后须大于 0。  
price | body | string | 否 | 每份限价，限价单必填。须大于 0、小于 1，且为 tick_size 的整数倍。市价单忽略此字段。  
text | body | string | 否 | 用户自定义订单号。仅支持英文字母、数字、下划线和短横线。留空时使用系统订单号。  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
outcome | YES  
outcome | NO  
side | BUY  
side | SELL  
type | LIMIT  
type | MARKET  
time_in_force | GTC  
time_in_force | POC  
time_in_force | IOC  
time_in_force | FOK  
  
####  请求体结构

CrossexPredictionOrderRequest

请求体结构类型 | 约束  
---|---  
CrossexPredictionOrderRequest | required: ["symbol","outcome","side","time_in_force"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 预测市场标识，通过查询预测市场交易规则获取。  
outcome | string | Required | enum: ["YES","NO"] | 结果方向。YES 和 NO 分别对应交易规则中的 yes_outcome 和 no_outcome。  
side | string | Required | enum: ["BUY","SELL"] | 买卖方向。BUY 买入，SELL 卖出。  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | 订单类型。LIMIT 限价单，MARKET 市价单。  
time_in_force | string | Required | enum: ["GTC","POC","IOC","FOK"] | 限价单支持 GTC（持续有效）和 POC（只做挂单）。市价单支持 IOC（立即成交并取消剩余部分）和 FOK（全部成交或取消）。  
qty | string | Optional |  | 委托份额。限价单和市价卖单必填，须大于 0 且不超过 1000000，满足 min_size 和 lot_size。市价买单忽略此字段。  
quote_qty | string | Optional |  | 市价买单必填，单位为 USDC。金额不超过 1000000，向下截断至一位小数后须大于 0。  
price | string | Optional |  | 每份限价，限价单必填。须大于 0、小于 1，且为 tick_size 的整数倍。市价单忽略此字段。  
text | string | Optional | maxLength: 64  
pattern: "^[a-zA-Z0-9_-]*$" | 用户自定义订单号。仅支持英文字母、数字、下划线和短横线。留空时使用系统订单号。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 请求已受理 | CrossexOrderActionResponse  
  
### 返回格式

状态码 **200**

CrossexOrderActionResponse

类型 | 约束  
---|---  
CrossexOrderActionResponse | required: ["order_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单号  
text | string | Required |  | 用户自定义订单号  
  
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
    
    url = '/crossex/prediction/orders'
    query_param = ''
    body='{"symbol":"POLYMARKET_123456","outcome":"YES","side":"BUY","type":"LIMIT","time_in_force":"GTC","qty":"10","price":"0.52","text":"prediction-001"}'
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
    url="/crossex/prediction/orders"
    query_param=""
    body_param='{"symbol":"POLYMARKET_123456","outcome":"YES","side":"BUY","type":"LIMIT","time_in_force":"GTC","qty":"10","price":"0.52","text":"prediction-001"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "POLYMARKET_123456",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "time_in_force": "GTC",
      "qty": "10",
      "price": "0.52",
      "text": "prediction-001"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "order_id": "123456789",
      "text": "prediction-001"
    }
    

##  查询预测市场单笔订单🔒 需要认证

GET`/crossex/prediction/orders/{order_id}`

GET `/crossex/prediction/orders/{order_id}`

_查询预测市场单笔订单_

按系统订单号或用户自定义订单号查询当前或历史订单。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 系统订单号或用户自定义订单号 text  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | CrossexPredictionOrder  
  
### 返回格式

状态码 **200**

CrossexPredictionOrder

类型 | 约束  
---|---  
CrossexPredictionOrder |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向（YES、NO）  
side | string | Optional |  | 买卖方向（BUY、SELL）  
type | string | Optional |  | 订单类型（LIMIT、MARKET）  
attribute | string | Optional |  | 订单属性（COMMON为普通订单，PREDICTION_SETTLEMENT为结算订单）  
qty | string | Optional |  | 委托份额  
quote_qty | string | Optional |  | 市价买入金额  
price | string | Optional |  | 委托价格  
executed_qty | string | Optional |  | 累计成交份额  
executed_avg_price | string | Optional |  | 成交均价  
executed_amount | string | Optional |  | 累计成交金额  
time_in_force | string | Optional |  | 订单有效方式  
state | string | Optional |  | 订单状态（NEW、OPEN、PARTIALLY_FILLED、FILLED、CANCELLED、REJECT、FAIL）  
reason | string | Optional |  | 订单状态原因  
last_executed_qty | string | Optional |  | 最近一次成交份额  
last_executed_price | string | Optional |  | 最近一次成交价格  
last_executed_amount | string | Optional |  | 最近一次成交金额  
fee | string | Optional |  | 手续费  
fee_coin | string | Optional |  | 手续费币种  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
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
    
    url = '/crossex/prediction/orders/string'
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
    url="/crossex/prediction/orders/string"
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
      "user_id": 10001,
      "order_id": 123456789,
      "text": "prediction-001",
      "symbol": "POLYMARKET_123456",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "attribute": "COMMON",
      "qty": "10",
      "quote_qty": "0",
      "price": "0.52",
      "executed_qty": "10",
      "executed_avg_price": "0.52",
      "executed_amount": "5.2",
      "time_in_force": "GTC",
      "state": "FILLED",
      "reason": "",
      "last_executed_qty": "10",
      "last_executed_price": "0.52",
      "last_executed_amount": "5.2",
      "fee": "0",
      "fee_coin": "USDC",
      "create_time": 1797292800000,
      "update_time": 1797292801000
    }
    

##  撤销预测市场订单🔒 需要认证

DELETE`/crossex/prediction/orders/{order_id}`

DELETE `/crossex/prediction/orders/{order_id}`

_撤销预测市场订单_

撤销尚未结束的订单。撤单请求受理后，请查询订单确认最终状态。限频：每 10 秒 100 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 系统订单号或用户自定义订单号 text  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 请求已受理 | CrossexOrderActionResponse  
  
### 返回格式

状态码 **200**

CrossexOrderActionResponse

类型 | 约束  
---|---  
CrossexOrderActionResponse | required: ["order_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单号  
text | string | Required |  | 用户自定义订单号  
  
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
    
    url = '/crossex/prediction/orders/string'
    query_param = ''
    # `gen_sign` 的实现参考认证一章
    sign_headers = gen_sign('DELETE', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('DELETE', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="DELETE"
    url="/crossex/prediction/orders/string"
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
      "order_id": "123456789",
      "text": "prediction-001"
    }
    

##  查询预测市场当前委托🔒 需要认证

GET`/crossex/prediction/open_orders`

GET `/crossex/prediction/open_orders`

_查询预测市场当前委托_

返回尚未结束的订单，可按市场和交易所筛选。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 市场标识，例如 POLYMARKET_123456  
exchange_type | 请求参数 | string | 否 | 交易所，例如 POLYMARKET  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionOrder

类型 | 约束  
---|---  
CrossexPredictionOrder |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向（YES、NO）  
side | string | Optional |  | 买卖方向（BUY、SELL）  
type | string | Optional |  | 订单类型（LIMIT、MARKET）  
attribute | string | Optional |  | 订单属性（COMMON为普通订单，PREDICTION_SETTLEMENT为结算订单）  
qty | string | Optional |  | 委托份额  
quote_qty | string | Optional |  | 市价买入金额  
price | string | Optional |  | 委托价格  
executed_qty | string | Optional |  | 累计成交份额  
executed_avg_price | string | Optional |  | 成交均价  
executed_amount | string | Optional |  | 累计成交金额  
time_in_force | string | Optional |  | 订单有效方式  
state | string | Optional |  | 订单状态（NEW、OPEN、PARTIALLY_FILLED、FILLED、CANCELLED、REJECT、FAIL）  
reason | string | Optional |  | 订单状态原因  
last_executed_qty | string | Optional |  | 最近一次成交份额  
last_executed_price | string | Optional |  | 最近一次成交价格  
last_executed_amount | string | Optional |  | 最近一次成交金额  
fee | string | Optional |  | 手续费  
fee_coin | string | Optional |  | 手续费币种  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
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
    
    url = '/crossex/prediction/open_orders'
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
    url="/crossex/prediction/open_orders"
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
    
    
    [
      {
        "user_id": 10001,
        "order_id": 123456789,
        "text": "prediction-001",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "attribute": "COMMON",
        "qty": "10",
        "quote_qty": "0",
        "price": "0.52",
        "executed_qty": "0",
        "executed_avg_price": "0",
        "executed_amount": "0",
        "time_in_force": "GTC",
        "state": "OPEN",
        "reason": "",
        "last_executed_qty": "0",
        "last_executed_price": "0",
        "last_executed_amount": "0",
        "fee": "0",
        "fee_coin": "USDC",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  查询预测市场当前持仓🔒 需要认证

GET`/crossex/prediction/positions`

GET `/crossex/prediction/positions`

_查询预测市场当前持仓_

仅返回持仓份额大于零的仓位，按创建时间倒序排列。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 市场标识，例如 POLYMARKET_123456  
exchange_type | 请求参数 | string | 否 | 交易所，例如 POLYMARKET  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionPosition]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionPosition

类型 | 约束  
---|---  
CrossexPredictionPosition |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_id | integer(int64) | Optional |  | 仓位ID  
user_id | integer(int64) | Optional |  | 用户ID  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
asset_id | string | Optional |  | 结果资产ID  
position_qty | string | Optional |  | 持仓份额  
position_value | string | Optional |  | 持仓价值  
upnl | string | Optional |  | 未实现盈亏  
upnl_rate | string | Optional |  | 未实现盈亏率  
entry_price | string | Optional |  | 开仓均价  
last_price | string | Optional |  | 最新价格  
fee | string | Optional |  | 手续费  
closed_pnl | string | Optional |  | 已平仓盈亏  
closed_pnl_rate | string | Optional |  | 已平仓盈亏率  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓份额  
closed_qty | string | Optional |  | 已平仓份额  
closed_value | string | Optional |  | 已平仓金额  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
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
    
    url = '/crossex/prediction/positions'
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
    url="/crossex/prediction/positions"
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
    
    
    [
      {
        "position_id": 234567890,
        "user_id": 10001,
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "asset_id": "12345678901",
        "position_qty": "10",
        "position_value": "5.2",
        "upnl": "0",
        "upnl_rate": "0",
        "entry_price": "0.52",
        "last_price": "0.52",
        "fee": "0",
        "closed_pnl": "0",
        "closed_pnl_rate": "0",
        "closed_avg_price": "0",
        "max_position_qty": "10",
        "closed_qty": "0",
        "closed_value": "0",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  查询预测市场历史订单🔒 需要认证

GET`/crossex/prediction/history_orders`

GET `/crossex/prediction/history_orders`

_查询预测市场历史订单_

多个筛选条件同时生效。按创建时间倒序返回。时间范围最早为 2025-01-01 00:00:00 UTC，同时指定时 from 不得晚于 to。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 市场标识，例如 POLYMARKET_123456  
order_id | 请求参数 | integer(int64) | 否 | 系统订单号  
text | 请求参数 | string | 否 | 用户自定义订单号  
attributes | 请求参数 | string | 否 | 订单属性，多个值用英文逗号分隔。COMMON 为普通订单，PREDICTION_SETTLEMENT 为结算订单。  
from | 请求参数 | integer(int64) | 否 | 起始毫秒时间戳，包含该时刻  
to | 请求参数 | integer(int64) | 否 | 结束毫秒时间戳，包含该时刻  
page | 请求参数 | integer | 否 | 页码，从 1 开始  
limit | 请求参数 | integer | 否 | 每页记录数  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionOrder

类型 | 约束  
---|---  
CrossexPredictionOrder |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向（YES、NO）  
side | string | Optional |  | 买卖方向（BUY、SELL）  
type | string | Optional |  | 订单类型（LIMIT、MARKET）  
attribute | string | Optional |  | 订单属性（COMMON为普通订单，PREDICTION_SETTLEMENT为结算订单）  
qty | string | Optional |  | 委托份额  
quote_qty | string | Optional |  | 市价买入金额  
price | string | Optional |  | 委托价格  
executed_qty | string | Optional |  | 累计成交份额  
executed_avg_price | string | Optional |  | 成交均价  
executed_amount | string | Optional |  | 累计成交金额  
time_in_force | string | Optional |  | 订单有效方式  
state | string | Optional |  | 订单状态（NEW、OPEN、PARTIALLY_FILLED、FILLED、CANCELLED、REJECT、FAIL）  
reason | string | Optional |  | 订单状态原因  
last_executed_qty | string | Optional |  | 最近一次成交份额  
last_executed_price | string | Optional |  | 最近一次成交价格  
last_executed_amount | string | Optional |  | 最近一次成交金额  
fee | string | Optional |  | 手续费  
fee_coin | string | Optional |  | 手续费币种  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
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
    
    url = '/crossex/prediction/history_orders'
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
    url="/crossex/prediction/history_orders"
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
    
    
    [
      {
        "user_id": 10001,
        "order_id": 123456789,
        "text": "prediction-001",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "type": "LIMIT",
        "attribute": "COMMON",
        "qty": "10",
        "quote_qty": "0",
        "price": "0.52",
        "executed_qty": "10",
        "executed_avg_price": "0.52",
        "executed_amount": "5.2",
        "time_in_force": "GTC",
        "state": "FILLED",
        "reason": "",
        "last_executed_qty": "10",
        "last_executed_price": "0.52",
        "last_executed_amount": "5.2",
        "fee": "0",
        "fee_coin": "USDC",
        "create_time": 1797292800000,
        "update_time": 1797292801000
      }
    ]
    

##  查询预测市场成交记录🔒 需要认证

GET`/crossex/prediction/history_trades`

GET `/crossex/prediction/history_trades`

_查询预测市场成交记录_

查询每笔成交的价格、份额、手续费及已实现盈亏。按创建时间倒序返回。时间范围最早为 2025-01-01 00:00:00 UTC，同时指定时 from 不得晚于 to。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 市场标识，例如 POLYMARKET_123456  
order_id | 请求参数 | integer(int64) | 否 | 系统订单号  
from | 请求参数 | integer(int64) | 否 | 起始毫秒时间戳，包含该时刻  
to | 请求参数 | integer(int64) | 否 | 结束毫秒时间戳，包含该时刻  
page | 请求参数 | integer | 否 | 页码，从 1 开始  
limit | 请求参数 | integer | 否 | 每页记录数  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionTransaction]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionTransaction

类型 | 约束  
---|---  
CrossexPredictionTransaction |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
transaction_id | integer(int64) | Optional |  | 成交ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
exchange_type | string | Optional |  | 交易所  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
side | string | Optional |  | 买卖方向  
qty | string | Optional |  | 成交份额  
price | string | Optional |  | 成交价格  
fee_coin | string | Optional |  | 手续费币种  
fee | string | Optional |  | 手续费  
fee_rate | string | Optional |  | 手续费率  
match_role | string | Optional |  | 成交角色（MAKER、TAKER）  
rpnl | string | Optional |  | 已实现盈亏  
create_time | integer(int64) | Optional |  | 成交时间（毫秒）  
  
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
    
    url = '/crossex/prediction/history_trades'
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
    url="/crossex/prediction/history_trades"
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
    
    
    [
      {
        "user_id": 10001,
        "transaction_id": 345678901,
        "order_id": 123456789,
        "text": "prediction-001",
        "exchange_type": "POLYMARKET",
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "side": "BUY",
        "qty": "10",
        "price": "0.52",
        "fee_coin": "USDC",
        "fee": "0",
        "fee_rate": "0",
        "match_role": "MAKER",
        "rpnl": "0",
        "create_time": 1797292800000
      }
    ]
    

##  查询预测市场历史仓位🔒 需要认证

GET`/crossex/prediction/history_positions`

GET `/crossex/prediction/history_positions`

_查询预测市场历史仓位_

查询部分或全部平仓的记录。按创建时间倒序返回。时间范围最早为 2025-01-01 00:00:00 UTC，同时指定时 from 不得晚于 to。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 市场标识，例如 POLYMARKET_123456  
from | 请求参数 | integer(int64) | 否 | 起始毫秒时间戳，包含该时刻  
to | 请求参数 | integer(int64) | 否 | 结束毫秒时间戳，包含该时刻  
page | 请求参数 | integer | 否 | 页码，从 1 开始  
limit | 请求参数 | integer | 否 | 每页记录数  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexPredictionPositionHistory]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPredictionPositionHistory

类型 | 约束  
---|---  
CrossexPredictionPositionHistory |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
position_id | integer(int64) | Optional |  | 仓位ID  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
closed_type | string | Optional |  | 平仓类型（PARTIAL_CLOSED为部分平仓，COMPLETE_CLOSED为全部平仓）  
closed_pnl | string | Optional |  | 已平仓盈亏  
closed_pnl_rate | string | Optional |  | 已平仓盈亏率  
open_avg_price | string | Optional |  | 开仓均价  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓份额  
closed_qty | string | Optional |  | 平仓份额  
fee | string | Optional |  | 手续费  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
closed_value | string | Optional |  | 平仓金额  
  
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
    
    url = '/crossex/prediction/history_positions'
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
    url="/crossex/prediction/history_positions"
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
    
    
    [
      {
        "user_id": 10001,
        "position_id": 234567890,
        "symbol": "POLYMARKET_123456",
        "outcome": "YES",
        "closed_type": "COMPLETE_CLOSED",
        "closed_pnl": "0",
        "closed_pnl_rate": "0",
        "open_avg_price": "0.52",
        "closed_avg_price": "0.52",
        "max_position_qty": "10",
        "closed_qty": "10",
        "fee": "0",
        "create_time": 1797292800000,
        "update_time": 1797292801000,
        "closed_value": "5.2"
      }
    ]
    

##  查询预测市场账户流水🔒 需要认证

GET`/crossex/fund_account_book`

GET `/crossex/fund_account_book`

_查询预测市场账户流水_

查询资金变动金额和变动后余额。按创建时间倒序返回。时间范围最早为 2025-01-01 00:00:00 UTC，同时指定时 from 不得晚于 to。限频：每 10 秒 200 次请求。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
coin | 请求参数 | string | 否 | 币种，例如 USDC  
statement_type | 请求参数 | string | 否 | 流水类型。TRANSFER_IN 转入，TRANSFER_OUT 转出，TRANSACTION 交易，TRADING_FEE 交易手续费，OTHER 其他。  
from | 请求参数 | integer(int64) | 否 | 起始毫秒时间戳，包含该时刻  
to | 请求参数 | integer(int64) | 否 | 结束毫秒时间戳，包含该时刻  
page | 请求参数 | integer | 否 | 页码，从 1 开始  
limit | 请求参数 | integer | 否 | 每页记录数  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [CrossexFundAccountBook]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexFundAccountBook

类型 | 约束  
---|---  
CrossexFundAccountBook |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
id | string | Optional |  | 流水ID  
business_id | string | Optional |  | 关联业务ID  
coin | string | Optional |  | 币种  
symbol | string | Optional |  | 市场标识  
statement_type | string | Optional |  | 流水类型  
exchange_type | string | Optional |  | 交易所  
balance | string | Optional |  | 变动后余额  
change | string | Optional |  | 变动金额  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
  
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
    
    url = '/crossex/fund_account_book'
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
    url="/crossex/fund_account_book"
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
    
    
    [
      {
        "user_id": 10001,
        "id": "456789012",
        "business_id": "345678901",
        "coin": "USDC",
        "symbol": "POLYMARKET_123456",
        "statement_type": "TRANSACTION",
        "exchange_type": "POLYMARKET",
        "balance": "94.8",
        "change": "-5.2",
        "create_time": 1797292800000
      }
    ]
    

#  模型

##  CrossexPredictionSymbolInfo

CrossexPredictionSymbolInfo

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Optional |  | 市场标识  
exchange_type | string | Optional |  | 交易所  
market_id | string | Optional |  | 市场ID  
title | string | Optional |  | 事件标题  
question | string | Optional |  | 市场问题  
slug | string | Optional |  | 市场短链接标识  
yes_outcome | string | Optional |  | YES对应的结果名称  
no_outcome | string | Optional |  | NO对应的结果名称  
yes_asset_id | string | Optional |  | YES对应的资产ID  
no_asset_id | string | Optional |  | NO对应的资产ID  
state | string | Optional |  | 市场状态  
min_size | string | Optional |  | 最小委托份额  
min_notional | string | Optional |  | 最小委托金额（USDC）  
lot_size | string | Optional |  | 数量步长  
tick_size | string | Optional |  | 价格步长  
taker_rate | string | Optional |  | 吃单费率  
maker_rate | string | Optional |  | 挂单返佣率  
fee_type | string | Optional |  | 费用类型  
start_time | integer(int64) | Optional |  | 市场开始时间（毫秒）  
end_time | integer(int64) | Optional |  | 市场结束时间（毫秒）  
      
    
    {
      "symbol": "string",
      "exchange_type": "string",
      "market_id": "string",
      "title": "string",
      "question": "string",
      "slug": "string",
      "yes_outcome": "string",
      "no_outcome": "string",
      "yes_asset_id": "string",
      "no_asset_id": "string",
      "state": "string",
      "min_size": "string",
      "min_notional": "string",
      "lot_size": "string",
      "tick_size": "string",
      "taker_rate": "string",
      "maker_rate": "string",
      "fee_type": "string",
      "start_time": 0,
      "end_time": 0
    }
    
    

##  CrossexPredictionOrder

CrossexPredictionOrder

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向（YES、NO）  
side | string | Optional |  | 买卖方向（BUY、SELL）  
type | string | Optional |  | 订单类型（LIMIT、MARKET）  
attribute | string | Optional |  | 订单属性（COMMON为普通订单，PREDICTION_SETTLEMENT为结算订单）  
qty | string | Optional |  | 委托份额  
quote_qty | string | Optional |  | 市价买入金额  
price | string | Optional |  | 委托价格  
executed_qty | string | Optional |  | 累计成交份额  
executed_avg_price | string | Optional |  | 成交均价  
executed_amount | string | Optional |  | 累计成交金额  
time_in_force | string | Optional |  | 订单有效方式  
state | string | Optional |  | 订单状态（NEW、OPEN、PARTIALLY_FILLED、FILLED、CANCELLED、REJECT、FAIL）  
reason | string | Optional |  | 订单状态原因  
last_executed_qty | string | Optional |  | 最近一次成交份额  
last_executed_price | string | Optional |  | 最近一次成交价格  
last_executed_amount | string | Optional |  | 最近一次成交金额  
fee | string | Optional |  | 手续费  
fee_coin | string | Optional |  | 手续费币种  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
      
    
    {
      "user_id": 0,
      "order_id": 0,
      "text": "string",
      "symbol": "string",
      "outcome": "string",
      "side": "string",
      "type": "string",
      "attribute": "string",
      "qty": "string",
      "quote_qty": "string",
      "price": "string",
      "executed_qty": "string",
      "executed_avg_price": "string",
      "executed_amount": "string",
      "time_in_force": "string",
      "state": "string",
      "reason": "string",
      "last_executed_qty": "string",
      "last_executed_price": "string",
      "last_executed_amount": "string",
      "fee": "string",
      "fee_coin": "string",
      "create_time": 0,
      "update_time": 0
    }
    
    

##  CrossexPredictionOrderRequest

CrossexPredictionOrderRequest

类型 | 约束  
---|---  
object | required: ["symbol","outcome","side","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 预测市场标识，通过查询预测市场交易规则获取。  
outcome | string | Required | enum: ["YES","NO"] | 结果方向。YES 和 NO 分别对应交易规则中的 yes_outcome 和 no_outcome。  
side | string | Required | enum: ["BUY","SELL"] | 买卖方向。BUY 买入，SELL 卖出。  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | 订单类型。LIMIT 限价单，MARKET 市价单。  
time_in_force | string | Required | enum: ["GTC","POC","IOC","FOK"] | 限价单支持 GTC（持续有效）和 POC（只做挂单）。市价单支持 IOC（立即成交并取消剩余部分）和 FOK（全部成交或取消）。  
qty | string | Optional |  | 委托份额。限价单和市价卖单必填，须大于 0 且不超过 1000000，满足 min_size 和 lot_size。市价买单忽略此字段。  
quote_qty | string | Optional |  | 市价买单必填，单位为 USDC。金额不超过 1000000，向下截断至一位小数后须大于 0。  
price | string | Optional |  | 每份限价，限价单必填。须大于 0、小于 1，且为 tick_size 的整数倍。市价单忽略此字段。  
text | string | Optional | maxLength: 64  
pattern: "^[a-zA-Z0-9_-]*$" | 用户自定义订单号。仅支持英文字母、数字、下划线和短横线。留空时使用系统订单号。  
      
    
    {
      "symbol": "string",
      "outcome": "YES",
      "side": "BUY",
      "type": "LIMIT",
      "time_in_force": "GTC",
      "qty": "string",
      "quote_qty": "string",
      "price": "string",
      "text": "string"
    }
    
    

##  CrossexPredictionPositionHistory

CrossexPredictionPositionHistory

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
position_id | integer(int64) | Optional |  | 仓位ID  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
closed_type | string | Optional |  | 平仓类型（PARTIAL_CLOSED为部分平仓，COMPLETE_CLOSED为全部平仓）  
closed_pnl | string | Optional |  | 已平仓盈亏  
closed_pnl_rate | string | Optional |  | 已平仓盈亏率  
open_avg_price | string | Optional |  | 开仓均价  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓份额  
closed_qty | string | Optional |  | 平仓份额  
fee | string | Optional |  | 手续费  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
closed_value | string | Optional |  | 平仓金额  
      
    
    {
      "user_id": 0,
      "position_id": 0,
      "symbol": "string",
      "outcome": "string",
      "closed_type": "string",
      "closed_pnl": "string",
      "closed_pnl_rate": "string",
      "open_avg_price": "string",
      "closed_avg_price": "string",
      "max_position_qty": "string",
      "closed_qty": "string",
      "fee": "string",
      "create_time": 0,
      "update_time": 0,
      "closed_value": "string"
    }
    
    

##  CrossexOrderActionResponse

CrossexOrderActionResponse

类型 | 约束  
---|---  
object | required: ["order_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单号  
text | string | Required |  | 用户自定义订单号  
      
    
    {
      "order_id": "string",
      "text": "string"
    }
    
    

##  CrossexPredictionTransaction

CrossexPredictionTransaction

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
transaction_id | integer(int64) | Optional |  | 成交ID  
order_id | integer(int64) | Optional |  | 订单号  
text | string | Optional |  | 用户自定义订单号  
exchange_type | string | Optional |  | 交易所  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
side | string | Optional |  | 买卖方向  
qty | string | Optional |  | 成交份额  
price | string | Optional |  | 成交价格  
fee_coin | string | Optional |  | 手续费币种  
fee | string | Optional |  | 手续费  
fee_rate | string | Optional |  | 手续费率  
match_role | string | Optional |  | 成交角色（MAKER、TAKER）  
rpnl | string | Optional |  | 已实现盈亏  
create_time | integer(int64) | Optional |  | 成交时间（毫秒）  
      
    
    {
      "user_id": 0,
      "transaction_id": 0,
      "order_id": 0,
      "text": "string",
      "exchange_type": "string",
      "symbol": "string",
      "outcome": "string",
      "side": "string",
      "qty": "string",
      "price": "string",
      "fee_coin": "string",
      "fee": "string",
      "fee_rate": "string",
      "match_role": "string",
      "rpnl": "string",
      "create_time": 0
    }
    
    

##  CrossexFundAccount

CrossexFundAccount

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
assets | array | Optional |  |   
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
  
**assets**

类型 | 约束  
---|---  
array |   
  
**assets / items**

CrossexFundAsset

类型 | 约束  
---|---  
CrossexFundAsset |   
      
    
    {
      "user_id": 0,
      "assets": [
        {
          "user_id": 0,
          "coin": "string",
          "available_balance": "string",
          "balance": "string"
        }
      ],
      "create_time": 0,
      "update_time": 0
    }
    
    

##  CrossexFundAccountBook

CrossexFundAccountBook

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
id | string | Optional |  | 流水ID  
business_id | string | Optional |  | 关联业务ID  
coin | string | Optional |  | 币种  
symbol | string | Optional |  | 市场标识  
statement_type | string | Optional |  | 流水类型  
exchange_type | string | Optional |  | 交易所  
balance | string | Optional |  | 变动后余额  
change | string | Optional |  | 变动金额  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
      
    
    {
      "user_id": 0,
      "id": "string",
      "business_id": "string",
      "coin": "string",
      "symbol": "string",
      "statement_type": "string",
      "exchange_type": "string",
      "balance": "string",
      "change": "string",
      "create_time": 0
    }
    
    

##  CrossexFundAsset

CrossexFundAsset

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户ID  
coin | string | Optional |  | 币种  
available_balance | string | Optional |  | 可用余额  
balance | string | Optional |  | 总余额  
      
    
    {
      "user_id": 0,
      "coin": "string",
      "available_balance": "string",
      "balance": "string"
    }
    
    

##  CrossexPredictionPosition

CrossexPredictionPosition

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_id | integer(int64) | Optional |  | 仓位ID  
user_id | integer(int64) | Optional |  | 用户ID  
symbol | string | Optional |  | 市场标识  
outcome | string | Optional |  | 结果方向  
asset_id | string | Optional |  | 结果资产ID  
position_qty | string | Optional |  | 持仓份额  
position_value | string | Optional |  | 持仓价值  
upnl | string | Optional |  | 未实现盈亏  
upnl_rate | string | Optional |  | 未实现盈亏率  
entry_price | string | Optional |  | 开仓均价  
last_price | string | Optional |  | 最新价格  
fee | string | Optional |  | 手续费  
closed_pnl | string | Optional |  | 已平仓盈亏  
closed_pnl_rate | string | Optional |  | 已平仓盈亏率  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓份额  
closed_qty | string | Optional |  | 已平仓份额  
closed_value | string | Optional |  | 已平仓金额  
create_time | integer(int64) | Optional |  | 创建时间（毫秒）  
update_time | integer(int64) | Optional |  | 更新时间（毫秒）  
      
    
    {
      "position_id": 0,
      "user_id": 0,
      "symbol": "string",
      "outcome": "string",
      "asset_id": "string",
      "position_qty": "string",
      "position_value": "string",
      "upnl": "string",
      "upnl_rate": "string",
      "entry_price": "string",
      "last_price": "string",
      "fee": "string",
      "closed_pnl": "string",
      "closed_pnl_rate": "string",
      "closed_avg_price": "string",
      "max_position_qty": "string",
      "closed_qty": "string",
      "closed_value": "string",
      "create_time": 0,
      "update_time": 0
    }