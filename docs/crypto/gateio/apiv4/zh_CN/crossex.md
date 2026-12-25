---
exchange: gateio
source_url: https://www.gate.com/docs/developers/apiv4/zh_CN/crossex
api_type: Trading
updated_at: 2026-12-25 19:02:52.547101
---

# CrossEx

CrossEx是一个跨交易所交易平台,允许用户通过统一账户在多个交易所(Binance、OKX、Gate、Bybit、Kraken、Hyperliquid、Deribit、Lighter、Aster)进行交易，并接入美股、港股、韩股和日股。CrossEx API提供完整的账户管理、资产划转、下单和仓位管理功能,支持跨交易所操作。

  * 股票及ETF仅支持跨所账户模式；股票市场使用US、HK、KR、JP作为exchange_type，使用STOCK、ETF作为business_type
  * REST API BaseURL 实盘交易: `https://api.gateio.ws/api/v4`
  * [帮助中心 ](https://www.gate.com/help/crossex/functional)
  * [跨所交易 ](https://www.gate.com/crossex)

##  查询币对信息

GET`/crossex/rule/symbols`

GET `/crossex/rule/symbols`

_查询币对信息_

查询交易对信息。 股票及ETF的交易对格式为 `{市场}_{业务类型}_{证券代码}_USDT`，例如 `US_STOCK_AAPL_USDT`、`HK_STOCK_00700_USDT`、`US_ETF_SPY_USDT`。 Aster 合约的交易对格式为 `ASTER_FUTURE_{Base}_{Counter}`。 Hyperliquid HIP-3 合约的交易对可包含 DEX 前缀，例如 `HYPERLIQUID_FUTURE_xyz:XYZ100_USDC`。下单、查询和订阅时使用本接口返回的完整 `symbol`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 币对列表，多个以逗号分隔  
示例值:  
BINANCE_FUTURE_ADA_USDT,OKX_FUTURE_ADA_USDT,US_STOCK_AAPL_USDT  
  
  
####  详细描述

**symbols** : 币对列表，多个以逗号分隔  
示例值:  
BINANCE_FUTURE_ADA_USDT,OKX_FUTURE_ADA_USDT,US_STOCK_AAPL_USDT  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Symbol]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
Symbol | required: ["symbol","exchange_type","business_type","state","min_size","min_notional","lot_size","tick_size","max_num_orders","max_market_size","max_limit_size","contract_size","liquidation_fee","delist_time","tag"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对唯一标识，格式为 ExchangeType_BusinessType_Base_Counter。  
股票及ETF使用市场作为ExchangeType（US/HK/KR/JP），业务类型为STOCK或ETF，例如US_STOCK_AAPL_USDT、HK_STOCK_00700_USDT、US_ETF_SPY_USDT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / STOCK 股票 / ETF 交易所交易基金）  
state | string | Required |  | 状态（live 在线 / suspend 暂停 / rebase 合约 Rebase 任务已开始）  
min_size | string | Required |  | 最小下单数量  
min_notional | string | Required |  | 最小下单价值  
lot_size | string | Required |  | 数量步长  
tick_size | string | Required |  | 价格步长  
max_num_orders | string | Required |  | 最大挂单数量  
max_market_size | string | Required |  | 市价单最大下单数量  
max_limit_size | string | Required |  | 限价单最大下单数量  
contract_size | string | Required |  | 合约乘数（已废弃，统一是量）  
liquidation_fee | string | Required |  | 清算费率  
delist_time | string | Required |  | 毫秒时间戳，0 表示正常未下架  
support_rpi | string | Optional |  | 是否支持rpi下单(true支持,false不支持)  
support_cross | string | Optional |  | 是否支持全仓下单(true支持,false不支持)  
tag | string | Required |  | 标签信息。Hyperliquid返回DEX信息；股票及ETF返回证券描述；其他业务返回空字符串  
  
**items / symbol**

交易对

交易对唯一标识，格式为 ExchangeType_BusinessType_Base_Counter。 股票及ETF使用市场作为ExchangeType（US/HK/KR/JP），业务类型为STOCK或ETF，例如US_STOCK_AAPL_USDT、HK_STOCK_00700_USDT、US_ETF_SPY_USDT。

类型 | 约束  
---|---  
string |   
  
**items / exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**items / business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**items / state**

可用状态

状态（live 在线 / suspend 暂停 / rebase 合约 Rebase 任务已开始）

类型 | 约束  
---|---  
string |   
  
**items / min_size**

最小下单数量

最小下单数量

类型 | 约束  
---|---  
string |   
  
**items / min_notional**

最小下单价值

最小下单价值

类型 | 约束  
---|---  
string |   
  
**items / lot_size**

数量步长

数量步长

类型 | 约束  
---|---  
string |   
  
**items / tick_size**

价格步长

价格步长

类型 | 约束  
---|---  
string |   
  
**items / max_num_orders**

最大挂单数量

最大挂单数量

类型 | 约束  
---|---  
string |   
  
**items / max_market_size**

市价最大下单数量

市价单最大下单数量

类型 | 约束  
---|---  
string |   
  
**items / max_limit_size**

限价最大下单数量

限价单最大下单数量

类型 | 约束  
---|---  
string |   
  
**items / contract_size**

Contract Size

合约乘数（已废弃，统一是量）

类型 | 约束  
---|---  
string |   
  
**items / liquidation_fee**

清算费率

清算费率

类型 | 约束  
---|---  
string |   
  
**items / delist_time**

下架时间

毫秒时间戳，0 表示正常未下架

类型 | 约束  
---|---  
string |   
  
**items / support_rpi**

是否支持rpi下单

是否支持rpi下单(true支持,false不支持)

类型 | 约束  
---|---  
string |   
  
**items / support_cross**

是否支持全仓下单

是否支持全仓下单(true支持,false不支持)

类型 | 约束  
---|---  
string |   
  
**items / tag**

标签

标签信息。Hyperliquid返回DEX信息；股票及ETF返回证券描述；其他业务返回空字符串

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
    
    url = '/crossex/rule/symbols'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/crossex/rule/symbols \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "exchange_type": "BINANCE",
        "business_type": "FUTURE",
        "state": "live",
        "min_size": "1",
        "min_notional": "5",
        "lot_size": "1",
        "tick_size": "0.00010",
        "max_num_orders": "200",
        "max_market_size": "300000",
        "max_limit_size": "2000000",
        "contract_size": "1",
        "liquidation_fee": "0.012500",
        "support_rpi": "false",
        "support_cross": "true",
        "delist_time": "0",
        "tag": ""
      },
      {
        "symbol": "OKX_FUTURE_ADA_USDT",
        "exchange_type": "OKX",
        "business_type": "FUTURE",
        "state": "suspend",
        "min_size": "10",
        "min_notional": "0",
        "lot_size": "10",
        "tick_size": "0.0001",
        "max_num_orders": "10",
        "max_market_size": "1000000",
        "max_limit_size": "10000000000",
        "contract_size": "100",
        "liquidation_fee": "0",
        "delist_time": "1762163297615",
        "support_rpi": "false",
        "support_cross": "true",
        "tag": ""
      },
      {
        "symbol": "US_STOCK_AAPL_USDT",
        "exchange_type": "US",
        "business_type": "STOCK",
        "state": "live",
        "min_size": "0.01",
        "min_notional": "0",
        "lot_size": "0.01",
        "tick_size": "0.01",
        "max_num_orders": "0",
        "max_market_size": "0",
        "max_limit_size": "0",
        "contract_size": "0",
        "liquidation_fee": "0",
        "delist_time": "0",
        "support_rpi": "false",
        "support_cross": "true",
        "tag": "Apple Inc."
      }
    ]
    

##  查询平台剩余可开仓价值

GET`/crossex/rule/open_capacity`

GET `/crossex/rule/open_capacity`

_查询平台剩余可开仓价值_

查询各合约交易对在 LONG、SHORT 方向当前剩余的最大开仓名义价值。 结果仅包含剩余可开仓价值低于阈值的交易对和仓位方向；未出现在结果中表示其剩余可开仓价值不低于该阈值。 `available_to_open_notional` 为 `0` 时，表示该交易对在对应仓位方向当前不能开仓。平仓方向不受该规则影响

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 查询成功 | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexOpenCapacity

类型 | 约束  
---|---  
object | required: ["symbol","position_side","available_to_open_notional"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易对  
position_side | string | Required | enum: ["LONG","SHORT"] | 仓位方向（LONG 多仓 / SHORT 空仓）  
available_to_open_notional | number(decimal) | Required |  | 对应仓位方向当前剩余的最大开仓名义价值；0 表示当前不能开仓  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/rule/open_capacity'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/crossex/rule/open_capacity \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "symbol": "GATE_FUTURE_HIVE_USDT",
        "position_side": "LONG",
        "available_to_open_notional": 390.625
      },
      {
        "symbol": "GATE_FUTURE_HIVE_USDT",
        "position_side": "SHORT",
        "available_to_open_notional": 390.625
      }
    ]
    

##  查询风险限额信息

GET`/crossex/rule/risk_limits`

GET `/crossex/rule/risk_limits`

_查询风险限额信息_

查询合约/杠杆交易对风险限额信息

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 是 | 币对列表，多个以逗号分隔  
示例值:  
BINANCE_FUTURE_ADA_USDT,GATE_MARGIN_ADA_USDT  
  
  
####  详细描述

**symbols** : 币对列表，多个以逗号分隔  
示例值:  
BINANCE_FUTURE_ADA_USDT,GATE_MARGIN_ADA_USDT  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexRiskLimit

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Optional |  |   
tiers | array | Optional |  |   
  
**items / tiers**

类型 | 约束  
---|---  
array |   
  
**items / tiers / items**

CrossexRiskLimitTier

类型 | 约束  
---|---  
object | required: ["min_risk_limit_value","max_risk_limit_value","quick_cal_amount","leverage_max","maintenance_rate","tier"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
min_risk_limit_value | string | Required |  | 最小风险限额价值  
max_risk_limit_value | string | Required |  | 最大风险限额价值  
quick_cal_amount | string | Required |  | 速算额  
leverage_max | string | Required |  | 最大杠杆  
maintenance_rate | string | Required |  | 维持保证金率  
tier | string | Required |  | 档位  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/rule/risk_limits'
    query_param = 'symbols=BINANCE_FUTURE_AAVE_USDT'
    r = requests.request('GET', host + prefix + url + "?" + query_param, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/crossex/rule/risk_limits?symbols=BINANCE_FUTURE_AAVE_USDT \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "symbol": "BINANCE_FUTURE_BTC_USDT",
        "tiers": [
          {
            "min_risk_limit_value": "0",
            "max_risk_limit_value": "50000",
            "quick_cal_amount": "0",
            "leverage_max": "20",
            "maintenance_rate": "0.004",
            "tier": "1"
          },
          {
            "min_risk_limit_value": "50000",
            "max_risk_limit_value": "100000",
            "quick_cal_amount": "50",
            "leverage_max": "18",
            "maintenance_rate": "0.005",
            "tier": "2"
          }
        ]
      }
    ]
    

##  查询划转币种支持

GET`/crossex/transfers/coin`

GET `/crossex/transfers/coin`

_查询划转币种支持_

`est_fee`: 预估手续费, 当你的资金划转涉及链上提现时, 该手续费由交易所收取, 此值为参考值, 实际情况以交易所为准

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
coin | 请求参数 | string | 否 | 指定币种名称查询  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexTransferCoin

类型 | 约束  
---|---  
object | required: ["coin","is_disabled","precision","est_fee","min_trans_amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
coin | string | Required |  | 币种  
min_trans_amount | string | Required |  | 最小划转数量，已包含预估手续费，以十进制字符串表示  
est_fee | string | Required |  | 预估手续费，以十进制字符串表示  
precision | integer | Required |  | 精度  
is_disabled | integer | Required |  | 是否禁用，0 表示未禁用  
  
该请求不需要认证 

示例代码
    
    
    # coding: utf-8
    import requests
    
    host = "https://api.gateio.ws"
    prefix = "/api/v4"
    headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}
    
    url = '/crossex/transfers/coin'
    query_param = ''
    r = requests.request('GET', host + prefix + url, headers=headers)
    print(r.json())
    
    
    
    
    curl -X GET https://api.gateio.ws/api/v4/crossex/transfers/coin \
      -H 'Accept: application/json'
    
    

> 返回示例

> 200 返回
    
    
    [
      {
        "coin": "USDT",
        "min_trans_amount": "10.1",
        "est_fee": "0.1",
        "precision": 6,
        "is_disabled": 0
      }
    ]
    

##  查询资金划转历史🔒 需要认证

GET`/crossex/transfers`

GET `/crossex/transfers`

_查询资金划转历史_

限频：每60秒1200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
coin | 请求参数 | string | 否 | 指定币种名称查询  
status | 请求参数 | string | 否 | 按划转状态筛选  
order_id | 请求参数 | string | 否 | 支持查询创建订单时返回的订单ID即tx_id字段，支持用户创建时指定的自定义ID即text字段  
  
from | 请求参数 | integer | 否 | 查询记录的起始时间  
to | 请求参数 | integer | 否 | 查询记录的结束时间，不指定则默认为当前时间  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
  
####  详细描述

**order_id** : 支持查询创建订单时返回的订单ID即tx_id字段，支持用户创建时指定的自定义ID即text字段  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
status | PENDING  
status | SUCCESS  
status | FAIL  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexTransferRecord

类型 | 约束  
---|---  
object | required: ["id","text","create_time","update_time","status","from_account_type","to_account_type","amount","coin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required |  | 订单 ID  
text | string | Required |  | 客户自定义Id  
from_account_type | string | Required |  | 转出账户（CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT）  
to_account_type | string | Required |  | 转入账户（CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT）  
coin | string | Required |  | 币种  
amount | string | Required |  | 转账数量，发起请求转账的数量  
actual_receive | string | Optional |  | 真实到帐金额（当 status = SUCCESS 时有值，其余状态时为空）  
status | string | Required |  | 划转状态  
\- `FAIL` : 失败  
\- `SUCCESS` : 成功  
\- `PENDING` : 划转执行中  
fail_reason | string | Optional |  | 失败原因（当 status = FAIL时有值，其余状态时为空）  
create_time | integer | Required |  | 订单创建时间  
update_time | integer | Required |  | 订单更新时间  
  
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
    
    url = '/crossex/transfers'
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
    url="/crossex/transfers"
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
        "id": "33829017692939266",
        "text": "33829017692939266",
        "from_account_type": "CROSSEX_BINANCE",
        "to_account_type": "CROSSEX_OKX",
        "coin": "BTC",
        "amount": "1.1234567",
        "actual_receive": "1.123",
        "status": "SUCCESS",
        "fail_reason": null,
        "create_time": 1750681141933,
        "update_time": 1750681141933
      },
      {
        "id": "38083797492939266",
        "text": "38083797492939266",
        "from_account_type": "CROSSEX",
        "to_account_type": "SPOT",
        "coin": "USDT",
        "amount": "100",
        "actual_receive": null,
        "status": "FAIL",
        "fail_reason": "Insufficient transferAvailable",
        "create_time": 1750681141933,
        "update_time": 1750681141933
      }
    ]
    

##  资金划转🔒 需要认证

POST`/crossex/transfers`

POST `/crossex/transfers`

_资金划转_

限频：每10秒10次请求

  * 在跨所模式下，划转USDT，`from` & `to`任意一侧必须为`SPOT`， 相应地另一侧应该是`CROSSEX` 如果填写的是`CROSSEX_${exchange_type}`(如`CROSSEX_GATE`)，会默认为你设置为`CROSSEX`
  * 在分所模式下，划转USDT，`from` & `to`任意一侧必须为`CROSSEX_${exchange_type}`，相应地另一侧应该是`SPOT`或者`CROSSEX_${exchange_type}` 如果填写的是`CROSSEX`，会默认为你设置为`CROSSEX_GATE`
  * 划转非USDT币种时，从CrossEx 进行转入或者转出，`from` & `to` 任意一侧都不可以是`CROSSEX`，必须指定为`CROSSEX_${exchange_type}`
  * 划转非USDT币种时，可以进行`CROSSEX_{exchange_type}` 之间的划转，如from = `CROSSEX_BINANCE` , to = `CROSSEX_GATE`
  * 划转任意一侧为 `CROSSEX_KRAKEN`时, 暂时只支持USDT
  * 划转任意一侧为 `CROSSEX_DERIBIT`时, 暂时只支持USDC
  * 划转任意一侧为 `CROSSEX_HYPERLIQUID`时, 另一侧只能为`SPOT`, coin只支持USDC
  * 划转任意一侧为 `CROSSEX_LIGHTER`时, 另一侧只能为`SPOT`, coin只支持USDC
  * 划转任意一侧为 `CROSSEX_ASTER` 时，另一侧必须为 `SPOT`，币种只支持 USDT
  * 预测市场账户（`CROSSEX_FUND`）仅支持与现货账户（`SPOT`）双向划转 USDC。转入预测市场账户时，`from` 填 `SPOT`，`to` 填 `CROSSEX_FUND`。转出时对调两者。

**从现货账户转入预测市场账户**
    
    
    {
      "coin": "USDC",
      "amount": "20",
      "from": "SPOT",
      "to": "CROSSEX_FUND"
    }
    

