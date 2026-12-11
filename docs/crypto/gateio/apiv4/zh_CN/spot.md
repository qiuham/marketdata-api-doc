---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/zh_CN/spot
api_type: Trading
updated_at: 2026-12-11 19:00:32.036911
---

# Spot

现货交易

##  查询所有币种信息

GET`/spot/currencies`

GET `/spot/currencies`

_查询所有币种信息_

`chains` 列出各条链及其充值、提现状态。Gate 不会就这些链级状态变更另行发布公告。实际充值或提现前，请通过 [`GET /wallet/currency_chains` ](https://www.gate.com/docs/developers/apiv4/zh_CN/wallet/#opIdlistCurrencyChains) 核对该币种在所选链上的当前可用性。

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [Currency]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
Currency |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种符号  
name | string | Optional |  | 币种名称  
delisted | boolean | Optional |  | 是否下架  
withdraw_disabled | boolean | Optional |  | 是否暂停提现（废弃）  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟（废弃）  
deposit_disabled | boolean | Optional |  | 是否暂停充值（废弃）  
trade_disabled | boolean | Optional |  | 是否暂停交易  
fixed_rate | string | Optional |  | 固定交易手续费率。仅限固定交易费率的币种，普通币种该字段无效  
chain | string | Optional |  | 币对应的主链  
chains | array | Optional |  | 该币种对应的全部区块链。  
total_supply | string | Optional |  | 币种总供应量  
market_cap | string | Optional |  | 币种市值  
tokenized_security_info | object | Optional |  | 代币化证券信息  
category | array | Optional |  | 币种分类  
  
\- stocks: 股票  
\- metals: 金属  
\- indices: 指数  
\- forex: 外汇  
\- commodities: 大宗商品  
  
**items / chains**

该币种对应的全部区块链。

类型 | 约束  
---|---  
array |   
  
**items / chains / items**

SpotCurrencyChain

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Optional |  | 链名  
addr | string | Optional |  | token地址  
withdraw_disabled | boolean | Optional |  | 是否暂停提现  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟  
deposit_disabled | boolean | Optional |  | 是否暂停充值  
  
**items / tokenized_security_info**

tokenizedSecurityInfo

代币化证券信息

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
underlying | string | Optional |  | 股票代币对应的股票标的  
current_multiplier | string | Optional |  | 股票代币最新拆分系数，仅适用于已发生拆分的股票代币。  
例如，AAPLX 的 `current_multiplier = 2` 表示标的股票发生过 1 拆 2。站内 2 个 AAPLX 代币等于 2 股 AAPL，也等于 1 个链上 AAPLX 代币。  
isin | string | Optional |  | 股票正股ISIN  
token_isin | string | Optional |  | 股票代币ISIN  
  
**items / category**

币种分类

  * stocks: 股票
  * metals: 金属
  * indices: 指数
  * forex: 外汇
  * commodities: 大宗商品

类型 | 约束  
---|---  
array |   
  
**items / category / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/currencies'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/currencies \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "currency": "GT",
        "name": "GateToken",
        "delisted": false,
        "withdraw_disabled": false,
        "withdraw_delayed": false,
        "deposit_disabled": false,
        "trade_disabled": false,
        "chain": "GT",
        "chains": [
          {
            "name": "GT",
            "addr": "",
            "withdraw_disabled": false,
            "withdraw_delayed": false,
            "deposit_disabled": false
          },
          {
            "name": "ETH",
            "withdraw_disabled": false,
            "withdraw_delayed": false,
            "deposit_disabled": false,
            "addr": "0xE66747a101bFF2dBA3697199DCcE5b743b454759"
          },
          {
            "name": "GTEVM",
            "withdraw_disabled": false,
            "withdraw_delayed": false,
            "deposit_disabled": false,
            "addr": ""
          }
        ],
        "total_supply": "2100000",
        "market_cap": "18880000",
        "category": []
      }
    ]
    

##  查询单个币种信息

GET`/spot/currencies/{currency}`

GET `/spot/currencies/{currency}`

_查询单个币种信息_

`chains` 列出各条链及其充值、提现状态。Gate 不会就这些链级状态变更另行发布公告。实际充值或提现前，请通过 [`GET /wallet/currency_chains` ](https://www.gate.com/docs/developers/apiv4/zh_CN/wallet/#opIdlistCurrencyChains) 核对该币种在所选链上的当前可用性。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency | URL | any | 是 | 币种名称  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | Currency  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
Currency |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种符号  
name | string | Optional |  | 币种名称  
delisted | boolean | Optional |  | 是否下架  
withdraw_disabled | boolean | Optional |  | 是否暂停提现（废弃）  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟（废弃）  
deposit_disabled | boolean | Optional |  | 是否暂停充值（废弃）  
trade_disabled | boolean | Optional |  | 是否暂停交易  
fixed_rate | string | Optional |  | 固定交易手续费率。仅限固定交易费率的币种，普通币种该字段无效  
chain | string | Optional |  | 币对应的主链  
chains | array | Optional |  | 该币种对应的全部区块链。  
total_supply | string | Optional |  | 币种总供应量  
market_cap | string | Optional |  | 币种市值  
tokenized_security_info | object | Optional |  | 代币化证券信息  
category | array | Optional |  | 币种分类  
  
\- stocks: 股票  
\- metals: 金属  
\- indices: 指数  
\- forex: 外汇  
\- commodities: 大宗商品  
  
**chains**

该币种对应的全部区块链。

类型 | 约束  
---|---  
array |   
  
**chains / items**

SpotCurrencyChain

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Optional |  | 链名  
addr | string | Optional |  | token地址  
withdraw_disabled | boolean | Optional |  | 是否暂停提现  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟  
deposit_disabled | boolean | Optional |  | 是否暂停充值  
  
**tokenized_security_info**

tokenizedSecurityInfo

代币化证券信息

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
underlying | string | Optional |  | 股票代币对应的股票标的  
current_multiplier | string | Optional |  | 股票代币最新拆分系数，仅适用于已发生拆分的股票代币。  
例如，AAPLX 的 `current_multiplier = 2` 表示标的股票发生过 1 拆 2。站内 2 个 AAPLX 代币等于 2 股 AAPL，也等于 1 个链上 AAPLX 代币。  
isin | string | Optional |  | 股票正股ISIN  
token_isin | string | Optional |  | 股票代币ISIN  
  
**category**

币种分类

  * stocks: 股票
  * metals: 金属
  * indices: 指数
  * forex: 外汇
  * commodities: 大宗商品

类型 | 约束  
---|---  
array |   
  
**category / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/currencies/GT'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/currencies/GT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    {
      "currency": "GT",
      "name": "GateToken",
      "delisted": false,
      "withdraw_disabled": false,
      "withdraw_delayed": false,
      "deposit_disabled": false,
      "trade_disabled": false,
      "chain": "GT",
      "chains": [
        {
          "name": "GT",
          "addr": "",
          "withdraw_disabled": false,
          "withdraw_delayed": false,
          "deposit_disabled": false
        },
        {
          "name": "ETH",
          "withdraw_disabled": false,
          "withdraw_delayed": false,
          "deposit_disabled": false,
          "addr": "0xE66747a101bFF2dBA3697199DCcE5b743b454759"
        },
        {
          "name": "GTEVM",
          "withdraw_disabled": false,
          "withdraw_delayed": false,
          "deposit_disabled": false,
          "addr": ""
        }
      ],
      "total_supply": "2100000",
      "market_cap": "18880000",
      "category": []
    }
    

##  查询支持的所有交易对

GET`/spot/currency_pairs`

GET `/spot/currency_pairs`

_查询支持的所有交易对_

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询到所有交易对 | [CurrencyPair]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货交易对

类型 | 约束  
---|---  
CurrencyPair |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 交易对  
base | string | Optional |  | 交易货币  
base_name | string | Optional |  | 交易货币名称  
quote | string | Optional |  | 计价货币  
quote_name | string | Optional |  | 计价货币名称  
trade_bases | array|null | Optional | nullable: true | 该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。  
trade_quotes | array|null | Optional | nullable: true | 统一市场支持的交易计价货币, null 表示该市场不支持统一计价币  
fee | string | Optional |  | 交易费率(已废弃)  
min_base_amount | string | Optional |  | 交易货币最低交易数量，null 表示无限制  
min_quote_amount | string | Optional |  | 计价货币最低交易数量，null 表示无限制  
max_base_amount | string | Optional |  | 交易货币最大交易数量，null 表示无限制  
max_quote_amount | string | Optional |  | 计价货币最大交易数量，null 表示无限制  
amount_precision | integer | Optional |  | 数量精度  
precision | integer | Optional |  | 价格精度  
trade_status | string | Optional | enum: ["untradable","buyable","sellable","tradable"] | 交易状态  
  
\- untradable: 不可交易  
\- buyable: 可买  
\- sellable: 可卖  
\- tradable: 买卖均可交易  
sell_start | integer(int64) | Optional |  | 允许卖出时间，秒级 Unix 时间戳  
buy_start | integer(int64) | Optional |  | 允许买入时间，秒级 Unix 时间戳  
delisting_time | integer(int64) | Optional |  | 预计下架时间，Unix 时间戳，单位秒。  
type | string | Optional |  | 交易对类型，normal:常规, premarket:盘前  
trade_url | string | Optional |  | 交易链接  
st_tag | boolean | Optional |  | 币对是否在ST风险评估中，false - 否，true - 是  
up_rate | string | Optional |  | 报价最大涨幅百分比  
down_rate | string | Optional |  | 报价最大跌幅百分比  
slippage | string | Optional |  | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
market_order_max_stock | string | Optional |  | 市价单最大下单数量，null 或 0 表示无限制  
market_order_max_money | string | Optional |  | 市价单最大下单金额，null 或 0 表示无限制  
  
**items / trade_bases**

该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。

类型 | 约束  
---|---  
array|null | nullable: true  
  
**items / trade_bases / items**

类型 | 约束  
---|---  
string |   
  
**items / trade_quotes**

统一市场支持的交易计价货币, null 表示该市场不支持统一计价币

类型 | 约束  
---|---  
array|null | nullable: true  
  
**items / trade_quotes / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/currency_pairs'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/currency_pairs \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "id": "AAPL_USD",
        "base": "AAPL",
        "base_name": "Apple",
        "quote": "USD",
        "quote_name": "US Dollar",
        "trade_bases": [
          "AAPLON",
          "AAPLX"
        ],
        "trade_quotes": [
          "USDC",
          "RLUSD"
        ],
        "fee": "0.2",
        "min_base_amount": "0.001",
        "min_quote_amount": "1.0",
        "max_base_amount": "10000",
        "max_quote_amount": "10000000",
        "amount_precision": 3,
        "precision": 6,
        "trade_status": "tradable",
        "sell_start": 1516378650,
        "buy_start": 1516378650,
        "delisting_time": 0,
        "type": "normal",
        "st_tag": false,
        "up_rate": "0.05",
        "down_rate": "0.02",
        "slippage": "0.05",
        "market_order_max_stock": "100000",
        "market_order_max_money": "1000000"
      }
    ]
    

##  查询单个交易对详情

GET`/spot/currency_pairs/{currency_pair}`

GET `/spot/currency_pairs/{currency_pair}`

_查询单个交易对详情_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | URL | string | 是 | 交易对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | CurrencyPair  
  
### 返回格式

状态码 **200**

现货交易对

类型 | 约束  
---|---  
CurrencyPair |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 交易对  
base | string | Optional |  | 交易货币  
base_name | string | Optional |  | 交易货币名称  
quote | string | Optional |  | 计价货币  
quote_name | string | Optional |  | 计价货币名称  
trade_bases | array|null | Optional | nullable: true | 该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。  
trade_quotes | array|null | Optional | nullable: true | 统一市场支持的交易计价货币, null 表示该市场不支持统一计价币  
fee | string | Optional |  | 交易费率(已废弃)  
min_base_amount | string | Optional |  | 交易货币最低交易数量，null 表示无限制  
min_quote_amount | string | Optional |  | 计价货币最低交易数量，null 表示无限制  
max_base_amount | string | Optional |  | 交易货币最大交易数量，null 表示无限制  
max_quote_amount | string | Optional |  | 计价货币最大交易数量，null 表示无限制  
amount_precision | integer | Optional |  | 数量精度  
precision | integer | Optional |  | 价格精度  
trade_status | string | Optional | enum: ["untradable","buyable","sellable","tradable"] | 交易状态  
  
\- untradable: 不可交易  
\- buyable: 可买  
\- sellable: 可卖  
\- tradable: 买卖均可交易  
sell_start | integer(int64) | Optional |  | 允许卖出时间，秒级 Unix 时间戳  
buy_start | integer(int64) | Optional |  | 允许买入时间，秒级 Unix 时间戳  
delisting_time | integer(int64) | Optional |  | 预计下架时间，Unix 时间戳，单位秒。  
type | string | Optional |  | 交易对类型，normal:常规, premarket:盘前  
trade_url | string | Optional |  | 交易链接  
st_tag | boolean | Optional |  | 币对是否在ST风险评估中，false - 否，true - 是  
up_rate | string | Optional |  | 报价最大涨幅百分比  
down_rate | string | Optional |  | 报价最大跌幅百分比  
slippage | string | Optional |  | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
market_order_max_stock | string | Optional |  | 市价单最大下单数量，null 或 0 表示无限制  
market_order_max_money | string | Optional |  | 市价单最大下单金额，null 或 0 表示无限制  
  
**trade_bases**

该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。

类型 | 约束  
---|---  
array|null | nullable: true  
  
**trade_bases / items**

类型 | 约束  
---|---  
string |   
  
**trade_quotes**

统一市场支持的交易计价货币, null 表示该市场不支持统一计价币

类型 | 约束  
---|---  
array|null | nullable: true  
  
**trade_quotes / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/currency_pairs/AAPL_USD'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/currency_pairs/AAPL_USD \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    {
      "id": "AAPL_USD",
      "base": "AAPL",
      "base_name": "Apple",
      "quote": "USD",
      "quote_name": "US Dollar",
      "trade_bases": [
        "AAPLON",
        "AAPLX"
      ],
      "trade_quotes": [
        "USDC",
        "RLUSD"
      ],
      "fee": "0.2",
      "min_base_amount": "0.001",
      "min_quote_amount": "1.0",
      "max_base_amount": "10000",
      "max_quote_amount": "10000000",
      "amount_precision": 3,
      "precision": 6,
      "trade_status": "tradable",
      "sell_start": 1516378650,
      "buy_start": 1516378650,
      "delisting_time": 0,
      "type": "normal",
      "st_tag": false,
      "up_rate": "0.05",
      "down_rate": "0.02",
      "slippage": "0.05",
      "market_order_max_stock": "100000",
      "market_order_max_money": "1000000"
    }
    

##  获取交易对 ticker 信息

GET`/spot/tickers`

GET `/spot/tickers`

_获取交易对 ticker 信息_

如果指定 `currency_pair` 则只查询该交易对，否则返回全部信息

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 交易对  
timezone | 请求参数 | string | 否 | 时区  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
timezone | utc0  
timezone | utc8  
timezone | all  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | [Ticker]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
Ticker |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
last | string | Optional |  | 最新成交价  
lowest_ask | string | Optional |  | 最新卖方最低价  
lowest_size | string | Optional |  | 最新卖方最低价数量；批量查询时不存在；单个查询时存在,如果没有数据时为空  
highest_bid | string | Optional |  | 最新买方最高价  
highest_size | string | Optional |  | 最新买方最高价数量；批量查询时不存在；单个查询时存在,如果没有数据时为空  
change_percentage | string | Optional |  | 最近24h涨跌百分比，跌用负数标识，如 -7.45  
change_utc0 | string | Optional |  | utc0时区，最近24h涨跌百分比，跌用负数标识，如 -7.45  
change_utc8 | string | Optional |  | utc8时区，最近24h涨跌百分比，跌用负数标识，如 -7.45  
base_volume | string | Optional |  | 最近24h交易货币成交量  
quote_volume | string | Optional |  | 最近24h计价货币成交量  
high_24h | string | Optional |  | 24小时最高价  
low_24h | string | Optional |  | 24小时最低价  
etf_net_value | string | Optional |  | ETF 净值  
etf_pre_net_value | string|null | Optional | nullable: true | ETF 前一再平衡点净值  
etf_pre_timestamp | integer(int64)|null | Optional | nullable: true | ETF 前一再平衡时间  
etf_leverage | string|null | Optional | nullable: true | ETF 当前杠杆率  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/tickers'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/tickers \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "currency_pair": "BTC3L_USDT",
        "last": "2.46140352",
        "lowest_ask": "2.477",
        "highest_bid": "2.4606821",
        "change_percentage": "-8.91",
        "change_utc0": "-8.91",
        "change_utc8": "-8.91",
        "base_volume": "656614.0845820589",
        "quote_volume": "1602221.66468375534639404191",
        "high_24h": "2.7431",
        "low_24h": "1.9863",
        "etf_net_value": "2.46316141",
        "etf_pre_net_value": "2.43201848",
        "etf_pre_timestamp": 1611244800,
        "etf_leverage": "2.2803019447281203"
      }
    ]
    

##  获取市场深度信息

GET`/spot/order_book`

GET `/spot/order_book`

_获取市场深度信息_

