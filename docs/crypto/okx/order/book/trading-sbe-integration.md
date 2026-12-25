---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#order-book-trading-sbe-integration
anchor_id: order-book-trading-sbe-integration
api_type: API
updated_at: 2026-12-25 19:04:16.992790
---

# Integration

OKX Simple Binary Encoding (SBE) services cover market data, order entry, and private data in both production and demo trading. All three WebSocket services share the login, heartbeat, notice event, and message framing mechanisms below. Each service uses its own connection URL and XML schema.

Existing REST and JSON WebSocket APIs remain unaffected.

**WebSocket URLs and XML schemas**

Service | WebSocket URLs | XML schema  
---|---|---  
Market data | Production: `wss://ws.okx.com/ws/v5/public-sbe`  
Demo trading: `wss://wspap.okx.com/ws/v5/public-sbe` | [okx_sbe_1_0.xml](/docs-v5/log_en/xml/okx_sbe_1_0.xml)  
Order entry | Production: `wss://ws.okx.com/ws/v5/trade-sbe`  
Demo trading: `wss://wspap.okx.com/ws/v5/trade-sbe` | [okx_sbe_trade_order_entry_standard_3_0.xml](/docs-v5/log_en/xml/okx_sbe_trade_order_entry_standard_3_0.xml)  
Private data | Production: `wss://ws.okx.com/ws/v5/private-sbe`  
Demo trading: `wss://wspap.okx.com/ws/v5/private-sbe` | [okx_sbe_trade_private_orders_2_0.xml](/docs-v5/log_en/xml/okx_sbe_trade_private_orders_2_0.xml)  
[okx_sbe_trade_private_fills_1_1.xml](/docs-v5/log_en/xml/okx_sbe_trade_private_fills_1_1.xml)  
  
**Authentication**

  * To log in, transmit your API key and signature in the WebSocket connection header.  

    * The connection requests must contain the following headers:  

      * `OK-ACCESS-KEY` The API key as a String.  

      * `OK-ACCESS-SIGN` The Base64-encoded signature.  

      * `OK-ACCESS-TIMESTAMP` Unix Epoch time in seconds. e.g : `1751335333`  

      * `OK-ACCESS-PASSPHRASE` The passphrase you specified when creating the API key.  

    * The `OK-ACCESS-SIGN` header is generated as follows:  

      * Create a pre-hash string of timestamp + method + requestPath  

      * Prepare the SecretKey.  

      * Sign the pre-hash string with the SecretKey using the HMAC SHA256.  

      * Encode the signature in the Base64 format. Example: sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp + 'GET' + '/users/self/verify', SecretKey))  

      * Example of timestamp: const timestamp = '' + Date.now() / 1,000, e.g. 1704876947  

      * Method: always 'GET'.  

      * RequestPath : always '/users/self/verify'  

    * The response HTTP code of `101` indicates the successful login.  

    * The response HTTP code `401`, along with an error message in the response body, indicates a failed login. The error message will be in JSON fromat.  

    
    
    Login error message example
    {
        "msg": "Invalid apiKey",
        "code": "60005",
        "connId":"24a2aea3"
    }
    

**Heartbeat**

  * The WebSocket server will send a ping frame with opcode `9` every 20 seconds after receiving a pong frame.  

    * If the WebSocket server does not receive a pong frame back from the connection within 60 secondes, the connection will be disconnected.  

    * Upon receiving a ping, you must respond with a pong frame using opcode `10`, along with a copy of the ping‘s payload as soon as possible (payload will be a random numerical text like 11446744073709551615).  

    * Unsolicited pong frames are permitted but will not prevent disconnection. It is advisable that the payload for these pong frames be empty.  

**Notice event**

The market data, order entry, and private data WebSocket services all support JSON notice events (`event: notice`), sent as text frames with opcode `1`.
    
    
    Notice event example
    {
        "event": "notice",
        "code": "64008",
        "msg": "The connection will soon be closed for a service upgrade. Please reconnect.",
        "connId": "a4d3ae55"
    }
    

**Message format and encoding**