**从预测市场账户转回现货账户**
    
    
    {
      "coin": "USDC",
      "amount": "20",
      "from": "CROSSEX_FUND",
      "to": "SPOT"
    }
    

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexTransferRequest | 否 |   
coin | body | string | 是 | 币种  
amount | body | string | 是 | 转账数量  
from | body | string | 是 | 转出账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
to | body | string | 是 | 转入账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
text | body | string | 否 | 用户自定义id  
  
####  请求体结构

资金划转请求体

请求体结构类型 | 约束  
---|---  
CrossexTransferRequest | required: ["amount","from","coin","to"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
coin | string | Required |  | 币种  
amount | string | Required |  | 转账数量  
from | string | Required |  | 转出账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
to | string | Required |  | 转入账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
text | string | Optional |  | 用户自定义id  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexTransferResponse  
  
### 返回格式

状态码 **200**

CrossexTransferResponse

类型 | 约束  
---|---  
CrossexTransferResponse | required: ["tx_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
tx_id | string | Required |  | 操作单号  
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
    
    url = '/crossex/transfers'
    query_param = ''
    body='{"coin":"USDT","amount":"242.45","from":"SPOT","to":"CROSSEX"}'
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
    url="/crossex/transfers"
    query_param=""
    body_param='{"coin":"USDT","amount":"242.45","from":"SPOT","to":"CROSSEX"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "coin": "USDT",
      "amount": "242.45",
      "from": "SPOT",
      "to": "CROSSEX"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "tx_id": "23453",
      "text": "23453"
    }
    

##  下单🔒 需要认证

POST`/crossex/orders`

POST `/crossex/orders`

_下单_

限频：每10秒100次请求，单个用户的最大挂单数为1,000个。 股票及ETF额外单用户1次/1s，仅支持跨所账户模式和GTC；股票及ETF必须使用qty下单，不支持quote_qty下单。 股票及ETF的委托价格使用上市市场原生计价币种：美股为USD、港股为HKD、韩股为KRW、日股为JPY。 股票及 ETF 买单按委托价格和当时的行情汇率计算 USDT 冻结本金。缺少行情汇率或市价单所需的最新价时，返回 `COMMON_FAIL_ORDER_ERROR`。 股票及 ETF 不支持分所账户模式或非 GTC 委托，分别返回 `SECURITY_ORDER_NOT_SUPPORT` 和 `SECURITY_ORDER_ONLY_SUPPORT_GTC`。 Hyperliquid、Lighter 和 Aster 合约不支持 `FOK`。 合约币对进入 Rebase 后，下单返回 HTTP `422`，`label` 为 `TRADE_REBASE_TASK_STARTED`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexOrderRequest | 否 |   
text | body | string | 否 | 客户定义的订单ID，仅支持字母（a-z）、数字（0-9）、符号（-，_）  
symbol | body | string | 是 | 唯一标识 Exchange_Business_Base_Counter  
示例：  
如果您想在BINANCE交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BINANCE_SPOT_ADA_USDT`;  
如果您想在OKX交易所上为ADA/USDT交易对下U本位永续合约订单，您可以使用这样的唯一标识符：`OKX_FUTURE_ADA_USDT`;  
如果您想在GATE交易所上为ADA/USDT交易对下现货杠杆订单，您可以使用这样的唯一标识符：`GATE_MARGIN_ADA_USDT`;  
如果您想在BYBIT交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BYBIT_SPOT_ADA_USDT`;  
如果您想在KRAKEN交易所上为ADA/USD交易对下合约订单，您可以使用这样的唯一标识符：`KRAKEN_FUTURE_ADA_USD`;  
如果您想在HYPERLIQUID交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`HYPERLIQUID_FUTURE_ADA_USDC`;  
如果您想在DERIBIT交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`DERIBIT_FUTURE_ADA_USDC`;  
如果您想在LIGHTER交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`LIGHTER_FUTURE_ADA_USDC`;  
如果您想交易美股AAPL，可以使用这样的唯一标识符：`US_STOCK_AAPL_USDT`;  
如果您想交易港股00700，可以使用这样的唯一标识符：`HK_STOCK_00700_USDT`;  
如果您想交易美股ETF SPY，可以使用这样的唯一标识符：`US_ETF_SPY_USDT`;  
目前支持现货订单、U本位永续合约订单、现货杠杆订单、股票订单和ETF订单。BYBIT/DERIBIT暂不支持现货杠杆订单，KRAKEN、HYPERLIQUID、LIGHTER、ASTER暂不支持现货与杠杆订单；股票及ETF仅支持跨所账户模式  
  
side | body | string | 是 | BUY, SELL  
type | body | string | 否 | 订单类型（默认`LIMIT`，支持类型列举：`LIMIT`、`MARKET`）  
time_in_force | body | string | 否 | 默认GTC，支持类型枚举，`GTC`，`IOC`，`FOK`，`POC`, `RPI`  
`GTC`: GoodTillCancelled  
`IOC`: ImmediateOrCancelled  
`FOK`: FillOrKill  
`POC`: PendingOrCancelled or PostOnly  
`RPI`: RPI  
股票及ETF仅支持`GTC`  
Hyperliquid、Lighter 和 Aster 合约不支持 `FOK`  
  
qty | body | string | 否 | 订单数量（强制性，除非现货和杠杆市价买入；股票及ETF必须传qty）  
price | body | string | 否 | 限价订单价格（限价订单必须）。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
quote_qty | body | string | 否 | 订单报价数量，现货和杠杆市价买单必传；股票及ETF不支持quote_qty下单  
reduce_only | body | string | 否 | 只减仓：`true`或者`false`  
position_side | body | string | 否 | 仓位方向：`NONE`, `LONG`, `SHORT`  
不传默认单向持仓`NONE`  
  
  
####  详细描述

** symbol**: 唯一标识 Exchange_Business_Base_Counter  
示例：  
如果您想在BINANCE交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BINANCE_SPOT_ADA_USDT`;  
如果您想在OKX交易所上为ADA/USDT交易对下U本位永续合约订单，您可以使用这样的唯一标识符：`OKX_FUTURE_ADA_USDT`;  
如果您想在GATE交易所上为ADA/USDT交易对下现货杠杆订单，您可以使用这样的唯一标识符：`GATE_MARGIN_ADA_USDT`;  
如果您想在BYBIT交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BYBIT_SPOT_ADA_USDT`;  
如果您想在KRAKEN交易所上为ADA/USD交易对下合约订单，您可以使用这样的唯一标识符：`KRAKEN_FUTURE_ADA_USD`;  
如果您想在HYPERLIQUID交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`HYPERLIQUID_FUTURE_ADA_USDC`;  
如果您想在DERIBIT交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`DERIBIT_FUTURE_ADA_USDC`;  
如果您想在LIGHTER交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`LIGHTER_FUTURE_ADA_USDC`;  
如果您想交易美股AAPL，可以使用这样的唯一标识符：`US_STOCK_AAPL_USDT`;  
如果您想交易港股00700，可以使用这样的唯一标识符：`HK_STOCK_00700_USDT`;  
如果您想交易美股ETF SPY，可以使用这样的唯一标识符：`US_ETF_SPY_USDT`;  
目前支持现货订单、U本位永续合约订单、现货杠杆订单、股票订单和ETF订单。BYBIT/DERIBIT暂不支持现货杠杆订单，KRAKEN、HYPERLIQUID、LIGHTER、ASTER暂不支持现货与杠杆订单；股票及ETF仅支持跨所账户模式  

** time_in_force**: 默认GTC，支持类型枚举，`GTC`，`IOC`，`FOK`，`POC`, `RPI`  
`GTC`: GoodTillCancelled  
`IOC`: ImmediateOrCancelled  
`FOK`: FillOrKill  
`POC`: PendingOrCancelled or PostOnly  
`RPI`: RPI  
股票及ETF仅支持`GTC`  
Hyperliquid、Lighter 和 Aster 合约不支持 `FOK`  

** position_side**: 仓位方向：`NONE`, `LONG`, `SHORT`  
不传默认单向持仓`NONE`  

####  枚举值列表

枚举值列表参数 | 值  
---|---  
side | BUY  
side | SELL  
type | LIMIT  
type | MARKET  
time_in_force | GTC  
time_in_force | IOC  
time_in_force | FOK  
time_in_force | POC  
time_in_force | RPI  
reduce_only | true  
reduce_only | false  
position_side | LONG  
position_side | SHORT  
position_side | NONE  
  
####  请求体结构

下单请求体

请求体结构类型 | 约束  
---|---  
CrossexOrderRequest | required: ["symbol","side"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
text | string | Optional |  | 客户定义的订单ID，仅支持字母（a-z）、数字（0-9）、符号（-，_）  
symbol | string | Required |  | 唯一标识 Exchange_Business_Base_Counter  
示例：  
如果您想在BINANCE交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BINANCE_SPOT_ADA_USDT`;  
如果您想在OKX交易所上为ADA/USDT交易对下U本位永续合约订单，您可以使用这样的唯一标识符：`OKX_FUTURE_ADA_USDT`;  
如果您想在GATE交易所上为ADA/USDT交易对下现货杠杆订单，您可以使用这样的唯一标识符：`GATE_MARGIN_ADA_USDT`;  
如果您想在BYBIT交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BYBIT_SPOT_ADA_USDT`;  
如果您想在KRAKEN交易所上为ADA/USD交易对下合约订单，您可以使用这样的唯一标识符：`KRAKEN_FUTURE_ADA_USD`;  
如果您想在HYPERLIQUID交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`HYPERLIQUID_FUTURE_ADA_USDC`;  
如果您想在DERIBIT交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`DERIBIT_FUTURE_ADA_USDC`;  
如果您想在LIGHTER交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`LIGHTER_FUTURE_ADA_USDC`;  
如果您想交易美股AAPL，可以使用这样的唯一标识符：`US_STOCK_AAPL_USDT`;  
如果您想交易港股00700，可以使用这样的唯一标识符：`HK_STOCK_00700_USDT`;  
如果您想交易美股ETF SPY，可以使用这样的唯一标识符：`US_ETF_SPY_USDT`;  
目前支持现货订单、U本位永续合约订单、现货杠杆订单、股票订单和ETF订单。BYBIT/DERIBIT暂不支持现货杠杆订单，KRAKEN、HYPERLIQUID、LIGHTER、ASTER暂不支持现货与杠杆订单；股票及ETF仅支持跨所账户模式  
side | string | Required | enum: ["BUY","SELL"] | BUY, SELL  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | 订单类型（默认`LIMIT`，支持类型列举：`LIMIT`、`MARKET`）  
time_in_force | string | Optional | enum: ["GTC","IOC","FOK","POC","RPI"]  
default: "GTC" | 默认GTC，支持类型枚举，`GTC`，`IOC`，`FOK`，`POC`, `RPI`  
`GTC`: GoodTillCancelled  
`IOC`: ImmediateOrCancelled  
`FOK`: FillOrKill  
`POC`: PendingOrCancelled or PostOnly  
`RPI`: RPI  
股票及ETF仅支持`GTC`  
Hyperliquid、Lighter 和 Aster 合约不支持 `FOK`  
qty | string | Optional |  | 订单数量（强制性，除非现货和杠杆市价买入；股票及ETF必须传qty）  
price | string | Optional |  | 限价订单价格（限价订单必须）。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
quote_qty | string | Optional |  | 订单报价数量，现货和杠杆市价买单必传；股票及ETF不支持quote_qty下单  
reduce_only | string | Optional | enum: ["true","false"] | 只减仓：`true`或者`false`  
position_side | string | Optional | enum: ["LONG","SHORT","NONE"] | 仓位方向：`NONE`, `LONG`, `SHORT`  
不传默认单向持仓`NONE`  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexOrderActionResponse  
  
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
    
    url = '/crossex/orders'
    query_param = ''
    body='{"symbol":"BINANCE_SPOT_ADA_USDT","side":"BUY","type":"MARKET","quote_qty":"10"}'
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
    url="/crossex/orders"
    query_param=""
    body_param='{"symbol":"BINANCE_SPOT_ADA_USDT","side":"BUY","type":"MARKET","quote_qty":"10"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "BINANCE_SPOT_ADA_USDT",
      "side": "BUY",
      "type": "MARKET",
      "quote_qty": "10"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "order_id": "123456",
      "text": "cross-test-1"
    }
    

##  批量撤单🔒 需要认证

POST`/crossex/batch_cancel_orders`

POST `/crossex/batch_cancel_orders`

_批量撤单_

批量撤销指定订单，order_id 或 text 必传其一；同时传入时优先使用 order_id。限频：每10秒100次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | array[CrossexBatchCancelOrderRequest] | 是 |   
  
####  请求体结构

请求体结构类型 | 约束  
---|---  
array |   
  
**items**

CrossexBatchCancelOrderRequest

批量撤单

请求体结构类型 | 约束  
---|---  
CrossexBatchCancelOrderRequest |   
  
**属性**

请求体结构名称 | 类型 | 当前对象内必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | 否 |  | 订单 ID，与 text 必传其一  
text | string | 否 |  | 用户创建订单时指定的自定义 ID，与 order_id 必传其一  
  
**items / anyOf[0]**

请求体结构类型 | 约束  
---|---  
any | required: ["order_id"]  
  
**items / anyOf[1]**

请求体结构类型 | 约束  
---|---  
any | required: ["text"]  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 批量撤单请求处理结果 | [CrossexBatchCancelOrderResponse]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexBatchCancelOrderResponse

批量撤单请求处理结果

类型 | 约束  
---|---  
CrossexBatchCancelOrderResponse | required: ["order_id","text","accepted","label","message"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 用户创建订单时指定的自定义 ID  
accepted | string | Required |  | 是否受理成功，字符串 true 或 false  
label | string | Required |  | 受理失败时的错误标识，成功时为空  
message | string | Required |  | 受理失败时的错误信息，成功时为空  
  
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
    
    url = '/crossex/batch_cancel_orders'
    query_param = ''
    body='[{"order_id":"123456"},{"text":"crossex-test-1"}]'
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
    url="/crossex/batch_cancel_orders"
    query_param=""
    body_param='[{"order_id":"123456"},{"text":"crossex-test-1"}]'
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
        "order_id": "123456"
      },
      {
        "text": "crossex-test-1"
      }
    ]
    

> 返回示例

> 200 返回
    
    
    [
      {
        "order_id": "123456",
        "text": "",
        "accepted": "true",
        "label": "",
        "message": ""
      },
      {
        "order_id": "",
        "text": "crossex-test-1",
        "accepted": "false",
        "label": "TRADE_ORDER_NOT_FOUND_ERROR",
        "message": "The order was not found"
      }
    ]
    

##  查询订单详情🔒 需要认证

GET`/crossex/orders/{order_id}`

GET `/crossex/orders/{order_id}`

_查询订单详情_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 1\. 支持查询创建订单时返回的订单 ID  
2\. 支持用户创建时指定的自定义 ID（即 text 字段）  
  
  
####  详细描述

**order_id** : 1. 支持查询创建订单时返回的订单 ID  
2\. 支持用户创建时指定的自定义 ID（即 text 字段）  

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexOrder  
  
### 返回格式

状态码 **200**

CrossexOrder