市场深度买单会按照价格从高到低排序，卖单反之

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 是 | 交易对  
interval | 请求参数 | string | 否 | 合并深度指定的价格精度，0 为不合并，不指定则默认为 0  
limit | 请求参数 | integer | 否 | 深度档位数量  
with_id | 请求参数 | boolean | 否 | 返回深度更新 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | OrderBook  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
OrderBook | required: ["asks","bids"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Optional |  | 深度更新ID。深度每发生一次变化，ID 就会更新一次。仅在 `with_id` 设置为 `true` 该值有效  
current | integer(int64) | Optional |  | 接口数据返回 ms 时间戳  
update | integer(int64) | Optional |  | 深度变化 ms 时间戳  
asks | array | Required |  | 卖方深度列表  
bids | array | Required |  | 买方深度列表  
  
**asks**

卖方深度列表

类型 | 约束  
---|---  
array |   
  
**asks / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**asks / items / items**

类型 | 约束  
---|---  
string |   
  
**bids**

买方深度列表

类型 | 约束  
---|---  
array |   
  
**bids / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**bids / items / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/order_book'
    query_param = 'currency_pair=BTC_USDT'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/order_book?currency_pair=BTC_USDT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    {
      "id": 123456,
      "current": 1623898993123,
      "update": 1623898993121,
      "asks": [
        [
          "1.52",
          "1.151"
        ],
        [
          "1.53",
          "1.218"
        ]
      ],
      "bids": [
        [
          "1.17",
          "201.863"
        ],
        [
          "1.16",
          "725.464"
        ]
      ]
    }
    

##  获取 RPI 市场深度信息

GET`/spot/rpi_order_book`

GET `/spot/rpi_order_book`

_获取 RPI 市场深度信息_

获取 RPI 市场深度信息，买单按照价格从高到低排序，卖单按照价格从低到高排序。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 是 | 交易对  
interval | 请求参数 | string | 否 | 合并深度指定的价格精度，0 为不合并，不指定则默认为 0  
limit | 请求参数 | integer | 否 | 深度档位数量  
with_id | 请求参数 | boolean | 否 | 返回深度更新 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | OrderBook  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
OrderBook | required: ["asks","bids"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Optional |  | 深度更新ID。深度每发生一次变化，ID 就会更新一次。仅在 `with_id` 设置为 `true` 该值有效  
current | integer(int64) | Optional |  | 接口数据返回 ms 时间戳  
update | integer(int64) | Optional |  | 深度变化 ms 时间戳  
asks | array | Required |  | 卖方深度列表  
bids | array | Required |  | 买方深度列表  
  
**asks**

卖方深度列表

类型 | 约束  
---|---  
array |   
  
**asks / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**asks / items / items**

类型 | 约束  
---|---  
string |   
  
**bids**

买方深度列表

类型 | 约束  
---|---  
array |   
  
**bids / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**bids / items / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/rpi_order_book'
    query_param = 'currency_pair=BTC_USDT'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/rpi_order_book?currency_pair=BTC_USDT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    {
      "id": 123456,
      "current": 1623898993123,
      "update": 1623898993121,
      "asks": [
        [
          "1.52",
          "1.151"
        ],
        [
          "1.53",
          "1.218"
        ]
      ],
      "bids": [
        [
          "1.17",
          "201.863"
        ],
        [
          "1.16",
          "725.464"
        ]
      ]
    }
    

##  查询市场成交记录

GET`/spot/trades`

GET `/spot/trades`

_查询市场成交记录_

支持指定 `from` 和 `to` 按时间范围查询或基于 `last_id` 的翻页查询。默认按时间范围查询,查询范围为最近30天。

基于 `last_id` 翻页的查询方式不再推荐继续使用。如果指定 `last_id` ，时间范围查询参数会被忽略。

使用 limit&page分页功能检索数据时最大分页数量为100,000条，即 limit * (page - 1) <= 100000。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 是 | 交易对  
limit | 请求参数 | integer(int32) | 否 | 列表返回的最大数量。默认为100，最小1，最大1000。  
last_id | 请求参数 | string | 否 | 以上个列表的最后一条记录的 ID 作为下个列表的起点  
  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后，在结束之后 1 小时内可查，过期之后只能使用订单 ID  
  
reverse | 请求参数 | boolean | 否 | 是否获取小于 `last_id` 的数据，默认返回大于 `last_id` 的记录。  
  
设置该字段为 `true` 可以用来回溯市场成交记录，为 `false` 可以用来获取最新成交。  
  
当 `last_id` 未设置时，该字段无效。  
  
from | 请求参数 | integer(int64) | 否 | 查询记录的起始时间  
to | 请求参数 | integer(int64) | 否 | 查询记录的结束时间，不指定则默认为当前时间  
page | 请求参数 | integer(int32) | 否 | 列表页数  
  
####  详细描述

**last_id** : 以上个列表的最后一条记录的 ID 作为下个列表的起点  
  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后，在结束之后 1 小时内可查，过期之后只能使用订单 ID  

**reverse** : 是否获取小于 `last_id` 的数据，默认返回大于 `last_id` 的记录。  
  
设置该字段为 `true` 可以用来回溯市场成交记录，为 `false` 可以用来获取最新成交。  
  
当 `last_id` 未设置时，该字段无效。  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [Trade]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
Trade |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 成交记录 ID  
create_time | string | Optional |  | 成交时间  
create_time_ms | string | Optional |  | 成交时间，毫秒精度  
currency_pair | string | Optional |  | 交易货币对  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
role | string | Optional | enum: ["taker","maker"] | 交易角色，公共接口无此字段返回  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 成交价格。  
order_id | string | Optional |  | 关联的订单 ID，公共接口无此字段返回  
fee | string | Optional |  | 成交扣除的手续费，公共接口无此字段返回  
fee_currency | string | Optional |  | 手续费计价单位，公共接口无此字段返回  
point_fee | string | Optional |  | 手续费抵扣使用的点卡数量，公共接口无此字段返回  
gt_fee | string | Optional |  | 手续费抵扣使用的 GT 数量，公共接口无此字段返回  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
sequence_id | string | Optional |  | 单市场连续成交ID  
text | string | Optional |  | 订单的自定义信息，公共接口无此字段返回  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
deal | string | Optional |  | 本次成交总额  
trade_base | string | Optional |  | 本笔成交的实际交易基础币  
trade_quote | string | Optional |  | 交易的计价货币  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/trades'
    query_param = 'currency_pair=BTC_USDT'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/trades?currency_pair=BTC_USDT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "id": "1232893232",
        "create_time": "1548000000",
        "create_time_ms": "1548000000123.456",
        "currency_pair": "AAPL_USD",
        "order_id": "4128442423",
        "side": "buy",
        "role": "maker",
        "amount": "0.15",
        "price": "0.03",
        "fee": "0.0005",
        "fee_currency": "AAPLX",
        "point_fee": "0",
        "gt_fee": "0",
        "sequence_id": "588018",
        "text": "t-test",
        "deal": "0.0045",
        "trade_quote": "USDC",
        "trade_base": "AAPLX"
      }
    ]
    

##  市场 K 线图

GET`/spot/candlesticks`

GET `/spot/candlesticks`

_市场 K 线图_

K 线图数据单次请求最大返回 1000 个点，指定 from, to 和 interval 的时候注意点数不能过多

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 是 | 交易对  
limit | 请求参数 | integer | 否 | 指定数据点的数量，适用于取最近 `limit` 数量的数据，该字段与 `from`, `to` 互斥，如果指定了 `from`, `to` 中的任意字段，该字段会被拒绝  
  
from | 请求参数 | integer(int64) | 否 | 指定 K 线图的起始时间，注意时间格式为秒(s)精度的 Unix 时间戳，不指定则默认为 to - 100 * interval，即向前最多 100 个点的时间  
to | 请求参数 | integer(int64) | 否 | 指定 K 线图的结束时间，不指定则默认当前时间，注意时间格式为秒(s)精度的 Unix 时间戳  
  
interval | 请求参数 | string | 否 | 数据点的时间间隔， 注意 `30d` 代表的是自然月，不是按30天对齐  
  
####  详细描述

**limit** : 指定数据点的数量，适用于取最近 `limit` 数量的数据，该字段与 `from`, `to` 互斥，如果指定了 `from`, `to` 中的任意字段，该字段会被拒绝  

**to** : 指定 K 线图的结束时间，不指定则默认当前时间，注意时间格式为秒(s)精度的 Unix 时间戳  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
interval | 1s  
interval | 10s  
interval | 1m  
interval | 5m  
interval | 15m  
interval | 30m  
interval | 1h  
interval | 4h  
interval | 8h  
interval | 1d  
interval | 7d  
interval | 30d  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | [[string]]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

每个时间粒度的 K 线数据，从左到右依次为:

  * 秒(s)精度的 Unix 时间戳
  * 计价货币交易额
  * 收盘价
  * 最高价
  * 最低价
  * 开盘价
  * 基础货币交易量
  * 窗口是否关闭，true 代表此段K线蜡烛图数据结束，false 代表此段K线蜡烛图数据尚未结束

类型 | 约束  
---|---  
array | minItems: 6  
  
**items / items**

类型 | 约束  
---|---  
string |   
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/candlesticks'
    query_param = 'currency_pair=BTC_USDT'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/candlesticks?currency_pair=BTC_USDT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      [
        "1539852480",
        "971519.677",
        "0.0021724",
        "0.0021922",
        "0.0021724",
        "0.0021737",
        "true"
      ]
    ]
    

##  查询账户费率🔒 需要认证

GET`/spot/fee`

GET `/spot/fee`

_查询账户费率_

该接口已废弃，不再推荐使用，新的费率查询接口为 `/wallet/fee`

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 指定交易对获取更准确的费率设置。  
  
该字段可选，通常情况下所有交易对的费率设置是一样的。  
  
  
####  详细描述

**currency_pair** : 指定交易对获取更准确的费率设置。  
  
该字段可选，通常情况下所有交易对的费率设置是一样的。  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | SpotFee  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
SpotFee |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户 ID  
taker_fee | string | Optional |  | taker 费率  
maker_fee | string | Optional |  | maker 费率  
rpi_maker_fee | string | Optional |  | RPI MM maker 费率  
gt_discount | boolean | Optional |  | 是否开启 GT 抵扣折扣  
gt_taker_fee | string | Optional |  | GT 抵扣 taker 费率，未开启 GT 抵扣则为 0  
gt_maker_fee | string | Optional |  | GT 抵扣 maker 费率，未开启 GT 抵扣则为 0  
loan_fee | string | Optional |  | 杠杆理财的费率  
point_type | string | Optional |  | 点卡类型，0 - 初版点卡，1 - 202009 启用的新点卡  
currency_pair | string | Optional |  | 交易对  
debit_fee | integer | Optional |  | 费率抵扣类型 , 1 - GT抵扣 , 2 - 点卡抵扣 , 3 - VIP费率  
rpi_mm | integer | Optional |  | RPI MM等级  
  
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
    
    url = '/spot/fee'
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
    url="/spot/fee"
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
      "taker_fee": "0.002",
      "maker_fee": "0.002",
      "gt_discount": false,
      "gt_taker_fee": "0",
      "gt_maker_fee": "0",
      "loan_fee": "0.18",
      "point_type": "1",
      "currency_pair": "BTC_USDT",
      "debit_fee": 3
    }
    

##  批量查询账户费率🔒 需要认证

GET`/spot/batch_fee`

GET `/spot/batch_fee`

_批量查询账户费率_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pairs | 请求参数 | string | 是 | 一次请求最多只能查询 50 个交易对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | Inline  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
object |   
  
**additionalProperties**

类型 | 约束  
---|---  
SpotFee |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户 ID  
taker_fee | string | Optional |  | taker 费率  
maker_fee | string | Optional |  | maker 费率  
rpi_maker_fee | string | Optional |  | RPI MM maker 费率  
gt_discount | boolean | Optional |  | 是否开启 GT 抵扣折扣  
gt_taker_fee | string | Optional |  | GT 抵扣 taker 费率，未开启 GT 抵扣则为 0  
gt_maker_fee | string | Optional |  | GT 抵扣 maker 费率，未开启 GT 抵扣则为 0  
loan_fee | string | Optional |  | 杠杆理财的费率  
point_type | string | Optional |  | 点卡类型，0 - 初版点卡，1 - 202009 启用的新点卡  
currency_pair | string | Optional |  | 交易对  
debit_fee | integer | Optional |  | 费率抵扣类型 , 1 - GT抵扣 , 2 - 点卡抵扣 , 3 - VIP费率  
rpi_mm | integer | Optional |  | RPI MM等级  
  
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
    
    url = '/spot/batch_fee'
    query_param = 'currency_pairs=BTC_USDT,ETH_USDT'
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
    url="/spot/batch_fee"
    query_param="currency_pairs=BTC_USDT,ETH_USDT"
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
      "BTC_USDT": {
        "user_id": 10001,
        "taker_fee": "0.002",
        "maker_fee": "0.002",
        "rpi_maker_fee": "-0.00175",
        "gt_discount": false,
        "gt_taker_fee": "0",
        "gt_maker_fee": "0",
        "loan_fee": "0.18",
        "point_type": "1",
        "currency_pair": "BTC_USDT",
        "debit_fee": 3,
        "rpi_mm": 2
      },
      "GT_USDT": {
        "user_id": 10001,
        "taker_fee": "0.002",
        "maker_fee": "0.002",
        "rpi_maker_fee": "-0.00175",
        "gt_discount": false,
        "gt_taker_fee": "0",
        "gt_maker_fee": "0",
        "loan_fee": "0.18",
        "point_type": "1",
        "currency_pair": "GT_USDT",
        "debit_fee": 3,
        "rpi_mm": 2
      },
      "ETH_USDT": {
        "user_id": 10001,
        "taker_fee": "0.002",
        "maker_fee": "0.002",
        "rpi_maker_fee": "-0.00175",
        "gt_discount": false,
        "gt_taker_fee": "0",
        "gt_maker_fee": "0",
        "loan_fee": "0.18",
        "point_type": "1",
        "currency_pair": "ETH_USDT",
        "debit_fee": 3,
        "rpi_mm": 2
      }
    }
    

##  获取现货交易账户列表🔒 需要认证

GET`/spot/accounts`

GET `/spot/accounts`

_获取现货交易账户列表_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency | 请求参数 | string | 否 | 指定币种名称查询  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [SpotAccount]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
SpotAccount |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种信息  
available | string | Optional |  | 可用金额  
locked | string | Optional |  | 冻结金额  
update_id | integer(int64) | Optional |  | 版本号  
  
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
    
    url = '/spot/accounts'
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
    url="/spot/accounts"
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
        "currency": "ETH",
        "available": "968.8",
        "locked": "0",
        "update_id": 98
      }
    ]
    

##  查询现货账户变动历史🔒 需要认证

GET`/spot/account_book`

GET `/spot/account_book`

_查询现货账户变动历史_

记录查询时间范围不允许超过 30 天。

使用 limit&page分页功能检索数据时最大分页数量为100,000条，即 limit * (page - 1) <= 100000。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency | 请求参数 | string | 否 | 指定币种名称查询  
from | 请求参数 | integer(int64) | 否 | 查询记录的起始时间  
to | 请求参数 | integer(int64) | 否 | 查询记录的结束时间，不指定则默认为当前时间  
page | 请求参数 | integer(int32) | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量  
type | 请求参数 | string | 否 | 指定账户变动类型查询，不指定则包含全部变动类型  
code | 请求参数 | string | 否 | 指定账户变动code查询，不指定则包含全部变动类型, 优先级高于 `type`  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [SpotAccountBook]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
SpotAccountBook |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 账户变更记录 ID  
time | integer(int64) | Optional |  | 账户变更时间戳，毫秒单位  
currency | string | Optional |  | 变更币种  
change | string | Optional |  | 变更金额，正数表示转入，负数表示转出  
balance | string | Optional |  | 变更后账户余额  
type | string | Optional |  | 账户变更类型 , 已弃用（参考 code 账户变更编码）  
code | string | Optional |  | 账户变更编码 , 详见[资产流水编码](/docs/developers/apiv4/zh_CN/#资产流水编码)  
text | string | Optional |  | 附加信息  
  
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
    
    url = '/spot/account_book'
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
    url="/spot/account_book"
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
        "id": "123456",
        "time": 1547633726123,
        "currency": "BTC",
        "change": "1.03",
        "balance": "4.59316525194",
        "type": "margin_in",
        "text": "3815099"
      }
    ]
    

##  批量下单🔒 需要认证

POST`/spot/batch_orders`

POST `/spot/batch_orders`

_批量下单_

批量下单要求：

  1. 用户自定义订单信息 `text` 必须指定
  2. 每次只能下最多 4 个交易对且每个交易对只可批量下 10 个单
  3. 现货交易和杠杆交易不能同时存在，即同个请求里所有 `account` 必须一致

批量下单不支持 `rpi_taker_access` 参数。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
body | body | array[Order] | 是 |   
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
array |   
  
**items**

现货单详情

请求体结构类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**items / stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 请求执行完成 | [BatchOrder]  
  
### 返回格式

状态码 **200**

包含多个订单对象，订单对象具体结构参考/spot/orders下单接口的结构

类型 | 约束  
---|---  
array |   
  
**items**

批量订单信息

类型 | 约束  
---|---  
BatchOrder |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Optional |  | 订单 ID  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
succeeded | boolean | Optional |  | 请求执行结果  
label | string | Optional |  | 错误标识，当订单成功时该字段为空串  
message | string | Optional |  | 错误详情，当订单成功时改字段为空串  
id | string | Optional | readOnly: true | 订单 ID  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态。  
  
