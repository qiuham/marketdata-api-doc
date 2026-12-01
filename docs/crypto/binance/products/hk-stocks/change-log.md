---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/change-log
api_type: Changelog
updated_at: 2026-12-01 18:40:30.710845
---

# Change Log

The latest update: 2026-12-01

## 2026-12-01

### New HK Stocks Trading module

- Added the HK Stocks Trading REST API under `/sapi/v1/equity-hk/*`:
  - Market Data: `GET /market/exchangeInfo`, `GET /market/tokenized-assets`, `GET /market/quote`,
    `GET /fx/rate`, `GET /market/depth` (L2, whitelist).
  - Trade: `POST /order/place`, `GET /order/preview`, `GET /order/max-quantity`,
    `POST /order/cancel`, `POST /order/cancel-all`, `GET /order/open-orders`, `GET /order/history`,
    `GET /order/detail`, `GET /trade/history`.
  - Tokenized: `POST /tokenized/mint`, `POST /tokenized/redeem`, `GET /tokenized/convert-status`,
    `GET /tokenized/history`.
  - Account: `POST /account/disclaimer`.
  - Streams: `POST /listenKey`, `POST /wss-token`.
- Market orders (`MARKET`) are not open yet and are rejected with `670472`.

---

# 更新日志

最新更新：2026-12-01

## 2026-12-01

### 新增港股交易模块

- 新增 `/sapi/v1/equity-hk/*` 港股交易 REST API：
  - 行情：`GET /market/exchangeInfo`、`GET /market/tokenized-assets`、`GET /market/quote`、`GET /fx/rate`、`GET /market/depth`（L2，白名单）。
  - 交易：`POST /order/place`、`GET /order/preview`、`GET /order/max-quantity`、`POST /order/cancel`、`POST /order/cancel-all`、`GET /order/open-orders`、`GET /order/history`、`GET /order/detail`、`GET /trade/history`。
  - 代币化：`POST /tokenized/mint`、`POST /tokenized/redeem`、`GET /tokenized/convert-status`、`GET /tokenized/history`。
  - 账户：`POST /account/disclaimer`。
  - 流：`POST /listenKey`、`POST /wss-token`。
- 市价单（`MARKET`）暂不开放，下单会被拒绝，返回 `670472`。