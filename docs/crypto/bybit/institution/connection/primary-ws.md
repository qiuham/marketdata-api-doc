---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/institution/connection/primary-ws
api_type: REST
updated_at: 2026-12-02 19:02:54.388601
---

# Primary WS Integration

The Primary WS is a dedicated hostname for institutional clients that routes trading traffic explicitly through Bybit's primary availability zone, AWS Tokyo [Availability Zone](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-availability-zones) ID `apne1-az4`. It gives you a simple, predictable way to reach the trading path without relying on automatic route selection, and helps avoid the extra network latency caused by cross-availability-zone traffic.

info

The Primary WS serves traffic only in `apne1-az4`. To benefit from it, your trading servers must run in `apne1-az4`; servers in other zones still incur cross-availability-zone latency. Availability Zone names such as `ap-northeast-1a` may map to different physical zones in different AWS accounts, so match by Availability Zone ID rather than by name.

The Primary WS is an additional connectivity option, offered alongside [MMGW](/docs/v5/institution/connection/mmgw) and [MMWS](/docs/v5/institution/connection/mmws). It does not replace the standard endpoints or your existing dedicated hostnames, and connectivity is unchanged for clients that do not use it.

Connection| Designed for  
---|---  
[MMGW](/docs/v5/institution/connection/mmgw)| Stable HTTP route for order-related REST requests  
[MMWS](/docs/v5/institution/connection/mmws)| Stable WebSocket route for private, trade, public, and SBE streams  
Primary WS| Low-latency route through the primary availability zone (`apne1-az4`)  
  
## Supported functions

The Primary WS supports the following functions:

Function| Scope  
---|---  
JSON Order Entry| [Websocket Trade](/docs/v5/websocket/trade/guideline)  
SBE Order Entry| [SBE Trade](/docs/v5/sbe/trade/order-entry)  
Fast Order push / acknowledgement| [Fast Order Response](/docs/v5/sbe/private/fast-order)  
Private order push| All topics under private stream  
Market data| SBE only. See [SBE Basic Information](/docs/v5/sbe/sbe-basic-info)  
  
Functions that are not listed above are not available through the Primary WS.

JSON market data not supported

From **10 December 2026 08:00 UTC** , the Primary WS no longer supports subscriptions through the WebSocket public stream (`/v5/public/*`) and supports only SBE market data. For JSON market data subscriptions through `/v5/public/*`, use a non-Primary WS. Migrate any affected subscriptions before this time to avoid service disruption.

Use the same authentication, request, and message formats as the standard V5 API. Bybit confirms the hostname and paths enabled for your account when your Primary WS is provisioned.

## Availability and failover

Client-managed failover

The Primary WS is designed for latency optimization, not for automatic multi-availability-zone high availability. If the primary availability zone (`apne1-az4`) becomes unavailable, Primary WS traffic is not automatically failed over. You are responsible for implementing your own failover strategy and switching to a secondary endpoint, such as the standard endpoint or your MMGW / MMWS hostname.

Before routing production traffic through the Primary WS:

  * Keep a secondary endpoint configured, whitelisted, and tested so that you can switch to it without a manual setup step.
  * Define how your system detects an outage, for example repeated connection failures, request timeouts, or missed ping/pong responses.
  * After switching, re-establish your sessions and subscriptions on the secondary endpoint, and reconcile order state with [Get Open & Closed Orders](/docs/v5/order/open-order) before you resume quoting.



## Primary WS Eligibility Requirements

Clients at **Pro 3 or above** can apply for access. We review eligibility quarterly and revoke access if a client's tier falls below Pro 3.

## Access setup

The Primary WS is available to eligible institutional clients. To apply, contact your Bybit Relationship Manager (RM).

The Primary WS uses your existing IP / CIDR whitelist.

After approval, Bybit will provide a dedicated Primary WS hostname for your account.

## Integration steps

  1. Apply for the Primary WS through your RM.
  2. Confirm that the source IP addresses or CIDR ranges you will connect from are whitelisted.
  3. For the supported trading functions, replace the hostname you currently use with the Primary WS hostname provided by Bybit. Keep the same paths.
  4. Keep the same request signing, authentication, ping/pong, reconnect, and error handling logic used by the standard V5 API.
  5. Configure and test failover to your secondary endpoint.
  6. Monitor your connection usage with [Get Institution Connection Limit](/docs/v5/institution/connection-limit). The Primary WS hostname is returned in `endpointDomain` together with your other dedicated hostnames.

---

# Primary WS 接入指南