类型 | 约束  
---|---  
CrossexOrder | required: ["user_id","order_id","text","state","symbol","side","type","exchange_type","attribute","executed_avg_price","executed_amount","executed_qty","time_in_force","price","quote_qty","qty","business_type","fee","fee_coin","reduce_only","leverage","last_executed_price","last_executed_qty","reason","position_side","last_executed_amount","update_time","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户 ID  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 客户自定义订单 ID  
state | string | Required |  | 订单状态：  
NEW：订单已通过校验，等待发送到交易所  
OPEN：订单已挂在交易所订单簿上  
PARTIALLY_FILLED：订单已部分成交  
FILLED：订单已完全成交  
FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因  
REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因  
CANCELLED: 订单被取消  
symbol | string | Required |  | 交易对唯一标识，示例：  
BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT  
side | string | Required |  | 方向（BUY 买入 / SELL 卖出）  
type | string | Required |  | 订单类型（LIMIT 限价 / MARKET 市价）  
attribute | string | Required |  | 订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。  
合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。  
如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）  
qty | string | Required |  | 基础货币下单数量  
quote_qty | string | Required |  | 报价币种下单数量  
price | string | Required |  | 订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
time_in_force | string | Required |  | 时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）  
executed_qty | string | Required |  | 已成交基础货币数量  
executed_amount | string | Required |  | 已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
executed_avg_price | string | Required |  | 已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
fee_coin | string | Required |  | 手续费币种  
fee | string | Required |  | 手续费金额  
reduce_only | string | Required |  | 是否仅减仓订单（"true" 或 "false"）  
leverage | string | Required |  | 订单杠杆倍数  
reason | string | Required |  | 订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`  
last_executed_qty | string | Required |  | 最新一次成交数量  
last_executed_price | string | Required |  | 最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
last_executed_amount | string | Required |  | 最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
position_side | string | Required |  | 仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
  
**user_id**

用户id

用户 ID

类型 | 约束  
---|---  
string |   
  
**order_id**

订单号

订单 ID

类型 | 约束  
---|---  
string |   
  
**text**

客户订单号

客户自定义订单 ID

类型 | 约束  
---|---  
string |   
  
**state**

订单状态

订单状态： NEW：订单已通过校验，等待发送到交易所 OPEN：订单已挂在交易所订单簿上 PARTIALLY_FILLED：订单已部分成交 FILLED：订单已完全成交 FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因 REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因 CANCELLED: 订单被取消

类型 | 约束  
---|---  
string |   
  
**symbol**

交易对

交易对唯一标识，示例： BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT

类型 | 约束  
---|---  
string |   
  
**side**

方向

方向（BUY 买入 / SELL 卖出）

类型 | 约束  
---|---  
string |   
  
**type**

类型

订单类型（LIMIT 限价 / MARKET 市价）

类型 | 约束  
---|---  
string |   
  
**attribute**

订单属性

订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。 合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。 如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。

类型 | 约束  
---|---  
string |   
  
**exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**qty**

基础货币数量

基础货币下单数量

类型 | 约束  
---|---  
string |   
  
**quote_qty**

报价币种数量

报价币种下单数量

类型 | 约束  
---|---  
string |   
  
**price**

价格

订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**time_in_force**

Time in force 策略

时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）

类型 | 约束  
---|---  
string |   
  
**executed_qty**

已成交数量

已成交基础货币数量

类型 | 约束  
---|---  
string |   
  
**executed_amount**

已成交金额

已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**executed_avg_price**

已成交均价

已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**fee_coin**

手续费币种

手续费币种

类型 | 约束  
---|---  
string |   
  
**fee**

手续费

手续费金额

类型 | 约束  
---|---  
string |   
  
**reduce_only**

只减仓

是否仅减仓订单（"true" 或 "false"）

类型 | 约束  
---|---  
string |   
  
**leverage**

杠杆

订单杠杆倍数

类型 | 约束  
---|---  
string |   
  
**reason**

原因

订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`

类型 | 约束  
---|---  
string |   
  
**last_executed_qty**

最新已成交量

最新一次成交数量

类型 | 约束  
---|---  
string |   
  
**last_executed_price**

最新已成交价

最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**last_executed_amount**

最新已成交金额

最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**position_side**

仓位方向

仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）

类型 | 约束  
---|---  
string |   
  
**create_time**

创建时间

创建时间

类型 | 约束  
---|---  
string |   
  
**update_time**

更新时间

更新时间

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
    
    url = '/crossex/orders/2048522992198912'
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
    url="/crossex/orders/2048522992198912"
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
      "user_id": "10001004",
      "order_id": "2048522992198912",
      "text": "2048522992198912",
      "state": "FILLED",
      "symbol": "BINANCE_SPOT_ADA_USDT",
      "side": "BUY",
      "type": "MARKET",
      "attribute": "COMMON",
      "exchange_type": "BINANCE",
      "business_type": "SPOT",
      "qty": "0",
      "quote_qty": "7",
      "price": "0",
      "time_in_force": "GTC",
      "executed_qty": "12.9",
      "executed_amount": "6.96471",
      "executed_avg_price": "0.5399",
      "fee_coin": "ADA",
      "fee": "0.0129",
      "reduce_only": "false",
      "leverage": "1",
      "reason": "",
      "last_executed_qty": "12.9",
      "last_executed_price": "0.5399",
      "last_executed_amount": "6.96471",
      "position_side": "NONE",
      "create_time": "1750681141933",
      "update_time": "1750681142379"
    }
    

##  改单🔒 需要认证

PUT`/crossex/orders/{order_id}`

PUT `/crossex/orders/{order_id}`

_改单_

限频：每10秒100次请求。 可只改数量或只改价格。省略某项或传入 `"0"` 时沿用原值。至少提供一个新的正数值。 币对进入 Rebase 后，改单返回 HTTP `422`，`label` 为 `TRADE_REBASE_TASK_STARTED`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 支持订单id或text改单  
body | body | CrossexOrderUpdateRequest | 否 |   
qty | body | string | 否 | 修改后的数量。省略或传入 `"0"` 时沿用原数量  
price | body | string | 否 | 修改后的价格。省略或传入 `"0"` 时沿用原价格  
  
####  请求体结构

改单请求体

请求体结构类型 | 约束  
---|---  
CrossexOrderUpdateRequest |   
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
qty | string | Optional |  | 修改后的数量。省略或传入 `"0"` 时沿用原数量  
price | string | Optional |  | 修改后的价格。省略或传入 `"0"` 时沿用原价格  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexOrderActionResponse  
  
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
    
    url = '/crossex/orders/string'
    query_param = ''
    body='{"qty":"20","price":"0.65"}'
    # `gen_sign` 的实现参考认证一章
    sign_headers = gen_sign('PUT', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('PUT', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="PUT"
    url="/crossex/orders/string"
    query_param=""
    body_param='{"qty":"20","price":"0.65"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "qty": "20",
      "price": "0.65"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "order_id": "123",
      "text": "crossex-test-1"
    }
    

##  撤单🔒 需要认证

DELETE`/crossex/orders/{order_id}`

DELETE `/crossex/orders/{order_id}`

_撤单_

限频：每10秒100次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
order_id | URL | string | 是 | 支持订单id或text撤单  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexOrderActionResponse  
  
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
    
    url = '/crossex/orders/string'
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
    url="/crossex/orders/string"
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
      "order_id": "123456",
      "text": "crossex-test-1"
    }
    

##  闪兑询价🔒 需要认证

POST`/crossex/convert/quote`

POST `/crossex/convert/quote`

_闪兑询价_

限频：每天100次请求 针对HYPERLIQUID, 支持`HYPERLIQUID_USDC` & `CROSSEX_USDT` 互兑, 暂不支持分所模式的HYPERLIQUID闪兑 针对LIGHTER, 支持`LIGHTER_USDC` & `CROSSEX_USDT` 互兑, 暂不支持分所模式的LIGHTER闪兑 针对KRAKEN, 仅支持`KRAKEN_USD`兑换为`CROSSEX_USDT`, 暂不支持分所模式的KRAKEN闪兑

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexConvertQuoteRequest | 否 |   
exchange_type | body | string | 是 | 交易所类型  
目前仅支持 BINANCE, OKX, GATE, BYBIT, HYPERLIQUID, KRAKEN, LIGHTER  
  
from_coin | body | string | 是 | 卖出的资产  
to_coin | body | string | 是 | 买入的资产名称  
OKX, GATE 只允许兑换成BTC, ETH, USDT  
BYBIT, BINANCE 只允许兑换成USDT  
HYPERLIQUID 只允许兑换成USDT, USDC  
KRAKEN 只允许兑换成USDT  
LIGHTER 只允许USDT与USDC互兑  
  
from_amount | body | string | 是 | 卖出的资产数量  
  
####  详细描述

** exchange_type**: 交易所类型  
目前仅支持 BINANCE, OKX, GATE, BYBIT, HYPERLIQUID, KRAKEN, LIGHTER  

** to_coin**: 买入的资产名称  
OKX, GATE 只允许兑换成BTC, ETH, USDT  
BYBIT, BINANCE 只允许兑换成USDT  
HYPERLIQUID 只允许兑换成USDT, USDC  
KRAKEN 只允许兑换成USDT  
LIGHTER 只允许USDT与USDC互兑  

####  请求体结构

闪兑询价请求体

