---
exchange: bitget
source_url: https://www.bitget.com/docs/uta/update-preview
api_type: Guide
updated_at: 2026-12-11 19:04:02.125957
---

# Update Preview

## Spot Auto-Borrow: Parameter Combination Changed from `SPOT` + `autoBorrow` to `MARGIN`

**Effective date:** December 24, 2026

Interface:
- `/api/v3/trade/place-order`
- WebSocket place order channel (`place-order`)
- Trading interfaces such as order query, cancel order and order history
- WebSocket order channel

Changes:
- Orders placed with `category`=`SPOT` together with `autoBorrow`=`yes` will no longer be supported and will be rejected. To place auto-borrow orders, please use `category`=`MARGIN`.
- In the trading interfaces and WebSocket order channel above, the `category` of auto-borrow orders will be unified to `MARGIN`. Please pass `category`=`MARGIN` accordingly for query, cancel and other requests.

:::warning{title="Note"}
Please complete the adaptation before the effective date to avoid failed auto-borrow orders.
:::

---

# 更新预告

## 现货自动借币：入参组合由 `SPOT` + `autoBorrow` 调整为 `MARGIN`

**生效时间：2026年12月24日**<br/>

接口:<br/>
- `/api/v3/trade/place-order`<br/>
- WebSocket 下单频道（`place-order`）<br/>
- 订单查询、撤单、历史订单等交易接口<br/>
- WebSocket 订单频道<br/>

调整内容:<br/>
- 下单时将不再支持 `category`=`SPOT` 且 `autoBorrow`=`yes` 的组合，此类请求将被拒绝。如需自动借币下单，请统一使用 `category`=`MARGIN`<br/>
- 上述交易接口及 WebSocket 订单频道中，自动借币订单的 `category` 将统一为 `MARGIN`，查询、撤单等请求请同步传入 `category`=`MARGIN`<br/>

:::warning{title="注意"}
请在生效前完成适配，避免自动借币下单失败。
:::