Primary WS 是面向機構客戶的專屬 hostname，會將交易流量明確路由至 Bybit 的主可用區 (primary availability zone)，即 AWS 東京[可用區域](https://docs.aws.amazon.com/zh_tw/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-availability-zones) ID `apne1-az4`。它讓您無需依賴自動路由選擇，即可透過簡單、可預期的方式接入交易路徑，並有助於避免跨可用區流量帶來的額外網路延遲。

信息

Primary WS 僅在 `apne1-az4` 提供服務。您的交易伺服器需部署在 `apne1-az4` 才能從中受益；部署在其他可用區的伺服器仍會產生跨可用區延遲。可用區名稱 (例如 `ap-northeast-1a`) 在不同 AWS 帳戶中可能對應到不同的實體可用區，請以可用區 ID 進行比對。

Primary WS 是與 [MMGW](/docs/zh-TW/v5/institution/connection/mmgw) 和 [MMWS](/docs/zh-TW/v5/institution/connection/mmws) 並列提供的額外接入選項。它不會取代標準 endpoint 或您現有的專屬 hostname，未使用 Primary WS 的客戶，其連線行為維持不變。

接入方式| 設計用途  
---|---  
[MMGW](/docs/zh-TW/v5/institution/connection/mmgw)| 為訂單相關 REST 請求提供穩定的 HTTP 路由  
[MMWS](/docs/zh-TW/v5/institution/connection/mmws)| 為私有、交易、公共及 SBE 流提供穩定的 WebSocket 路由  
Primary WS| 經由主可用區 (`apne1-az4`) 的低延遲路由  
  
## 支援的功能

Primary WS 支援以下功能:

功能| 範圍  
---|---  
JSON Order Entry| [Websocket Trade](/docs/zh-TW/v5/websocket/trade/guideline)  
SBE Order Entry| [SBE Trade](/docs/zh-TW/v5/sbe/trade/order-entry)  
Fast Order 推送 / 回報| [快速訂單回報](/docs/zh-TW/v5/sbe/private/fast-order)  
私有訂單推送| 私有推送下所有頻道  
行情| 僅支援 SBE，請參考 [SBE 基本信息](/docs/zh-TW/v5/sbe/sbe-basic-info)  
  
上表未列出的功能無法透過 Primary WS 使用。

不支援 JSON 行情

自 **2026 年 12 月 10 日 08:00 UTC** 起，Primary WS 不再支援透過 WebSocket 公共流 (`/v5/public/*`) 訂閱，僅支援 SBE 行情。如需透過 `/v5/public/*` 訂閱 JSON 行情，請使用非 Primary 的連線。請在此時間前完成相關訂閱的遷移，以避免服務中斷。

請保持與標準 V5 API 相同的鑑權、請求與消息格式。Bybit 會在為您開通 Primary WS 時，確認您帳戶可用的 hostname 及路徑。

## 可用性與故障切換

由客戶自行處理故障切換

Primary WS 的設計重點是延遲優化，而不是自動的多可用區高可用。若主可用區 (`apne1-az4`) 不可用，Primary WS 的流量不會自動切換。您需要自行實現故障切換策略，並切換至備用 endpoint，例如標準 endpoint 或您的 MMGW / MMWS hostname。

在將生產流量路由至 Primary WS 之前:

  * 預先配置好備用 endpoint，並完成白名單配置與測試，確保切換時無需額外的手動配置步驟。
  * 定義系統判斷故障的方式，例如連續連線失敗、請求超時或 ping/pong 無回應。
  * 切換後，在備用 endpoint 上重新建立 session 與訂閱，並在恢復報價前透過[查詢實時和終態委託單](/docs/zh-TW/v5/order/open-order)核對訂單狀態。



## 准入資格

**Pro3 及以上** 的機構客戶可以申請。我們將會於每個季度審核客戶等級狀態，並根據結果決定是否繼續授予接入權限。

## 接入配置

Primary WS 面向符合資格的機構客戶開放。如需申請，請聯繫您的 Bybit 客戶經理 (RM)。

Primary WS 將沿用現有的 IP / CIDR 白名單。

審核通過後，Bybit 會為您的帳戶提供專屬 Primary WS hostname。

## 接入步驟

  1. 透過您的 RM 申請 Primary WS。
  2. 確認將用於連線的源 IP 位址或 CIDR 範圍已加入白名單。
  3. 對於支援的交易功能，將目前使用的 hostname 替換為 Bybit 提供的 Primary WS hostname，路徑保持不變。
  4. 保持與標準 V5 API 相同的請求簽名、鑑權、ping/pong、重連和錯誤處理邏輯。
  5. 配置並測試切換至備用 endpoint 的故障切換流程。
  6. 透過[查詢機構連線限制](/docs/zh-TW/v5/institution/connection-limit)監控連線使用情況。Primary WS hostname 會與您的其他專屬 hostname 一同在 `endpointDomain` 中返回。