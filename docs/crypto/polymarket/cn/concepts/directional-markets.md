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
source_url: 'https://docs.polymarket.com/cn/concepts/directional-markets'
updated_at: 2026-12-21
---

# 定向市场

> 了解阈值如何判定，以及如何通过关联持仓取回抵押品

定向市场询问某个数值（例如比特币价格）最终是否达到或超过一个阈值。**定向事件**将针对同一数值、采用不同阈值的市场归在一起。每个阈值称为一条**线**（line）。

## 市场判定

假设一个事件询问 2026 年 12 月 31 日的比特币价格，设置了 \$100,000、\$110,000、\$120,000 和 \$130,000 四条线。如果比特币收于 \$115,000，前两个市场判定为 Yes，后两个市场判定为 No。

| 市场 | 判定结果 |
| - | - |
| \$100,000 或更高 | Yes |
| \$110,000 或更高 | Yes |
| \$120,000 或更高 | No |
| \$130,000 或更高 | No |

这些线将可能的数值划分为多个区间，每个区间称为一个**桶**（bucket）。这四条线形成五个桶：一个低于 \$100,000，三个位于相邻的线之间，一个为 \$130,000 或更高。最终数值恰好落在一个桶中。在本例中，\$115,000 落在从 \$110,000 到低于 \$120,000 的桶中。

## 返还抵押品

较低线的 Yes 持仓与较高线的 No 持仓相互关联。假设你持有 \$100,000 线的一份 Yes 和 \$120,000 线的一份 No。对于任何最终数值，至少有一份持仓可以获得兑付。

| 最终数值 | 获胜持仓 | 总兑付 |
| - | - | - |
| 低于 \$100,000 | No | 1 pUSD |
| \$100,000 至低于 \$120,000 | Yes 和 No | 2 pUSD |
| \$120,000 或更高 | Yes | 1 pUSD |

在事件判定前，你可以合并这对持仓，获得 1 pUSD 和两条线之间每个桶的一枚 Yes 代币。如果最终数值落在两条线之间，桶代币保留了额外的兑付。你也可以反向操作，支出 1 pUSD 和这些桶代币来重建这对持仓。

* [识别定向事件](https://docs.polymarket.com/cn/market-data/market-details.md#识别事件类型)
* [返还抵押品](https://docs.polymarket.com/cn/trading/positions/manage.md#返还抵押品)
* [重建阈值持仓](https://docs.polymarket.com/cn/trading/positions/manage.md#重建阈值持仓)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
