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
source_url: 'https://docs.polymarket.com/cn/changelog/predictions'
updated_at: 2026-12-17
---

# 预测市场更新日志

> 预测市场交易接口及集成方式的重要变更。

完整历史记录见[英文更新日志](https://docs.polymarket.com/changelog/predictions.md)。

**2026 年 12 月 9 日**

CLOB 更新：吃单延迟、订单簿哈希和 pUSD 授权

### 12 月 18 日：加密货币市场吃单延迟计划降至 100 毫秒

维护窗口为 2026 年 12 月 18 日 15:00 至 16:00 UTC。加密货币市场在 NEX 上线时沿用 150 毫秒的吃单延迟，计划在此窗口内降至 100 毫秒。其他市场的延迟保持不变。

### 12 月 29 日：订单簿哈希和 pUSD 授权

维护窗口为 2026 年 12 月 29 日 15:00 至 16:00 UTC。

#### 订单簿哈希将变为空字符串

从 12 月 14 日起，市场数据流提供序号。如果你依赖订单簿哈希检测更新是否遗漏，请在 12 月 29 日维护前改用序号。

> [tab] TypeScript
>
> 读取订单簿快照或 `priceChanges` 各项中的 `sequence`（如果存在）。

> [tab] Python
>
> 读取订单簿快照或 `price_changes` 各项中的 `sequence`（如果存在）。

> [tab] API
>
> 使用实时 `book` 消息以及 `price_changes` 各项中的 `epoch` 和 `seq`。12 月 29
> 日维护期间，两种消息都会保留 `hash` 字段，其值将变为 `""`。

如果漏掉更新，请参阅[同步本地订单簿](https://docs.polymarket.com/cn/market-data/realtime-data.md#同步本地订单簿)。

#### pUSD 只接受最大授权额度

NEX 上线时支持部分 pUSD 授权。从 12 月 29 日起，只有最大授权额度会被接受。即使部分授权足以覆盖订单，订单也会因授权额度不足而被拒绝。


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
