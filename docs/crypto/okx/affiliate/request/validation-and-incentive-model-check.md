---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#affiliate-request-validation-and-incentive-model-check
anchor_id: affiliate-request-validation-and-incentive-model-check
api_type: API
updated_at: 2026-12-11 19:01:39.597005
---

# Request validation and incentive model check

The following endpoints accept only the query parameters listed in their request parameter tables; any other query parameter is rejected as a parameter error instead of being ignored:  
  
  * `GET /api/v5/affiliate/performance/summary`
  * `GET /api/v5/affiliate/invitee/detail`
  * `GET /api/v5/affiliate/invitee/list`
  * `GET /api/v5/affiliate/link/list`

For these endpoints, the affiliate's incentive model is checked against the end of the queried data window rather than only the account's current model. A request is rejected when the account did not use the endpoint's incentive model (CPS or TVB) at that time, or when the model for that time cannot be determined.

The following time-parameter rules apply only to endpoints whose request parameter tables include `begin` and `end`: these parameters must be supplied together and can only be used with `periodType=custom` or when `periodType` is omitted. When `periodType` is omitted, supplying both selects `custom`, and omitting both selects `total`. Supplying only one is rejected as a parameter error. Passing `begin` or `end` together with any other explicit `periodType` is also rejected as a parameter error.

Calendar-day boundaries for preset windows use UTC+8. `last_7d` and `last_30d` end at the end of the previous day, and `last_month` ends at the end of the previous calendar month. Endpoints without time-window parameters check the incentive model at the current time.

The invitee relation endpoint is not subject to the parameter allowlist or the incentive model check described above.

---

# 请求校验与激励模式校验

以下接口仅接受各自请求参数表中列出的请求参数；传入任何其他请求参数将作为参数错误被拒绝，而不是被忽略：  
  
  * `GET /api/v5/affiliate/performance/summary`
  * `GET /api/v5/affiliate/invitee/detail`
  * `GET /api/v5/affiliate/invitee/list`
  * `GET /api/v5/affiliate/link/list`

对于上述接口，节点的激励模式按所查询数据窗口的结束时点校验，而不是仅按账户当前的激励模式。若账户在该时点未采用该接口对应的激励模式（CPS 或 TVB），或无法确定该时点的激励模式，请求将被拒绝。

以下时间参数规则仅适用于请求参数表中包含 `begin` 和 `end` 的接口：两者只能在 `periodType=custom` 或省略 `periodType` 时使用，且必须成对传入。省略 `periodType` 时，同时传入两者按 `custom` 处理，两者都不传按 `total` 处理；仅传入一个将作为参数错误被拒绝。显式传入其他 `periodType` 时若同时传入 `begin` 或 `end`，也将作为参数错误被拒绝。

预设窗口的自然日边界按 UTC+8 计算。`last_7d` 与 `last_30d` 截至前一日结束，`last_month` 截至上一自然月结束。没有时间窗口参数的接口按当前时点校验激励模式。

邀请关系查询接口不适用上述参数白名单与激励模式校验。