请求体结构类型 | 约束  
---|---  
CrossexConvertQuoteRequest | required: ["exchange_type","from_coin","to_coin","from_amount"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
exchange_type | string | Required |  | 交易所类型  
目前仅支持 BINANCE, OKX, GATE, BYBIT, HYPERLIQUID, KRAKEN, LIGHTER  
from_coin | string | Required |  | 卖出的资产  
to_coin | string | Required |  | 买入的资产名称  
OKX, GATE 只允许兑换成BTC, ETH, USDT  
BYBIT, BINANCE 只允许兑换成USDT  
HYPERLIQUID 只允许兑换成USDT, USDC  
KRAKEN 只允许兑换成USDT  
LIGHTER 只允许USDT与USDC互兑  
from_amount | string | Required |  | 卖出的资产数量  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexConvertQuoteResponse  
  
### 返回格式

状态码 **200**

CrossexConvertQuoteResponse

类型 | 约束  
---|---  
CrossexConvertQuoteResponse | required: ["quote_id","valid_ms","from_coin","to_coin","from_amount","to_amount","price"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
quote_id | string | Required |  | 报价id  
valid_ms | string | Required |  | 有效时间（毫秒时间戳）  
from_coin | string | Required |  | 卖出的资产  
to_coin | string | Required |  | 买入的资产  
from_amount | string | Required |  | 卖出的资产数量  
to_amount | string | Required |  | 买入的资产数量  
price | string | Required |  | 报价价格  
  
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
    
    url = '/crossex/convert/quote'
    query_param = ''
    body='{"exchange_type":"GATE","from_coin":"BTC","to_coin":"USDT","from_amount":"0.00008"}'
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
    url="/crossex/convert/quote"
    query_param=""
    body_param='{"exchange_type":"GATE","from_coin":"BTC","to_coin":"USDT","from_amount":"0.00008"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "exchange_type": "GATE",
      "from_coin": "BTC",
      "to_coin": "USDT",
      "from_amount": "0.00008"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "quote_id": "2074460878500352",
      "valid_ms": "5000",
      "from_coin": "USDT",
      "to_coin": "BTC",
      "from_amount": "3",
      "to_amount": "0.000027",
      "price": "0.000009"
    }
    

##  闪兑交易🔒 需要认证

POST`/crossex/convert/orders`

POST `/crossex/convert/orders`

_闪兑交易_

限频：每10秒10次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexConvertOrderRequest | 否 |   
quote_id | body | string | 是 | 询价ID  
  
####  请求体结构

闪兑交易请求体

请求体结构类型 | 约束  
---|---  
CrossexConvertOrderRequest | required: ["quote_id"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
quote_id | string | Required |  | 询价ID  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexConvertOrderResponse  
  
### 返回格式

状态码 **200**

CrossexConvertOrderResponse

类型 | 约束  
---|---  
CrossexConvertOrderResponse | required: ["order_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单号  
text | string | Required |  | 订单号(无法自定义)  
  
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
    
    url = '/crossex/convert/orders'
    query_param = ''
    body='{"quote_id":"232321331"}'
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
    url="/crossex/convert/orders"
    query_param=""
    body_param='{"quote_id":"232321331"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "quote_id": "232321331"
    }
    

> 返回示例

> 200 返回
    
    
    {
      "order_id": "123456",
      "text": "123456"
    }
    

##  查询账户资产🔒 需要认证

GET`/crossex/accounts`

GET `/crossex/accounts`

_查询账户资产_

限频：每10秒200次请求 100% <= initial_margin_rate < 110%,禁止划出保证金币种 initial_margin_rate < 100%，系统自动撤单，只能平仓不能开仓 maintenance_margin_rate <= 100%，系统强制平仓

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
exchange_type | 请求参数 | string | 否 | 交易所。当跨所模式下不用传，当分所模式下必传(BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER)  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexAccount  
  
### 返回格式

状态码 **200**

CrossexAccount

类型 | 约束  
---|---  
CrossexAccount | required: ["user_id","available_margin","margin_balance","initial_margin","maintenance_margin","initial_margin_rate","maintenance_margin_rate","position_mode","create_time","update_time","assets"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户id  
available_margin | string | Required |  | 可用保证金  
margin_balance | string | Required |  | 保证金余额  
initial_margin | string | Required |  | 初始保证金  
maintenance_margin | string | Required |  | 维持保证金  
initial_margin_rate | string | Required |  | 初始保证金率  
maintenance_margin_rate | string | Required |  | 维持保证金率  
position_mode | string | Required |  | 合约仓位模式  
account_limit | string | Optional |  | 账户限额  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
account_mode | string | Optional |  | 账户模式。CROSS_EXCHANGE：跨所模式。ISOLATED_EXCHANGE：分所模式  
exchange_type | string | Optional |  | 交易所类型。当account_mode为CROSS_EXCHANGE时，必为CROSSEX。否则则为其他交易所  
assets | array | Required |  | 资产列表，按交易所与币种维度返回各账户余额、保证金及盈亏明细  
  
**assets**

资产列表，按交易所与币种维度返回各账户余额、保证金及盈亏明细

类型 | 约束  
---|---  
array |   
  
**assets / items**

CrossexAccountAsset

类型 | 约束  
---|---  
object | required: ["borrowing_initial_margin","borrowing_maintenance_margin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Optional |  | 用户id  
coin | string | Optional |  | 币种  
exchange_type | string | Optional |  | 交易所  
price | string | Optional |  | 按 USDT 计价的资产估值价格。USDT 返回 `"1"`，其他币种优先使用指数价，缺少指数价时使用对应现货最新价  
balance | string | Optional |  | 余额  
upnl | string | Optional |  | 未结盈亏  
equity | string | Optional |  | 币种的保证金净资产权益  
futures_initial_margin | string | Optional |  | 币种的合约初始保证金, 合约结算币种（USDT/USDC/USD）会有此值  
futures_maintenance_margin | string | Optional |  | 币种的合约维持保证金, 合约结算币种（USDT/USDC/USD）会有此值  
borrowing_initial_margin | string | Required |  | 币种的杠杆交易初始保证金, 杠杆/合约结算币种（USDT/USDC/USD）会有此值  
borrowing_maintenance_margin | string | Required |  | 币种的杠杆交易维持保证金, 杠杆/合约结算币种（USDT/USDC/USD）会有此值  
available_balance | string | Optional |  | 可用余额  
liability | string | Optional |  | 币种负债, 仅（USDT/USDC/USD）会有值  
  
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
    
    url = '/crossex/accounts'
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
    url="/crossex/accounts"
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
      "user_id": "123456789",
      "available_margin": "1200",
      "margin_balance": "1200",
      "initial_margin": "500",
      "maintenance_margin": "250",
      "initial_margin_rate": "2.4",
      "maintenance_margin_rate": "4.8",
      "position_mode": "SINGLE",
      "account_limit": "5000",
      "create_time": "1687573845000",
      "update_time": "1687588938000",
      "account_mode": "CROSS_EXCHANGE",
      "exchange_type": "CROSSEX",
      "assets": [
        {
          "user_id": "123456789",
          "coin": "USDT",
          "exchange_type": "BINANCE",
          "price": "1",
          "balance": "1000",
          "upnl": "200",
          "equity": "1200",
          "futures_initial_margin": "400",
          "futures_maintenance_margin": "130",
          "borrowing_initial_margin": "100",
          "borrowing_maintenance_margin": "120",
          "available_balance": "1000.0",
          "liability": "0"
        }
      ]
    }
    

##  更改账户合约仓位模式或账户模式🔒 需要认证

PUT`/crossex/accounts`

PUT `/crossex/accounts`

_更改账户合约仓位模式或账户模式_

限频：每60秒100次请求，position_mode+exchange_type更改合约仓位模式（当前用户的账户模式为分所时，exchange_type必传）；account_mode更改用户的账户模式。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexAccountUpdateRequest | 否 |   
position_mode | body | string | 否 | 合约仓位模式（SINGLE/DUAL）  
account_mode | body | string | 否 | 账户模式（CROSS_EXCHANGE/ISOLATED_EXCHANGE，默认：CROSS_EXCHANGE）  
exchange_type | body | string | 否 | 交易所（BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER/CROSSEX，当账户模式为ISOLATED_EXCHANGE时，修改合约仓位模式必须指定交易所）  
  
####  请求体结构

更改账户请求体

请求体结构类型 | 约束  
---|---  
CrossexAccountUpdateRequest |   
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_mode | string | Optional |  | 合约仓位模式（SINGLE/DUAL）  
account_mode | string | Optional |  | 账户模式（CROSS_EXCHANGE/ISOLATED_EXCHANGE，默认：CROSS_EXCHANGE）  
exchange_type | string | Optional |  | 交易所（BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER/CROSSEX，当账户模式为ISOLATED_EXCHANGE时，修改合约仓位模式必须指定交易所）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexAccountUpdateResponse  
  
### 返回格式

状态码 **202**

CrossexAccountUpdateResponse

类型 | 约束  
---|---  
CrossexAccountUpdateResponse |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_mode | string | Optional |  | 请求修改的合约仓位模式（SINGLE/DUAL）  
account_mode | string | Optional |  | 请求修改的账户模式（CROSS_EXCHANGE/ISOLATED_EXCHANGE，默认：CROSS_EXCHANGE）  
exchange_type | string | Optional |  | 请求修改的交易所（BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER/CROSSEX，当账户模式为ISOLATED_EXCHANGE时，修改合约仓位模式必须指定交易所）  
  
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
    
    url = '/crossex/accounts'
    query_param = ''
    body='{"position_mode":"SINGLE"}'
    # `gen_sign` 的实现参考认证一章
    sign_headers = gen_sign('PUT', prefix + url, query_param, body)
    headers.update(sign_headers)
    r = requests.request('PUT', host + prefix + url, headers=headers, data=body)
    print(r.json())
    
    
    
    
    key="YOUR_API_KEY"
    secret="YOUR_API_SECRET"
    host="https://api.gateio.ws"
    prefix="/api/v4"
    method="PUT"
    url="/crossex/accounts"
    query_param=""
    body_param='{"position_mode":"SINGLE"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "position_mode": "SINGLE"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "position_mode": "SINGLE"
    }
    

##  查询合约交易对的杠杆倍数🔒 需要认证

GET`/crossex/positions/leverage`

GET `/crossex/positions/leverage`

_查询合约交易对的杠杆倍数_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 币对列表，多个以逗号分隔  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | Inline  
  
### 返回格式

状态码 **200**

交易对到杠杆倍数的映射

类型 | 约束  
---|---  
object |   
  
**additionalProperties**

对应交易对的杠杆倍数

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
    
    url = '/crossex/positions/leverage'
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
    url="/crossex/positions/leverage"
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
      "BINANCE_FUTURE_BTC_USDT": "3",
      "OKX_FUTURE_BTC_USDT": "3",
      "GATE_FUTURE_BTC_USDT": "3"
    }
    

##  更改合约交易币对的杠杆倍数🔒 需要认证

POST`/crossex/positions/leverage`

POST `/crossex/positions/leverage`

_更改合约交易币对的杠杆倍数_

限频：每10秒100次请求。 币对进入 Rebase 后，修改杠杆返回 HTTP `422`，`label` 为 `TRADE_REBASE_TASK_STARTED`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexLeverageRequest | 否 |   
symbol | body | string | 是 | 交易对  
leverage | body | string | 是 | 杠杆  
  
####  请求体结构

更改杠杆请求体（合约/杠杆通用）

请求体结构类型 | 约束  
---|---  
CrossexLeverageRequest | required: ["symbol","leverage"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 杠杆  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexLeverageResponse  
  
### 返回格式

状态码 **202**

CrossexLeverageResponse

类型 | 约束  
---|---  
CrossexLeverageResponse | required: ["symbol","leverage"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 请求修改的杠杆倍数  
  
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
    
    url = '/crossex/positions/leverage'
    query_param = ''
    body='{"symbol":"OKX_FUTURE_ADA_USDT","leverage":"1"}'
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
    url="/crossex/positions/leverage"
    query_param=""
    body_param='{"symbol":"OKX_FUTURE_ADA_USDT","leverage":"1"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "OKX_FUTURE_ADA_USDT",
      "leverage": "1"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "symbol": "OKX_FUTURE_ADA_USDT",
      "leverage": "1"
    }
    

##  查询杠杆交易对的杠杆倍数🔒 需要认证

GET`/crossex/margin_positions/leverage`

GET `/crossex/margin_positions/leverage`

_查询杠杆交易对的杠杆倍数_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 币对列表，多个以逗号分隔  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | Inline  
  
### 返回格式

状态码 **200**

交易对到杠杆倍数的映射

类型 | 约束  
---|---  
object |   
  
**additionalProperties**

对应交易对的杠杆倍数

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
    
    url = '/crossex/margin_positions/leverage'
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
    url="/crossex/margin_positions/leverage"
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
      "BINANCE_MARGIN_BTC_USDT": "3",
      "OKX_MARGIN_BTC_USDT": "3",
      "GATE_MARGIN_BTC_USDT": "3"
    }
    

##  更改杠杆交易币对的杠杆倍数🔒 需要认证

POST`/crossex/margin_positions/leverage`

POST `/crossex/margin_positions/leverage`

_更改杠杆交易币对的杠杆倍数_

限频：每10秒100次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexLeverageRequest | 否 |   
symbol | body | string | 是 | 交易对  
leverage | body | string | 是 | 杠杆  
  
####  请求体结构

更改杠杆请求体（合约/杠杆通用）

请求体结构类型 | 约束  
---|---  
CrossexLeverageRequest | required: ["symbol","leverage"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 杠杆  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexLeverageResponse  
  
### 返回格式

状态码 **202**

CrossexLeverageResponse

类型 | 约束  
---|---  
CrossexLeverageResponse | required: ["symbol","leverage"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 请求修改的杠杆倍数  
  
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
    
    url = '/crossex/margin_positions/leverage'
    query_param = ''
    body='{"symbol":"OKX_MARGIN_ADA_USDT","leverage":"1"}'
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
    url="/crossex/margin_positions/leverage"
    query_param=""
    body_param='{"symbol":"OKX_MARGIN_ADA_USDT","leverage":"1"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "OKX_MARGIN_ADA_USDT",
      "leverage": "1"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "symbol": "string",
      "leverage": "string"
    }
    

##  完全平仓🔒 需要认证

POST`/crossex/position`

POST `/crossex/position`

_完全平仓_

限频：每天100次请求。自动平仓规则。支持平仓FUTURE仓位或者MARGIN仓位

使用本接口前，需要满足以下前置条件：

  * 当前账户中不存在该symbol的任何挂单。
  * 在满足前置条件的情况下，当系统检测到仓位在满足以下任一限制时：
  * 小于最小名义金额（minNotional）
  * 小于最小下单数量（minSize）

满足条件后，系统将自动生成一笔平仓委托，并对该仓位进行立即的完全平仓处理。 该接口用于避免因订单规模过小而触发无法在交易所下单的问题，确保小额仓位在达到阈值时能够顺利被平掉。 币对进入 Rebase 后，完全平仓返回 HTTP `422`，`label` 为 `TRADE_REBASE_TASK_STARTED`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexClosePositionRequest | 否 |   
symbol | body | string | 是 | 交易币对  
1\. 支持杠杆交易币对, 如 BINANCE_MARGIN_SOL_USDT  
2\. 支持合约交易币对, 如 OKX_FUTURE_ETH_USDT  
  
position_side | body | string | 否 | 仓位方向  
1\. 针对杠杆仓位, 必须传递此参数  
2\. 针对合约仓位, 需要根据你的合约持仓方式选择性传递  
  
  
####  详细描述

** symbol**: 交易币对  
1\. 支持杠杆交易币对, 如 BINANCE_MARGIN_SOL_USDT  
2\. 支持合约交易币对, 如 OKX_FUTURE_ETH_USDT  

** position_side**: 仓位方向  
1\. 针对杠杆仓位, 必须传递此参数  
2\. 针对合约仓位, 需要根据你的合约持仓方式选择性传递  

####  请求体结构

完全平仓请求体

请求体结构类型 | 约束  
---|---  
CrossexClosePositionRequest | required: ["symbol"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易币对  
1\. 支持杠杆交易币对, 如 BINANCE_MARGIN_SOL_USDT  
2\. 支持合约交易币对, 如 OKX_FUTURE_ETH_USDT  
position_side | string | Optional |  | 仓位方向  
1\. 针对杠杆仓位, 必须传递此参数  
2\. 针对合约仓位, 需要根据你的合约持仓方式选择性传递  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexOrderActionResponse  
  
### 返回格式

状态码 **202**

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
    
    url = '/crossex/position'
    query_param = ''
    body='{"symbol":"BINANCE_FUTURE_SOL_USDT","position_side":"LONG"}'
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
    url="/crossex/position"
    query_param=""
    body_param='{"symbol":"BINANCE_FUTURE_SOL_USDT","position_side":"LONG"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "BINANCE_FUTURE_SOL_USDT",
      "position_side": "LONG"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "order_id": "123456",
      "text": "123456"
    }
    

##  查询合约仓位保证金模式🔒 需要认证

GET`/crossex/positions/margin_mode`

GET `/crossex/positions/margin_mode`

_查询合约仓位保证金模式_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 是 | 合约交易币对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | CrossexMarginModeResponse  
  
### 返回格式

状态码 **200**

CrossexMarginModeResponse

类型 | 约束  
---|---  
CrossexMarginModeResponse | required: ["symbol","margin_mode"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易币对  
margin_mode | string | Required |  | 保证金模式（CROSS/ISOLATED）  
  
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
    
    url = '/crossex/positions/margin_mode'
    query_param = 'symbol=HYPERLIQUID_FUTURE_CXMT_USDC'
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
    url="/crossex/positions/margin_mode"
    query_param="symbol=HYPERLIQUID_FUTURE_CXMT_USDC"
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
      "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
      "margin_mode": "ISOLATED"
    }
    

##  修改合约仓位保证金模式🔒 需要认证

POST`/crossex/positions/margin_mode`

POST `/crossex/positions/margin_mode`

_修改合约仓位保证金模式_

限频：每10秒100次请求。仅支持Hyperliquid合约交易币对，存在挂单或仓位时不允许修改

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexMarginModeRequest | 否 |   
symbol | body | string | 是 | Hyperliquid合约交易币对  
margin_mode | body | string | 是 | 保证金模式（CROSS/ISOLATED）  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
margin_mode | CROSS  
margin_mode | ISOLATED  
  
####  请求体结构

修改合约仓位保证金模式请求体

请求体结构类型 | 约束  
---|---  
CrossexMarginModeRequest | required: ["symbol","margin_mode"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | Hyperliquid合约交易币对  
margin_mode | string | Required | enum: ["CROSS","ISOLATED"] | 保证金模式（CROSS/ISOLATED）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexMarginModeResponse  
  
### 返回格式

状态码 **202**

CrossexMarginModeResponse

类型 | 约束  
---|---  
CrossexMarginModeResponse | required: ["symbol","margin_mode"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易币对  
margin_mode | string | Required |  | 保证金模式（CROSS/ISOLATED）  
  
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
    
    url = '/crossex/positions/margin_mode'
    query_param = ''
    body='{"symbol":"HYPERLIQUID_FUTURE_CXMT_USDC","margin_mode":"ISOLATED"}'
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
    url="/crossex/positions/margin_mode"
    query_param=""
    body_param='{"symbol":"HYPERLIQUID_FUTURE_CXMT_USDC","margin_mode":"ISOLATED"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
      "margin_mode": "ISOLATED"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
      "margin_mode": "ISOLATED"
    }
    

##  增加或减少逐仓保证金🔒 需要认证

POST`/crossex/positions/margin`

POST `/crossex/positions/margin`

_增加或减少逐仓保证金_

限频：每10秒100次请求。仅支持 Hyperliquid 逐仓合约仓位。 币对进入 Rebase 后，调整逐仓保证金返回 HTTP `422`，`label` 为 `TRADE_REBASE_TASK_STARTED`。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
body | body | CrossexIsolatedMarginRequest | 否 |   
symbol | body | string | 是 | Hyperliquid合约交易币对  
margin | body | string | 是 | 保证金调整金额。正数为增加，负数为减少，超过两位小数时向零截断。追加金额折合 USDT 后不得超过账户可用保证金的 80%  
position_side | body | string | 否 | 仓位方向。单向持仓省略该字段时使用 NONE，双向持仓必须指定 LONG 或 SHORT  
  
####  枚举值列表

枚举值列表参数 | 值  
---|---  
position_side | NONE  
position_side | LONG  
position_side | SHORT  
  
####  请求体结构

增加或减少逐仓保证金请求体

请求体结构类型 | 约束  
---|---  
CrossexIsolatedMarginRequest | required: ["symbol","margin"]  
  
**属性**

请求体结构名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | Hyperliquid合约交易币对  
margin | string | Required |  | 保证金调整金额。正数为增加，负数为减少，超过两位小数时向零截断。追加金额折合 USDT 后不得超过账户可用保证金的 80%  
position_side | string | Optional | enum: ["NONE","LONG","SHORT"] | 仓位方向。单向持仓省略该字段时使用 NONE，双向持仓必须指定 LONG 或 SHORT  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
202 | [Accepted ](https://tools.ietf.org/html/rfc7231#section-6.3.3) | none | CrossexIsolatedMarginResponse  
  
### 返回格式

状态码 **202**

CrossexIsolatedMarginResponse

类型 | 约束  
---|---  
CrossexIsolatedMarginResponse | required: ["symbol","margin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易币对  
margin | string | Required |  | 本次增加或减少的逐仓保证金  
position_side | string | Optional |  | 仓位方向（NONE/LONG/SHORT），单向持仓不传时默认为NONE  
  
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
    
    url = '/crossex/positions/margin'
    query_param = ''
    body='{"symbol":"HYPERLIQUID_FUTURE_CXMT_USDC","margin":"-30","position_side":"NONE"}'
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
    url="/crossex/positions/margin"
    query_param=""
    body_param='{"symbol":"HYPERLIQUID_FUTURE_CXMT_USDC","margin":"-30","position_side":"NONE"}'
    timestamp=$(date +%s)
    body_hash=$(printf "$body_param" | openssl sha512 | awk '{print $NF}')
    sign_string="$method\n$prefix$url\n$query_param\n$body_hash\n$timestamp"
    sign=$(printf "$sign_string" | openssl sha512 -hmac "$secret" | awk '{print $NF}')
    
    full_url="$host$prefix$url"
    curl -X $method $full_url -d "$body_param" -H "Content-Type: application/json" \
        -H "Timestamp: $timestamp" -H "KEY: $key" -H "SIGN: $sign"
    
    

> 请求体示例
    
    
    {
      "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
      "margin": "-30",
      "position_side": "NONE"
    }
    

> 返回示例

> 202 返回
    
    
    {
      "symbol": "HYPERLIQUID_FUTURE_CXMT_USDC",
      "margin": "-30",
      "position_side": "NONE"
    }
    

##  查询杠杆币种利率🔒 需要认证

GET`/crossex/interest_rate`

GET `/crossex/interest_rate`

_查询杠杆币种利率_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
coin | 请求参数 | string | 否 | 指定币种名称查询  
exchange_type | 请求参数 | string | 否 | 交易所  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexInterestRate

类型 | 约束  
---|---  
object | required: ["coin","exchange_type","hour_interest_rate","time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
coin | string | Required |  | 币种  
exchange_type | string | Required |  | 交易所  
hour_interest_rate | string | Required |  | 小时利率  
time | string | Required |  | 毫秒时间戳  
  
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
    
    url = '/crossex/interest_rate'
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
    url="/crossex/interest_rate"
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
        "coin": "BCH",
        "exchange_type": "GATE",
        "hour_interest_rate": "0.00000485",
        "time": "1763971200000"
      },
      {
        "coin": "ADA",
        "exchange_type": "BINANCE",
        "hour_interest_rate": "0.0000036558334",
        "time": "1763971200000"
      },
      {
        "coin": "BCH",
        "exchange_type": "OKX",
        "hour_interest_rate": "0.00000115",
        "time": "1763971200000"
      }
    ]
    

##  查询用户手续费率🔒 需要认证

GET`/crossex/fee`

GET `/crossex/fee`

_查询用户手续费率_

限频：每10秒200次请求

### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

CrossexFee

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
object | required: ["spot_maker_fee","spot_taker_fee","future_maker_fee","future_taker_fee","special_fee_list"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
exchange_type | string | Optional |  | 交易所  
spot_maker_fee | string | Required |  | 现货Maker费率  
spot_taker_fee | string | Required |  | 现货Taker费率  
spot_rpi_maker_fee | string | Optional |  | 现货RPI订单Maker费率  
future_maker_fee | string | Required |  | 合约Maker费率  
future_taker_fee | string | Required |  | 合约Taker费率  
future_rpi_maker_fee | string | Optional |  | 合约RPI订单Maker费率  
special_fee_list | array | Required |  | 按交易对返回适用的特殊费率。  
Binance TradFi 合约的 Maker 费率为零，Taker 费率为用户合约 Taker 费率的一半。  
Bybit TradFi 合约的 Maker 费率为零，Taker 费率按用户合约 Taker 费率与配置乘数计算。  
Gate TradFi 合约按适用的 VIP 档位和费率配置返回 Maker 或 Taker 费率，做市费率配置会影响 Maker 适用条件。  
用户具备 RPI 资格且币对支持 RPI 时，相应条目可包含 `rpi_fee_rate`。  
  
**items / special_fee_list**

按交易对返回适用的特殊费率。 Binance TradFi 合约的 Maker 费率为零，Taker 费率为用户合约 Taker 费率的一半。 Bybit TradFi 合约的 Maker 费率为零，Taker 费率按用户合约 Taker 费率与配置乘数计算。 Gate TradFi 合约按适用的 VIP 档位和费率配置返回 Maker 或 Taker 费率，做市费率配置会影响 Maker 适用条件。 用户具备 RPI 资格且币对支持 RPI 时，相应条目可包含 `rpi_fee_rate`。

类型 | 约束  
---|---  
array |   
  
**items / special_fee_list / items**

CrossexSpecialFee

类型 | 约束  
---|---  
object | required: ["symbol","taker_fee_rate","maker_fee_rate"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
taker_fee_rate | string | Required |  | Taker费率  
maker_fee_rate | string | Required |  | Maker费率  
rpi_fee_rate | string | Optional |  | RPI订单Maker费率  
  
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
    
    url = '/crossex/fee'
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
    url="/crossex/fee"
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
        "exchange_type": "BINANCE",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": "",
        "special_fee_list": []
      },
      {
        "exchange_type": "OKX",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": "",
        "special_fee_list": [
          {
            "symbol": "OKX_SPOT_FLOW_USDT",
            "taker_fee_rate": "0.0004",
            "maker_fee_rate": "0.0001"
          }
        ]
      },
      {
        "exchange_type": "GATE",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": "",
        "special_fee_list": []
      },
      {
        "exchange_type": "BYBIT",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": "",
        "special_fee_list": [
          {
            "symbol": "BYBIT_FUTURE_BLAST_USDT",
            "taker_fee_rate": "0.00029",
            "maker_fee_rate": "0.00006"
          }
        ]
      },
      {
        "exchange_type": "KRAKEN",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": ""
      },
      {
        "exchange_type": "HYPERLIQUID",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": ""
      },
      {
        "exchange_type": "DERIBIT",
        "spot_maker_fee": "0.0001",
        "spot_taker_fee": "0.00025",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00006",
        "future_taker_fee": "0.00022",
        "future_rpi_maker_fee": ""
      },
      {
        "exchange_type": "LIGHTER",
        "spot_maker_fee": "0.0005",
        "spot_taker_fee": "0.0005",
        "spot_rpi_maker_fee": "",
        "future_maker_fee": "0.00005",
        "future_taker_fee": "0.00005",
        "future_rpi_maker_fee": ""
      }
    ]
    

##  查询合约仓位🔒 需要认证

GET`/crossex/positions`

GET `/crossex/positions`

_查询合约仓位_

限频：每10秒200次请求。 币对进入 Rebase 后，仓位的标记价格、市值和未结盈亏等指标暂停重算，可能保留上次计算值。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 币对  
exchange_type | 请求参数 | string | 否 | 交易所  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexPosition

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Optional |  | 用户id  
position_id | string | Optional |  | 仓位id  
symbol | string | Optional |  | 交易对  
position_side | string | Optional |  | 仓位方向  
initial_margin | string | Optional |  | 初始保证金  
isolated_margin | string | Optional |  | 逐仓保证金。全仓时为0，仅逐仓有效  
margin_mode | string | Optional |  | 保证金模式（CROSS/ISOLATED）  
maintenance_margin | string | Optional |  | 维持保证金  
position_qty | string | Optional |  | 仓位数量  
position_value | string | Optional |  | 仓位价值  
upnl | string | Optional |  | 未结盈亏  
upnl_rate | string | Optional |  | 未结盈亏比  
entry_price | string | Optional |  | 仓位入场均价  
liq_price | string | Optional |  | 强平价格。全仓时为0，仅逐仓有效；逐仓时为0代表不强平  
mark_price | string | Optional |  | 标记价格  
leverage | string | Optional |  | 仓位杠杆  
max_leverage | string | Optional |  | 最大杠杆  
risk_limit | string | Optional |  | 风险限额  
fee | string | Optional |  | 仓位手续费  
funding_fee | string | Optional |  | 累计仓位资金费。正数代表有收益，负数代表有亏损  
funding_time | string | Optional |  | 仓位资金费收取时间（0代表还未收取过）  
create_time | string | Optional |  | 仓位创建时间  
update_time | string | Optional |  | 仓位更新时间  
closed_pnl | string | Optional |  | 已结盈亏  
risk_limits | array | Optional |  | 仓位专属风险限额档位。无专属档位时返回空数组，有档位时返回包含该仓位交易对和档位列表的单元素数组  
  
**items / risk_limits**

仓位专属风险限额档位。无专属档位时返回空数组，有档位时返回包含该仓位交易对和档位列表的单元素数组

类型 | 约束  
---|---  
array |   
  
**items / risk_limits / items**

类型 | 约束  
---|---  
CrossexPositionRiskLimit | required: ["symbol","tiers"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 仓位交易对  
tiers | array | Required |  | 该仓位的风险限额档位列表  
  
**items / risk_limits / items / tiers**

该仓位的风险限额档位列表

类型 | 约束  
---|---  
array |   
  
**items / risk_limits / items / tiers / items**

类型 | 约束  
---|---  
CrossexPositionRiskLimitTier | required: ["min_risk_limit_value","max_risk_limit_value","quick_cal_amount","leverage_max","maintenance_rate","tier"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
min_risk_limit_value | string | Required |  | 档位的名义价值下限  
max_risk_limit_value | string | Required |  | 档位的名义价值上限  
quick_cal_amount | string | Required |  | 维持保证金速算扣除额  
leverage_max | string | Required |  | 档位允许的最大杠杆倍数  
maintenance_rate | string | Required |  | 档位的维持保证金率  
tier | string | Required |  | 档位编号  
  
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
    
    url = '/crossex/positions'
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
    url="/crossex/positions"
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
        "user_id": "10001004",
        "position_id": "20062926505289216",
        "symbol": "OKX_FUTURE_ADA_USDT",
        "position_side": "LONG",
        "initial_margin": "5.79934625",
        "isolated_margin": "0",
        "margin_mode": "CROSS",
        "maintenance_margin": "0.06229625",
        "position_qty": "10",
        "position_value": "5.795",
        "upnl": "0.369",
        "upnl_rate": "0.068005897530409141",
        "entry_price": "0.5426",
        "liq_price": "0",
        "mark_price": "0.5795",
        "leverage": "1",
        "max_leverage": "18",
        "risk_limit": "1",
        "fee": "0.002713",
        "funding_fee": "0",
        "funding_time": "0",
        "create_time": "1750682334273",
        "update_time": "1750730699867",
        "closed_pnl": "12",
        "risk_limits": [
          {
            "symbol": "OKX_FUTURE_ADA_USDT",
            "tiers": [
              {
                "min_risk_limit_value": "0",
                "max_risk_limit_value": "50000",
                "quick_cal_amount": "0",
                "leverage_max": "18",
                "maintenance_rate": "0.01",
                "tier": "1"
              }
            ]
          }
        ]
      }
    ]
    

##  查询证券仓位🔒 需要认证

GET`/crossex/security_positions`

GET `/crossex/security_positions`

_查询证券仓位_

查询股票及ETF仓位。限频：每10秒200次请求。 价格、持仓价值和未结盈亏使用上市市场原生计价币种：美股为USD、港股为HKD、韩股为KRW、日股为JPY。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 股票或ETF交易对  
exchange_type | 请求参数 | string | 否 | 股票市场（US/HK/KR/JP）  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexSecurityPosition

类型 | 约束  
---|---  
object | required: ["user_id","symbol","price","entry_price","diluted_cost_price","upnl","position_qty","position_value"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户ID  
symbol | string | Required |  | 股票或ETF交易对  
price | string | Required |  | 最新价格，单位为上市市场原生计价币种  
entry_price | string | Required |  | 持仓成本价，单位为上市市场原生计价币种  
diluted_cost_price | string | Required |  | 摊薄成本价，单位为上市市场原生计价币种  
upnl | string | Required |  | 未结盈亏，单位为上市市场原生计价币种  
position_qty | string | Required |  | 持仓数量  
position_value | string | Required |  | 持仓价值，单位为上市市场原生计价币种  
  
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
    
    url = '/crossex/security_positions'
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
    url="/crossex/security_positions"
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
        "user_id": "59138103",
        "symbol": "HK_STOCK_00700_USDT",
        "price": "424.8",
        "entry_price": "428",
        "diluted_cost_price": "428",
        "upnl": "-0.032",
        "position_qty": "0.01",
        "position_value": "4.248"
      }
    ]
    

##  查询杠杆仓位🔒 需要认证

GET`/crossex/margin_positions`

GET `/crossex/margin_positions`

_查询杠杆仓位_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 交易对  
exchange_type | 请求参数 | string | 否 | 交易所  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexMarginPosition

类型 | 约束  
---|---  
object | required: ["user_id","position_id","symbol","position_side","initial_margin","maintenance_margin","asset_qty","asset_coin","position_value","liability","liability_coin","interest","max_position_qty","entry_price","index_price","upnl","upnl_rate","leverage","max_leverage","create_time","update_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户id  
position_id | string | Required |  | 杠杆仓位Id  
symbol | string | Required |  | 币对  
position_side | string | Required |  | 仓位方向  
initial_margin | string | Required |  | 仓位初始保证金  
maintenance_margin | string | Required |  | 仓位维持保证金  
asset_qty | string | Required |  | 仓位资产数量  
asset_coin | string | Required |  | 仓位资产币种  
position_value | string | Required |  | 仓位价值  
liability | string | Required |  | 负债数量  
liability_coin | string | Required |  | 负债币种  
interest | string | Required |  | 已扣利息  
max_position_qty | string | Required |  | 最大持仓量  
entry_price | string | Required |  | 持仓成本价(开仓均价)  
index_price | string | Required |  | 指数价格  
upnl | string | Required |  | 未结盈亏  
upnl_rate | string | Required |  | 未结盈亏比  
leverage | string | Required |  | 开仓杠杆  
max_leverage | string | Required |  | 最大杠杆  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
  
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
    
    url = '/crossex/margin_positions'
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
    url="/crossex/margin_positions"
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
        "user_id": "12345",
        "position_id": "20126312530221056",
        "symbol": "BINANCE_MARGIN_ADA_USDT",
        "position_side": "LONG",
        "initial_margin": "0",
        "maintenance_margin": "0",
        "asset_qty": "0",
        "asset_coin": "ADA",
        "position_value": "0",
        "liability": "0.0001708920658",
        "liability_coin": "USDT",
        "interest": "0.0001708920658",
        "max_position_qty": "0",
        "entry_price": "0",
        "index_price": "0.35466844",
        "upnl": "-0.0001708920658",
        "upnl_rate": "-3",
        "leverage": "3",
        "max_leverage": "5",
        "create_time": "1765794740152",
        "update_time": "1766716075010"
      }
    ]
    

##  查询ADL减仓灯🔒 需要认证

GET`/crossex/adl_rank`

GET `/crossex/adl_rank`

_查询ADL减仓灯_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 是 | 币对  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | Inline  
  
### 返回格式

状态码 **200**

CrossexAdlRank

类型 | 约束  
---|---  
object | required: ["user_id","symbol","crossex_adl_rank","exchange_adl_rank"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户id  
symbol | string | Required |  | 交易对  
crossex_adl_rank | string | Required |  | Crossex ADL 减仓优先级，取值为 1-5  
优先级从高到低：5、4、3、2、1  
exchange_adl_rank | string | Required |  | 交易所原始 ADL 排名。各交易所优先级从高到低如下：  
\- BINANCE：4、3、2、1、0  
\- OKX：5、4、3、2、1、0  
\- GATE：1、2、3、4、5  
\- Kraken：20、40、60、80、100  
\- BYBIT：5、4、3、2、1、0  
  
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
    
    url = '/crossex/adl_rank'
    query_param = 'symbol=BINANCE_FUTURE_ADA_USDT'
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
    url="/crossex/adl_rank"
    query_param="symbol=BINANCE_FUTURE_ADA_USDT"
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
        "user_id": "111",
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "crossex_adl_rank": "1",
        "exchange_adl_rank": "1"
      }
    ]
    

##  查询当前所有挂单🔒 需要认证

GET`/crossex/open_orders`

GET `/crossex/open_orders`

_查询当前所有挂单_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 币对  
exchange_type | 请求参数 | string | 否 | 交易所  
business_type | 请求参数 | string | 否 | 业务类型  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [CrossexOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexOrder

类型 | 约束  
---|---  
CrossexOrder | required: ["user_id","order_id","text","state","symbol","side","type","exchange_type","attribute","executed_avg_price","executed_amount","executed_qty","time_in_force","price","quote_qty","qty","business_type","fee","fee_coin","reduce_only","leverage","last_executed_price","last_executed_qty","reason","position_side","last_executed_amount","update_time","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户 ID  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 客户自定义订单 ID  
state | string | Required |  | 订单状态：  
NEW：订单已通过校验，等待发送到交易所  
OPEN：订单已挂在交易所订单簿上  
PARTIALLY_FILLED：订单已部分成交  
FILLED：订单已完全成交  
FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因  
REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因  
CANCELLED: 订单被取消  
symbol | string | Required |  | 交易对唯一标识，示例：  
BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT  
side | string | Required |  | 方向（BUY 买入 / SELL 卖出）  
type | string | Required |  | 订单类型（LIMIT 限价 / MARKET 市价）  
attribute | string | Required |  | 订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。  
合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。  
如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）  
qty | string | Required |  | 基础货币下单数量  
quote_qty | string | Required |  | 报价币种下单数量  
price | string | Required |  | 订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
time_in_force | string | Required |  | 时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）  
executed_qty | string | Required |  | 已成交基础货币数量  
executed_amount | string | Required |  | 已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
executed_avg_price | string | Required |  | 已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
fee_coin | string | Required |  | 手续费币种  
fee | string | Required |  | 手续费金额  
reduce_only | string | Required |  | 是否仅减仓订单（"true" 或 "false"）  
leverage | string | Required |  | 订单杠杆倍数  
reason | string | Required |  | 订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`  
last_executed_qty | string | Required |  | 最新一次成交数量  
last_executed_price | string | Required |  | 最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
last_executed_amount | string | Required |  | 最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
position_side | string | Required |  | 仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
  
**items / user_id**

用户id

用户 ID

类型 | 约束  
---|---  
string |   
  
**items / order_id**

订单号

订单 ID

类型 | 约束  
---|---  
string |   
  
**items / text**

客户订单号

客户自定义订单 ID

类型 | 约束  
---|---  
string |   
  
**items / state**

订单状态

订单状态： NEW：订单已通过校验，等待发送到交易所 OPEN：订单已挂在交易所订单簿上 PARTIALLY_FILLED：订单已部分成交 FILLED：订单已完全成交 FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因 REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因 CANCELLED: 订单被取消

类型 | 约束  
---|---  
string |   
  
**items / symbol**

交易对

交易对唯一标识，示例： BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT

类型 | 约束  
---|---  
string |   
  
**items / side**

方向

方向（BUY 买入 / SELL 卖出）

类型 | 约束  
---|---  
string |   
  
**items / type**

类型

订单类型（LIMIT 限价 / MARKET 市价）

类型 | 约束  
---|---  
string |   
  
**items / attribute**

订单属性

订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。 合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。 如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。

类型 | 约束  
---|---  
string |   
  
**items / exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**items / business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**items / qty**

基础货币数量

基础货币下单数量

类型 | 约束  
---|---  
string |   
  
**items / quote_qty**

报价币种数量

报价币种下单数量

类型 | 约束  
---|---  
string |   
  
**items / price**

价格

订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / time_in_force**

Time in force 策略

时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）

类型 | 约束  
---|---  
string |   
  
**items / executed_qty**

已成交数量

已成交基础货币数量

类型 | 约束  
---|---  
string |   
  
**items / executed_amount**

已成交金额

已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / executed_avg_price**

已成交均价

已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / fee_coin**

手续费币种

手续费币种

类型 | 约束  
---|---  
string |   
  
**items / fee**

手续费

手续费金额

类型 | 约束  
---|---  
string |   
  
**items / reduce_only**

只减仓

是否仅减仓订单（"true" 或 "false"）

类型 | 约束  
---|---  
string |   
  
**items / leverage**

杠杆

订单杠杆倍数

类型 | 约束  
---|---  
string |   
  
**items / reason**

原因

订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`

类型 | 约束  
---|---  
string |   
  
**items / last_executed_qty**

最新已成交量

最新一次成交数量

类型 | 约束  
---|---  
string |   
  
**items / last_executed_price**

最新已成交价

最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / last_executed_amount**

最新已成交金额

最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / position_side**

仓位方向

仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）

类型 | 约束  
---|---  
string |   
  
**items / create_time**

创建时间

创建时间

类型 | 约束  
---|---  
string |   
  
**items / update_time**

更新时间

更新时间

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
    
    url = '/crossex/open_orders'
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
    url="/crossex/open_orders"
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
        "user_id": "10001004",
        "order_id": "2048529119934720",
        "client_order_id": "2048529119934720",
        "state": "PARTIALLY_FILLED",
        "symbol": "OKX_SPOT_ADA_USDT",
        "side": "BUY",
        "type": "MARKET",
        "attribute": "COMMON",
        "exchange_type": "OKX",
        "business_type": "SPOT",
        "qty": "6",
        "quote_qty": "6",
        "price": "0",
        "time_in_force": "GTC",
        "executed_qty": "11.0354",
        "executed_amount": "5.99994698",
        "executed_avg_price": "0.5437",
        "fee_coin": "ADA",
        "fee": "0.0110354",
        "reduce_only": "false",
        "leverage": "1",
        "reason": "",
        "last_executed_qty": "11.0354",
        "last_executed_price": "0.5437",
        "last_executed_amount": "5.99994698",
        "position_side": "NONE",
        "create_time": "1750682602377",
        "update_time": "1750682602413"
      }
    ]
    

##  查询订单历史🔒 需要认证

GET`/crossex/history_orders`

GET `/crossex/history_orders`

_查询订单历史_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量  
symbol | 请求参数 | string | 否 | 交易对  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
attributes | 请求参数 | string | 否 | 订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单），多个值以逗号分隔  
order_id | 请求参数 | integer(int64) | 否 | 按平台订单 ID 精确筛选。与 text 同时传入时，记录必须同时匹配两项  
text | 请求参数 | string | 否 | 按客户自定义订单号精确筛选  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [CrossexOrder]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexOrder

类型 | 约束  
---|---  
CrossexOrder | required: ["user_id","order_id","text","state","symbol","side","type","exchange_type","attribute","executed_avg_price","executed_amount","executed_qty","time_in_force","price","quote_qty","qty","business_type","fee","fee_coin","reduce_only","leverage","last_executed_price","last_executed_qty","reason","position_side","last_executed_amount","update_time","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户 ID  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 客户自定义订单 ID  
state | string | Required |  | 订单状态：  
NEW：订单已通过校验，等待发送到交易所  
OPEN：订单已挂在交易所订单簿上  
PARTIALLY_FILLED：订单已部分成交  
FILLED：订单已完全成交  
FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因  
REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因  
CANCELLED: 订单被取消  
symbol | string | Required |  | 交易对唯一标识，示例：  
BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT  
side | string | Required |  | 方向（BUY 买入 / SELL 卖出）  
type | string | Required |  | 订单类型（LIMIT 限价 / MARKET 市价）  
attribute | string | Required |  | 订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。  
合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。  
如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）  
qty | string | Required |  | 基础货币下单数量  
quote_qty | string | Required |  | 报价币种下单数量  
price | string | Required |  | 订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
time_in_force | string | Required |  | 时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）  
executed_qty | string | Required |  | 已成交基础货币数量  
executed_amount | string | Required |  | 已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
executed_avg_price | string | Required |  | 已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
fee_coin | string | Required |  | 手续费币种  
fee | string | Required |  | 手续费金额  
reduce_only | string | Required |  | 是否仅减仓订单（"true" 或 "false"）  
leverage | string | Required |  | 订单杠杆倍数  
reason | string | Required |  | 订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`  
last_executed_qty | string | Required |  | 最新一次成交数量  
last_executed_price | string | Required |  | 最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
last_executed_amount | string | Required |  | 最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
position_side | string | Required |  | 仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
  
**items / user_id**

用户id

用户 ID

类型 | 约束  
---|---  
string |   
  
**items / order_id**

订单号

订单 ID

类型 | 约束  
---|---  
string |   
  
**items / text**

客户订单号

客户自定义订单 ID

类型 | 约束  
---|---  
string |   
  
**items / state**

订单状态

订单状态： NEW：订单已通过校验，等待发送到交易所 OPEN：订单已挂在交易所订单簿上 PARTIALLY_FILLED：订单已部分成交 FILLED：订单已完全成交 FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因 REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因 CANCELLED: 订单被取消

类型 | 约束  
---|---  
string |   
  
**items / symbol**

交易对

交易对唯一标识，示例： BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT

类型 | 约束  
---|---  
string |   
  
**items / side**

方向

方向（BUY 买入 / SELL 卖出）

类型 | 约束  
---|---  
string |   
  
**items / type**

类型

订单类型（LIMIT 限价 / MARKET 市价）

类型 | 约束  
---|---  
string |   
  
**items / attribute**

订单属性

订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。 合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。 如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。

类型 | 约束  
---|---  
string |   
  
**items / exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**items / business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**items / qty**

基础货币数量

基础货币下单数量

类型 | 约束  
---|---  
string |   
  
**items / quote_qty**

报价币种数量

报价币种下单数量

类型 | 约束  
---|---  
string |   
  
**items / price**

价格

订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / time_in_force**

Time in force 策略

时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）

类型 | 约束  
---|---  
string |   
  
**items / executed_qty**

已成交数量

已成交基础货币数量

类型 | 约束  
---|---  
string |   
  
**items / executed_amount**

已成交金额

已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / executed_avg_price**

已成交均价

已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / fee_coin**

手续费币种

手续费币种

类型 | 约束  
---|---  
string |   
  
**items / fee**

手续费

手续费金额

类型 | 约束  
---|---  
string |   
  
**items / reduce_only**

只减仓

是否仅减仓订单（"true" 或 "false"）

类型 | 约束  
---|---  
string |   
  
**items / leverage**

杠杆

订单杠杆倍数

类型 | 约束  
---|---  
string |   
  
**items / reason**

原因

订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`

类型 | 约束  
---|---  
string |   
  
**items / last_executed_qty**

最新已成交量

最新一次成交数量

类型 | 约束  
---|---  
string |   
  
**items / last_executed_price**

最新已成交价

最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / last_executed_amount**

最新已成交金额

最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**items / position_side**

仓位方向

仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）

类型 | 约束  
---|---  
string |   
  
**items / create_time**

创建时间

创建时间

类型 | 约束  
---|---  
string |   
  
**items / update_time**

更新时间

更新时间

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
    
    url = '/crossex/history_orders'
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
    url="/crossex/history_orders"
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
        "user_id": "10001004",
        "order_id": "2048522992198912",
        "text": "2048522992198912",
        "state": "FILLED",
        "symbol": "BINANCE_SPOT_ADA_USDT",
        "side": "BUY",
        "type": "MARKET",
        "attribute": "COMMON",
        "exchange_type": "BINANCE",
        "business_type": "SPOT",
        "qty": "0",
        "quote_qty": "7",
        "price": "0",
        "time_in_force": "GTC",
        "executed_qty": "12.9",
        "executed_amount": "6.96471",
        "executed_avg_price": "0.5399",
        "fee_coin": "ADA",
        "fee": "0.0129",
        "reduce_only": "false",
        "leverage": "1",
        "reason": "",
        "last_executed_qty": "12.9",
        "last_executed_price": "0.5399",
        "last_executed_amount": "6.96471",
        "position_side": "NONE",
        "create_time": "1750681141933",
        "update_time": "1750681142379"
      }
    ]
    

