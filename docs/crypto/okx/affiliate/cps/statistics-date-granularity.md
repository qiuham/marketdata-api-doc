---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#affiliate-cps-statistics-date-granularity
anchor_id: affiliate-cps-statistics-date-granularity
api_type: API
updated_at: 2026-12-23 19:03:36.698441
---

# CPS statistics date granularity

The following rules apply to the custom statistics windows of `GET /api/v5/affiliate/invitee/list` and `GET /api/v5/affiliate/performance/summary`:

  * `begin` and `end` are Unix timestamps in milliseconds. For statistics, the server extracts the calendar date of each timestamp in **UTC** and discards its time of day.
  * Statistics are selected by date, including both the start and end dates. These parameters do not support an arbitrary intraday trading or commission window. In particular, `end` is not an exclusive upper bound: midnight on the following UTC date selects that following date as well.
  * UTC is used to extract the requested date labels; this does not redefine the underlying business-day statistics as UTC-day statistics. Business-day aggregation and preset calendar-day windows remain based on UTC+8.

Examples of custom date selection (subject to the endpoint's time-range validation):

`begin` (UTC) | `end` (UTC) | Dates selected for statistics  
---|---|---  
`1796256000000` (`2026-12-03T00:00:00Z`) | `1796342399999` (`2026-12-03T23:59:59.999Z`) | `2026-12-03` only  
`1796292000000` (`2026-12-03T10:00:00Z`) | `1796295600000` (`2026-12-03T11:00:00Z`) | `2026-12-03` only, not the one-hour interval  
`1796256000000` (`2026-12-03T00:00:00Z`) | `1796342400000` (`2026-12-04T00:00:00Z`) | `2026-12-03` through `2026-12-04`, inclusive  
  
The invitee-list filters `joinTimeBegin` and `joinTimeEnd` are different: they filter the relationship-established timestamp, retain the supplied time-of-day boundaries, and do not define the statistics window. The UTC date extraction described here does not apply to them.

---

# CPS 统计日期粒度

以下规则适用于 `GET /api/v5/affiliate/invitee/list` 和 `GET /api/v5/affiliate/performance/summary` 的自定义统计窗口：

  * `begin` 与 `end` 使用 Unix 毫秒时间戳。统计查询会分别按 **UTC** 提取时间戳对应的日历日期，不保留时、分、秒及毫秒部分。
  * 统计数据按日期选取，包含起始日期和结束日期。不支持按任意日内时间段查询交易量或返佣。特别注意，`end` 不是不包含端点的上界：传入次日 UTC 零点会将次日也纳入选定统计日期范围。
  * UTC 用于提取请求的日期标签，不表示将底层业务日统计改为 UTC 自然日统计。业务日聚合和预设窗口的自然日边界仍使用 UTC+8。

自定义日期选取示例（请求仍须满足接口的时间范围校验）：

`begin`（UTC） | `end`（UTC） | 选定统计日期  
---|---|---  
`1796256000000`（`2026-12-03T00:00:00Z`） | `1796342399999`（`2026-12-03T23:59:59.999Z`） | 仅 `2026-12-03`  
`1796292000000`（`2026-12-03T10:00:00Z`） | `1796295600000`（`2026-12-03T11:00:00Z`） | 仅 `2026-12-03`，不是这一个小时内的数据  
`1796256000000`（`2026-12-03T00:00:00Z`） | `1796342400000`（`2026-12-04T00:00:00Z`） | `2026-12-03` 至 `2026-12-04`，包含首尾日期  
  
直客列表的 `joinTimeBegin` 与 `joinTimeEnd` 则用于筛选返佣关系建立时间，保留传入的日内时间边界，不决定统计窗口；上述 UTC 日期提取规则不适用于这两个筛选参数。