JSON control messages use text frames with opcode `1`, while SBE messages use binary frames with opcode `2`. Market and private data subscription requests and responses use JSON, while channel data uses SBE. Order entry requests and responses are encoded according to the order entry XML schema.

  * Prices and quantities will be encoded as exponential decimals, using a signed integer mantissa and signed exponent. For example, a mantissa of 123456 and a exponent of -4 represents 12.3456 (actual value = mantissa * 10 ^ exponent).  

  * The SBE protocol uses `instIdCode` , an integer is provided by [Get instruments](/docs-v5/en/#public-data-rest-api-get-instruments) to represent trading instruments. Users must map `instIdCode` to `instId`, noting that `instIdCode` will change if a trading symbol is relisted, but `instIdCode` remains unchanged when `instId` is renamed.  

Refer to the XML schema for each service for complete message layouts and field definitions.

**Connection rate limit**

The `/ws/v5/trade-sbe` and `/ws/v5/private-sbe` WebSocket services share a connection rate limit of **500 connection requests per 5 minutes per IP**.

**Upgrade**

The following XML schema upgrade rules apply to the market data, order entry, and private data services.

  * In general, only compatible upgrades are made, such as adding a new field. In these cases, the XML schema ID remains unchanged, while the schema version is incremented.
  * If a breaking change is needed, a new XML schema with a new schema ID will be released at least 1–2 months in advance. Before the end of the transition period, you’ll need to support both the old and new schemas, based on their schema ID and version.

---

# 接入说明

欧易的简单二进制编码（Simple Binary Encoding，SBE）服务涵盖行情数据、交易及私有数据，生产环境和模拟交易环境均已支持。三个 WebSocket 服务共用以下登录、心跳、通知事件和消息帧机制，各服务使用独立的连接地址和 XML 模板。

现有 REST API 和 JSON WebSocket API 不受影响。

**WebSocket 地址与 XML 模板**

服务 | WebSocket 地址 | XML 模板  
---|---|---  
行情 | 生产环境: `wss://ws.okx.com/ws/v5/public-sbe`  
模拟交易环境: `wss://wspap.okx.com/ws/v5/public-sbe` | [okx_sbe_1_0.xml](/docs-v5/log_zh/xml/okx_sbe_1_0.xml)  
交易 | 生产环境: `wss://ws.okx.com/ws/v5/trade-sbe`  
模拟交易环境: `wss://wspap.okx.com/ws/v5/trade-sbe` | [okx_sbe_trade_order_entry_standard_3_0.xml](/docs-v5/log_zh/xml/okx_sbe_trade_order_entry_standard_3_0.xml)  
私有数据 | 生产环境: `wss://ws.okx.com/ws/v5/private-sbe`  
模拟交易环境: `wss://wspap.okx.com/ws/v5/private-sbe` | [okx_sbe_trade_private_orders_2_0.xml](/docs-v5/log_zh/xml/okx_sbe_trade_private_orders_2_0.xml)  
[okx_sbe_trade_private_fills_1_1.xml](/docs-v5/log_zh/xml/okx_sbe_trade_private_fills_1_1.xml)  
  
**登录鉴权**

  * 需在 WebSocket 连接请求头中添加 API key 和 签名进行登录：  

    * 连接请求必须包含以下内容：  

      * `OK-ACCESS-KEY`：API 密钥，字符串格式。  

      * `OK-ACCESS-SIGN`：Base64 编码的签名。  

      * `OK-ACCESS-TIMESTAMP`：Unix Epoch 时间（秒），例如：`1751335333`。  

      * `OK-ACCESS-PASSPHRASE`：创建 API 密钥时指定的 Passphrase。  

    * `OK-ACCESS-SIGN` 头的生成方式如下：  

      * 准备签名前字符串：`timestamp + method + requestPath`  

      * 准备 SecretKey。  

      * 使用 HMAC SHA256 算法对签名前字符串进行签名。  

      * 将签名编码为 Base64 格式。例如：sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp + 'GET' + '/users/self/verify', SecretKey))  

      * `timestamp` 示例：const timestamp = '' + Date.now() / 1,000，例如 `1704876947`。  

      * `method`：始终为 'GET'。  

      * `requestPath`：始终为 '/users/self/verify'。  

    * HTTP 响应状态码 `101` 表示登录成功。  

    * HTTP 响应状态代码 `401` 表示登录失败，响应体中会包含报错消息，报错消息采用 JSON 格式。  

    
    
    登录报错示例：
    {
        "msg": "Invalid apiKey",
        "code": "60005"
        "connId":"24a2aea3"
    }
    

**心跳**

  * 服务端在收到 pong 帧 20 秒后会发送一次操作码为 `9` 的 ping 帧。  

    * 如果 WebSocket 服务器在 60 秒内未收到 pong 帧，连接将自动断开。  

    * 收到 ping 帧后，需尽快以 opcode `10` 的 pong 帧响应，并复制 ping 帧的 `payload`（`payload`为随机数字文本，如 11446744073709551615）。  

    * 允许发送未经请求的 pong 帧，但无法阻止断开连接。建议这些 pong 帧的 `payload` 为空。  

**通知事件**

行情、交易和私有数据三个 WebSocket 服务均支持 JSON 格式的通知事件（`event: notice`），使用 opcode 为 `1` 的文本帧发送。
    
    
    通知事件示例
    {
        "event": "notice",
        "code": "64008",
        "msg": "The connection will soon be closed for a service upgrade. Please reconnect.",
        "connId": "a4d3ae55"
    }
    

**消息格式与编码**

JSON 控制消息使用 opcode 为 `1` 的文本帧，SBE 消息使用 opcode 为 `2` 的二进制帧。行情和私有数据的订阅请求及响应使用 JSON，频道数据使用 SBE 编码。交易请求及响应按交易 XML 模板编码。

  * 价格和数量将会使用尾数和指数来表示。例如，尾数为 123456，指数为 -4，表示 12.3456（实际值 = 尾数 * 10 ^ 指数）。  

  * [获取交易产品基础信息](/docs-v5/zh/#public-data-rest-api-get-instruments) 接口提供整数类型的 `instIdCode` 字段，SBE 协议使用该字段代表交易产品，用户需要将 `instIdCode` 映射为 `instId`. 请注意 `instIdCode` 在交易产品重新上币时会发生改变，然而，`instIdCode` 在 `instId` 重命名时保持不变。  

完整的消息结构及字段定义请参考各服务的 XML 模板。

**连接频率限制**

`/ws/v5/trade-sbe` 和 `/ws/v5/private-sbe` 两个 WebSocket 服务共享连接频率限制：**每个 IP 每 5 分钟最多发起 500 次连接请求** 。

**升级**

以下 XML 模板升级规则适用于行情、交易和私有数据服务。

  * 通常情况下，升级是兼容的（例如新增一个字段）。这种情况下，XML schema ID 不会变化，但 schema version 会增加。
  * 如果涉及不兼容的变更，则会至少提前 1–2 个月发布新的 XML schema（使用新的 schema ID）。在过渡期结束前，你需要做好同时使用新旧 XML schema 处理数据的准备（基于他们的 schema ID 和 version）。