##  查询合约仓位历史🔒 需要认证

GET`/crossex/history_positions`

GET `/crossex/history_positions`

_查询合约仓位历史_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
symbol | 请求参数 | string | 否 | 交易对  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexHistoricalPosition

类型 | 约束  
---|---  
object | required: ["business_type"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_id | string | Optional |  | 仓位id  
user_id | string | Optional |  | 用户id  
symbol | string | Optional |  | 交易对  
closed_type | string | Optional |  | 平仓类型（PARTIAL_CLOSED 部分成交，COMPLETE_CLOSED 完全成交）  
closed_pnl | string | Optional |  | 平仓盈亏  
closed_pnl_rate | string | Optional |  | 平仓盈亏率  
open_avg_price | string | Optional |  | 开仓均价  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓量  
closed_qty | string | Optional |  | 平仓量  
closed_value | string | Optional |  | 平仓价值  
fee | string | Optional |  | 仓位累计手续费  
liq_fee | string | Optional |  | 强平费  
funding_fee | string | Optional |  | 资金费  
position_side | string | Optional |  | 平仓前仓位方向  
position_mode | string | Optional |  | 平仓时的仓位模式  
leverage | string | Optional |  | 平仓时的杠杆  
margin_mode | string | Optional |  | 保证金模式（CROSS/ISOLATED）  
business_type | string | Required |  | 业务类型  
create_time | string | Optional |  | 创建时间  
update_time | string | Optional |  | 更新时间  
  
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
    
    url = '/crossex/history_positions'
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
    url="/crossex/history_positions"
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
        "position_id": "20064013106942976",
        "user_id": "12345678",
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "closed_type": "COMPLETE_CLOSED",
        "closed_pnl": "-0.001",
        "closed_pnl_rate": "-0.001",
        "open_avg_price": "0.5598",
        "closed_avg_price": "0.5597",
        "max_position_qty": "10",
        "closed_qty": "10",
        "closed_value": "5.597",
        "fee": "0.0055975",
        "liq_fee": "0",
        "funding_fee": "0",
        "position_side": "LONG",
        "position_mode": "DUAL",
        "leverage": "1",
        "create_time": "1750941400632",
        "update_time": "1750941402661",
        "margin_mode": "CROSS"
      }
    ]
    

