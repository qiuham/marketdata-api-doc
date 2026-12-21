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
source_url: 'https://docs.polymarket.com/cn/api-reference/rate-limits'
updated_at: 2026-12-21
---

# 速率限制

> Polymarket API 的 HTTP 请求速率限制和 CLOB WebSocket 连接数限制。

Cloudflare 按 IP 地址统计滑动时间窗口内的 HTTP 请求数。超出限制的请求会排队等待。

> [!NOTE]
>
> CLOB
> 下单和取消请求还受到独立的[按签名者地址划分的令牌桶限制](https://docs.polymarket.com/cn/api-reference/trading-rate-limits.md)。

***

## 通用

| 端点 | 限制 |
| - | - |
| 通用速率限制 | 15,000 req / 10s |
| 健康检查（`/ok`） | 100 req / 10s |

***

## Gamma API

Base URL: `https://gamma-api.polymarket.com`

| 端点 | 限制 |
| - | - |
| 通用 | 4,000 req / 10s |
| `/events` | 500 req / 10s |
| `/markets` | 300 req / 10s |
| `/markets` + `/events` 列表 | 900 req / 10s |
| `/comments` | 200 req / 10s |
| `/tags` | 200 req / 10s |
| `/public-search` | 350 req / 10s |

***

## Data API

Base URL: `https://data-api.polymarket.com`

### v1

| 端点 | 限制 |
| - | - |
| 通用 | 1,000 req / 10s |
| `/trades` | 200 req / 10s |
| `/positions` | 150 req / 10s |
| `/closed-positions` | 150 req / 10s |
| 健康检查（`/ok`） | 100 req / 10s |

### v2

| 端点 | 限制 |
| - | - |
| 通用（所有 `/v2` 端点） | 800 req / 10s |
| `/v2/trades` | 300 req / 10s |
| `/v2/positions`、`/v2/positions/combos` | 200 req / 10s |
| `/v2/activity`、`/v2/activity/combos` | 200 req / 10s |
| `/v2/prices-history` | 200 req / 10s |
| `/v2/status` | 100 req / 10s |

***

## CLOB API

Base URL: `https://clob.polymarket.com`

### 通用

| 端点 | 限制 |
| - | - |
| 通用 | 9,000 req / 10s |
| `GET` balance allowance | 200 req / 10s |
| `UPDATE` balance allowance | 50 req / 10s |

### 市场数据

| 端点 | 限制 |
| - | - |
| `/book` | 1,500 req / 10s |
| `/books` | 500 req / 10s |
| `/price` | 1,500 req / 10s |
| `/prices` | 500 req / 10s |
| `/midpoint` | 1,500 req / 10s |
| `/midpoints` | 500 req / 10s |
| Market tick size | 200 req / 10s |

### 账本

| 端点 | 限制 |
| - | - |
| `/trades`, `/orders`, `/notifications`, `/order` | 900 req / 10s |
| `/data/orders` | 500 req / 10s |
| `/data/trades` | 500 req / 10s |
| `/notifications` | 125 req / 10s |

### 身份验证

| 端点 | 限制 |
| - | - |
| API key 端点 | 100 req / 10s |

### 奖励

| 端点 | 限制 |
| - | - |
| `GET /rewards/user/markets` | 200 req / 10s |
| `GET /rewards/markets/multi` | 200 req / 10s |
| `GET /rewards/markets/current` | 300 req / 10s |
| `GET /rebates/current` | 300 req / 10s |

### 交易

Cloudflare 对交易端点同时应用**突发**限制（允许短期峰值）和**持续**限制（较长期的平均值）。

| 端点 | 突发限制 | 持续限制 |
| - | - | - |
| `POST /order` | 5,000 req / 10s | 120,000 req / 10 min |
| `DELETE /order` | 5,000 req / 10s | 120,000 req / 10 min |
| `POST /orders` | 2,000 req / 10s | 21,000 req / 10 min |
| `DELETE /orders` | 2,000 req / 10s | 15,000 req / 10 min |
| `DELETE /cancel-all` | 250 req / 10s | 6,000 req / 10 min |
| `DELETE /cancel-market-orders` | 1,500 req / 10s | 21,000 req / 10 min |

### WebSocket 连接数

连接 `wss://ws-subscriptions-clob.polymarket.com` 时，并发连接数上限取决于频道路径。

| 频道路径 | 并发连接数上限 |
| - | - |
| `/ws/market`、`/ws/user` | 应用层不限制连接数 |
| `/beta/ws/market` | 每个 IP 地址 50 个 |
| `/beta/ws/user` | 每个 IP 地址 20 个，每个 API 密钥 10 个 |

v2 用户频道同时执行两项限制。通过同一 NAT 访问的客户端共享同一个公网 IP 地址的额度。

***

## Bridge API

Base URL: `https://bridge.polymarket.com`

| 端点 | 限制 |
| - | - |
| 通用 | 50 req / 10s |

***

## 其他

| 端点 | 限制 |
| - | - |
| Relayer `/submit` | 25 req / 1 min |
| User PNL API | 200 req / 10s |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