\- `open`: 等待处理  
\- `closed`: 已结束的订单  
\- `cancelled`: 订单撤销  
currency_pair | string | Optional |  | 交易货币对  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | enum: ["spot","margin","cross_margin","unified"]  
default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 交易价  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | Time in force 策略。  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单不吃单  
\- fok: FillOrKill，全部成交或者全部取消  
iceberg | string | Optional |  | 冰山下单显示的数量，不指定或传 0 都默认为普通下单。目前不支持全部冰山。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回`-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object | Optional |  | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object | Optional |  | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**items / stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/batch_orders'
    query_param = ''
    body='[{"text":"t-abc123","currency_pair":"BTC_USDT","trade_quote":"USDC","type":"limit","account":"unified","side":"buy","amount":"0.001","price":"65000","time_in_force":"gtc","iceberg":"0","slippage":"0.05","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"},"use_earn":false}]'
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
    url="/spot/batch_orders"
    query_param=""
    body_param='[{"text":"t-abc123","currency_pair":"BTC_USDT","trade_quote":"USDC","type":"limit","account":"unified","side":"buy","amount":"0.001","price":"65000","time_in_force":"gtc","iceberg":"0","slippage":"0.05","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"},"use_earn":false}]'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    [
      {
        "text": "t-abc123",
        "currency_pair": "BTC_USDT",
        "trade_quote": "USDC",
        "type": "limit",
        "account": "unified",
        "side": "buy",
        "amount": "0.001",
        "price": "65000",
        "time_in_force": "gtc",
        "iceberg": "0",
        "slippage": "0.05",
        "stop_profit": {
          "trigger_price": "67000",
          "order_price": "67000"
        },
        "stop_loss": {
          "trigger_price": "63000",
          "order_price": "63000"
        },
        "use_earn": false
      }
    ]
    

> 返回示例

> 200 返回
    
    
    [
      {
        "order_id": "12332324",
        "amend_text": "t-123456",
        "text": "t-123456",
        "succeeded": true,
        "label": "",
        "message": "",
        "id": "12332324",
        "create_time": "1548000000",
        "update_time": "1548000100",
        "create_time_ms": 1548000000123,
        "update_time_ms": 1548000100123,
        "currency_pair": "ETC_BTC",
        "status": "cancelled",
        "type": "limit",
        "account": "spot",
        "side": "buy",
        "amount": "1",
        "price": "5.00032",
        "time_in_force": "gtc",
        "iceberg": "0",
        "left": "0.5",
        "filled_amount": "1.242",
        "filled_total": "2.50016",
        "avg_deal_price": "5.00032",
        "fee": "0.005",
        "fee_currency": "ETH",
        "point_fee": "0",
        "gt_fee": "0",
        "gt_discount": false,
        "rebated_fee": "0",
        "rebated_fee_currency": "BTC",
        "stp_act": "cn",
        "finish_as": "stp",
        "stp_id": 10240
      }
    ]
    

##  查询所有挂单🔒 需要认证

GET`/spot/open_orders`

GET `/spot/open_orders`

_查询所有挂单_

查询所有交易对的当前挂单列表。

注意分页参数控制的是每个交易对里的挂单数量，交易对个数没有分页控制，所有有挂单的交易对全部返回。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer(int32) | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 每个交易对每页最多返回的数量  
account | 请求参数 | string | 否 | 指定查询账户。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [OpenOrders]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
OpenOrders |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
total | integer | Optional |  | 该交易对当前页面的挂单总数  
orders | array | Optional |  |   
  
**items / orders**

类型 | 约束  
---|---  
array |   
  
**items / orders / items**

现货单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**items / orders / items / stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / orders / items / stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/open_orders'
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
    url="/spot/open_orders"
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
        "currency_pair": "AAPL_USD",
        "total": 1,
        "orders": [
          {
            "id": "12332324",
            "text": "t-123456",
            "create_time": "1548000000",
            "update_time": "1548000100",
            "currency_pair": "AAPL_USD",
            "status": "open",
            "type": "limit",
            "account": "spot",
            "side": "buy",
            "amount": "1",
            "price": "5.00032",
            "time_in_force": "gtc",
            "left": "0.5",
            "filled_total": "2.50016",
            "fee": "0.005",
            "fee_currency": "AAPLX",
            "point_fee": "0",
            "gt_fee": "0",
            "gt_discount": false,
            "rebated_fee": "0",
            "rebated_fee_currency": "USDC",
            "trade_base": "AAPLX",
            "trade_quote": "USDC"
          }
        ]
      }
    ]
    

##  禁用币种下平仓单🔒 需要认证

POST`/spot/cross_liquidate_orders`

POST `/spot/cross_liquidate_orders`

_禁用币种下平仓单_

目前只支持全仓账户对禁用币种进行买入下单 最大买入数量 = (未还本息 - 币种余额 - 挂单该币种数量) / 0.998

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | LiquidateOrder | 是 |   
text | body | string | 否 | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
currency_pair | body | string | 是 | 交易货币对  
amount | body | string | 是 | 交易数量  
price | body | string | 是 | 交易价  
action_mode | body | string | 否 | 处理模式:  
  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
  
####  详细描述

** text**: 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  

** action_mode**: 处理模式:  
  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  

####  请求体结构

现货平仓单详情

请求体结构类型 | 约束  
---|---  
LiquidateOrder | required: ["currency_pair","amount","price"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
currency_pair | string | Required |  | 交易货币对  
amount | string | Required |  | 交易数量  
price | string | Required |  | 交易价  
action_mode | string | Optional |  | 处理模式:  
  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
201 | [Created ](https://tools.ietf.org/html/rfc7231#section-6.3.2) | 交易成功执行 | Order  
  
### 返回格式

状态码 **201**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/cross_liquidate_orders'
    query_param = ''
    body='{"currency_pair":"GT_USDT","amount":"12","price":"10.15","text":"t-34535"}'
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
    url="/spot/cross_liquidate_orders"
    query_param=""
    body_param='{"currency_pair":"GT_USDT","amount":"12","price":"10.15","text":"t-34535"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "currency_pair": "GT_USDT",
      "amount": "12",
      "price": "10.15",
      "text": "t-34535"
    }
    

> 返回示例

> 201 返回
    
    
    {
      "id": "1852454420",
      "text": "t-abc123",
      "amend_text": "-",
      "create_time": "1710488334",
      "update_time": "1710488334",
      "create_time_ms": 1710488334073,
      "update_time_ms": 1710488334074,
      "status": "closed",
      "currency_pair": "BTC_USDT",
      "trade_quote": "USDC",
      "type": "limit",
      "account": "unified",
      "side": "buy",
      "amount": "0.001",
      "price": "65000",
      "time_in_force": "gtc",
      "iceberg": "0",
      "left": "0",
      "filled_amount": "0.001",
      "fill_price": "63.4693",
      "filled_total": "63.4693",
      "avg_deal_price": "63469.3",
      "fee": "0.00000022",
      "fee_currency": "BTC",
      "point_fee": "0",
      "gt_fee": "0",
      "gt_maker_fee": "0",
      "gt_taker_fee": "0",
      "gt_discount": false,
      "rebated_fee": "0",
      "rebated_fee_currency": "USDT",
      "finish_as": "filled",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      },
      "use_earn": false
    }
    

##  查询订单列表🔒 需要认证

GET`/spot/orders`

GET `/spot/orders`

_查询订单列表_

注意查询结果默认是现货，统一账户和逐仓杠杆账户的现货订单列表。

`status` 设置为 `open` ，即查询挂单列表时，只支持 `page` 和 `limit` 的分页控制。 `limit` 最大只允许设置到 100 。 不支持 `side` 和按时间范围查询的 `from`, `to` 参数。

`status` 设置为 `finished` ，即查询历史委托的时候， 除分页查询以外，还支持 `from` 和 `to` 按时间范围的查询。 此外还支持设置 `side` 参数筛选单边历史。

时间范围筛选的参数均是按订单**结束** 时间来处理。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 是 | 指定交易对查询。如果查询挂单的记录，该字段必选。如果查询已成交的记录，该字段可以不指定。  
status | 请求参数 | string | 是 | 基于状态查询订单列表  
  
`open` \- 挂单中  
`finished` \- 已结束  
  
page | 请求参数 | integer(int32) | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，如果 status 设置为 `open` ，`limit` 最大允许 100  
account | 请求参数 | string | 否 | 指定查询账户。  
from | 请求参数 | integer(int64) | 否 | 查询记录的起始时间  
to | 请求参数 | integer(int64) | 否 | 查询记录的结束时间，不指定则默认为当前时间  
side | 请求参数 | string | 否 | 指定全部买单或全部卖单，不指定则两者都包括  
  
####  详细描述

**status** : 基于状态查询订单列表  
  
`open` \- 挂单中  
`finished` \- 已结束  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [Order]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**items / stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/orders'
    query_param = 'currency_pair=BTC_USDT&status=open'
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
    url="/spot/orders"
    query_param="currency_pair=BTC_USDT&status=open"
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
    
    
    [
      {
        "id": "1852454420",
        "text": "t-abc123",
        "amend_text": "-",
        "create_time": "1710488334",
        "update_time": "1710488334",
        "create_time_ms": 1710488334073,
        "update_time_ms": 1710488334074,
        "status": "closed",
        "currency_pair": "BTC_USDT",
        "trade_quote": "USDC",
        "type": "limit",
        "account": "unified",
        "side": "buy",
        "amount": "0.001",
        "price": "65000",
        "time_in_force": "gtc",
        "iceberg": "0",
        "left": "0",
        "filled_amount": "0.001",
        "fill_price": "63.4693",
        "filled_total": "63.4693",
        "avg_deal_price": "63469.3",
        "fee": "0.00000022",
        "fee_currency": "BTC",
        "point_fee": "0",
        "gt_fee": "0",
        "gt_maker_fee": "0",
        "gt_taker_fee": "0",
        "gt_discount": false,
        "rebated_fee": "0",
        "rebated_fee_currency": "USDT",
        "finish_as": "filled",
        "stop_profit": {
          "trigger_price": "67000",
          "order_price": "67000"
        },
        "stop_loss": {
          "trigger_price": "63000",
          "order_price": "63000"
        },
        "use_earn": false
      }
    ]
    

##  下单🔒 需要认证

POST`/spot/orders`

POST `/spot/orders`

_下单_

支持现货、保证金、杠杆、全仓杠杆下单。通过 `account` 字段来使用不同的账户，默认为 `spot` ，即使用现货账户下单，如果用户是 `unified` 账户，默认是用统一账户下单

使用杠杆账户交易，即 `account` 设置为 `margin` 的时候，可以设置 `auto_borrow` 为 `true`， 在账户余额不足的情况，由系统自动执行 `POST /margin/uni/loans` 借入不足部分。 杠杆下单成交之后的获取到的资产是否自动用于归还逐仓杠杆账户的借入单，取决于用户逐仓杠杆**账户** 的自动还款设置， 该账户自动还款设置可以通过 `/margin/auto_repay` 来查询和设置。

使用统一账户交易，即 `account` 设置为 `unified` 的时候，同样可以启用 `auto_borrow` 来实现自动借入不足部分，但是与逐仓杠杆账户不同的是，统一账户的委托是否自动还款取决于下单时的 `auto_repay` 设置，该设置只对当前委托生效，即只有该委托成交之后获取到的资产会用来还款全仓杠杆账户的借入单。 统一账户下单目前支持同时开启 `auto_borrow` 和 `auto_repay`。

自动还款会在订单结束时触发，即 `status` 为 `cancelled` 或者 `closed` 。

**委托状态**

挂单中的委托状态是 `open` ，在数量全部成交之前保持为 `open` 。如果被全部吃掉，则订单结束，状态变成 `closed` 。 假如全部成交之前，订单被撤销，不管是否有部分成交，状态都会变为 `cancelled`

**冰山委托**

`iceberg` 用来设置冰山委托显示的数量，不支持完全隐藏。注意隐藏部分成交时按照taker 的手续费率收取。

**限制用户自成交**

设置 `stp_act` 来决定使用限制用户自成交的策略

**统一市场**

可以指定不同计价币种进行撮合的市场，通过`trade_quote`指定实际计价币种。 比如BTC_USD市场中，支持USDC、RLUSD等计价币进行互相撮合。 可调用 `GET /spot/currency_pairs` 查询各交易对支持的 `trade_bases` 和 `trade_quotes`。

基础币统一市场只支持现货账户。下单时使用 `account: spot`，并从该交易对的 `trade_bases` 中选择 `trade_base`。 如果基础币和计价币均统一，还必须从该交易对的 `trade_quotes` 中选择 `trade_quote`。基础币统一市场不支持改单。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
body | body | CreateSpotOrder | 是 |   
id | body | string | 否 | 订单 ID  
text | body | string | 否 | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
  
amend_text | body | string | 否 | 用户修改订单时备注的信息  
create_time | body | string | 否 | 订单创建时间  
update_time | body | string | 否 | 订单最新修改时间  
create_time_ms | body | integer(int64) | 否 | 订单创建时间，毫秒精度  
update_time_ms | body | integer(int64) | 否 | 订单最近修改时间，毫秒精度  
status | body | string | 否 | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
  
currency_pair | body | string | 是 | 交易货币对  
trade_base | body | string | 否 | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | body | string | 否 | 交易的计价货币，仅在统一市场可指定  
type | body | string | 否 | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
  
account | body | string | 否 | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
  
side | body | string | 是 | 买单或者卖单  
amount | body | string | 是 | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
  
price | body | string | 否 | 交易价,`type`=`limit`时必填  
time_in_force | body | string | 否 | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
  
iceberg | body | string | 否 | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | body | boolean | 否 | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | body | boolean | 否 | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
  
left | body | string | 否 | 交易货币未成交数量  
filled_amount | body | string | 否 | 交易货币已成交数量  
fill_price | body | string | 否 | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | body | string | 否 | 已成交总金额  
avg_deal_price | body | string | 否 | 平均成交价  
fee | body | string | 否 | 成交扣除的手续费  
fee_currency | body | string | 否 | 手续费计价单位  
point_fee | body | string | 否 | 手续费抵扣使用的点卡数量  
gt_fee | body | string | 否 | 手续费抵扣使用的 GT 数量  
gt_maker_fee | body | string | 否 | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | body | string | 否 | 手续费taker抵扣使用的 GT 数量  
gt_discount | body | boolean | 否 | 是否开启GT抵扣  
rebated_fee | body | string | 否 | 返还的手续费  
rebated_fee_currency | body | string | 否 | 返还手续费计价单位  
stp_id | body | integer | 否 | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
  
stp_act | body | string | 否 | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
  
finish_as | body | string | 否 | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
  
action_mode | body | string | 否 | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
slippage | body | string | 否 | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | body | object|null | 否 | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
» trigger_price | body | string | 否 | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
  
» order_price | body | string | 否 | 止盈委托价  
stop_loss | body | object|null | 否 | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
» trigger_price | body | string | 否 | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
  
» order_price | body | string | 否 | 止损委托价  
use_earn | body | boolean|null | 否 | 下单支持余币宝赎回  
rpi_taker_access | body | boolean | 否 | 是否通过 Speed Bump 申请本笔订单的 RPI 吃单资格。  
仅支持生效的 `time_in_force` 为 `ioc` 或 `fok` 的订单。市价单省略时默认为 `ioc`；限价单省略时默认为 `gtc`，不能传 true。  
true：接受平台等待后获取本笔订单的 RPI 吃单资格；false 或省略：沿用原下单行为。  
等待时长由平台设置，初始为 20 ms，不代表请求总耗时，也不保证成交。  
仅用于单笔下单。详见 [RPI 流动性接入（Speed Bump）](/docs/developers/apiv4/zh_CN/#rpi-taker-access)。  
  
  
####  详细描述

** text**: 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  

** status**: 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  

** type**: 订单类型  
  
\- limit : 限价单  
\- market : 市价单  

** account**: 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  

** amount**: 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  

** time_in_force**: 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  

** auto_repay**: 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  

** stp_id**: 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  

** stp_act**: Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  

** finish_as**: 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  

** action_mode**: 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  

**» trigger_price** : 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  

**» trigger_price** : 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  

** rpi_taker_access**: 是否通过 Speed Bump 申请本笔订单的 RPI 吃单资格。  
仅支持生效的 `time_in_force` 为 `ioc` 或 `fok` 的订单。市价单省略时默认为 `ioc`；限价单省略时默认为 `gtc`，不能传 true。  
true：接受平台等待后获取本笔订单的 RPI 吃单资格；false 或省略：沿用原下单行为。  
等待时长由平台设置，初始为 20 ms，不代表请求总耗时，也不保证成交。  
仅用于单笔下单。详见 [RPI 流动性接入（Speed Bump）](/docs/developers/apiv4/zh_CN/#rpi-taker-access)。  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
status | open  
status | closed  
status | cancelled  
type | limit  
type | market  
side | buy  
side | sell  
time_in_force | gtc  
time_in_force | ioc  
time_in_force | poc  
time_in_force | fok  
stp_act | cn  
stp_act | co  
stp_act | cb  
stp_act | -  
finish_as | open  
finish_as | filled  
finish_as | cancelled  
finish_as | liquidate_cancelled  
finish_as | depth_not_enough  
finish_as | trader_not_enough  
finish_as | small  
finish_as | ioc  
finish_as | poc  
finish_as | fok  
finish_as | stp  
finish_as | price_protect_cancelled  
finish_as | unknown  
  
####  请求体结构

现货单笔下单请求体

请求体结构类型 | 约束  
---|---  
CreateSpotOrder |   
  
**allOf[0]**

现货单详情

请求体结构类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**allOf[0] / stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**allOf[0] / stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
**allOf[1]**

请求体结构类型 | 约束  
---|---  
object |   
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
rpi_taker_access | boolean | Optional | default: false  
writeOnly: true | 是否通过 Speed Bump 申请本笔订单的 RPI 吃单资格。  
仅支持生效的 `time_in_force` 为 `ioc` 或 `fok` 的订单。市价单省略时默认为 `ioc`；限价单省略时默认为 `gtc`，不能传 true。  
true：接受平台等待后获取本笔订单的 RPI 吃单资格；false 或省略：沿用原下单行为。  
等待时长由平台设置，初始为 20 ms，不代表请求总耗时，也不保证成交。  
仅用于单笔下单。详见 [RPI 流动性接入（Speed Bump）](/docs/developers/apiv4/zh_CN/#rpi-taker-access)。  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
201 | [Created ](https://tools.ietf.org/html/rfc7231#section-6.3.2) | 交易成功执行。具体执行结果根据下单时的 Time in force 策略决定。 | Order  
  
### 返回格式

状态码 **201**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/orders'
    query_param = ''
    body='{"currency_pair":"BTC_USDT","type":"limit","account":"spot","side":"buy","amount":"0.01","price":"60000","time_in_force":"ioc","rpi_taker_access":true}'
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
    url="/spot/orders"
    query_param=""
    body_param='{"currency_pair":"BTC_USDT","type":"limit","account":"spot","side":"buy","amount":"0.01","price":"60000","time_in_force":"ioc","rpi_taker_access":true}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "currency_pair": "BTC_USDT",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "amount": "0.01",
      "price": "60000",
      "time_in_force": "ioc",
      "rpi_taker_access": true
    }
    

> 返回示例

> ACK response body example
    
    
    {
      "id": "12332324",
      "text": "t-123456",
      "amend_text": "test2"
    }
    

> RESULT response body example
    
    
    {
      "id": "12332324",
      "text": "t-123456",
      "create_time": "1548000000",
      "update_time": "1548000100",
      "create_time_ms": 1548000000123,
      "update_time_ms": 1548000100123,
      "currency_pair": "ETH_BTC",
      "status": "cancelled",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "iceberg": "0",
      "amount": "1",
      "price": "5.00032",
      "time_in_force": "gtc",
      "auto_borrow": false,
      "left": "0.5",
      "filled_total": "2.50016",
      "avg_deal_price": "5.00032",
      "stp_act": "cn",
      "finish_as": "stp",
      "stp_id": 10240
    }
    

> FULL response body example
    
    
    {
      "id": "1852454420",
      "text": "t-abc123",
      "amend_text": "-",
      "create_time": "1710488334",
      "update_time": "1710488334",
      "create_time_ms": 1710488334073,
      "update_time_ms": 1710488334074,
      "status": "closed",
      "currency_pair": "BTC_USDT",
      "trade_quote": "USDC",
      "type": "limit",
      "account": "unified",
      "side": "buy",
      "amount": "0.001",
      "price": "65000",
      "time_in_force": "gtc",
      "iceberg": "0",
      "left": "0",
      "filled_amount": "0.001",
      "fill_price": "63.4693",
      "filled_total": "63.4693",
      "avg_deal_price": "63469.3",
      "fee": "0.00000022",
      "fee_currency": "BTC",
      "point_fee": "0",
      "gt_fee": "0",
      "gt_maker_fee": "0",
      "gt_taker_fee": "0",
      "gt_discount": false,
      "rebated_fee": "0",
      "rebated_fee_currency": "USDT",
      "finish_as": "filled",
      "slippage": "0.05",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      },
      "use_earn": false
    }
    

##  批量撤销状态为 `open` 的订单（可按交易对筛选）🔒 需要认证

DELETE`/spot/orders`

DELETE `/spot/orders`

_批量撤销状态为`open` 的订单（可按交易对筛选）_

不指定 `account` 参数时，包括现货、统一账户、逐仓杠杆在内的所有挂单都会执行撤销操作。 不指定 `currency_pair`时，会撤销所有交易对的挂单 可以单独指定某一种账户，撤销指定账户下的所有挂单

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 交易对  
side | 请求参数 | string | 否 | 指定全部买单或全部卖单，不指定则两者都包括  
account | 请求参数 | string | 否 | 指定账户类型  
  
\- 经典账户：不指定则全部包含  
\- 统一账户：指定`unified`  
  
trade_quote | 请求参数 | string | 否 | 仅在**统一市场** 用于指定撤单的实际计价币种；未指定时，撤销符合其他条件的所有订单  
  
action_mode | 请求参数 | string | 否 | 处理模式  
  
下单时根据action_mode返回不同的字段  
  
\- `ACK`: 异步模式，只返回订单关键字段  
\- `RESULT`: 无清算信息  
\- `FULL`: 完整模式（默认）  
  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
trade_base | 请求参数 | string | 否 | 仅在基础币统一市场中，按实际交易基础币筛选要撤销的订单。省略时不按基础币筛选。  
  
####  详细描述

**account** : 指定账户类型  
  
\- 经典账户：不指定则全部包含  
\- 统一账户：指定`unified`  

**trade_quote** : 仅在**统一市场** 用于指定撤单的实际计价币种；未指定时，撤销符合其他条件的所有订单  

**action_mode** : 处理模式  
  
下单时根据action_mode返回不同的字段  
  
\- `ACK`: 异步模式，只返回订单关键字段  
\- `RESULT`: 无清算信息  
\- `FULL`: 完整模式（默认）  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 批量撤销请求接收并处理，是否成功根据订单列表来决定 | [OrderCancel]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货单详情

类型 | 约束  
---|---  
OrderCancel | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
succeeded | boolean | Optional |  | 请求执行结果  
label | string | Optional |  | 错误标识，当订单成功时该字段为空串  
message | string | Optional |  | 错误详情，当订单成功时改字段为空串  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态。  
  
\- `open`: 等待处理  
\- `closed`: 已结束的订单  
\- `cancelled`: 订单撤销  
currency_pair | string | Required |  | 交易货币对  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 交易数量   
`type`为`limit`时，指交易货币，即需要交易的货币，如`BTC_USDT`中指`BTC`。   
`type`为`market`时，根据买卖不同指代不同   
\- `side` : `buy` 指代计价货币，`BTC_USDT`中指`USDT`  
\- `side` : `sell` 指代交易货币，`BTC_USDT`中指`BTC`  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | Time in force 策略。  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单不吃单  
\- fok: FillOrKill，全部成交或者全部取消  
  
`type`=`market`时仅支持`ioc`和`fok`  
iceberg | string | Optional |  | 冰山下单显示的数量，不指定或传 0 都默认为普通下单。目前不支持全部冰山。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","ioc","stp"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- ioc: 未立即完全成交，因为 tif 设置为 ioc  
\- stp: 订单发生自成交限制而被撤销  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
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
    
    url = '/spot/orders'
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
    url="/spot/orders"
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
        "id": "1852454420",
        "text": "t-abc123",
        "amend_text": "-",
        "succeeded": true,
        "create_time": "1710488334",
        "update_time": "1710488334",
        "create_time_ms": 1710488334073,
        "update_time_ms": 1710488334074,
        "status": "closed",
        "currency_pair": "BTC_USDT",
        "type": "limit",
        "account": "unified",
        "side": "buy",
        "amount": "0.001",
        "price": "65000",
        "time_in_force": "gtc",
        "iceberg": "0",
        "left": "0",
        "filled_amount": "0.001",
        "fill_price": "63.4693",
        "filled_total": "63.4693",
        "avg_deal_price": "63469.3",
        "fee": "0.00000022",
        "fee_currency": "BTC",
        "point_fee": "0",
        "gt_fee": "0",
        "gt_maker_fee": "0",
        "gt_taker_fee": "0",
        "gt_discount": false,
        "rebated_fee": "0",
        "rebated_fee_currency": "USDT",
        "finish_as": "filled"
      }
    ]
    

##  批量撤销指定 ID 的订单列表🔒 需要认证

POST`/spot/cancel_batch_orders`

POST `/spot/cancel_batch_orders`

_批量撤销指定 ID 的订单列表_

可以指定多个不同的交易对。一次请求最多只能撤销 20 条记录

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
body | body | array[CancelBatchOrder] | 是 |   
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
array |   
  
**items**

需要撤销的订单信息

请求体结构类型 | 约束  
---|---  
CancelBatchOrder | required: ["currency_pair","id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Required |  | 订单的交易对  
id | string | Required |  | 订单 ID 或者用户自定义 ID 。  
如果使用自定义 ID，只能在订单创建后的 30 分钟内有效  
account | string | Optional |  | 撤销的订单如果是统一账户apikey，该字段必须指定且设置为 `unified`  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 撤销任务执行完成 | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CancelOrderResult

订单撤销结果

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 订单的交易对  
id | string | Optional |  | 订单 ID  
text | string | Optional |  | 订单自定义信息  
succeeded | boolean | Optional |  | 是否撤销成功  
label | string | Optional |  | 撤销失败时的错误标识，成功时为空  
message | string | Optional |  | 撤销失败时的错误描述，成功时为空  
account | string | Optional |  | 默认为空 (废弃)  
  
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
    
    url = '/spot/cancel_batch_orders'
    query_param = ''
    body='[{"currency_pair":"BTC_USDT","id":"123456"}]'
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
    url="/spot/cancel_batch_orders"
    query_param=""
    body_param='[{"currency_pair":"BTC_USDT","id":"123456"}]'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    [
      {
        "currency_pair": "BTC_USDT",
        "id": "123456"
      }
    ]
    

> 返回示例

> 200 返回
    
    
    [
      {
        "currency_pair": "BTC_USDT",
        "id": "123456",
        "text": "123456",
        "succeeded": true,
        "label": null,
        "message": null
      }
    ]
    

##  查询单个订单详情🔒 需要认证

GET`/spot/orders/{order_id}`

GET `/spot/orders/{order_id}`

_查询单个订单详情_

默认查询现货、统一账户和逐仓杠杆账户的订单。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  
  
currency_pair | 请求参数 | string | 是 | 指定交易对查询。如果查询挂单的记录，该字段必选。如果查询已成交的记录，该字段可以不指定  
account | 请求参数 | string | 否 | 指定查询账户。  
  
####  详细描述

**order_id** : 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 详情查询成功 | Order  
  
### 返回格式

状态码 **200**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/orders/12345'
    query_param = 'currency_pair=BTC_USDT'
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
    url="/spot/orders/12345"
    query_param="currency_pair=BTC_USDT"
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
      "id": "1852454420",
      "text": "t-abc123",
      "amend_text": "-",
      "create_time": "1710488334",
      "update_time": "1710488334",
      "create_time_ms": 1710488334073,
      "update_time_ms": 1710488334074,
      "status": "closed",
      "currency_pair": "BTC_USDT",
      "trade_quote": "USDC",
      "type": "limit",
      "account": "unified",
      "side": "buy",
      "amount": "0.001",
      "price": "65000",
      "time_in_force": "gtc",
      "iceberg": "0",
      "left": "0",
      "filled_amount": "0.001",
      "fill_price": "63.4693",
      "filled_total": "63.4693",
      "avg_deal_price": "63469.3",
      "fee": "0.00000022",
      "fee_currency": "BTC",
      "point_fee": "0",
      "gt_fee": "0",
      "gt_maker_fee": "0",
      "gt_taker_fee": "0",
      "gt_discount": false,
      "rebated_fee": "0",
      "rebated_fee_currency": "USDT",
      "finish_as": "filled",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      },
      "use_earn": false
    }
    

##  修改单个订单🔒 需要认证

PATCH`/spot/orders/{order_id}`

PATCH `/spot/orders/{order_id}`

_修改单个订单_

默认修改现货、统一账户和逐仓杠杆账户的订单。

目前请求体和query都支持currency_pair和account传参，但请求体优先级更高

currency_pair必须在请求体或query中二选一填入

关于限速：修改订单和创建订单共享限速规则

关于匹配优先级：只修改数量变小不影响匹配优先级，修改价格或修改数量变大则优先级将调整到新价格最后面

注意事项:修改数量小于已成交数量会触发撤单操作

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  
  
currency_pair | 请求参数 | string | 否 | 交易对  
account | 请求参数 | string | 否 | 指定查询账户。  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
body | body | OrderPatch | 是 |   
currency_pair | body | string | 否 | 交易对  
account | body | string | 否 | 指定查询账户。  
  
amount | body | string | 否 | 交易数量，`amount`和`price`必须指定其中一个  
price | body | string | 否 | 交易价，`amount`和`price`必须指定其中一个  
amend_text | body | string | 否 | 用户可以备注这次修改的信息。  
action_mode | body | string | 否 | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
  
stop_profit | body | object|null | 否 | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
» trigger_price | body | string | 否 | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
  
» order_price | body | string | 否 | 止盈委托价  
stop_loss | body | object|null | 否 | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
» trigger_price | body | string | 否 | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
  
» order_price | body | string | 否 | 止损委托价  
  
####  详细描述

**order_id** : 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  

** account**: 指定查询账户。  

** action_mode**: 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  

**» trigger_price** : 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  

**» trigger_price** : 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  

####  请求体结构

现货单详情

请求体结构类型 | 约束  
---|---  
OrderPatch |   
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
account | string | Optional |  | 指定查询账户。  
amount | string | Optional |  | 交易数量，`amount`和`price`必须指定其中一个  
price | string | Optional |  | 交易价，`amount`和`price`必须指定其中一个  
amend_text | string | Optional | maxLength: 31 | 用户可以备注这次修改的信息。  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 修改成功 | Order  
  
### 返回格式

状态码 **200**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/orders/12345'
    query_param = ''
    body='{"currency_pair":"BTC_USDT","account":"spot","amount":"1","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"}}'
    # `gen_sign` 的实现参考认证一章
    sign_headers = gen_sign('PATCH', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('PATCH', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="PATCH"
    url="/spot/orders/12345"
    query_param=""
    body_param='{"currency_pair":"BTC_USDT","account":"spot","amount":"1","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"}}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "currency_pair": "BTC_USDT",
      "account": "spot",
      "amount": "1",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      }
    }
    

> 返回示例

> 200 返回
    
    
    {
      "id": "1852454420",
      "text": "t-abc123",
      "amend_text": "-",
      "create_time": "1710488334",
      "update_time": "1710488334",
      "create_time_ms": 1710488334073,
      "update_time_ms": 1710488334074,
      "status": "closed",
      "currency_pair": "BTC_USDT",
      "trade_quote": "USDC",
      "type": "limit",
      "account": "unified",
      "side": "buy",
      "amount": "0.001",
      "price": "65000",
      "time_in_force": "gtc",
      "iceberg": "0",
      "left": "0",
      "filled_amount": "0.001",
      "fill_price": "63.4693",
      "filled_total": "63.4693",
      "avg_deal_price": "63469.3",
      "fee": "0.00000022",
      "fee_currency": "BTC",
      "point_fee": "0",
      "gt_fee": "0",
      "gt_maker_fee": "0",
      "gt_taker_fee": "0",
      "gt_discount": false,
      "rebated_fee": "0",
      "rebated_fee_currency": "USDT",
      "finish_as": "filled",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      },
      "use_earn": false
    }
    

##  撤销单个订单🔒 需要认证

DELETE`/spot/orders/{order_id}`

DELETE `/spot/orders/{order_id}`

_撤销单个订单_

默认撤销现货、统一账户和逐仓杠杆账户的订单。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  
  
currency_pair | 请求参数 | string | 是 | 交易对  
account | 请求参数 | string | 否 | 指定查询账户。  
action_mode | 请求参数 | string | 否 | 处理模式  
  
下单时根据action_mode返回不同的字段  
  
\- `ACK`: 异步模式，只返回订单关键字段  
\- `RESULT`: 无清算信息  
\- `FULL`: 完整模式（默认）  
  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
  
####  详细描述

**order_id** : 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
基于自定义 ID 的操作只在挂单中可查，当结束订单（成交/取消）后只能使用订单 ID  

**action_mode** : 处理模式  
  
下单时根据action_mode返回不同的字段  
  
\- `ACK`: 异步模式，只返回订单关键字段  
\- `RESULT`: 无清算信息  
\- `FULL`: 完整模式（默认）  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 订单撤销成功 | Order  
  
### 返回格式

状态码 **200**

现货单详情

类型 | 约束  
---|---  
Order | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/orders/12345'
    query_param = 'currency_pair=BTC_USDT'
    # `gen_sign` 的实现参考认证一章
    sign_headers = gen_sign('DELETE', prefix + url, query_param)
    headers.update(sign_headers)
    r = requests.request('DELETE', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="DELETE"
    url="/spot/orders/12345"
    query_param="currency_pair=BTC_USDT"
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
      "id": "1852454420",
      "text": "t-abc123",
      "amend_text": "-",
      "create_time": "1710488334",
      "update_time": "1710488334",
      "create_time_ms": 1710488334073,
      "update_time_ms": 1710488334074,
      "status": "closed",
      "currency_pair": "BTC_USDT",
      "trade_quote": "USDC",
      "type": "limit",
      "account": "unified",
      "side": "buy",
      "amount": "0.001",
      "price": "65000",
      "time_in_force": "gtc",
      "iceberg": "0",
      "left": "0",
      "filled_amount": "0.001",
      "fill_price": "63.4693",
      "filled_total": "63.4693",
      "avg_deal_price": "63469.3",
      "fee": "0.00000022",
      "fee_currency": "BTC",
      "point_fee": "0",
      "gt_fee": "0",
      "gt_maker_fee": "0",
      "gt_taker_fee": "0",
      "gt_discount": false,
      "rebated_fee": "0",
      "rebated_fee_currency": "USDT",
      "finish_as": "filled",
      "stop_profit": {
        "trigger_price": "67000",
        "order_price": "67000"
      },
      "stop_loss": {
        "trigger_price": "63000",
        "order_price": "63000"
      },
      "use_earn": false
    }
    

##  查询个人成交记录🔒 需要认证

GET`/spot/my_trades`

GET `/spot/my_trades`

_查询个人成交记录_

默认查询现货、统一账户和逐仓杠杆账户的成交记录 。

可以通过指定 `from` 或(和) `to` 来查询指定时间范围内的历史。

  * 如果不指定任何时间参数，只能获取最近 7 天的数据。
  * 如果只指定 `from` 或 `to` 的任一参数，也同样只返回指定时间开始（或结束）的 7 天范围的数据。
  * `from` 和 `to` 的范围不允许超过 30 天 。

时间范围筛选的参数均是按订单**结束** 时间来处理。

使用 limit&page分页功能检索数据时最大分页数量为100,000条，即 limit * (page - 1) <= 100000。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 指定交易对查询  
limit | 请求参数 | integer | 否 | 列表返回的最大数量。默认为100，最小1，最大1000。  
page | 请求参数 | integer(int32) | 否 | 列表页数  
order_id | 请求参数 | string | 否 | 指定查询订单 ID 的成交记录。指定该参数时 `currency_pair` 要求必填  
account | 请求参数 | string | 否 | account参数已过期。接口支持查询账户的全部成交记录。  
from | 请求参数 | integer(int64) | 否 | 查询记录的起始时间  
to | 请求参数 | integer(int64) | 否 | 查询记录的结束时间，不指定则默认为当前时间  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [Trade]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
Trade |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 成交记录 ID  
create_time | string | Optional |  | 成交时间  
create_time_ms | string | Optional |  | 成交时间，毫秒精度  
currency_pair | string | Optional |  | 交易货币对  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
role | string | Optional | enum: ["taker","maker"] | 交易角色，公共接口无此字段返回  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 成交价格。  
order_id | string | Optional |  | 关联的订单 ID，公共接口无此字段返回  
fee | string | Optional |  | 成交扣除的手续费，公共接口无此字段返回  
fee_currency | string | Optional |  | 手续费计价单位，公共接口无此字段返回  
point_fee | string | Optional |  | 手续费抵扣使用的点卡数量，公共接口无此字段返回  
gt_fee | string | Optional |  | 手续费抵扣使用的 GT 数量，公共接口无此字段返回  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
sequence_id | string | Optional |  | 单市场连续成交ID  
text | string | Optional |  | 订单的自定义信息，公共接口无此字段返回  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
deal | string | Optional |  | 本次成交总额  
trade_base | string | Optional |  | 本笔成交的实际交易基础币  
trade_quote | string | Optional |  | 交易的计价货币  
  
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
    
    url = '/spot/my_trades'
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
    url="/spot/my_trades"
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
        "id": "1232893232",
        "create_time": "1548000000",
        "create_time_ms": "1548000000123.456",
        "currency_pair": "AAPL_USD",
        "order_id": "4128442423",
        "side": "buy",
        "role": "maker",
        "amount": "0.15",
        "price": "0.03",
        "fee": "0.0005",
        "fee_currency": "AAPLX",
        "point_fee": "0",
        "gt_fee": "0",
        "sequence_id": "588018",
        "text": "t-test",
        "deal": "0.0045",
        "trade_quote": "USDC",
        "trade_base": "AAPLX"
      }
    ]
    

##  获取服务器当前时间

GET`/spot/time`

GET `/spot/time`

_获取服务器当前时间_

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功查询 | SystemTime  
  
### 返回格式

状态码 **200**

SystemTime

类型 | 约束  
---|---  
SystemTime |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
server_time | integer(int64) | Optional |  | 服务器当前时间(ms)  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/time'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/time \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    {
      "server_time": 1597026383085
    }
    

##  倒计时取消订单🔒 需要认证

POST`/spot/countdown_cancel_all`

POST `/spot/countdown_cancel_all`

_倒计时取消订单_

现货订单心跳检测，在到达用户设置的`timeout`时间时如果没有`取消既有倒计时`或`设置新的倒计时`将会自动取消相关的`现货挂单`。 该接口可重复调用，以便设置新的倒计时或取消倒计时。 用法示例： 以30s的间隔重复此接口，每次倒计时`timeout`设置为`30(秒)`。 如果在30秒内未再次调用此接口，则您指定`currency_pair`上的所有挂单都会被自动撤销，如果未指定`currency_pair`，则撤销所有交易对的挂单。 如果在30秒内以将`timeout`设置为0，则倒数计时器将终止，自动撤单功能取消。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CountdownCancelAllSpotTask | 是 |   
timeout | body | integer(int32) | 是 | 倒计时时间，单位 秒  
至少5秒，为0时表示取消倒计时  
  
currency_pair | body | string | 否 | 交易货币对  
  
####  详细描述

** timeout**: 倒计时时间，单位 秒  
至少5秒，为0时表示取消倒计时  

####  请求体结构

CountdownCancelAllSpotTask

倒计时任务详情

请求体结构类型 | 约束  
---|---  
CountdownCancelAllSpotTask | required: ["timeout"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
timeout | integer(int32) | Required |  | 倒计时时间，单位 秒  
至少5秒，为0时表示取消倒计时  
currency_pair | string | Optional |  | 交易货币对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 设置倒计时成功 | TriggerTime  
  
### 返回格式

状态码 **200**

triggerTime

类型 | 约束  
---|---  
TriggerTime |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
triggerTime | integer(int64) | Optional |  | 倒计时结束时的时间戳，毫秒  
  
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
    
    url = '/spot/countdown_cancel_all'
    query_param = ''
    body='{"timeout":30,"currency_pair":"BTC_USDT"}'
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
    url="/spot/countdown_cancel_all"
    query_param=""
    body_param='{"timeout":30,"currency_pair":"BTC_USDT"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "timeout": 30,
      "currency_pair": "BTC_USDT"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "triggerTime": "1660039145000"
    }
    

##  批量修改订单🔒 需要认证

POST`/spot/amend_batch_orders`

POST `/spot/amend_batch_orders`

_批量修改订单_

默认修改现货、统一账户和逐仓杠杆账户的订单。 修改未完成的订单，一次最多可批量修改5个订单。请求参数应该按数组格式传递。 批量修改过程中有订单修改失败会继续执行下个订单的修改，执行后返回会携带相应订单的失败信息 批量修改订单的调用顺序与订单列表顺序一致 批量修改订单的返回内容顺序,与订单列表顺序一致

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
x-gate-exptime | 请求头部 | string | 否 | 指定过期时间(毫秒); 如果 Gate 收到请求的时间大于过期时间, 请求将被拒绝  
body | body | array[BatchAmendItem] | 是 |   
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
array |   
  
**items**

需要修改的订单信息

请求体结构类型 | 约束  
---|---  
BatchAmendItem | required: ["order_id","currency_pair"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 text 字段）。  
currency_pair | string | Required |  | 交易对  
account | string | Optional |  | 默认现货、统一账户和逐仓杠杆账户。  
amount | string | Optional |  | 交易数量，`amount`和`price`只能指定一个  
price | string | Optional |  | 交易价，`amount`和`price`只能指定一个  
amend_text | string | Optional | maxLength: 31 | 用户可以备注这次修改的信息。  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**items / stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

请求体结构类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 修改订单执行完成 | [BatchOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

批量订单信息

类型 | 约束  
---|---  
BatchOrder |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Optional |  | 订单 ID  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
succeeded | boolean | Optional |  | 请求执行结果  
label | string | Optional |  | 错误标识，当订单成功时该字段为空串  
message | string | Optional |  | 错误详情，当订单成功时改字段为空串  
id | string | Optional | readOnly: true | 订单 ID  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态。  
  
\- `open`: 等待处理  
\- `closed`: 已结束的订单  
\- `cancelled`: 订单撤销  
currency_pair | string | Optional |  | 交易货币对  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | enum: ["spot","margin","cross_margin","unified"]  
default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 交易价  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | Time in force 策略。  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单不吃单  
\- fok: FillOrKill，全部成交或者全部取消  
iceberg | string | Optional |  | 冰山下单显示的数量，不指定或传 0 都默认为普通下单。目前不支持全部冰山。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回`-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object | Optional |  | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object | Optional |  | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**items / stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**items / stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
  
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
    
    url = '/spot/amend_batch_orders'
    query_param = ''
    body='[{"order_id":"121212","currency_pair":"BTC_USDT","account":"spot","amount":"1","amend_text":"test","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"}}]'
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
    url="/spot/amend_batch_orders"
    query_param=""
    body_param='[{"order_id":"121212","currency_pair":"BTC_USDT","account":"spot","amount":"1","amend_text":"test","stop_profit":{"trigger_price":"67000","order_price":"67000"},"stop_loss":{"trigger_price":"63000","order_price":"63000"}}]'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    [
      {
        "order_id": "121212",
        "currency_pair": "BTC_USDT",
        "account": "spot",
        "amount": "1",
        "amend_text": "test",
        "stop_profit": {
          "trigger_price": "67000",
          "order_price": "67000"
        },
        "stop_loss": {
          "trigger_price": "63000",
          "order_price": "63000"
        }
      }
    ]
    