##  查询杠杆仓位历史🔒 需要认证

GET`/crossex/history_margin_positions`

GET `/crossex/history_margin_positions`

_查询杠杆仓位历史_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
symbol | 请求参数 | string | 否 | 交易对  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexHistoricalMarginPosition

类型 | 约束  
---|---  
object | required: ["business_type","interest"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_id | string | Optional |  | 仓位id  
user_id | string | Optional |  | 用户id  
symbol | string | Optional |  | 交易对  
closed_type | string | Optional |  | 平仓类型（PARTIAL_CLOSED 部分成交，COMPLETE_CLOSED 完全成交）  
closed_pnl | string | Optional |  | 平仓盈亏  
closed_pnl_rate | string | Optional |  | 平仓盈亏率  
open_avg_price | string | Optional |  | 开仓均价  
closed_avg_price | string | Optional |  | 平仓均价  
max_position_qty | string | Optional |  | 最大持仓量  
closed_qty | string | Optional |  | 平仓量  
closed_value | string | Optional |  | 平仓价值  
liq_fee | string | Optional |  | 强平费  
position_side | string | Optional |  | 平仓前仓位方向  
leverage | string | Optional |  | 平仓时的杠杆  
interest | string | Required |  | 仓位累计利息  
business_type | string | Required |  | 仓位业务类型  
create_time | string | Optional |  | 创建时间  
update_time | string | Optional |  | 更新时间  
  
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
    
    url = '/crossex/history_margin_positions'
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
    url="/crossex/history_margin_positions"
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
        "position_id": "20064013106942976",
        "user_id": "12345678",
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "closed_type": "COMPLETE_CLOSED",
        "closed_pnl": "-0.001",
        "closed_pnl_rate": "-0.001",
        "open_avg_price": "0.5598",
        "closed_avg_price": "0.5597",
        "max_position_qty": "10",
        "closed_qty": "10",
        "closed_value": "5.597",
        "liq_fee": "0",
        "position_side": "LONG",
        "leverage": "1",
        "interest": "0.2",
        "business_type": "MARGIN",
        "create_time": "1750941400632",
        "update_time": "1750941402661"
      }
    ]
    

##  查询杠杆扣息历史🔒 需要认证

GET`/crossex/history_margin_interests`

GET `/crossex/history_margin_interests`

_查询杠杆扣息历史_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbol | 请求参数 | string | 否 | 交易对  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
exchange_type | 请求参数 | string | 否 | 交易所  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexMarginInterestRecord

类型 | 约束  
---|---  
object | required: ["user_id","symbol","interest_id","liability_id","liability","liability_coin","interest","interest_rate","interest_type","create_time","exchange_type"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户Id  
symbol | string | Required |  | 币对  
interest_id | string | Required |  | 扣息Id  
liability_id | string | Required |  | 负债源Id,可以是挂单Id 或者仓位Id  
liability | string | Required |  | 负债数量  
liability_coin | string | Required |  | 负债币种  
interest | string | Required |  | 利息  
interest_rate | string | Required |  | 利率  
interest_type | string | Required |  | 扣息类型  
`PERIODIC_POSITION`: 整点仓位收息  
`PERIODIC_OPEN_ORDER`: 整点挂单收息  
`IMMEDIATE_OPEN_ORDER`: 开单收息  
`PERIODIC_ISOLATED`: 整点负债收息  
create_time | string | Required |  | 创建时间  
exchange_type | string | Required |  | 交易所  
  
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
    
    url = '/crossex/history_margin_interests'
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
    url="/crossex/history_margin_interests"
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
        "user_id": "2124575357",
        "symbol": "OKX_MARGIN_WLD_USDT",
        "interest_id": "2115944013038336",
        "liability_id": "2115944013038080",
        "liability": "2",
        "liability_coin": "USDT",
        "interest": "0.00000732",
        "interest_rate": "0.00000366",
        "interest_type": "IMMEDIATE_OPEN_ORDER",
        "create_time": "1766755565807",
        "exchange_type": "OKX"
      },
      {
        "user_id": "2124575357",
        "symbol": "OKX_MARGIN_WLD_USDT",
        "interest_id": "2114666587422976",
        "liability_id": "2114666587422720",
        "liability": "2",
        "liability_coin": "USDT",
        "interest": "0.00000732",
        "interest_rate": "0.00000366",
        "interest_type": "IMMEDIATE_OPEN_ORDER",
        "create_time": "1766451003780",
        "exchange_type": "OKX"
      }
    ]
    

##  查询成交历史🔒 需要认证

GET`/crossex/history_trades`

GET `/crossex/history_trades`

_查询成交历史_

限频：每10秒200次请求。 股票及 ETF 的成交价格使用上市市场原生计价币种。该笔成交折合的 USDT 本金为 `qty × price × fx_rate`。手续费由 `fee` 和 `fee_coin` 单独表示。 合约 Rebase 调整仓位生成的系统成交也会出现在成交历史中，可通过 `order_id` 查询。

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
symbol | 请求参数 | string | 否 | 交易对  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
order_id | 请求参数 | integer(int64) | 否 | 按平台订单 ID 查询该订单的成交记录  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexTrade

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Optional |  | 用户ID  
transaction_id | string | Optional |  | 成交记录ID  
order_id | string | Optional |  | 订单ID  
text | string | Optional |  | 用户订单号  
symbol | string | Optional |  | 交易对  
exchange_type | string | Optional |  | 交易所。股票及 ETF 返回上市市场（US、HK、KR 或 JP）  
business_type | string | Optional |  | 业务类型。股票及 ETF 分别为 STOCK 和 ETF  
side | string | Optional |  | 买卖方向  
qty | string | Optional |  | 成交数量  
price | string | Optional |  | 成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
fx_rate | string | Optional |  | 该笔股票或 ETF 成交使用的结算汇率。以十进制字符串表示，数值为每单位上市市场计价币种折合的 USDT。部分历史成交可能缺少汇率  
fee | string | Optional |  | 手续费  
fee_coin | string | Optional |  | 手续费币种  
fee_rate | string | Optional |  | 手续费率  
match_role | string | Optional |  | 成交角色  
rpnl | string | Optional |  | 实现盈亏  
position_mode | string | Optional |  | 仓位模式  
position_side | string | Optional |  | 仓位方向  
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
    
    url = '/crossex/history_trades'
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
    url="/crossex/history_trades"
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
        "user_id": "3511316454450547",
        "transaction_id": "2049614605858560",
        "order_id": "2049614605857536",
        "text": "2049614605857536",
        "symbol": "BINANCE_FUTURE_ADA_USDT",
        "exchange_type": "BINANCE",
        "business_type": "FUTURE",
        "side": "SELL",
        "qty": "10",
        "price": "0.5597",
        "fee": "0.002798500000000000",
        "fee_coin": "USDT",
        "fee_rate": "0.0005",
        "match_role": "MAKER",
        "rpnl": "-0.001",
        "position_mode": "DUAL",
        "position_side": "LONG",
        "create_time": "1750941402661"
      },
      {
        "user_id": "3511316454450547",
        "transaction_id": "2069614605858560",
        "order_id": "2069614605857536",
        "text": "stock-buy-1",
        "symbol": "HK_STOCK_00700_USDT",
        "exchange_type": "HK",
        "business_type": "STOCK",
        "side": "BUY",
        "qty": "2",
        "price": "100",
        "fx_rate": "0.127",
        "fee": "0.0254",
        "fee_coin": "USDT",
        "fee_rate": "0.001",
        "match_role": "TAKER",
        "rpnl": "0",
        "position_mode": "SINGLE",
        "position_side": "NONE",
        "create_time": "1795392000000"
      }
    ]
    

##  查询账户资产变更历史🔒 需要认证

GET`/crossex/account_book`

GET `/crossex/account_book`

_查询账户资产变更历史_

限频：每10秒200次请求

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
page | 请求参数 | integer | 否 | 列表页数  
limit | 请求参数 | integer | 否 | 列表返回的最大数量，最大1000  
coin | 请求参数 | string | 否 | 指定币种名称查询  
statement_type | 请求参数 | string | 否 | 账单流水类型。过滤同返回数据  
from | 请求参数 | integer | 否 | 起始毫秒时间戳  
to | 请求参数 | integer | 否 | 终止毫秒时间戳  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexAccountBookRecord

类型 | 约束  
---|---  
object | required: ["user_id","business_id","statement_type","exchange_type","change","balance","create_time","id","coin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
id | string | Required |  | 账户变更记录ID  
user_id | string | Required |  | 用户ID  
business_id | string | Required |  | 业务ID。不同的 `statement_type` 时会有不同的含义。  
TRANSACTION: 对应订单 ID  
TRADING_FEE: 对应订单 ID  
LIQUIDATION_FEE: 对应强平订单 ID  
FUNDING_FEE: 对应仓位 ID 和资金费结算时间  
其他类型的为系统处理 ID，不作任何含义  
statement_type | string | Required |  | 账单流水类型  
`TRANSACTION` 成交  
`TRADING_FEE` 手续费  
`FUNDING_FEE` 合约资金费  
`LIQUIDATION_FEE` 强平费  
`TRANSFER_IN` 资金转入  
`TRANSFER_OUT` 资金转出  
`BANKRUPT_COMPENSATION` 穿仓补贴  
`AUTO_REPAY` 杠杆仓位自动还负债  
`INTEREST_ISOLATED` 利息流水  
`ACCOUNT_MODE_CHANGE` 账户模式切换资金变动流水  
`KRAKEN_CONVERSION` KRAKEN_USD负余额用其他保证金币种兑换  
`SECURITY_DIVIDEND` 股票或ETF分红派息  
`SECURITY_CORPORATE_ACTION` 股票或ETF拆合股  
`OTHER` 其他  
exchange_type | string | Required |  | 交易所  
coin | string | Required |  | 币种  
symbol | string | Optional |  | 币对  
change | string | Required |  | 变更金额（正数表示增加，负数表示减少）  
balance | string | Required |  | 变更后账户余额  
create_time | string | Required |  | 创建时间  
  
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
    
    url = '/crossex/account_book'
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
    url="/crossex/account_book"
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
        "id": "121",
        "user_id": "12345678",
        "business_id": "20818182821",
        "statement_type": "FUNDING_FEE",
        "exchange_type": "BINANCE",
        "coin": "USDT",
        "symbol": "BINANCE_FUTURE_BTC_USDT",
        "change": "-0.002",
        "balance": "81",
        "create_time": "1750941402661"
      }
    ]
    

##  查询币种折扣率🔒 需要认证

GET`/crossex/coin_discount_rate`

GET `/crossex/coin_discount_rate`

_查询币种折扣率_

Rate Limit: 200 requests per 10 seconds

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
coin | 请求参数 | string | 否 | 指定币种名称查询  
exchange_type | 请求参数 | string | 否 | OKX/GATE/BINANCE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

CrossexCoinDiscountRate

