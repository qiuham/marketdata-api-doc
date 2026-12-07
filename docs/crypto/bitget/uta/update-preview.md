---
exchange: bitget
source_url: https://www.bitget.com/docs/uta/update-preview
api_type: Guide
updated_at: 2026-12-07 19:05:11.231709
---

# Update Preview

## books50 Depth Channel: Incremental Push

**Live date:** December 1, 2026

Interface:
- WebSocket `books50` depth channel (JSON)
- WebSocket SBE Depth50 channel (`books50`, templateId=1001)

Changes:
- The `books50` channel will change from full snapshot on every push to incremental push: the first push after subscription is a full `snapshot`, and all subsequent pushes are incremental `update`s. This applies to both the JSON text-frame channel and the SBE binary channel.
- The `pseq` push parameter will also have a value for the `books50` channel (previously only for the `books` channel), and can be used to determine whether there has been packet loss.
- On the SBE side, the schema version will be raised to `5`, and the `Depth50` message (templateId=1001) will carry two additional fields: `depthAction` (`0` = `snapshot`, `1` = `update`) to distinguish the two frame types explicitly, and `pseq` for packet-loss detection.
- Currently effective in **demo trading**.

---

# 更新预告

## books50 深度频道：改为增量推送

**上线时间：2026年12月1日**<br/>

接口:<br/>
- WebSocket `books50` 深度频道（JSON）<br/>
- WebSocket SBE Depth50 频道（`books50`，templateId=1001）<br/>

调整内容:<br/>
- `books50` 频道将由「每次推送全量快照」改为**增量推送**：订阅后首次推送全量 `snapshot`，后续推送增量 `update`。JSON 文本帧频道与 SBE 二进制频道均适用<br/>
- 推送参数 `pseq` 在 `books50` 频道同样有值（此前仅 `books` 频道有值），可用于判断是否丢包<br/>
- SBE 侧 Schema 版本将升至 `5`，`Depth50` 消息（templateId=1001）新增两个字段：`depthAction`（`0` = `snapshot`，`1` = `update`）用于显式区分两类帧，以及 `pseq` 用于丢包检测<br/>
- 目前**模拟盘已生效**<br/>