> 返回示例

> 200 返回
    
    
    [
      {
        "order_id": "12332324",
        "amend_text": "t-123456",
        "text": "t-123456",
        "succeeded": true,
        "label": "",
        "message": "",
        "id": "12332324",
        "create_time": "1548000000",
        "update_time": "1548000100",
        "create_time_ms": 1548000000123,
        "update_time_ms": 1548000100123,
        "currency_pair": "ETC_BTC",
        "status": "cancelled",
        "type": "limit",
        "account": "spot",
        "side": "buy",
        "amount": "1",
        "price": "5.00032",
        "time_in_force": "gtc",
        "iceberg": "0",
        "left": "0.5",
        "filled_amount": "1.242",
        "filled_total": "2.50016",
        "avg_deal_price": "5.00032",
        "fee": "0.005",
        "fee_currency": "ETH",
        "point_fee": "0",
        "gt_fee": "0",
        "gt_discount": false,
        "rebated_fee": "0",
        "rebated_fee_currency": "BTC",
        "stp_act": "cn",
        "finish_as": "stp",
        "stp_id": 10240
      }
    ]
    

##  查询现货保险基金历史数据

GET`/spot/insurance_history`

GET `/spot/insurance_history`

_查询现货保险基金历史数据_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
business | 请求参数 | string | 是 | 杠杆业务，margin - 逐仓；unified - 统一账户  
currency | 请求参数 | string | 是 | 币种  
page | 请求参数 | integer(int32) | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量, 默认值30  
from | 请求参数 | integer(int64) | 是 | 起始时间戳，秒级  
to | 请求参数 | integer(int64) | 是 | 终止时间戳，秒级  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [SpotInsuranceHistory]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
SpotInsuranceHistory |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种  
balance | string | Optional |  | 余额  
time | integer(int64) | Optional |  | 创建时间，时间戳，毫秒级  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/spot/insurance_history'
    query_param = 'business=margin&currency=BTC&from=1547706332&to=1547706332'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/spot/insurance_history?business=margin&currency=BTC&from=1547706332&to=1547706332 \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "currency": "BTC",
        "balance": "1021.21",
        "time": 1727054547
      }
    ]
    