类型 | 约束  
---|---  
object | required: ["coin","exchange_type","tier","min_value","max_value","discount_rate"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
coin | string | Required |  | 币种  
exchange_type | string | Required |  | 交易所  
tier | string | Required |  | 等级  
min_value | string | Required |  | 价值最小值  
max_value | string | Required |  | 价值最大值  
discount_rate | string | Required |  | 折扣率  
  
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
    
    url = '/crossex/coin_discount_rate'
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
    url="/crossex/coin_discount_rate"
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
        "coin": "SOL",
        "exchange_type": "GATE",
        "tier": "1",
        "min_value": "0",
        "max_value": "10000",
        "discount_rate": "0.95"
      },
      {
        "coin": "SOL",
        "exchange_type": "GATE",
        "tier": "2",
        "min_value": "10000",
        "max_value": "20000",
        "discount_rate": "0.93"
      },
      {
        "coin": "SOL",
        "exchange_type": "GATE",
        "tier": "3",
        "min_value": "20000",
        "max_value": "30000",
        "discount_rate": "0.2"
      }
    ]
    

##  获取交易所ticker🔒 需要认证

GET`/crossex/market/tickers`

GET `/crossex/market/tickers`

_获取交易所ticker_

限频：每1秒1次请求

  * 无法直接传杠杆币对作为参数, 例如`GATE_MARGIN_BTC_USDT`是无效参数

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 币对列表，多个以逗号分隔  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
object | required: ["symbol","timestamp"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 币对  
last_price | string | Optional |  | 最新价  
open_24h | string | Optional |  | 24小时开盘价  
low_24h | string | Optional |  | 24小时最低价  
high_24h | string | Optional |  | 24小时最高价  
volume_24h_base | string | Optional |  | 最近24小时成交量，以基础货币为单位  
volume_24h_quote | string | Optional |  | 最近24小时成交量，以计价货币为单位  
mark_price | string | Optional |  | 标记价格  
index_price | string | Optional |  | 指数价格  
open_interest | string | Optional |  | 总持仓量  
open_interest_quote | string | Optional |  | 总持仓量(计价币种)  
timestamp | string | Required |  | 更新时间戳  
  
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
    
    url = '/crossex/market/tickers'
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
    url="/crossex/market/tickers"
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
        "symbol": "GATE_FUTURE_BTC_USDT",
        "last_price": "64052.4",
        "open_24h": "65144.7",
        "low_24h": "64375",
        "high_24h": "65734.8",
        "volume_24h_base": "31705",
        "volume_24h_quote": "2063128626",
        "mark_price": "65148.9",
        "index_price": "65174.38",
        "open_interest": "65568.2144",
        "open_interest_quote": "4271697043.12416",
        "timestamp": "1785168000000"
      },
      {
        "symbol": "GATE_SPOT_BTC_USDT",
        "last_price": "65179.4",
        "open_24h": "",
        "low_24h": "65744",
        "high_24h": "64410.9",
        "volume_24h_base": "3480.769758",
        "volume_24h_quote": "226794942.82361",
        "mark_price": "",
        "index_price": "",
        "open_interest": "",
        "open_interest_quote": "",
        "timestamp": "1785168000000"
      }
    ]
    

##  获取交易所合约资金费率信息🔒 需要认证

GET`/crossex/market/funding_info`

GET `/crossex/market/funding_info`

_获取交易所合约资金费率信息_

限频：每1秒1次请求

  * 针对`Deribit`, `funding_rate`是按8小时周期计算的当前实时利率

### 参数

参数名称 | 位置 | 类型 | 必选 | 描述  
---|---|---|---|---  
symbols | 请求参数 | string | 否 | 币对列表，多个以逗号分隔  
  
### 返回

返回状态码 | 含义 | 描述 | 格式  
---|---|---|---  
200 | [OK ](https://tools.ietf.org/html/rfc7231#section-6.3.1) | none | [Inline]  
  
### 返回格式

状态码 **200**

类型 | 约束  
---|---  
array |   
  
**items**

类型 | 约束  
---|---  
object | required: ["symbol","funding_rate","funding_interval","funding_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 币种  
funding_rate | string | Required |  | 资金费率  
funding_interval | string | Required |  | 资金费间隔时间(单位为秒)  
funding_time | string | Required |  | 下次资金费率时间(毫秒时间戳)  
  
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
    
    url = '/crossex/market/funding_info'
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
    url="/crossex/market/funding_info"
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
        "symbol": "BINANCE_FUTURE_BTC_USDT",
        "funding_rate": "0.00006537",
        "funding_time": "1785168000000",
        "funding_interval": "28800"
      },
      {
        "symbol": "OKX_FUTURE_BTC_USDT",
        "funding_rate": "0.0000543885374247",
        "funding_time": "1785168000000",
        "funding_interval": "28800"
      },
      {
        "symbol": "KRAKEN_FUTURE_BTC_USD",
        "funding_rate": "0.000011898754310345",
        "funding_time": "1785139200000",
        "funding_interval": "3600"
      },
      {
        "symbol": "GATE_FUTURE_BTC_USDT",
        "funding_rate": "0.0001",
        "funding_time": "1785168000000",
        "funding_interval": "28800"
      },
      {
        "symbol": "BYBIT_FUTURE_BTC_USDT",
        "funding_rate": "0.00008708",
        "funding_time": "1785168000000",
        "funding_interval": "28800"
      }
    ]
    

#  模型

##  CrossexOrder

CrossexOrder

