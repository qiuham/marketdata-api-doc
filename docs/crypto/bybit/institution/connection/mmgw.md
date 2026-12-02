---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/institution/connection/mmgw
api_type: REST
updated_at: 2026-12-02 19:02:54.291816
---

# MMGW Integration

info

New applications for dedicated HTTP hostnames for REST API access have been **suspended** since October 2025.

The Market Maker Gateway (MMGW) is a dedicated HTTP access path for market makers and institutional clients making REST API requests. MMGW bypasses the CDN and therefore operates outside the CDN-layer per-IP rate limits enforced on `api.bybit.com`. End-to-end latency through MMGW can still match or exceed that of `api.bybit.com`.

## Supported paths

MMGW supports the following V5 HTTP API paths:

Type| Path  
---|---  
Order APIs| `/v5/order/*`  
Position APIs| `/v5/position/*`  
Execution list| `/v5/execution/list`  
Account| `/v5/account/wallet-balance`  
Account| `/v5/account/withdrawal;`  
Asset| `/v5/asset/transfer/query-account-coins-balance`  
Asset| `/v5/asset/transfer/query-account-coin-balance`  
Asset| `/v5/asset/withdraw/withdrawable-amount`  
RFQ| `/v5/rfq/*`  
  
Use the dedicated hostname provided by Bybit with the same HTTP path structure:
    
    
    https://{MMGW hostname}/v5/order/create  
    https://{MMGW hostname}/v5/order/amend  
    https://{MMGW hostname}/v5/execution/list  
    

For paths that are not supported by MMGW, continue to use the `api.bybit.com`.

## Integration steps

  1. Confirm that your traffic uses only the MMGW-supported paths listed above.
  2. Make sure the IP has been whitelisted.
  3. Replace the `api.bybit.com` with the dedicated MMGW hostname for supported endpoints.
  4. Keep the same request signing, timestamp, receive window, retry, and error handling logic used by the standard V5 REST API.
  5. Route unsupported endpoints through `api.bybit.com`.



## Operational notes

  * MMGW is a stability-focused access path, not a guaranteed latency shortcut.
  * Do not share the assigned MMGW hostnames outside your approved infrastructure.
  * If your source IP changes, update the whitelist before routing production traffic through the dedicated hostname.
  * Keep fallback routing available for unsupported API paths.

---

# MMGW 接入指南

信息

從2025年10月起，新申請者不再提供MMGW域名的接入。

Market Maker Gateway (MMGW) 是面向做市商與機構客戶的專屬 HTTP 接入路徑，用於發送與訂單相關的 Rest API 請求。它為延遲敏感的交易流程提供穩定路由，並降低對 `api.bybit.com` 的依賴。

經過MMGW域名發送的api請求是不經過CDN的，因此不存在 `api.bybit.com` 規定IP速率限制。

MMGW 的設計重點是路由品質與連線穩定性。MMGW 並不保證相較標準的 api.bybit.com 具備絕對延遲優勢。

## 支援路徑

MMGW 支援以下 V5 HTTP API 路徑:

類型| 路徑  
---|---  
訂單 API| `/v5/order/*`  
倉位 API| `/v5/position/*`  
成交列表| `/v5/execution/list`  
帳戶| `/v5/account/wallet-balance`  
帳戶| `/v5/account/withdrawal;`  
資產| `/v5/asset/transfer/query-account-coins-balance`  
資產| `/v5/asset/transfer/query-account-coin-balance`  
資產| `/v5/asset/withdraw/withdrawable-amount`  
RFQ| `/v5/rfq/*`  
  
使用 Bybit 提供的專屬 hostname，並保持相同的 HTTP 路徑結構:
    
    
    https://{MMGW hostname}/v5/order/create  
    https://{MMGW hostname}/v5/order/amend  
    https://{MMGW hostname}/v5/execution/list  
    

對於 MMGW 不支援的 API，請繼續使用標準的 api.bybit.com。

## 接入步驟

  1. 確認您的流量只使用上方列出的 MMGW 支援路徑。
  2. 將源 IP 已經加入到白名單配置。
  3. 將支援 endpoint 的 api.bybit.com 替換為專屬 MMGW hostname。
  4. 保持與標準 V5 REST API 相同的請求簽名、timestamp、receive window、重試和錯誤處理邏輯。
  5. 將不支援的 endpoint 路由至 `api.bybit.com`。
  6. 遷移後監控超時率、session 穩定性以及路由一致性。



## 運維注意事項

  * MMGW 是以穩定性為重點的接入路徑，並不是保證低延遲的捷徑。
  * 不要在已批准的基礎設施之外分享已分配的 MMGW hostname。
  * 若源 IP 發生變更，請先更新白名單，再將生產流量路由到專屬 hostname。
  * 請為不支援的 API 路徑保留備用路由。