##  查询进行中自动订单列表🔒 需要认证

GET`/spot/price_orders`

GET `/spot/price_orders`

_查询进行中自动订单列表_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
status | 请求参数 | string | 是 | 基于状态查询订单列表  
market | 请求参数 | string | 否 | 交易市场  
account | 请求参数 | string | 否 | 交易账户类型，统一账户只能设置 unified  
limit | 请求参数 | integer | 否 | 列表返回的最大数量  
offset | 请求参数 | integer | 否 | 列表返回的偏移量，从 0 开始  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
status | open  
status | finished  
account | normal  
account | margin  
account | unified  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 列表查询成功 | [SpotPriceTriggeredOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货价格单详情

类型 | 约束  
---|---  
SpotPriceTriggeredOrder | required: ["trigger","put","market"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
  
**items / trigger**

类型 | 约束  
---|---  
SpotPriceTrigger | required: ["price","rule"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
  
**items / put**

类型 | 约束  
---|---  
SpotPricePutOrder | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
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
    
    url = '/spot/price_orders'
    query_param = 'status=open'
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
    url="/spot/price_orders"
    query_param="status=open"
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
    
    
    [
      {
        "trigger": {
          "price": "100",
          "rule": ">=",
          "expiration": 3600
        },
        "put": {
          "type": "limit",
          "side": "buy",
          "price": "2.15",
          "amount": "2.00000000",
          "account": "normal",
          "time_in_force": "gtc",
          "text": "api"
        },
        "id": 1283293,
        "user": 1234,
        "market": "GT_USDT",
        "ctime": 1616397800,
        "ftime": 1616397801,
        "fired_order_id": 0,
        "status": "",
        "reason": ""
      }
    ]
    

##  创建价格触发订单🔒 需要认证

POST`/spot/price_orders`

POST `/spot/price_orders`

_创建价格触发订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | SpotPriceTriggeredOrder | 是 |   
trigger | body | SpotPriceTrigger | 是 |   
» price | body | string | 是 | 触发价格  
» rule | body | string | 是 | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
  
» expiration | body | integer | 否 | 最长等待触发时间，超时则取消该订单，单位是秒 s  
put | body | SpotPricePutOrder | 是 |   
» type | body | string | 否 | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
  
» side | body | string | 是 | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
  
» price | body | string | 是 | 挂单价格  
» amount | body | string | 是 | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
» account | body | string | 是 | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
  
» time_in_force | body | string | 是 | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
  
» auto_borrow | body | boolean | 否 | 是否自动借币  
  
» auto_repay | body | boolean | 否 | 是否自动还款  
  
» text | body | string | 否 | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
id | body | integer(int64) | 否 | 自动订单 ID  
user | body | integer | 否 | 用户 ID  
market | body | string | 是 | 市场  
ctime | body | integer(int64) | 否 | 创建时间  
ftime | body | integer(int64) | 否 | 结束时间  
fired_order_id | body | integer(int64) | 否 | 触发后委托单ID  
status | body | string | 否 | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
  
reason | body | string | 否 | 订单结束的附加描述信息  
  
####  详细描述

**» rule** : 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  

**» type** : 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  

**» side** : 买卖方向  
  
\- buy: 买  
\- sell: 卖  

**» account** : 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  

**» time_in_force** : time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  

**» auto_borrow** : 是否自动借币  

**» auto_repay** : 是否自动还款  

**» text** : 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  

** status**: 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
» rule | >=  
» rule | <=  
» type | limit  
» type | market  
» side | buy  
» side | sell  
» account | normal  
» account | margin  
» account | unified  
» time_in_force | gtc  
» time_in_force | ioc  
  
####  请求体结构

现货价格单详情

请求体结构类型 | 约束  
---|---  
SpotPriceTriggeredOrder | required: ["trigger","put","market"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
  
**trigger**

请求体结构类型 | 约束  
---|---  
SpotPriceTrigger | required: ["price","rule"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
  
**put**

请求体结构类型 | 约束  
---|---  
SpotPricePutOrder | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
201 | [Created ](https://tools.ietf.org/html/rfc7231#section-6.3.2) | 成功下单 | TriggerOrderResponse  
  
### 返回格式

状态码 **201**

TriggerOrderResponse

类型 | 约束  
---|---  
TriggerOrderResponse |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Optional |  | 自动订单 ID  
id_string | string | Optional | readOnly: true | 自动订单 ID 的字符串形式，与数值字段 `id` 表示同一笔订单，为 `id` 的十进制字符串，便于在 JavaScript 等环境中避免 int64 精度丢失。  
前端展示订单编号或需要字符串类型唯一标识时建议使用本字段；与 `id` 一一对应。合约价格触发单相关 REST 与 `futures.orders`、`futures.autoorders` 等 WebSocket 推送中的同名字段含义一致。  
  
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
    
    url = '/spot/price_orders'
    query_param = ''
    body='{"trigger":{"price":"100","rule":">=","expiration":3600},"put":{"type":"limit","side":"buy","price":"2.15","amount":"2.00000000","account":"normal","time_in_force":"gtc","text":"api"},"market":"GT_USDT"}'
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
    url="/spot/price_orders"
    query_param=""
    body_param='{"trigger":{"price":"100","rule":">=","expiration":3600},"put":{"type":"limit","side":"buy","price":"2.15","amount":"2.00000000","account":"normal","time_in_force":"gtc","text":"api"},"market":"GT_USDT"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "trigger": {
        "price": "100",
        "rule": ">=",
        "expiration": 3600
      },
      "put": {
        "type": "limit",
        "side": "buy",
        "price": "2.15",
        "amount": "2.00000000",
        "account": "normal",
        "time_in_force": "gtc",
        "text": "api"
      },
      "market": "GT_USDT"
    }
    

> 返回示例

> 201 返回
    
    
    {
      "id": 1432329
    }
    

##  批量取消自动订单🔒 需要认证

DELETE`/spot/price_orders`

DELETE `/spot/price_orders`

_批量取消自动订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
market | 请求参数 | string | 否 | 交易市场  
account | 请求参数 | string | 否 | 交易账户类型，统一账户只能设置 unified  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
account | normal  
account | margin  
account | unified  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 批量撤销请求接收并处理，是否成功根据订单列表来决定 | [SpotPriceTriggeredOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货价格单详情

类型 | 约束  
---|---  
SpotPriceTriggeredOrder | required: ["trigger","put","market"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
  
**items / trigger**

类型 | 约束  
---|---  
SpotPriceTrigger | required: ["price","rule"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
  
**items / put**

类型 | 约束  
---|---  
SpotPricePutOrder | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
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
    
    url = '/spot/price_orders'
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
    url="/spot/price_orders"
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
        "trigger": {
          "price": "100",
          "rule": ">=",
          "expiration": 3600
        },
        "put": {
          "type": "limit",
          "side": "buy",
          "price": "2.15",
          "amount": "2.00000000",
          "account": "normal",
          "time_in_force": "gtc",
          "text": "api"
        },
        "id": 1283293,
        "user": 1234,
        "market": "GT_USDT",
        "ctime": 1616397800,
        "ftime": 1616397801,
        "fired_order_id": 0,
        "status": "",
        "reason": ""
      }
    ]
    

##  查询单个自动订单详情🔒 需要认证

GET`/spot/price_orders/{order_id}`

GET `/spot/price_orders/{order_id}`

_查询单个自动订单详情_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 自动订单详情 | SpotPriceTriggeredOrder  
  
### 返回格式

状态码 **200**

现货价格单详情

类型 | 约束  
---|---  
SpotPriceTriggeredOrder | required: ["trigger","put","market"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
  
**trigger**

类型 | 约束  
---|---  
SpotPriceTrigger | required: ["price","rule"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
  
**put**

类型 | 约束  
---|---  
SpotPricePutOrder | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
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
    
    url = '/spot/price_orders/string'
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
    url="/spot/price_orders/string"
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
      "trigger": {
        "price": "100",
        "rule": ">=",
        "expiration": 3600
      },
      "put": {
        "type": "limit",
        "side": "buy",
        "price": "2.15",
        "amount": "2.00000000",
        "account": "normal",
        "time_in_force": "gtc",
        "text": "api"
      },
      "id": 1283293,
      "user": 1234,
      "market": "GT_USDT",
      "ctime": 1616397800,
      "ftime": 1616397801,
      "fired_order_id": 0,
      "status": "",
      "reason": ""
    }
    

##  撤销单个自动订单🔒 需要认证

DELETE`/spot/price_orders/{order_id}`

DELETE `/spot/price_orders/{order_id}`

_撤销单个自动订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的 ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 自动订单详情 | SpotPriceTriggeredOrder  
  
### 返回格式

状态码 **200**

现货价格单详情

类型 | 约束  
---|---  
SpotPriceTriggeredOrder | required: ["trigger","put","market"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
  
**trigger**

类型 | 约束  
---|---  
SpotPriceTrigger | required: ["price","rule"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
  
**put**

类型 | 约束  
---|---  
SpotPricePutOrder | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
  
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
    
    url = '/spot/price_orders/string'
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
    url="/spot/price_orders/string"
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
      "trigger": {
        "price": "100",
        "rule": ">=",
        "expiration": 3600
      },
      "put": {
        "type": "limit",
        "side": "buy",
        "price": "2.15",
        "amount": "2.00000000",
        "account": "normal",
        "time_in_force": "gtc",
        "text": "api"
      },
      "id": 1283293,
      "user": 1234,
      "market": "GT_USDT",
      "ctime": 1616397800,
      "ftime": 1616397801,
      "fired_order_id": 0,
      "status": "",
      "reason": ""
    }
    

##  查询比例成交策略订单🔒 需要认证

GET`/spot/pov_orders`

GET `/spot/pov_orders`

_查询比例成交策略订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 交易对  
status | 请求参数 | string | 是 | 订单状态 , 默认查询open  
  
\- open: 进行中的订单  
\- finished: 已结束的订单  
  
side | 请求参数 | string | 否 | 指定全部买单或全部卖单，不指定则两者都包括  
page | 请求参数 | integer(int32) | 否 | 列表页数，最大 100 页  
limit | 请求参数 | integer | 否 | 列表返回的最大数量  
  
####  详细描述

**status** : 订单状态 , 默认查询open  
  
\- open: 进行中的订单  
\- finished: 已结束的订单  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [SpotPovOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货比例成交策略订单详情

类型 | 约束  
---|---  
SpotPovOrder | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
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
    
    url = '/spot/pov_orders'
    query_param = 'status=open'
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
    url="/spot/pov_orders"
    query_param="status=open"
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
    
    
    [
      {
        "id": "1216",
        "currency_pair": "BTC_USDT",
        "side": "buy",
        "amount": "0.010000",
        "participation_rate": 10,
        "ttl": "1h",
        "limit_price": "63000",
        "trigger_price": "63000",
        "status": "CREATED",
        "terminated_as": "",
        "start_time_ms": 0,
        "end_time_ms": 0,
        "expire_time_ms": 1784365405074,
        "create_time_ms": 1784279005258,
        "update_time_ms": 1784279005258
      }
    ]
    

##  创建现货比例成交（POV）策略订单🔒 需要认证

POST`/spot/pov_orders`

POST `/spot/pov_orders`

_创建现货比例成交（POV）策略订单_

participation_rate 为目标参与率，ttl 为有效期。响应包含订单 id，可用于 GET /spot/pov_orders/{order_id} 查询详情。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | SpotPovOrderCreator | 是 |   
currency_pair | body | string | 是 | 交易货币对  
side | body | string | 是 | 买单或者卖单  
amount | body | string | 是 | 交易数量  
participation_rate | body | integer | 是 | 目标参与率（百分比）, 有效值 "5", "10", "20", "40"  
ttl | body | string | 是 | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | body | string | 否 | 限制价格，不设置则按市场价格  
trigger_price | body | string | 否 | 触发价格，不设置则立即触发  
text | body | string | 否 | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
  
####  详细描述

** text**: 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
side | buy  
side | sell  
  
####  请求体结构

现货比例成交策略订单创建协议

请求体结构类型 | 约束  
---|---  
SpotPovOrderCreator | required: ["currency_pair","side","amount","participation_rate","ttl"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Required |  | 交易货币对  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 交易数量  
participation_rate | integer | Required |  | 目标参与率（百分比）, 有效值 "5", "10", "20", "40"  
ttl | string | Required |  | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional |  | 限制价格，不设置则按市场价格  
trigger_price | string | Optional |  | 触发价格，不设置则立即触发  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
201 | [Created ](https://tools.ietf.org/html/rfc7231#section-6.3.2) | 成功下单 | SpotPovOrder  
  
### 返回格式

状态码 **201**

现货比例成交策略订单详情

类型 | 约束  
---|---  
SpotPovOrder | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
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
    
    url = '/spot/pov_orders'
    query_param = ''
    body='{"currency_pair":"BTC_USDT","side":"buy","amount":"1","participation_rate":5,"ttl":"1h","limit_price":"63000","trigger_price":"63000"}'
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
    url="/spot/pov_orders"
    query_param=""
    body_param='{"currency_pair":"BTC_USDT","side":"buy","amount":"1","participation_rate":5,"ttl":"1h","limit_price":"63000","trigger_price":"63000"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "currency_pair": "BTC_USDT",
      "side": "buy",
      "amount": "1",
      "participation_rate": 5,
      "ttl": "1h",
      "limit_price": "63000",
      "trigger_price": "63000"
    }
    

> 返回示例

> 201 返回
    
    
    {
      "id": "1216",
      "currency_pair": "BTC_USDT",
      "side": "buy",
      "amount": "0.010000",
      "participation_rate": 10,
      "ttl": "1h",
      "limit_price": "63000",
      "trigger_price": "63000",
      "status": "CREATED",
      "terminated_as": "",
      "start_time_ms": 0,
      "end_time_ms": 0,
      "expire_time_ms": 1784365405074,
      "create_time_ms": 1784279005258,
      "update_time_ms": 1784279005258
    }
    

##  撤销比例成交策略订单🔒 需要认证

DELETE`/spot/pov_orders`

DELETE `/spot/pov_orders`

_撤销比例成交策略订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
currency_pair | 请求参数 | string | 否 | 交易对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 批量撤销请求接收并处理，是否成功根据订单列表来决定 | [SpotPovOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

现货比例成交策略订单详情

类型 | 约束  
---|---  
SpotPovOrder | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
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
    
    url = '/spot/pov_orders'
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
    url="/spot/pov_orders"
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
        "id": "1216",
        "currency_pair": "BTC_USDT",
        "side": "buy",
        "amount": "0.010000",
        "participation_rate": 10,
        "ttl": "1h",
        "limit_price": "63000",
        "trigger_price": "63000",
        "status": "CREATED",
        "terminated_as": "",
        "start_time_ms": 0,
        "end_time_ms": 0,
        "expire_time_ms": 1784365405074,
        "create_time_ms": 1784279005258,
        "update_time_ms": 1784279005258
      }
    ]
    

##  查询比例成交策略订单详情🔒 需要认证

GET`/spot/pov_orders/{order_id}`

GET `/spot/pov_orders/{order_id}`

_查询比例成交策略订单详情_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
  
  
####  详细描述

**order_id** : 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 详情查询成功 | SpotPovOrder  
  
### 返回格式

状态码 **200**

现货比例成交策略订单详情

类型 | 约束  
---|---  
SpotPovOrder | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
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
    
    url = '/spot/pov_orders/12345'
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
    url="/spot/pov_orders/12345"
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
      "id": "1216",
      "currency_pair": "BTC_USDT",
      "side": "buy",
      "amount": "0.010000",
      "participation_rate": 10,
      "ttl": "1h",
      "limit_price": "63000",
      "trigger_price": "63000",
      "status": "CREATED",
      "terminated_as": "",
      "start_time_ms": 0,
      "end_time_ms": 0,
      "expire_time_ms": 1784365405074,
      "create_time_ms": 1784279005258,
      "update_time_ms": 1784279005258
    }
    

##  撤销单个比例成交策略订单🔒 需要认证

DELETE`/spot/pov_orders/{order_id}`

DELETE `/spot/pov_orders/{order_id}`

_撤销单个比例成交策略订单_

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  
  
  
####  详细描述

**order_id** : 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 `text` 字段）。  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 订单撤销成功 | SpotPovOrder  
  
### 返回格式

状态码 **200**

现货比例成交策略订单详情

类型 | 约束  
---|---  
SpotPovOrder | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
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
    
    url = '/spot/pov_orders/12345'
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
    url="/spot/pov_orders/12345"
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
      "id": "1216",
      "currency_pair": "BTC_USDT",
      "side": "buy",
      "amount": "0.010000",
      "participation_rate": 10,
      "ttl": "1h",
      "limit_price": "63000",
      "trigger_price": "63000",
      "status": "CREATED",
      "terminated_as": "",
      "start_time_ms": 0,
      "end_time_ms": 0,
      "expire_time_ms": 1784365405074,
      "create_time_ms": 1784279005258,
      "update_time_ms": 1784279005258
    }
    

#  模型

##  LiquidateOrder

现货平仓单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","amount","price"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
currency_pair | string | Required |  | 交易货币对  
amount | string | Required |  | 交易数量  
price | string | Required |  | 交易价  
action_mode | string | Optional |  | 处理模式:  
  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
      
    
    {
      "text": "string",
      "currency_pair": "string",
      "amount": "string",
      "price": "string",
      "action_mode": "string"
    }
    
    

##  TriggerOrderResponse

TriggerOrderResponse

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Optional |  | 自动订单 ID  
id_string | string | Optional | readOnly: true | 自动订单 ID 的字符串形式，与数值字段 `id` 表示同一笔订单，为 `id` 的十进制字符串，便于在 JavaScript 等环境中避免 int64 精度丢失。  
前端展示订单编号或需要字符串类型唯一标识时建议使用本字段；与 `id` 一一对应。合约价格触发单相关 REST 与 `futures.orders`、`futures.autoorders` 等 WebSocket 推送中的同名字段含义一致。  
      
    
    {
      "id": 0,
      "id_string": "string"
    }
    
    

##  Order

现货单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
      
    
    {
      "id": "string",
      "text": "string",
      "amend_text": "string",
      "create_time": "string",
      "update_time": "string",
      "create_time_ms": 0,
      "update_time_ms": 0,
      "status": "open",
      "currency_pair": "string",
      "trade_base": "string",
      "trade_quote": "string",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "amount": "string",
      "price": "string",
      "time_in_force": "gtc",
      "iceberg": "string",
      "auto_borrow": true,
      "auto_repay": true,
      "left": "string",
      "filled_amount": "string",
      "fill_price": "string",
      "filled_total": "string",
      "avg_deal_price": "string",
      "fee": "string",
      "fee_currency": "string",
      "point_fee": "string",
      "gt_fee": "string",
      "gt_maker_fee": "string",
      "gt_taker_fee": "string",
      "gt_discount": true,
      "rebated_fee": "string",
      "rebated_fee_currency": "string",
      "stp_id": 0,
      "stp_act": "cn",
      "finish_as": "open",
      "action_mode": "string",
      "slippage": "string",
      "stop_profit": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "stop_loss": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "use_earn": true
    }
    
    

##  SpotPriceTriggeredOrder

现货价格单详情

类型 | 约束  
---|---  
object | required: ["trigger","put","market"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger | SpotPriceTrigger | Required | required: ["price","rule"] |   
put | SpotPricePutOrder | Required | required: ["side","price","amount","account","time_in_force"] |   
id | integer(int64) | Optional | readOnly: true | 自动订单 ID  
user | integer | Optional | readOnly: true | 用户 ID  
market | string | Required |  | 市场  
ctime | integer(int64) | Optional | readOnly: true | 创建时间  
ftime | integer(int64) | Optional | readOnly: true | 结束时间  
fired_order_id | integer(int64) | Optional | readOnly: true | 触发后委托单ID  
status | string | Optional | readOnly: true | 状态  
  
\- open: 正在运行  
\- cancelled: 被取消  
\- finish: 成功结束  
\- failed: 失败  
\- expired - 过期  
reason | string | Optional | readOnly: true | 订单结束的附加描述信息  
      
    
    {
      "trigger": {
        "price": "string",
        "rule": ">=",
        "expiration": 0
      },
      "put": {
        "type": "limit",
        "side": "buy",
        "price": "string",
        "amount": "string",
        "account": "normal",
        "time_in_force": "gtc",
        "auto_borrow": false,
        "auto_repay": false,
        "text": "string"
      },
      "id": 0,
      "user": 0,
      "market": "string",
      "ctime": 0,
      "ftime": 0,
      "fired_order_id": 0,
      "status": "string",
      "reason": "string"
    }
    
    

##  CurrencyPair

现货交易对

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 交易对  
base | string | Optional |  | 交易货币  
base_name | string | Optional |  | 交易货币名称  
quote | string | Optional |  | 计价货币  
quote_name | string | Optional |  | 计价货币名称  
trade_bases | array|null | Optional | nullable: true | 该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。  
trade_quotes | array|null | Optional | nullable: true | 统一市场支持的交易计价货币, null 表示该市场不支持统一计价币  
fee | string | Optional |  | 交易费率(已废弃)  
min_base_amount | string | Optional |  | 交易货币最低交易数量，null 表示无限制  
min_quote_amount | string | Optional |  | 计价货币最低交易数量，null 表示无限制  
max_base_amount | string | Optional |  | 交易货币最大交易数量，null 表示无限制  
max_quote_amount | string | Optional |  | 计价货币最大交易数量，null 表示无限制  
amount_precision | integer | Optional |  | 数量精度  
precision | integer | Optional |  | 价格精度  
trade_status | string | Optional | enum: ["untradable","buyable","sellable","tradable"] | 交易状态  
  
\- untradable: 不可交易  
\- buyable: 可买  
\- sellable: 可卖  
\- tradable: 买卖均可交易  
sell_start | integer(int64) | Optional |  | 允许卖出时间，秒级 Unix 时间戳  
buy_start | integer(int64) | Optional |  | 允许买入时间，秒级 Unix 时间戳  
delisting_time | integer(int64) | Optional |  | 预计下架时间，Unix 时间戳，单位秒。  
type | string | Optional |  | 交易对类型，normal:常规, premarket:盘前  
trade_url | string | Optional |  | 交易链接  
st_tag | boolean | Optional |  | 币对是否在ST风险评估中，false - 否，true - 是  
up_rate | string | Optional |  | 报价最大涨幅百分比  
down_rate | string | Optional |  | 报价最大跌幅百分比  
slippage | string | Optional |  | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
market_order_max_stock | string | Optional |  | 市价单最大下单数量，null 或 0 表示无限制  
market_order_max_money | string | Optional |  | 市价单最大下单金额，null 或 0 表示无限制  
  
**trade_bases**

该交易对支持的实际交易基础币列表。null 表示该交易对不是基础币统一市场。

类型 | 约束  
---|---  
array|null | nullable: true  
  
**trade_bases / items**

类型 | 约束  
---|---  
string |   
  
**trade_quotes**

统一市场支持的交易计价货币, null 表示该市场不支持统一计价币

类型 | 约束  
---|---  
array|null | nullable: true  
  
**trade_quotes / items**

类型 | 约束  
---|---  
string |   
      
    
    {
      "id": "string",
      "base": "string",
      "base_name": "string",
      "quote": "string",
      "quote_name": "string",
      "trade_bases": [
        "string"
      ],
      "trade_quotes": [
        "string"
      ],
      "fee": "string",
      "min_base_amount": "string",
      "min_quote_amount": "string",
      "max_base_amount": "string",
      "max_quote_amount": "string",
      "amount_precision": 0,
      "precision": 0,
      "trade_status": "untradable",
      "sell_start": 0,
      "buy_start": 0,
      "delisting_time": 0,
      "type": "string",
      "trade_url": "string",
      "st_tag": true,
      "up_rate": "string",
      "down_rate": "string",
      "slippage": "string",
      "market_order_max_stock": "string",
      "market_order_max_money": "string"
    }
    
    

##  OrderPatch

现货单详情

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
account | string | Optional |  | 指定查询账户。  
amount | string | Optional |  | 交易数量，`amount`和`price`必须指定其中一个  
price | string | Optional |  | 交易价，`amount`和`price`必须指定其中一个  
amend_text | string | Optional | maxLength: 31 | 用户可以备注这次修改的信息。  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
      
    
    {
      "currency_pair": "string",
      "account": "string",
      "amount": "string",
      "price": "string",
      "amend_text": "string",
      "action_mode": "string",
      "stop_profit": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "stop_loss": {
        "trigger_price": "string",
        "order_price": "string"
      }
    }
    
    

##  SystemTime

SystemTime

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
server_time | integer(int64) | Optional |  | 服务器当前时间(ms)  
      
    
    {
      "server_time": 0
    }
    
    

##  SpotPovOrderCreator

现货比例成交策略订单创建协议

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount","participation_rate","ttl"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Required |  | 交易货币对  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 交易数量  
participation_rate | integer | Required |  | 目标参与率（百分比）, 有效值 "5", "10", "20", "40"  
ttl | string | Required |  | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional |  | 限制价格，不设置则按市场价格  
trigger_price | string | Optional |  | 触发价格，不设置则立即触发  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
      
    
    {
      "currency_pair": "string",
      "side": "buy",
      "amount": "string",
      "participation_rate": 0,
      "ttl": "string",
      "limit_price": "string",
      "trigger_price": "string",
      "text": "string"
    }
    
    

##  CancelBatchOrder

需要撤销的订单信息

类型 | 约束  
---|---  
object | required: ["currency_pair","id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Required |  | 订单的交易对  
id | string | Required |  | 订单 ID 或者用户自定义 ID 。  
如果使用自定义 ID，只能在订单创建后的 30 分钟内有效  
account | string | Optional |  | 撤销的订单如果是统一账户apikey，该字段必须指定且设置为 `unified`  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
      
    
    {
      "currency_pair": "string",
      "id": "string",
      "account": "string",
      "action_mode": "string"
    }
    
    

##  OpenOrders

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
total | integer | Optional |  | 该交易对当前页面的挂单总数  
orders | array | Optional |  |   
  
**orders**

类型 | 约束  
---|---  
array |   
  
**orders / items**

现货单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态：  
  
\- `open`：等待处理  
\- `closed`：已结束  
\- `cancelled`：已撤销  
currency_pair | string | Required |  | 交易货币对  
trade_base | string | Optional |  | 实际交易基础币。基础币统一市场下单时必填，须从该交易对的 trade_bases 中选择。该市场仅支持现货账户，且不支持改单。基础币和计价币均统一时还须指定 trade_quote。  
trade_quote | string | Optional |  | 交易的计价货币，仅在统一市场可指定  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 委托数量。  
  
\- `type=limit`：以交易货币计量。  
\- `type=market`：`side=buy` 以计价货币计量，`side=sell` 以交易货币计量。  
  
以 `BTC_USDT` 为例，交易货币为 `BTC`，计价货币为 `USDT`。  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | 订单有效方式：  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或取消，只吃单、不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单、不吃单  
\- fok: FillOrKill，全部成交或全部取消  
  
`type=market` 时，仅支持 `ioc` 和 `fok`。  
iceberg | string | Optional |  | 冰山委托的显示数量。不传或传 "0" 表示普通委托；不支持完全隐藏。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
use_earn | boolean|null | Optional | nullable: true | 下单支持余币宝赎回  
  
**orders / items / stop_profit**

SpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**orders / items / stop_loss**

SpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
      
    
    {
      "currency_pair": "string",
      "total": 0,
      "orders": [
        {
          "id": "string",
          "text": "string",
          "amend_text": "string",
          "create_time": "string",
          "update_time": "string",
          "create_time_ms": 0,
          "update_time_ms": 0,
          "status": "open",
          "currency_pair": "string",
          "trade_base": "string",
          "trade_quote": "string",
          "type": "limit",
          "account": "spot",
          "side": "buy",
          "amount": "string",
          "price": "string",
          "time_in_force": "gtc",
          "iceberg": "string",
          "auto_borrow": true,
          "auto_repay": true,
          "left": "string",
          "filled_amount": "string",
          "fill_price": "string",
          "filled_total": "string",
          "avg_deal_price": "string",
          "fee": "string",
          "fee_currency": "string",
          "point_fee": "string",
          "gt_fee": "string",
          "gt_maker_fee": "string",
          "gt_taker_fee": "string",
          "gt_discount": true,
          "rebated_fee": "string",
          "rebated_fee_currency": "string",
          "stp_id": 0,
          "stp_act": "cn",
          "finish_as": "open",
          "action_mode": "string",
          "slippage": "string",
          "stop_profit": {},
          "stop_loss": {},
          "use_earn": true
        }
      ]
    }
    
    

##  Ticker

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency_pair | string | Optional |  | 交易对  
last | string | Optional |  | 最新成交价  
lowest_ask | string | Optional |  | 最新卖方最低价  
lowest_size | string | Optional |  | 最新卖方最低价数量；批量查询时不存在；单个查询时存在,如果没有数据时为空  
highest_bid | string | Optional |  | 最新买方最高价  
highest_size | string | Optional |  | 最新买方最高价数量；批量查询时不存在；单个查询时存在,如果没有数据时为空  
change_percentage | string | Optional |  | 最近24h涨跌百分比，跌用负数标识，如 -7.45  
change_utc0 | string | Optional |  | utc0时区，最近24h涨跌百分比，跌用负数标识，如 -7.45  
change_utc8 | string | Optional |  | utc8时区，最近24h涨跌百分比，跌用负数标识，如 -7.45  
base_volume | string | Optional |  | 最近24h交易货币成交量  
quote_volume | string | Optional |  | 最近24h计价货币成交量  
high_24h | string | Optional |  | 24小时最高价  
low_24h | string | Optional |  | 24小时最低价  
etf_net_value | string | Optional |  | ETF 净值  
etf_pre_net_value | string|null | Optional | nullable: true | ETF 前一再平衡点净值  
etf_pre_timestamp | integer(int64)|null | Optional | nullable: true | ETF 前一再平衡时间  
etf_leverage | string|null | Optional | nullable: true | ETF 当前杠杆率  
      
    
    {
      "currency_pair": "string",
      "last": "string",
      "lowest_ask": "string",
      "lowest_size": "string",
      "highest_bid": "string",
      "highest_size": "string",
      "change_percentage": "string",
      "change_utc0": "string",
      "change_utc8": "string",
      "base_volume": "string",
      "quote_volume": "string",
      "high_24h": "string",
      "low_24h": "string",
      "etf_net_value": "string",
      "etf_pre_net_value": "string",
      "etf_pre_timestamp": 0,
      "etf_leverage": "string"
    }
    
    

##  SpotAccountBook

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 账户变更记录 ID  
time | integer(int64) | Optional |  | 账户变更时间戳，毫秒单位  
currency | string | Optional |  | 变更币种  
change | string | Optional |  | 变更金额，正数表示转入，负数表示转出  
balance | string | Optional |  | 变更后账户余额  
type | string | Optional |  | 账户变更类型 , 已弃用（参考 code 账户变更编码）  
code | string | Optional |  | 账户变更编码 , 详见[资产流水编码](/docs/developers/apiv4/zh_CN/#资产流水编码)  
text | string | Optional |  | 附加信息  
      
    
    {
      "id": "string",
      "time": 0,
      "currency": "string",
      "change": "string",
      "balance": "string",
      "type": "string",
      "code": "string",
      "text": "string"
    }
    
    

##  SpotFee

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | integer(int64) | Optional |  | 用户 ID  
taker_fee | string | Optional |  | taker 费率  
maker_fee | string | Optional |  | maker 费率  
rpi_maker_fee | string | Optional |  | RPI MM maker 费率  
gt_discount | boolean | Optional |  | 是否开启 GT 抵扣折扣  
gt_taker_fee | string | Optional |  | GT 抵扣 taker 费率，未开启 GT 抵扣则为 0  
gt_maker_fee | string | Optional |  | GT 抵扣 maker 费率，未开启 GT 抵扣则为 0  
loan_fee | string | Optional |  | 杠杆理财的费率  
point_type | string | Optional |  | 点卡类型，0 - 初版点卡，1 - 202009 启用的新点卡  
currency_pair | string | Optional |  | 交易对  
debit_fee | integer | Optional |  | 费率抵扣类型 , 1 - GT抵扣 , 2 - 点卡抵扣 , 3 - VIP费率  
rpi_mm | integer | Optional |  | RPI MM等级  
      
    
    {
      "user_id": 0,
      "taker_fee": "string",
      "maker_fee": "string",
      "rpi_maker_fee": "string",
      "gt_discount": true,
      "gt_taker_fee": "string",
      "gt_maker_fee": "string",
      "loan_fee": "string",
      "point_type": "string",
      "currency_pair": "string",
      "debit_fee": 0,
      "rpi_mm": 0
    }
    
    

##  CountdownCancelAllSpotTask

CountdownCancelAllSpotTask

倒计时任务详情

类型 | 约束  
---|---  
object | required: ["timeout"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
timeout | integer(int32) | Required |  | 倒计时时间，单位 秒  
至少5秒，为0时表示取消倒计时  
currency_pair | string | Optional |  | 交易货币对  
      
    
    {
      "timeout": 0,
      "currency_pair": "string"
    }
    
    

##  SpotPricePutOrder

类型 | 约束  
---|---  
object | required: ["side","price","amount","account","time_in_force"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型，默认为限价单  
  
\- limit : 限价单  
\- market : 市价单  
side | string | Required | enum: ["buy","sell"] | 买卖方向  
  
\- buy: 买  
\- sell: 卖  
price | string | Required |  | 挂单价格  
amount | string | Required |  | 交易数量，指交易货币的交易数量，即需要交易的货币，如BTC_USDT中指BTC的数量  
account | string | Required | enum: ["normal","margin","unified"]  
default: "normal" | 交易账户类型，统一账户只能设置 unified  
  
\- normal: 现货交易  
\- margin: 杠杆交易  
\- unified: 统一账户  
time_in_force | string | Required | enum: ["gtc","ioc"]  
default: "gtc" | time_in_force  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
auto_borrow | boolean | Optional | default: false | 是否自动借币  
auto_repay | boolean | Optional | default: false | 是否自动还款  
text | string | Optional |  | 订单的来源，包括：  
  
\- web: 网页  
\- api: API 调用  
\- app: 移动端  
      
    
    {
      "type": "limit",
      "side": "buy",
      "price": "string",
      "amount": "string",
      "account": "normal",
      "time_in_force": "gtc",
      "auto_borrow": false,
      "auto_repay": false,
      "text": "string"
    }
    
    

##  SpotPovOrder

现货比例成交策略订单详情

类型 | 约束  
---|---  
object | required: ["id","currency_pair","side","amount","participation_rate","ttl","status","create_time_ms"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required | readOnly: true | 订单 ID  
currency_pair | string | Required | readOnly: true | 交易货币对  
side | string | Required | readOnly: true | 买单或者卖单  
amount | string | Required | readOnly: true | 交易数量  
participation_rate | integer | Required | readOnly: true | 目标参与率（百分比）, 可选值 "5", "10", "20", "40"  
ttl | string | Required | readOnly: true | 有效期, 有效值 "1h", "6h", "12h", "1d", "2d", "3d", "4d", "5d", "6d", "7d"  
limit_price | string | Optional | readOnly: true | 限制价格，不设置则按市场价格  
trigger_price | string | Optional | readOnly: true | 触发价格，不设置则立即触发  
status | string | Required | readOnly: true | 订单状态  
  
\- CREATED: 新建  
\- CANCELING: 取消  
\- RUNNING: 执行中  
\- COMPLETED: 已完成  
\- EXPIRED: 过期  
\- TERMINATED: 终止  
terminated_as | string | Optional | readOnly: true | 订单终止原因编码  
start_time_ms | integer(int64) | Optional | readOnly: true | 订单开始执行时间，毫秒精度  
end_time_ms | integer(int64) | Optional | readOnly: true | 订单结束执行时间，毫秒精度  
expire_time_ms | integer(int64) | Optional | readOnly: true | 订单到期时间，毫秒精度  
create_time_ms | integer(int64) | Required | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
      
    
    {
      "id": "string",
      "currency_pair": "string",
      "side": "string",
      "amount": "string",
      "participation_rate": 0,
      "ttl": "string",
      "limit_price": "string",
      "trigger_price": "string",
      "status": "string",
      "terminated_as": "string",
      "start_time_ms": 0,
      "end_time_ms": 0,
      "expire_time_ms": 0,
      "create_time_ms": 0,
      "update_time_ms": 0,
      "text": "string"
    }
    
    

##  SpotPriceTrigger

类型 | 约束  
---|---  
object | required: ["price","rule"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
price | string | Required |  | 触发价格  
rule | string | Required | enum: [">=","<="] | 价格条件类型  
\- `>=`: 表示市场价格大于等于 `price`时触发  
\- `<=`: 表示市场价格小于等于 `price`时触发  
expiration | integer | Optional |  | 最长等待触发时间，超时则取消该订单，单位是秒 s  
      
    
    {
      "price": "string",
      "rule": ">=",
      "expiration": 0
    }
    
    

##  Currency

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种符号  
name | string | Optional |  | 币种名称  
delisted | boolean | Optional |  | 是否下架  
withdraw_disabled | boolean | Optional |  | 是否暂停提现（废弃）  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟（废弃）  
deposit_disabled | boolean | Optional |  | 是否暂停充值（废弃）  
trade_disabled | boolean | Optional |  | 是否暂停交易  
fixed_rate | string | Optional |  | 固定交易手续费率。仅限固定交易费率的币种，普通币种该字段无效  
chain | string | Optional |  | 币对应的主链  
chains | array | Optional |  | 该币种对应的全部区块链。  
total_supply | string | Optional |  | 币种总供应量  
market_cap | string | Optional |  | 币种市值  
tokenized_security_info | object | Optional |  | 代币化证券信息  
category | array | Optional |  | 币种分类  
  
\- stocks: 股票  
\- metals: 金属  
\- indices: 指数  
\- forex: 外汇  
\- commodities: 大宗商品  
  
**chains**

该币种对应的全部区块链。

类型 | 约束  
---|---  
array |   
  
**chains / items**

SpotCurrencyChain

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
name | string | Optional |  | 链名  
addr | string | Optional |  | token地址  
withdraw_disabled | boolean | Optional |  | 是否暂停提现  
withdraw_delayed | boolean | Optional |  | 提现是否存在延迟  
deposit_disabled | boolean | Optional |  | 是否暂停充值  
  
**tokenized_security_info**

tokenizedSecurityInfo

代币化证券信息

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
underlying | string | Optional |  | 股票代币对应的股票标的  
current_multiplier | string | Optional |  | 股票代币最新拆分系数，仅适用于已发生拆分的股票代币。  
例如，AAPLX 的 `current_multiplier = 2` 表示标的股票发生过 1 拆 2。站内 2 个 AAPLX 代币等于 2 股 AAPL，也等于 1 个链上 AAPLX 代币。  
isin | string | Optional |  | 股票正股ISIN  
token_isin | string | Optional |  | 股票代币ISIN  
  
**category**

币种分类

  * stocks: 股票
  * metals: 金属
  * indices: 指数
  * forex: 外汇
  * commodities: 大宗商品

类型 | 约束  
---|---  
array |   
  
**category / items**

类型 | 约束  
---|---  
string |   
      
    
    {
      "currency": "string",
      "name": "string",
      "delisted": true,
      "withdraw_disabled": true,
      "withdraw_delayed": true,
      "deposit_disabled": true,
      "trade_disabled": true,
      "fixed_rate": "string",
      "chain": "string",
      "chains": [
        {
          "name": "string",
          "addr": "string",
          "withdraw_disabled": true,
          "withdraw_delayed": true,
          "deposit_disabled": true
        }
      ],
      "total_supply": "string",
      "market_cap": "string",
      "tokenized_security_info": {
        "underlying": "string",
        "current_multiplier": "string",
        "isin": "string",
        "token_isin": "string"
      },
      "category": [
        "string"
      ]
    }
    
    

##  OrderCancel

现货单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional | readOnly: true | 订单 ID  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
  
除用户自定义信息以外，以下为内部保留字段，标识订单来源:  
101 代表 `android` 下单  
102 代表 `IOS` 下单  
103 代表 `IPAD` 下单  
104 代表 `webapp` 下单  
3 代表 `web` 下单  
2 代表 `apiv2` 下单  
apiv4 代表 `apiv4` 下单  
amend_text | string | Optional | readOnly: true | 用户修改订单时备注的信息  
succeeded | boolean | Optional |  | 请求执行结果  
label | string | Optional |  | 错误标识，当订单成功时该字段为空串  
message | string | Optional |  | 错误详情，当订单成功时改字段为空串  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态。  
  
\- `open`: 等待处理  
\- `closed`: 已结束的订单  
\- `cancelled`: 订单撤销  
currency_pair | string | Required |  | 交易货币对  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Required | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Required |  | 交易数量   
`type`为`limit`时，指交易货币，即需要交易的货币，如`BTC_USDT`中指`BTC`。   
`type`为`market`时，根据买卖不同指代不同   
\- `side` : `buy` 指代计价货币，`BTC_USDT`中指`USDT`  
\- `side` : `sell` 指代交易货币，`BTC_USDT`中指`BTC`  
price | string | Optional |  | 交易价,`type`=`limit`时必填  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | Time in force 策略。  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单不吃单  
\- fok: FillOrKill，全部成交或者全部取消  
  
`type`=`market`时仅支持`ioc`和`fok`  
iceberg | string | Optional |  | 冰山下单显示的数量，不指定或传 0 都默认为普通下单。目前不支持全部冰山。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_maker_fee | string | Optional | readOnly: true | 手续费maker抵扣使用的 GT 数量  
gt_taker_fee | string | Optional | readOnly: true | 手续费taker抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回 `-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","ioc","stp"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- ioc: 未立即完全成交，因为 tif 设置为 ioc  
\- stp: 订单发生自成交限制而被撤销  
action_mode | string | Optional | writeOnly: true | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
      
    
    {
      "id": "string",
      "text": "string",
      "amend_text": "string",
      "succeeded": true,
      "label": "string",
      "message": "string",
      "create_time": "string",
      "update_time": "string",
      "create_time_ms": 0,
      "update_time_ms": 0,
      "status": "open",
      "currency_pair": "string",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "amount": "string",
      "price": "string",
      "time_in_force": "gtc",
      "iceberg": "string",
      "auto_borrow": true,
      "auto_repay": true,
      "left": "string",
      "filled_amount": "string",
      "fill_price": "string",
      "filled_total": "string",
      "avg_deal_price": "string",
      "fee": "string",
      "fee_currency": "string",
      "point_fee": "string",
      "gt_fee": "string",
      "gt_maker_fee": "string",
      "gt_taker_fee": "string",
      "gt_discount": true,
      "rebated_fee": "string",
      "rebated_fee_currency": "string",
      "stp_id": 0,
      "stp_act": "cn",
      "finish_as": "open",
      "action_mode": "string"
    }
    
    

##  BatchAmendItem

需要修改的订单信息

类型 | 约束  
---|---  
object | required: ["order_id","currency_pair"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 成功创建订单时返回的订单 ID 或者用户创建时指定的自定义 ID（即 text 字段）。  
currency_pair | string | Required |  | 交易对  
account | string | Optional |  | 默认现货、统一账户和逐仓杠杆账户。  
amount | string | Optional |  | 交易数量，`amount`和`price`只能指定一个  
price | string | Optional |  | 交易价，`amount`和`price`只能指定一个  
amend_text | string | Optional | maxLength: 31 | 用户可以备注这次修改的信息。  
action_mode | string | Optional |  | 处理模式:  
下单时根据action_mode返回不同的字段, 该字段只在请求时有效，响应结果中不包含该字段  
`ACK`: 异步模式，只返回订单关键字段  
`RESULT`: 无清算信息  
`FULL`: 完整模式（默认）  
stop_profit | object|null | Optional | nullable: true | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object|null | Optional | nullable: true | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object|null | nullable: true  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
      
    
    {
      "order_id": "string",
      "currency_pair": "string",
      "account": "string",
      "amount": "string",
      "price": "string",
      "amend_text": "string",
      "action_mode": "string",
      "stop_profit": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "stop_loss": {
        "trigger_price": "string",
        "order_price": "string"
      }
    }
    
    

##  OrderBook

类型 | 约束  
---|---  
object | required: ["asks","bids"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | integer(int64) | Optional |  | 深度更新ID。深度每发生一次变化，ID 就会更新一次。仅在 `with_id` 设置为 `true` 该值有效  
current | integer(int64) | Optional |  | 接口数据返回 ms 时间戳  
update | integer(int64) | Optional |  | 深度变化 ms 时间戳  
asks | array | Required |  | 卖方深度列表  
bids | array | Required |  | 买方深度列表  
  
**asks**

卖方深度列表

类型 | 约束  
---|---  
array |   
  
**asks / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**asks / items / items**

类型 | 约束  
---|---  
string |   
  
**bids**

买方深度列表

类型 | 约束  
---|---  
array |   
  
**bids / items**

价格，数量的二元组

类型 | 约束  
---|---  
array | minItems: 2  
maxItems: 2  
  
**bids / items / items**

类型 | 约束  
---|---  
string |   
      
    
    {
      "id": 0,
      "current": 0,
      "update": 0,
      "asks": [
        [
          "string",
          "string"
        ]
      ],
      "bids": [
        [
          "string",
          "string"
        ]
      ]
    }
    
    

##  TriggerTime

triggerTime

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
triggerTime | integer(int64) | Optional |  | 倒计时结束时的时间戳，毫秒  
      
    
    {
      "triggerTime": "1660039145000"
    }
    
    

##  CreateSpotOrder

现货单笔下单请求体

类型 | 约束  
---|---  
object |   
  
**allOf[0]**

现货单详情

类型 | 约束  
---|---  
object | required: ["currency_pair","side","amount"]  
  
**allOf[1]**

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
rpi_taker_access | boolean | Optional | default: false  
writeOnly: true | 是否通过 Speed Bump 申请本笔订单的 RPI 吃单资格。  
仅支持生效的 `time_in_force` 为 `ioc` 或 `fok` 的订单。市价单省略时默认为 `ioc`；限价单省略时默认为 `gtc`，不能传 true。  
true：接受平台等待后获取本笔订单的 RPI 吃单资格；false 或省略：沿用原下单行为。  
等待时长由平台设置，初始为 20 ms，不代表请求总耗时，也不保证成交。  
仅用于单笔下单。详见 [RPI 流动性接入（Speed Bump）](/docs/developers/apiv4/zh_CN/#rpi-taker-access)。  
      
    
    {
      "id": "string",
      "text": "string",
      "amend_text": "string",
      "create_time": "string",
      "update_time": "string",
      "create_time_ms": 0,
      "update_time_ms": 0,
      "status": "open",
      "currency_pair": "string",
      "trade_base": "string",
      "trade_quote": "string",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "amount": "string",
      "price": "string",
      "time_in_force": "gtc",
      "iceberg": "string",
      "auto_borrow": true,
      "auto_repay": true,
      "left": "string",
      "filled_amount": "string",
      "fill_price": "string",
      "filled_total": "string",
      "avg_deal_price": "string",
      "fee": "string",
      "fee_currency": "string",
      "point_fee": "string",
      "gt_fee": "string",
      "gt_maker_fee": "string",
      "gt_taker_fee": "string",
      "gt_discount": true,
      "rebated_fee": "string",
      "rebated_fee_currency": "string",
      "stp_id": 0,
      "stp_act": "cn",
      "finish_as": "open",
      "action_mode": "string",
      "slippage": "string",
      "stop_profit": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "stop_loss": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "use_earn": true,
      "rpi_taker_access": false
    }
    
    

##  Trade

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Optional |  | 成交记录 ID  
create_time | string | Optional |  | 成交时间  
create_time_ms | string | Optional |  | 成交时间，毫秒精度  
currency_pair | string | Optional |  | 交易货币对  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
role | string | Optional | enum: ["taker","maker"] | 交易角色，公共接口无此字段返回  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 成交价格。  
order_id | string | Optional |  | 关联的订单 ID，公共接口无此字段返回  
fee | string | Optional |  | 成交扣除的手续费，公共接口无此字段返回  
fee_currency | string | Optional |  | 手续费计价单位，公共接口无此字段返回  
point_fee | string | Optional |  | 手续费抵扣使用的点卡数量，公共接口无此字段返回  
gt_fee | string | Optional |  | 手续费抵扣使用的 GT 数量，公共接口无此字段返回  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
sequence_id | string | Optional |  | 单市场连续成交ID  
text | string | Optional |  | 订单的自定义信息，公共接口无此字段返回  
pm_liquidate、comb_margin_liquidate、scm_liquidate 这三种场景代表全仓强平订单  
liquidate 代表逐仓强平订单  
deal | string | Optional |  | 本次成交总额  
trade_base | string | Optional |  | 本笔成交的实际交易基础币  
trade_quote | string | Optional |  | 交易的计价货币  
      
    
    {
      "id": "string",
      "create_time": "string",
      "create_time_ms": "string",
      "currency_pair": "string",
      "side": "buy",
      "role": "taker",
      "amount": "string",
      "price": "string",
      "order_id": "string",
      "fee": "string",
      "fee_currency": "string",
      "point_fee": "string",
      "gt_fee": "string",
      "amend_text": "string",
      "sequence_id": "string",
      "text": "string",
      "deal": "string",
      "trade_base": "string",
      "trade_quote": "string"
    }
    
    

##  SpotAccount

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种信息  
available | string | Optional |  | 可用金额  
locked | string | Optional |  | 冻结金额  
update_id | integer(int64) | Optional |  | 版本号  
      
    
    {
      "currency": "string",
      "available": "string",
      "locked": "string",
      "update_id": 0
    }
    
    

##  SpotInsuranceHistory

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
currency | string | Optional |  | 币种  
balance | string | Optional |  | 余额  
time | integer(int64) | Optional |  | 创建时间，时间戳，毫秒级  
      
    
    {
      "currency": "string",
      "balance": "string",
      "time": 0
    }
    
    

##  BatchOrder

批量订单信息

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Optional |  | 订单 ID  
amend_text | string | Optional |  | 用户修改订单时备注的信息  
text | string | Optional |  | 订单自定义信息，用户可以用该字段设置自定义 ID，用户自定义字段必须满足以下条件：  
  
1\. 必须以 `t-` 开头  
2\. 不计算 `t-` ，长度不能超过 28 字节  
3\. 输入内容只能包含数字、字母、下划线(_)、中划线(-) 或者点(.)  
succeeded | boolean | Optional |  | 请求执行结果  
label | string | Optional |  | 错误标识，当订单成功时该字段为空串  
message | string | Optional |  | 错误详情，当订单成功时改字段为空串  
id | string | Optional | readOnly: true | 订单 ID  
create_time | string | Optional | readOnly: true | 订单创建时间  
update_time | string | Optional | readOnly: true | 订单最新修改时间  
create_time_ms | integer(int64) | Optional | readOnly: true | 订单创建时间，毫秒精度  
update_time_ms | integer(int64) | Optional | readOnly: true | 订单最近修改时间，毫秒精度  
status | string | Optional | enum: ["open","closed","cancelled"]  
readOnly: true | 订单状态。  
  
\- `open`: 等待处理  
\- `closed`: 已结束的订单  
\- `cancelled`: 订单撤销  
currency_pair | string | Optional |  | 交易货币对  
type | string | Optional | enum: ["limit","market"]  
default: "limit" | 订单类型  
  
\- limit : 限价单  
\- market : 市价单  
account | string | Optional | enum: ["spot","margin","cross_margin","unified"]  
default: "spot" | 账户类型，spot - 现货账户，margin - 杠杆账户，unified - 统一账户  
side | string | Optional | enum: ["buy","sell"] | 买单或者卖单  
amount | string | Optional |  | 交易数量  
price | string | Optional |  | 交易价  
time_in_force | string | Optional | enum: ["gtc","ioc","poc","fok"]  
default: "gtc" | Time in force 策略。  
  
\- gtc: GoodTillCancelled  
\- ioc: ImmediateOrCancelled，立即成交或者取消，只吃单不挂单  
\- poc: PendingOrCancelled，被动委托，只挂单不吃单  
\- fok: FillOrKill，全部成交或者全部取消  
iceberg | string | Optional |  | 冰山下单显示的数量，不指定或传 0 都默认为普通下单。目前不支持全部冰山。  
auto_borrow | boolean | Optional | writeOnly: true | 杠杆(包括逐仓全仓)交易时，如果账户余额不足，是否由系统自动借入不足部分  
auto_repay | boolean | Optional |  | 全仓杠杆下单是否开启自动还款，默认关闭。需要注意的是:  
  
1\. 此字段仅针对全仓杠杆有效。逐仓杠杆不支持订单级别的自动还款设置，只能通过 `POST /margin/auto_repay` 修改用户级别的设置  
2\. `auto_borrow` 与 `auto_repay` 支持同时开启  
left | string | Optional | readOnly: true | 交易货币未成交数量  
filled_amount | string | Optional | readOnly: true | 交易货币已成交数量  
fill_price | string | Optional | readOnly: true | 已成交的计价币种总额，该字段废弃，建议使用相同意义的 `filled_total`  
filled_total | string | Optional | readOnly: true | 已成交总金额  
avg_deal_price | string | Optional | readOnly: true | 平均成交价  
fee | string | Optional | readOnly: true | 成交扣除的手续费  
fee_currency | string | Optional | readOnly: true | 手续费计价单位  
point_fee | string | Optional | readOnly: true | 手续费抵扣使用的点卡数量  
gt_fee | string | Optional | readOnly: true | 手续费抵扣使用的 GT 数量  
gt_discount | boolean | Optional | readOnly: true | 是否开启GT抵扣  
rebated_fee | string | Optional | readOnly: true | 返还的手续费  
rebated_fee_currency | string | Optional | readOnly: true | 返还手续费计价单位  
stp_id | integer | Optional | readOnly: true | 订单所属的`STP用户组`id，同一个`STP用户组`内用户之间的订单不允许发生自成交。  
  
1\. 如果撮合时两个订单的 `stp_id` 非 `0` 且相等，则不成交，而是根据 `taker` 的 `stp_act` 执行相应策略。  
2\. 没有设置`STP用户组`成交的订单，`stp_id` 默认返回 `0`。  
stp_act | string | Optional | enum: ["cn","co","cb","-"] | Self-Trading Prevention Action,用户可以用该字段设置自定义限制自成交策略。  
  
1\. 用户在设置加入`STP用户组`后，可以通过传递 `stp_act` 来限制用户发生自成交的策略，没有传递 `stp_act` 默认按照 `cn` 的策略。  
2\. 用户在没有设置加入`STP用户组`时，传递 `stp_act` 参数会报错。  
3\. 用户没有使用 `stp_act` 发生成交的订单，`stp_act` 返回`-`。  
  
\- cn: Cancel newest,取消新订单，保留老订单  
\- co: Cancel oldest,取消⽼订单，保留新订单  
\- cb: Cancel both,新旧订单都取消  
finish_as | string | Optional | enum: ["open","filled","cancelled","liquidate_cancelled","depth_not_enough","trader_not_enough","small","ioc","poc","fok","stp","price_protect_cancelled","unknown"]  
readOnly: true | 订单结束方式，包括：  
  
\- open: 等待处理  
\- filled: 完全成交  
\- cancelled: 用户撤销  
\- liquidate_cancelled: 爆仓撤销  
\- small: 订单数量太小  
\- depth_not_enough: 深度不足导致撤单  
\- trader_not_enough: 对手方不足导致撤单  
\- ioc: 未立即成交，因为 tif 设置为 ioc  
\- poc: 未满足挂单策略，因为 tif 设置为 poc 表示只想成为maker, 经检查会成为taker被拒绝  
\- fok: 未立即完全成交，因为 tif 设置为 fok  
\- stp: 订单发生自成交限制而被撤销  
\- price_protect_cancelled: 价格保护导致撤单  
\- unknown: 未知  
slippage | string | Optional | writeOnly: true | 现货市价下单支持的最大滑点比率，以下单时的市场最新价格为基准计算（示例：0.03即3%）  
stop_profit | object | Optional |  | 限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改  
stop_loss | object | Optional |  | 限价单止损，取消止损时传{}, 传null表示不进行止损修改  
  
**stop_profit**

PatchSpotOrderStopProfit

限价单止盈，取消止盈时传{}, 传null表示不进行止盈修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止盈触发价  
`side == "buy"` 时， `trigger_price` 需大于 `price`  
`side == "sell"` 时， `trigger_price` 需小于 `price`  
order_price | string | Optional |  | 止盈委托价  
  
**stop_loss**

PatchSpotOrderStopLoss

限价单止损，取消止损时传{}, 传null表示不进行止损修改

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
trigger_price | string | Optional |  | 止损触发价  
`side == "buy"` 时， `trigger_price` 需小于 `price`  
`side == "sell"` 时， `trigger_price` 需大于 `price`  
order_price | string | Optional |  | 止损委托价  
      
    
    {
      "order_id": "string",
      "amend_text": "string",
      "text": "string",
      "succeeded": true,
      "label": "string",
      "message": "string",
      "id": "string",
      "create_time": "string",
      "update_time": "string",
      "create_time_ms": 0,
      "update_time_ms": 0,
      "status": "open",
      "currency_pair": "string",
      "type": "limit",
      "account": "spot",
      "side": "buy",
      "amount": "string",
      "price": "string",
      "time_in_force": "gtc",
      "iceberg": "string",
      "auto_borrow": true,
      "auto_repay": true,
      "left": "string",
      "filled_amount": "string",
      "fill_price": "string",
      "filled_total": "string",
      "avg_deal_price": "string",
      "fee": "string",
      "fee_currency": "string",
      "point_fee": "string",
      "gt_fee": "string",
      "gt_discount": true,
      "rebated_fee": "string",
      "rebated_fee_currency": "string",
      "stp_id": 0,
      "stp_act": "cn",
      "finish_as": "open",
      "slippage": "string",
      "stop_profit": {
        "trigger_price": "string",
        "order_price": "string"
      },
      "stop_loss": {
        "trigger_price": "string",
        "order_price": "string"
      }
    }