类型 | 约束  
---|---  
object | required: ["user_id","order_id","text","state","symbol","side","type","exchange_type","attribute","executed_avg_price","executed_amount","executed_qty","time_in_force","price","quote_qty","qty","business_type","fee","fee_coin","reduce_only","leverage","last_executed_price","last_executed_qty","reason","position_side","last_executed_amount","update_time","create_time"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户 ID  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 客户自定义订单 ID  
state | string | Required |  | 订单状态：  
NEW：订单已通过校验，等待发送到交易所  
OPEN：订单已挂在交易所订单簿上  
PARTIALLY_FILLED：订单已部分成交  
FILLED：订单已完全成交  
FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因  
REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因  
CANCELLED: 订单被取消  
symbol | string | Required |  | 交易对唯一标识，示例：  
BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT  
side | string | Required |  | 方向（BUY 买入 / SELL 卖出）  
type | string | Required |  | 订单类型（LIMIT 限价 / MARKET 市价）  
attribute | string | Required |  | 订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。  
合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。  
如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）  
qty | string | Required |  | 基础货币下单数量  
quote_qty | string | Required |  | 报价币种下单数量  
price | string | Required |  | 订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
time_in_force | string | Required |  | 时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）  
executed_qty | string | Required |  | 已成交基础货币数量  
executed_amount | string | Required |  | 已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
executed_avg_price | string | Required |  | 已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
fee_coin | string | Required |  | 手续费币种  
fee | string | Required |  | 手续费金额  
reduce_only | string | Required |  | 是否仅减仓订单（"true" 或 "false"）  
leverage | string | Required |  | 订单杠杆倍数  
reason | string | Required |  | 订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`  
last_executed_qty | string | Required |  | 最新一次成交数量  
last_executed_price | string | Required |  | 最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
last_executed_amount | string | Required |  | 最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
position_side | string | Required |  | 仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
  
**user_id**

用户id

用户 ID

类型 | 约束  
---|---  
string |   
  
**order_id**

订单号

订单 ID

类型 | 约束  
---|---  
string |   
  
**text**

客户订单号

客户自定义订单 ID

类型 | 约束  
---|---  
string |   
  
**state**

订单状态

订单状态： NEW：订单已通过校验，等待发送到交易所 OPEN：订单已挂在交易所订单簿上 PARTIALLY_FILLED：订单已部分成交 FILLED：订单已完全成交 FAIL：CrossEx 内部校验未通过，请查看 reason 字段了解失败原因 REJECT：订单被交易所拒绝，请查看 reason 字段了解失败原因 CANCELLED: 订单被取消

类型 | 约束  
---|---  
string |   
  
**symbol**

交易对

交易对唯一标识，示例： BINANCE_SPOT_BTC_USDT、BINANCE_FUTURE_BTC_USDT

类型 | 约束  
---|---  
string |   
  
**side**

方向

方向（BUY 买入 / SELL 卖出）

类型 | 约束  
---|---  
string |   
  
**type**

类型

订单类型（LIMIT 限价 / MARKET 市价）

类型 | 约束  
---|---  
string |   
  
**attribute**

订单属性

订单属性（COMMON 普通单 / LIQ 强平接管单 / REDUCE 强平减仓单 / ADL 自动减仓 / SETTLEMENT 下架清算 / REBASE Rebase 系统订单）。 合约 Rebase 执行仓位转换时，系统生成一笔平掉原仓位的订单和一笔开立调整后仓位的订单。两笔订单的状态均为 FILLED，属性为 REBASE。 如果交易所规则仅支持平掉原仓位，系统不会自动开立新仓位。该平仓订单的状态为 FILLED，属性为 SETTLEMENT。

类型 | 约束  
---|---  
string |   
  
**exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / CONVERT 闪兑 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**qty**

基础货币数量

基础货币下单数量

类型 | 约束  
---|---  
string |   
  
**quote_qty**

报价币种数量

报价币种下单数量

类型 | 约束  
---|---  
string |   
  
**price**

价格

订单价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**time_in_force**

Time in force 策略

时效策略（默认 GTC，枚举值：GTC / IOC / FOK / POC / RPI）

类型 | 约束  
---|---  
string |   
  
**executed_qty**

已成交数量

已成交基础货币数量

类型 | 约束  
---|---  
string |   
  
**executed_amount**

已成交金额

已成交报价币种金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**executed_avg_price**

已成交均价

已成交均价。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**fee_coin**

手续费币种

手续费币种

类型 | 约束  
---|---  
string |   
  
**fee**

手续费

手续费金额

类型 | 约束  
---|---  
string |   
  
**reduce_only**

只减仓

是否仅减仓订单（"true" 或 "false"）

类型 | 约束  
---|---  
string |   
  
**leverage**

杠杆

订单杠杆倍数

类型 | 约束  
---|---  
string |   
  
**reason**

原因

订单失败或取消的原因。Rebase 系统订单会返回调整比例，例如 `POSITION_REBASE_RATIO=10`

类型 | 约束  
---|---  
string |   
  
**last_executed_qty**

最新已成交量

最新一次成交数量

类型 | 约束  
---|---  
string |   
  
**last_executed_price**

最新已成交价

最新一次成交价格。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**last_executed_amount**

最新已成交金额

最新一次成交金额。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）

类型 | 约束  
---|---  
string |   
  
**position_side**

仓位方向

仓位方向（NONE 单向持仓 / LONG 多仓 / SHORT 空仓）

类型 | 约束  
---|---  
string |   
  
**create_time**

创建时间

创建时间

类型 | 约束  
---|---  
string |   
  
**update_time**

更新时间

更新时间

类型 | 约束  
---|---  
string |   
      
    
    {
      "user_id": "string",
      "order_id": "string",
      "text": "string",
      "state": "string",
      "symbol": "string",
      "side": "string",
      "type": "string",
      "attribute": "string",
      "exchange_type": "string",
      "business_type": "string",
      "qty": "string",
      "quote_qty": "string",
      "price": "string",
      "time_in_force": "string",
      "executed_qty": "string",
      "executed_amount": "string",
      "executed_avg_price": "string",
      "fee_coin": "string",
      "fee": "string",
      "reduce_only": "string",
      "leverage": "string",
      "reason": "string",
      "last_executed_qty": "string",
      "last_executed_price": "string",
      "last_executed_amount": "string",
      "position_side": "string",
      "create_time": "string",
      "update_time": "string"
    }
    
    

##  CrossexAccountUpdateRequest

更改账户请求体

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_mode | string | Optional |  | 合约仓位模式（SINGLE/DUAL）  
account_mode | string | Optional |  | 账户模式（CROSS_EXCHANGE/ISOLATED_EXCHANGE，默认：CROSS_EXCHANGE）  
exchange_type | string | Optional |  | 交易所（BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER/CROSSEX，当账户模式为ISOLATED_EXCHANGE时，修改合约仓位模式必须指定交易所）  
      
    
    {
      "position_mode": "string",
      "account_mode": "string",
      "exchange_type": "string"
    }
    
    

##  CrossexConvertQuoteRequest

闪兑询价请求体

类型 | 约束  
---|---  
object | required: ["exchange_type","from_coin","to_coin","from_amount"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
exchange_type | string | Required |  | 交易所类型  
目前仅支持 BINANCE, OKX, GATE, BYBIT, HYPERLIQUID, KRAKEN, LIGHTER  
from_coin | string | Required |  | 卖出的资产  
to_coin | string | Required |  | 买入的资产名称  
OKX, GATE 只允许兑换成BTC, ETH, USDT  
BYBIT, BINANCE 只允许兑换成USDT  
HYPERLIQUID 只允许兑换成USDT, USDC  
KRAKEN 只允许兑换成USDT  
LIGHTER 只允许USDT与USDC互兑  
from_amount | string | Required |  | 卖出的资产数量  
      
    
    {
      "exchange_type": "string",
      "from_coin": "string",
      "to_coin": "string",
      "from_amount": "string"
    }
    
    

##  CrossexPositionRiskLimit

类型 | 约束  
---|---  
object | required: ["symbol","tiers"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 仓位交易对  
tiers | array | Required |  | 该仓位的风险限额档位列表  
  
**tiers**

该仓位的风险限额档位列表

类型 | 约束  
---|---  
array |   
  
**tiers / items**

类型 | 约束  
---|---  
CrossexPositionRiskLimitTier | required: ["min_risk_limit_value","max_risk_limit_value","quick_cal_amount","leverage_max","maintenance_rate","tier"]  
      
    
    {
      "symbol": "string",
      "tiers": [
        {
          "min_risk_limit_value": "string",
          "max_risk_limit_value": "string",
          "quick_cal_amount": "string",
          "leverage_max": "string",
          "maintenance_rate": "string",
          "tier": "string"
        }
      ]
    }
    
    

##  CrossexConvertOrderResponse

CrossexConvertOrderResponse

类型 | 约束  
---|---  
object | required: ["order_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单号  
text | string | Required |  | 订单号(无法自定义)  
      
    
    {
      "order_id": "string",
      "text": "string"
    }
    
    

##  CrossexLeverageRequest

更改杠杆请求体（合约/杠杆通用）

类型 | 约束  
---|---  
object | required: ["symbol","leverage"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 杠杆  
      
    
    {
      "symbol": "string",
      "leverage": "string"
    }
    
    

##  CrossexBatchCancelOrderResponse

CrossexBatchCancelOrderResponse

批量撤单请求处理结果

类型 | 约束  
---|---  
object | required: ["order_id","text","accepted","label","message"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | Required |  | 订单 ID  
text | string | Required |  | 用户创建订单时指定的自定义 ID  
accepted | string | Required |  | 是否受理成功，字符串 true 或 false  
label | string | Required |  | 受理失败时的错误标识，成功时为空  
message | string | Required |  | 受理失败时的错误信息，成功时为空  
      
    
    {
      "order_id": "string",
      "text": "string",
      "accepted": "string",
      "label": "string",
      "message": "string"
    }
    
    

##  CrossexMarginModeRequest

修改合约仓位保证金模式请求体

类型 | 约束  
---|---  
object | required: ["symbol","margin_mode"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | Hyperliquid合约交易币对  
margin_mode | string | Required | enum: ["CROSS","ISOLATED"] | 保证金模式（CROSS/ISOLATED）  
      
    
    {
      "symbol": "string",
      "margin_mode": "CROSS"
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
    
    

##  CrossexOrderUpdateRequest

改单请求体

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
qty | string | Optional |  | 修改后的数量。省略或传入 `"0"` 时沿用原数量  
price | string | Optional |  | 修改后的价格。省略或传入 `"0"` 时沿用原价格  
      
    
    {
      "qty": "string",
      "price": "string"
    }
    
    

##  CrossexClosePositionRequest

完全平仓请求体

类型 | 约束  
---|---  
object | required: ["symbol"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易币对  
1\. 支持杠杆交易币对, 如 BINANCE_MARGIN_SOL_USDT  
2\. 支持合约交易币对, 如 OKX_FUTURE_ETH_USDT  
position_side | string | Optional |  | 仓位方向  
1\. 针对杠杆仓位, 必须传递此参数  
2\. 针对合约仓位, 需要根据你的合约持仓方式选择性传递  
      
    
    {
      "symbol": "string",
      "position_side": "string"
    }
    
    

##  CrossexTransferResponse

CrossexTransferResponse

类型 | 约束  
---|---  
object | required: ["tx_id","text"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
tx_id | string | Required |  | 操作单号  
text | string | Required |  | 用户自定义订单号  
      
    
    {
      "tx_id": "string",
      "text": "string"
    }
    
    

##  Symbol

类型 | 约束  
---|---  
object | required: ["symbol","exchange_type","business_type","state","min_size","min_notional","lot_size","tick_size","max_num_orders","max_market_size","max_limit_size","contract_size","liquidation_fee","delist_time","tag"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对唯一标识，格式为 ExchangeType_BusinessType_Base_Counter。  
股票及ETF使用市场作为ExchangeType（US/HK/KR/JP），业务类型为STOCK或ETF，例如US_STOCK_AAPL_USDT、HK_STOCK_00700_USDT、US_ETF_SPY_USDT。  
exchange_type | string | Required |  | 交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）  
business_type | string | Required |  | 业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / STOCK 股票 / ETF 交易所交易基金）  
state | string | Required |  | 状态（live 在线 / suspend 暂停 / rebase 合约 Rebase 任务已开始）  
min_size | string | Required |  | 最小下单数量  
min_notional | string | Required |  | 最小下单价值  
lot_size | string | Required |  | 数量步长  
tick_size | string | Required |  | 价格步长  
max_num_orders | string | Required |  | 最大挂单数量  
max_market_size | string | Required |  | 市价单最大下单数量  
max_limit_size | string | Required |  | 限价单最大下单数量  
contract_size | string | Required |  | 合约乘数（已废弃，统一是量）  
liquidation_fee | string | Required |  | 清算费率  
delist_time | string | Required |  | 毫秒时间戳，0 表示正常未下架  
support_rpi | string | Optional |  | 是否支持rpi下单(true支持,false不支持)  
support_cross | string | Optional |  | 是否支持全仓下单(true支持,false不支持)  
tag | string | Required |  | 标签信息。Hyperliquid返回DEX信息；股票及ETF返回证券描述；其他业务返回空字符串  
  
**symbol**

交易对

交易对唯一标识，格式为 ExchangeType_BusinessType_Base_Counter。 股票及ETF使用市场作为ExchangeType（US/HK/KR/JP），业务类型为STOCK或ETF，例如US_STOCK_AAPL_USDT、HK_STOCK_00700_USDT、US_ETF_SPY_USDT。

类型 | 约束  
---|---  
string |   
  
**exchange_type**

交易所

交易所类型（BINANCE / OKX / GATE / BYBIT / KRAKEN / HYPERLIQUID / DERIBIT / LIGHTER / ASTER）；股票及ETF返回上市市场（US / HK / KR / JP）

类型 | 约束  
---|---  
string |   
  
**business_type**

业务类型

业务类型（SPOT 现货 / FUTURE 合约 / MARGIN 杠杆 / STOCK 股票 / ETF 交易所交易基金）

类型 | 约束  
---|---  
string |   
  
**state**

可用状态

状态（live 在线 / suspend 暂停 / rebase 合约 Rebase 任务已开始）

类型 | 约束  
---|---  
string |   
  
**min_size**

最小下单数量

最小下单数量

类型 | 约束  
---|---  
string |   
  
**min_notional**

最小下单价值

最小下单价值

类型 | 约束  
---|---  
string |   
  
**lot_size**

数量步长

数量步长

类型 | 约束  
---|---  
string |   
  
**tick_size**

价格步长

价格步长

类型 | 约束  
---|---  
string |   
  
**max_num_orders**

最大挂单数量

最大挂单数量

类型 | 约束  
---|---  
string |   
  
**max_market_size**

市价最大下单数量

市价单最大下单数量

类型 | 约束  
---|---  
string |   
  
**max_limit_size**

限价最大下单数量

限价单最大下单数量

类型 | 约束  
---|---  
string |   
  
**contract_size**

Contract Size

合约乘数（已废弃，统一是量）

类型 | 约束  
---|---  
string |   
  
**liquidation_fee**

清算费率

清算费率

类型 | 约束  
---|---  
string |   
  
**delist_time**

下架时间

毫秒时间戳，0 表示正常未下架

类型 | 约束  
---|---  
string |   
  
**support_rpi**

是否支持rpi下单

是否支持rpi下单(true支持,false不支持)

类型 | 约束  
---|---  
string |   
  
**support_cross**

是否支持全仓下单

是否支持全仓下单(true支持,false不支持)

类型 | 约束  
---|---  
string |   
  
**tag**

标签

标签信息。Hyperliquid返回DEX信息；股票及ETF返回证券描述；其他业务返回空字符串

类型 | 约束  
---|---  
string |   
      
    
    {
      "symbol": "string",
      "exchange_type": "string",
      "business_type": "string",
      "state": "string",
      "min_size": "string",
      "min_notional": "string",
      "lot_size": "string",
      "tick_size": "string",
      "max_num_orders": "string",
      "max_market_size": "string",
      "max_limit_size": "string",
      "contract_size": "string",
      "liquidation_fee": "string",
      "delist_time": "string",
      "support_rpi": "string",
      "support_cross": "string",
      "tag": "string"
    }
    
    

##  CrossexLeverageResponse

CrossexLeverageResponse

类型 | 约束  
---|---  
object | required: ["symbol","leverage"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 交易对  
leverage | string | Required |  | 请求修改的杠杆倍数  
      
    
    {
      "symbol": "string",
      "leverage": "string"
    }
    
    

##  CrossexIsolatedMarginRequest

增加或减少逐仓保证金请求体

类型 | 约束  
---|---  
object | required: ["symbol","margin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | Hyperliquid合约交易币对  
margin | string | Required |  | 保证金调整金额。正数为增加，负数为减少，超过两位小数时向零截断。追加金额折合 USDT 后不得超过账户可用保证金的 80%  
position_side | string | Optional | enum: ["NONE","LONG","SHORT"] | 仓位方向。单向持仓省略该字段时使用 NONE，双向持仓必须指定 LONG 或 SHORT  
      
    
    {
      "symbol": "string",
      "margin": "string",
      "position_side": "NONE"
    }
    
    

##  CrossexAccountUpdateResponse

CrossexAccountUpdateResponse

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
position_mode | string | Optional |  | 请求修改的合约仓位模式（SINGLE/DUAL）  
account_mode | string | Optional |  | 请求修改的账户模式（CROSS_EXCHANGE/ISOLATED_EXCHANGE，默认：CROSS_EXCHANGE）  
exchange_type | string | Optional |  | 请求修改的交易所（BINANCE/OKX/GATE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER/ASTER/CROSSEX，当账户模式为ISOLATED_EXCHANGE时，修改合约仓位模式必须指定交易所）  
      
    
    {
      "position_mode": "string",
      "account_mode": "string",
      "exchange_type": "string"
    }
    
    

##  CrossexPositionRiskLimitTier

类型 | 约束  
---|---  
object | required: ["min_risk_limit_value","max_risk_limit_value","quick_cal_amount","leverage_max","maintenance_rate","tier"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
min_risk_limit_value | string | Required |  | 档位的名义价值下限  
max_risk_limit_value | string | Required |  | 档位的名义价值上限  
quick_cal_amount | string | Required |  | 维持保证金速算扣除额  
leverage_max | string | Required |  | 档位允许的最大杠杆倍数  
maintenance_rate | string | Required |  | 档位的维持保证金率  
tier | string | Required |  | 档位编号  
      
    
    {
      "min_risk_limit_value": "string",
      "max_risk_limit_value": "string",
      "quick_cal_amount": "string",
      "leverage_max": "string",
      "maintenance_rate": "string",
      "tier": "string"
    }
    
    

##  CrossexIsolatedMarginResponse

CrossexIsolatedMarginResponse

类型 | 约束  
---|---  
object | required: ["symbol","margin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易币对  
margin | string | Required |  | 本次增加或减少的逐仓保证金  
position_side | string | Optional |  | 仓位方向（NONE/LONG/SHORT），单向持仓不传时默认为NONE  
      
    
    {
      "symbol": "string",
      "margin": "string",
      "position_side": "string"
    }
    
    

##  CrossexConvertQuoteResponse

CrossexConvertQuoteResponse

类型 | 约束  
---|---  
object | required: ["quote_id","valid_ms","from_coin","to_coin","from_amount","to_amount","price"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
quote_id | string | Required |  | 报价id  
valid_ms | string | Required |  | 有效时间（毫秒时间戳）  
from_coin | string | Required |  | 卖出的资产  
to_coin | string | Required |  | 买入的资产  
from_amount | string | Required |  | 卖出的资产数量  
to_amount | string | Required |  | 买入的资产数量  
price | string | Required |  | 报价价格  
      
    
    {
      "quote_id": "string",
      "valid_ms": "string",
      "from_coin": "string",
      "to_coin": "string",
      "from_amount": "string",
      "to_amount": "string",
      "price": "string"
    }
    
    

##  CrossexAccount

CrossexAccount

类型 | 约束  
---|---  
object | required: ["user_id","available_margin","margin_balance","initial_margin","maintenance_margin","initial_margin_rate","maintenance_margin_rate","position_mode","create_time","update_time","assets"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Required |  | 用户id  
available_margin | string | Required |  | 可用保证金  
margin_balance | string | Required |  | 保证金余额  
initial_margin | string | Required |  | 初始保证金  
maintenance_margin | string | Required |  | 维持保证金  
initial_margin_rate | string | Required |  | 初始保证金率  
maintenance_margin_rate | string | Required |  | 维持保证金率  
position_mode | string | Required |  | 合约仓位模式  
account_limit | string | Optional |  | 账户限额  
create_time | string | Required |  | 创建时间  
update_time | string | Required |  | 更新时间  
account_mode | string | Optional |  | 账户模式。CROSS_EXCHANGE：跨所模式。ISOLATED_EXCHANGE：分所模式  
exchange_type | string | Optional |  | 交易所类型。当account_mode为CROSS_EXCHANGE时，必为CROSSEX。否则则为其他交易所  
assets | array | Required |  | 资产列表，按交易所与币种维度返回各账户余额、保证金及盈亏明细  
  
**assets**

资产列表，按交易所与币种维度返回各账户余额、保证金及盈亏明细

类型 | 约束  
---|---  
array |   
  
**assets / items**

CrossexAccountAsset

类型 | 约束  
---|---  
object | required: ["borrowing_initial_margin","borrowing_maintenance_margin"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
user_id | string | Optional |  | 用户id  
coin | string | Optional |  | 币种  
exchange_type | string | Optional |  | 交易所  
price | string | Optional |  | 按 USDT 计价的资产估值价格。USDT 返回 `"1"`，其他币种优先使用指数价，缺少指数价时使用对应现货最新价  
balance | string | Optional |  | 余额  
upnl | string | Optional |  | 未结盈亏  
equity | string | Optional |  | 币种的保证金净资产权益  
futures_initial_margin | string | Optional |  | 币种的合约初始保证金, 合约结算币种（USDT/USDC/USD）会有此值  
futures_maintenance_margin | string | Optional |  | 币种的合约维持保证金, 合约结算币种（USDT/USDC/USD）会有此值  
borrowing_initial_margin | string | Required |  | 币种的杠杆交易初始保证金, 杠杆/合约结算币种（USDT/USDC/USD）会有此值  
borrowing_maintenance_margin | string | Required |  | 币种的杠杆交易维持保证金, 杠杆/合约结算币种（USDT/USDC/USD）会有此值  
available_balance | string | Optional |  | 可用余额  
liability | string | Optional |  | 币种负债, 仅（USDT/USDC/USD）会有值  
      
    
    {
      "user_id": "string",
      "available_margin": "string",
      "margin_balance": "string",
      "initial_margin": "string",
      "maintenance_margin": "string",
      "initial_margin_rate": "string",
      "maintenance_margin_rate": "string",
      "position_mode": "string",
      "account_limit": "string",
      "create_time": "string",
      "update_time": "string",
      "account_mode": "string",
      "exchange_type": "string",
      "assets": [
        {
          "user_id": "string",
          "coin": "string",
          "exchange_type": "string",
          "price": "string",
          "balance": "string",
          "upnl": "string",
          "equity": "string",
          "futures_initial_margin": "string",
          "futures_maintenance_margin": "string",
          "borrowing_initial_margin": "string",
          "borrowing_maintenance_margin": "string",
          "available_balance": "string",
          "liability": "string"
        }
      ]
    }
    
    

##  CrossexOrderRequest

下单请求体

类型 | 约束  
---|---  
object | required: ["symbol","side"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
text | string | Optional |  | 客户定义的订单ID，仅支持字母（a-z）、数字（0-9）、符号（-，_）  
symbol | string | Required |  | 唯一标识 Exchange_Business_Base_Counter  
示例：  
如果您想在BINANCE交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BINANCE_SPOT_ADA_USDT`;  
如果您想在OKX交易所上为ADA/USDT交易对下U本位永续合约订单，您可以使用这样的唯一标识符：`OKX_FUTURE_ADA_USDT`;  
如果您想在GATE交易所上为ADA/USDT交易对下现货杠杆订单，您可以使用这样的唯一标识符：`GATE_MARGIN_ADA_USDT`;  
如果您想在BYBIT交易所上为ADA/USDT交易对下现货订单，您可以使用这样的唯一标识符：`BYBIT_SPOT_ADA_USDT`;  
如果您想在KRAKEN交易所上为ADA/USD交易对下合约订单，您可以使用这样的唯一标识符：`KRAKEN_FUTURE_ADA_USD`;  
如果您想在HYPERLIQUID交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`HYPERLIQUID_FUTURE_ADA_USDC`;  
如果您想在DERIBIT交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`DERIBIT_FUTURE_ADA_USDC`;  
如果您想在LIGHTER交易所上为ADA/USDC交易对下合约订单，您可以使用这样的唯一标识符：`LIGHTER_FUTURE_ADA_USDC`;  
如果您想交易美股AAPL，可以使用这样的唯一标识符：`US_STOCK_AAPL_USDT`;  
如果您想交易港股00700，可以使用这样的唯一标识符：`HK_STOCK_00700_USDT`;  
如果您想交易美股ETF SPY，可以使用这样的唯一标识符：`US_ETF_SPY_USDT`;  
目前支持现货订单、U本位永续合约订单、现货杠杆订单、股票订单和ETF订单。BYBIT/DERIBIT暂不支持现货杠杆订单，KRAKEN、HYPERLIQUID、LIGHTER、ASTER暂不支持现货与杠杆订单；股票及ETF仅支持跨所账户模式  
side | string | Required | enum: ["BUY","SELL"] | BUY, SELL  
type | string | Optional | enum: ["LIMIT","MARKET"]  
default: "LIMIT" | 订单类型（默认`LIMIT`，支持类型列举：`LIMIT`、`MARKET`）  
time_in_force | string | Optional | enum: ["GTC","IOC","FOK","POC","RPI"]  
default: "GTC" | 默认GTC，支持类型枚举，`GTC`，`IOC`，`FOK`，`POC`, `RPI`  
`GTC`: GoodTillCancelled  
`IOC`: ImmediateOrCancelled  
`FOK`: FillOrKill  
`POC`: PendingOrCancelled or PostOnly  
`RPI`: RPI  
股票及ETF仅支持`GTC`  
Hyperliquid、Lighter 和 Aster 合约不支持 `FOK`  
qty | string | Optional |  | 订单数量（强制性，除非现货和杠杆市价买入；股票及ETF必须传qty）  
price | string | Optional |  | 限价订单价格（限价订单必须）。股票及ETF使用上市市场原生计价币种（USD/HKD/KRW/JPY）  
quote_qty | string | Optional |  | 订单报价数量，现货和杠杆市价买单必传；股票及ETF不支持quote_qty下单  
reduce_only | string | Optional | enum: ["true","false"] | 只减仓：`true`或者`false`  
position_side | string | Optional | enum: ["LONG","SHORT","NONE"] | 仓位方向：`NONE`, `LONG`, `SHORT`  
不传默认单向持仓`NONE`  
      
    
    {
      "text": "string",
      "symbol": "string",
      "side": "BUY",
      "type": "LIMIT",
      "time_in_force": "GTC",
      "qty": "string",
      "price": "string",
      "quote_qty": "string",
      "reduce_only": "true",
      "position_side": "LONG"
    }
    
    

##  CrossexTransferRequest

资金划转请求体

类型 | 约束  
---|---  
object | required: ["amount","from","coin","to"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
coin | string | Required |  | 币种  
amount | string | Required |  | 转账数量  
from | string | Required |  | 转出账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
to | string | Required |  | 转入账户: CROSSEX_BINANCE, CROSSEX_OKX, CROSSEX_GATE, CROSSEX_BYBIT, CROSSEX_KRAKEN, CROSSEX_HYPERLIQUID, CROSSEX_DERIBIT, CROSSEX_LIGHTER, CROSSEX_ASTER, CROSSEX_FUND, CROSSEX, SPOT  
text | string | Optional |  | 用户自定义id  
      
    
    {
      "coin": "string",
      "amount": "string",
      "from": "string",
      "to": "string",
      "text": "string"
    }
    
    

##  CrossexConvertOrderRequest

闪兑交易请求体

类型 | 约束  
---|---  
object | required: ["quote_id"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
quote_id | string | Required |  | 询价ID  
      
    
    {
      "quote_id": "string"
    }
    
    

##  CrossexMarginModeResponse

CrossexMarginModeResponse

类型 | 约束  
---|---  
object | required: ["symbol","margin_mode"]  
  
**属性**

名称 | 类型 | 必填 | 约束 | 描述  
---|---|---|---|---  
symbol | string | Required |  | 合约交易币对  
margin_mode | string | Required |  | 保证金模式（CROSS/ISOLATED）  
      
    
    {
      "symbol": "string",
      "margin_mode": "string"
    }
    
    

##  CrossexBatchCancelOrderRequest

CrossexBatchCancelOrderRequest

批量撤单

类型 | 约束  
---|---  
object |   
  
**属性**

名称 | 类型 | 当前对象内必填 | 约束 | 描述  
---|---|---|---|---  
order_id | string | 否 |  | 订单 ID，与 text 必传其一  
text | string | 否 |  | 用户创建订单时指定的自定义 ID，与 order_id 必传其一  
  
**anyOf[0]**

类型 | 约束  
---|---  
any | required: ["order_id"]  
  
**anyOf[1]**

类型 | 约束  
---|---  
any | required: ["text"]  
      
    
    {}