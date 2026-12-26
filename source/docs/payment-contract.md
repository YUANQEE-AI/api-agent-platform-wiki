# 在线充值、退款、发票与对账契约

本章定义“用渠道资金换取平台余额”及其后处理的平台契约：在线充值、退款、税务发票和资金对账。它同时服务自助充值的 2C 应用和需要人工审核的企业账户。

渠道只负责收付款。平台余额只由 Blnk 记账。Lago 只负责服务计价与账单。税务发票由发票服务商开具，平台保存发票档案。Platform Core 负责订单、状态机、幂等、审计和对账编排，不自行记账。

## 事实来源

| 环节 | 唯一事实来源 | 禁止承担 |
| --- | --- | --- |
| 收款、退款 | 微信支付、支付宝等渠道 | 渠道回执不能直接修改平台余额 |
| 余额、冻结、扣款 | Blnk 钱包与交易流水 | Blnk 不保存渠道证书和商品语义 |
| 服务计价与账单 | Lago 指标、套餐、账单 | Lago 账单不是税务发票 |
| 税务发票 | 发票服务商，平台保存档案 | 开票不改变资金状态 |
| 订单、状态、审计、对账 | Platform Core | Platform Core 不替代上述任一账本 |

## 不变量

1. 订单金额在创建时固定。通知、查单和对账都不能改写它；金额不一致只能进入 `review_required`。
2. 入账只由 Blnk 交易成功表示。渠道返回支付成功，只把订单推进到 `paid`。
3. 一个渠道交易只能入账一次，唯一键为 `channel + transaction_id`。
4. 退款累计金额不得超过该充值单的已入账金额，且必须先占用余额再请求渠道；渠道失败必须释放占用。
5. 开票金额只按已结算消费汇总，不含未消费的充值余额。退款前必须完成红冲，或确认该笔消费未开票。
6. 金额一律使用人民币分整数 `cents`。时间为 RFC 3339 UTC。资金账期日切使用 `Asia/Shanghai`。
7. 浏览器不持有渠道密钥、平台 API Key 或 Blnk 凭证。支付参数由后端签发，前端只渲染二维码或跳转地址。

## 对象

| 对象 | 标识 | 语义 |
| --- | --- | --- |
| `topup_order` | `topup_id` | 一次充值意图，固定账户、渠道、金额、币种和幂等键 |
| `channel_trade` | `channel + transaction_id` | 渠道侧交易事实的本地只读副本，含金额、状态和原始报文摘要 |
| `refund` | `refund_id` | 针对某笔充值单的原路退回，支持部分退款 |
| `invoice` | `invoice_id` | 一个账户在一个账期的开票申请与档案 |
| `invoice_line` | `invoice_line_id` | 发票行，引用被结算的 `charge_id` |
| `reconciliation_run` | `reconciliation_run_id` | 一次对账执行，固定渠道、账期和数据快照 |
| `reconciliation_report` | `reconciliation_report_id` | 对账结果与四栏核对明细，关闭后不可修改 |
| `payment_config` | `channel` | 商户号、证书序列号、有效期、开关和限额，密钥只存本地环境变量 |

`channel_trade` 只能由通知验签、主动查单或渠道对账单写入。三者指向同一 `transaction_id` 时必须合并为一条记录，冲突字段保留原值并产生审计事件。

## 金额与限额

| 项 | 默认值 | 可配置 | 越界行为 |
| --- | --- | --- | --- |
| 单笔充值下限 | 100 分 | 是 | `422 amount_below_minimum` |
| 单笔充值上限 | 500000 分 | 是 | `422 amount_above_maximum` |
| 单账户日累计充值 | 2000000 分 | 是 | `409 amount_daily_limit` |
| 订单有效期 | 900 秒 | 是 | 1 到 3600 秒，超范围 `422` |
| 退款免复核阈值 | 50000 分 | 是 | 超过阈值需要第二名财务复核 |
| 对账账期 | T+1 | 否 | `Asia/Shanghai` 00:00 日切 |

限额按账户和渠道分别计算，跨渠道不合并。限额变更属于 `payment_config` 变更，须留审计，不回写历史订单。

## 状态机

### 充值单

| 状态 | 含义 | 允许的下一步 | 终态 |
| --- | --- | --- | --- |
| `created` | 订单已落库，尚未取得支付参数 | `channel_pending`、`closed` | 否 |
| `channel_pending` | 已签发二维码或跳转地址，等待用户支付 | `paid`、`expired`、`closed` | 否 |
| `paid` | 渠道确认收款，尚未入账 | `crediting`、`review_required` | 否 |
| `crediting` | 已向 Blnk 发起入账 | `credited`、`review_required` | 否 |
| `credited` | 入账成功，余额可用 | — | 是 |
| `closed` | 用户或运营在支付前关闭 | — | 是 |
| `expired` | 超过有效期未支付 | — | 是 |
| `review_required` | 金额、商户、重复交易或入账失败需人工核实 | `crediting`、`closed` | 否 |

同一账户同一渠道同时只允许一个未终结订单。重复创建返回 `409 topup_in_progress` 并给出原 `topup_id`。

![充值单状态机](images/payment-topup.svg)

### 退款

| 状态 | 含义 | 允许的下一步 | 终态 |
| --- | --- | --- | --- |
| `requested` | 已提交申请，待审批 | `approved`、`rejected` | 否 |
| `approved` | 审批通过，等待执行 | `executing` | 否 |
| `executing` | 已冻结余额并请求渠道 | `succeeded`、`failed`、`review_required` | 否 |
| `succeeded` | 渠道退款成功且已记反向交易 | — | 是 |
| `rejected` | 审批拒绝 | — | 是 |
| `failed` | 渠道拒绝或超期，已解冻 | `requested`、`review_required` | 否 |
| `review_required` | 金额或回执异常，需人工核实 | `executing`、`rejected` | 否 |

退款单固定引用 `topup_id`、渠道、金额和原因。审批人与申请人不能相同。超过阈值或走人工转账渠道时，需要第二名财务复核。`failed` 后重新申请必须新建 `refund_id`，不复用原单。

![退款状态机](images/payment-refund.svg)

### 税务发票

| 状态 | 含义 | 允许的下一步 | 终态 |
| --- | --- | --- | --- |
| `requested` | 已提交，待审核 | `reviewing`、`rejected` | 否 |
| `reviewing` | 财务核对可开金额与发票行 | `issuing`、`rejected` | 否 |
| `issuing` | 已提交服务商开具 | `issued`、`failed` | 否 |
| `issued` | 已开具，待交付 | `delivered`、`red_flushing` | 否 |
| `delivered` | 已交付且可下载 | — | 是 |
| `rejected` | 审核拒绝 | — | 是 |
| `failed` | 开具失败，可修正后重提 | `issuing`、`rejected` | 否 |
| `red_flushing` | 红冲进行中 | `red_flushed` | 否 |
| `red_flushed` | 已红冲，原发票作废 | — | 是 |

`issuing` 超时先查询服务商结果，不重复开具。`red_flushed` 之后才能对同笔消费重新开票，且必须新建 `invoice_id`。

![发票状态机](images/payment-invoice.svg)

### 对账执行状态

```text
run:    started → collecting → comparing → closed | failed
report: balanced | discrepancy | review_pending → closed
```

`closed` 的报告不可修改。发现差异时新增差异明细和处置记录，不重写历史报告。

## 渠道适配器

每个渠道实现同一组操作，由 Platform Core 调用，不对外暴露。

| 操作 | 输入 | 输出 | 失败语义 |
| --- | --- | --- | --- |
| `initialize(config)` | 商户号、应用标识、证书序列号、回调地址 | 就绪状态 | 配置无效返回 `channel_config_invalid`，不落库 |
| `create(order)` | `out_trade_no`、`amount_cents`、`subject`、`expires_at` | 二维码或跳转地址、渠道预单号 | 渠道拒绝返回 `channel_rejected`；网络失败可用同一 `out_trade_no` 重试 |
| `query(out_trade_no)` | 商户订单号 | 渠道状态、`transaction_id`、实收金额 | 查不到返回 `not_found`，不能推断失败 |
| `close(out_trade_no)` | 商户订单号 | 关闭结果 | 已支付订单不能关闭，返回 `state_conflict` |
| `verify_notification(headers, body)` | 原始请求头和密文 | 明文事件、签名结论 | 验签失败返回 `signature_invalid`，不写业务表 |
| `refund(refund)` | `out_refund_no`、`transaction_id`、金额 | 渠道退款单号、受理状态 | 余额不足或超期返回 `channel_rejected` |
| `query_refund(out_refund_no)` | 商户退款单号 | 退款状态和金额 | 查不到不等于失败 |
| `download_statement(date)` | 账期 | 渠道对账单文件及摘要 | 账单未生成返回 `statement_pending` |

统一约定：`out_trade_no` 等于 `topup_id`，`out_refund_no` 等于 `refund_id`；金额只传分；回调地址固定为 `/hooks/{channel}`；渠道返回的金额、币种、商户号和应用标识全部参与校验，任一不符进入 `review_required`。

| 渠道 | 支付方式 | 通知校验 | 退款期限 | 对账单 |
| --- | --- | --- | --- | --- |
| 微信支付 | Native 扫码 | 平台公钥验签加 AES-256-GCM 解密 | 以渠道规则为准，超期转人工 | 交易账单、资金账单 |
| 支付宝 | 当面付或电脑网站支付 | RSA2 验签 | 以渠道规则为准，超期转人工 | 交易账单、退款账单 |
| `mock` | 本地模拟 | 仅允许 `PAYMENT_MOCK=true` 时启用 | 立即成功 | 生成合成账单 |

`mock` 只用于本机联调和自动化测试。配置为真实渠道时不得回落到 `mock`。

## HTTP 契约

所有路径以 `/payment/v1` 开头，经 Gravitee 调用。请求必须同时具备应用订阅凭证和用户访问令牌；账户从已验证主体与服务端成员关系推导。除平台管理员或财务协助入账外，请求体不能指定 `account_id`。

写操作必须带 `Idempotency-Key`，幂等范围为应用、方法、规范化路径和键。相同键不同请求体返回 `409 idempotency_conflict`；处理中重复请求返回 `409 request_in_progress`。

通用语义沿用[协议基础](protocols.md)和 [HTTP API 契约](http-contract.md)。支付域额外固定以下各项。

| 项 | 要求 |
| --- | --- |
| 幂等 | 所有 `POST` 必须带 `Idempotency-Key`；`GET` 不要求 |
| 幂等结果 | 相同键相同请求体返回首次响应和原资源；原请求未完成返回 `409 request_in_progress` |
| 状态推进幂等 | `close`、`approve`、`reject`、`issue`、`red-flush` 重复提交同一目标状态返回 `200` 和当前资源，不重复执行副作用；与当前状态冲突返回 `409` 和资源对应的冲突码 |
| 并发控制 | 单资源 `GET` 返回 `ETag`；`close`、`approve`、`reject`、`issue` 接受 `If-Match`，版本不符返回 `412` |
| 分页 | 集合接口使用 `limit` 与 `cursor`，`limit` 默认 50、上限 200，响应为 `{"items":[],"next_cursor":null}` |
| 限流 | 超配额返回 `429`，附 `Retry-After` 与 `RateLimit-*`；调用方按建议等待，不轮询 |
| 认证 | 全部 `/payment/v1` 接口要求用户令牌；`/hooks/{channel}` 例外，改用渠道签名 |
| 响应元数据 | 每个响应返回 `X-Request-Id`；写操作返回资源 `state` 与 `updated_at` |
| 文档 | 实现前发布 OpenAPI 3.1 与 JSON Schema，覆盖全部路径、错误码、分页和回调 |

### 充值

| 方法 | 路径 | 权限 | 成功 | 说明 |
| --- | --- | --- | --- | --- |
| `POST` | `/topups` | 本人或财务 | `201`，重放 `200` | 创建充值单并返回支付参数 |
| `GET` | `/topups/{topup_id}` | 本人、财务、运营 | `200` | 查询订单、渠道交易和入账结果 |
| `GET` | `/topups` | 本人、财务、运营 | `200` | 按账户、渠道、状态和创建时间分页 |
| `POST` | `/topups/{topup_id}/close` | 本人、运营 | `200`、`409` | 仅 `created`、`channel_pending` 可关闭 |
| `POST` | `/topups/{topup_id}/refresh` | 运营、财务 | `200` | 主动查单，不改变已入账结果 |
| `POST` | `/topups/{topup_id}/reconcile` | 财务 | `202`、`409` | 对单笔差异发起人工核对 |

```http
POST /payment/v1/topups HTTP/1.1
Authorization: Bearer <user-token>
X-API-Key: <application-key>
Idempotency-Key: topup-01J...
Content-Type: application/json

{"channel":"wechat","amount_cents":10000,"subject":"账户充值","expires_in":900}
```

```json
{
  "topup_id": "top_123",
  "state": "channel_pending",
  "channel": "wechat",
  "amount_cents": 10000,
  "currency": "CNY",
  "expires_at": "2026-12-25T10:15:00Z",
  "pay": {"type": "qr_code", "code_url": "weixin://wxpay/bizpayurl?pr=...", "expires_at": "2026-12-25T10:15:00Z"},
  "request_id": "req_123"
}
```

已入账订单的查询响应必须包含 `credited_at`、`ledger_tx_id` 和 `channel_trade` 摘要。`ledger_tx_id` 是 Blnk 交易编号，人工核查以它为准。

```json
{
  "topup_id": "top_123",
  "state": "credited",
  "channel": "wechat",
  "amount_cents": 10000,
  "credited_cents": 10000,
  "refunded_cents": 0,
  "channel_trade": {"transaction_id": "42000000000000", "paid_at": "2026-12-25T02:00:00Z"},
  "ledger_tx_id": "blnk_tx_456",
  "credited_at": "2026-12-25T02:00:05Z",
  "updated_at": "2026-12-25T02:00:05Z",
  "request_id": "req_124"
}
```

不变量：`refunded_cents` 不得超过 `credited_cents`。实际可退上限还受钱包当前可用余额约束，取两者较小值；不足时返回 `402 refund_exceeds_available`，因为已入账金额可能已被消费。

### 退款

| 方法 | 路径 | 权限 | 成功 | 说明 |
| --- | --- | --- | --- | --- |
| `POST` | `/refunds` | 本人、财务 | `201` | 发起退款申请，不立即扣款 |
| `GET` | `/refunds/{refund_id}` | 本人、财务、运营 | `200` | 查询审批、渠道和账本结果 |
| `GET` | `/refunds` | 财务、运营 | `200` | 按充值单、状态和日期分页 |
| `POST` | `/refunds/{refund_id}/approve` | 财务 | `200`、`409` | 审批通过，记录审批人 |
| `POST` | `/refunds/{refund_id}/reject` | 财务 | `200`、`409` | 拒绝并记录原因 |
| `POST` | `/refunds/{refund_id}/execute` | 财务 | `202`、`402`、`409` | 占用余额后请求渠道 |
| `POST` | `/refunds/{refund_id}/refresh` | 财务、运营 | `200` | 查询渠道退款结果 |

```json
{"topup_id":"top_123","amount_cents":5000,"reason":"用户申请退回部分充值"}
```

执行顺序固定为：校验可退余额与累计退款上限，Blnk 冻结退款额度，调用渠道退款，成功后 Blnk 记反向交易并解冻，失败则解冻并保留失败原因。余额不足返回 `402 refund_exceeds_available`。

```json
{
  "refund_id": "rfd_123",
  "topup_id": "top_123",
  "state": "executing",
  "amount_cents": 5000,
  "currency": "CNY",
  "approved_by": "prn_finance_1",
  "channel_refund_id": "5030000000000000",
  "ledger_tx_id": null,
  "updated_at": "2026-12-25T03:20:00Z",
  "request_id": "req_123"
}
```

`approved_by` 与申请人不能相同。`state` 为 `executing` 时 `ledger_tx_id` 必须为 `null`，只有 `succeeded` 才返回反向交易号。重复 `execute` 返回当前状态，不发起第二次渠道请求。

### 税务发票

| 方法 | 路径 | 权限 | 成功 | 说明 |
| --- | --- | --- | --- | --- |
| `POST` | `/invoices` | 本人、财务 | `201` | 按账期提交开票申请，返回可开金额与行数 |
| `GET` | `/invoices/{invoice_id}` | 本人、财务 | `200` | 查询状态、金额和服务商流水 |
| `GET` | `/invoices` | 财务、运营 | `200` | 按账户、账期和状态分页 |
| `POST` | `/invoices/{invoice_id}/approve` | 财务 | `200` | 审核通过，锁定发票行 |
| `POST` | `/invoices/{invoice_id}/reject` | 财务 | `200` | 拒绝并记录原因 |
| `POST` | `/invoices/{invoice_id}/issue` | 财务、系统 | `202` | 提交服务商开具 |
| `POST` | `/invoices/{invoice_id}/red-flush` | 财务 | `202` | 全额或按行红冲，需说明原因 |
| `GET` | `/invoices/{invoice_id}/file` | 本人、财务 | `200` | 下载 PDF 或 OFD，短期签名地址，不缓存 |

```json
{
  "period": "2026-12",
  "title": {"type":"company","name":"示例科技有限公司","tax_id":"91310000XXXXXXXXXX"},
  "delivery": {"email":"finance@example.com"},
  "content": "service_consumption"
}
```

可开金额等于该账期已 `settled` 收费单金额之和，减去已开票金额和红冲金额。账期未关闭或没有可开消费时分别返回 `409 invoice_period_not_closed` 和 `422 invoice_nothing_to_bill`。发票行必须能回溯到 `charge_id` 和 `run_id`。

```json
{
  "invoice_id": "inv_123",
  "period": "2026-12",
  "state": "issued",
  "billable_cents": 128000,
  "issued_cents": 128000,
  "red_flushed_cents": 0,
  "line_count": 12,
  "provider_ref": "vendor-serial-0001",
  "file": {"format": "pdf", "expires_at": "2026-12-25T04:00:00Z"},
  "updated_at": "2026-12-25T03:40:00Z",
  "request_id": "req_123"
}
```

`billable_cents` 是提交时快照，`issued_cents` 是实际开具金额，`red_flushed_cents` 是累计红冲金额。开具成功后 `issued_cents` 必须等于 `billable_cents`；净开票额为 `issued_cents - red_flushed_cents`，账期关闭前必须与该账期已结算消费一致。

### 对账接口

| 方法 | 路径 | 权限 | 成功 | 说明 |
| --- | --- | --- | --- | --- |
| `POST` | `/reconciliation/runs` | 财务、系统 | `202` | 按渠道和账期发起对账 |
| `GET` | `/reconciliation/runs/{run_id}` | 财务、运营 | `200` | 查询执行进度 |
| `GET` | `/reconciliation/reports` | 财务、运营 | `200` | 按日期、渠道和结论分页 |
| `GET` | `/reconciliation/reports/{report_id}` | 财务、运营 | `200` | 四栏核对与差异明细 |
| `GET` | `/reconciliation/reports/{report_id}/export` | 财务、运营 | `200` | 导出 CSV，含渠道流水号和差异原因 |
| `POST` | `/reconciliation/reports/{report_id}/close` | 财务 | `200`、`409` | 关闭日结，存在未处置差异时拒绝 |

```json
{
  "report_id": "rec_20261224_wechat",
  "channel": "wechat",
  "period": "2026-12-24",
  "state": "closed",
  "counts": {"matched": 42, "missing_ledger_tx": 0, "orphan_channel_trade": 1, "amount_mismatch": 0},
  "totals": {"channel_cents": 500000, "topup_cents": 500000, "ledger_cents": 500000},
  "closed_at": "2026-12-25T01:10:00Z",
  "request_id": "req_123"
}
```

`totals` 三项相等才允许 `closed`。存在未处置差异时 `close` 返回 `409 reconciliation_open`，报告保持 `review_pending`。

### 渠道回调

| 方法 | 路径 | 认证 | 响应 |
| --- | --- | --- | --- |
| `POST` | `/hooks/wechat` | 平台公钥验签加 AEAD 解密 | `200 {"code":"SUCCESS"}`，失败 `4xx` 触发渠道重试 |
| `POST` | `/hooks/alipay` | RSA2 验签 | `200 success`，失败返回 `failure` |

回调遵循[协议基础](protocols.md)的入站回调约定：验签与解密通过后才写业务表，按 `channel + transaction_id` 去重，5 秒内应答，重复投递返回相同结果。渠道专有部分是签名算法、应答报文和金额字段位置，见渠道适配器表。

支付结果不能只依赖回调。未收到通知的订单由定时查单和对账兜底，查单间隔从创建起按 15 秒、30 秒、1 分钟、2 分钟、5 分钟退避，超时后由对账接管。

## 内部管理页

管理页属于[业务运营平台](operations-platform.md)，面向运营、客服和财务人员。员工通过 Keycloak 单点登录，运营平台后端携带已验证的员工身份调用 Platform Core 管理接口。Platform Core 按 realm 角色、资源归属和订单状态校验每项操作并记录审计。客户通过自己的业务应用办理，不直接访问管理页。

| 页面 | 用途 | 数据来源 | 权限 | 关键操作 |
| --- | --- | --- | --- | --- |
| 充值台账 | 按时间、账户、渠道和状态查单 | `topup_order`、`channel_trade`、Blnk 交易 | `support`、`finance`、`platform-admin` | 关闭未支付单、发起查单、查看差异 |
| 退款工单 | 审批和执行退款 | `refund`、充值单、Blnk 冻结 | `finance`、`platform-admin` | 通过、拒绝、执行、重试、转人工 |
| 开票工作台 | 按账期核对可开金额并开具 | `invoice`、`invoice_line`、已结算收费单 | `finance`、`platform-admin` | 审核、开具、红冲、下载文件 |
| 对账日报 | 四栏核对和日结 | `reconciliation_report`、渠道账单 | `finance`、`support`、`platform-admin` | 重跑、查看差异、导出 CSV、关账 |
| 渠道配置 | 查看和切换渠道状态 | `payment_config`、环境变量摘要 | `platform-admin` | 启停渠道、设置单笔限额、查看证书到期 |

页面只做查询和受控操作，不允许直接改余额、改订单金额或改渠道流水。列表默认按创建时间倒序，每页 50 条，筛选条件和分页写入 URL 便于复核。金额展示为元，输入和存储一律为分。

### 渠道配置变更

`payment_config` 变更走受控流程：提交变更单，第二名 `platform-admin` 复核，写入生效时间和回滚点，变更前后各产生一条 `payment_config.changed` 审计。密钥值只存在本机环境变量或密钥管理，页面只显示指纹、证书序列号和到期时间。停用渠道只阻止新建订单，未完成订单仍可查单、入账和退款。

## 错误码

| 错误码 | HTTP | 语义 |
| --- | --- | --- |
| `principal_account_missing` | `409` | 主体尚未开通可充值账户 |
| `topup_in_progress` | `409` | 同账户同渠道已有未终结订单 |
| `topup_state_conflict` | `409` | 当前状态不允许该操作 |
| `topup_expired` | `409` | 订单已过期，需要新建 |
| `topup_already_credited` | `409` | 订单已入账，禁止重复入账 |
| `refund_exceeds_credited` | `422` | 退款超过该充值单已入账金额 |
| `refund_exceeds_available` | `402` | 可退余额不足 |
| `amount_below_minimum` | `422` | 低于单笔充值下限 |
| `amount_above_maximum` | `422` | 高于单笔充值上限 |
| `amount_daily_limit` | `409` | 超过账户日累计充值上限 |
| `refund_not_approved` | `409` | 未审批或审批人无效 |
| `invoice_period_not_closed` | `409` | 账期未关闭，不能开票 |
| `invoice_nothing_to_bill` | `422` | 无可开消费或金额为零 |
| `invoice_already_issued` | `409` | 已开具，需红冲后重开 |
| `invoice_red_flush_required` | `409` | 已开票消费不能直接退款 |
| `channel_unsupported` | `400` | 渠道未启用或不在白名单 |
| `channel_config_invalid` | `503` | 商户配置、证书或回调地址无效 |
| `channel_unavailable` | `503` | 渠道不可用，可用原幂等键重试 |
| `channel_rejected` | `422` | 渠道明确拒绝，需修改后重试 |
| `channel_amount_mismatch` | `409` | 渠道金额或币种与订单不符 |
| `signature_invalid` | `401` | 回调验签失败 |
| `statement_pending` | `409` | 渠道对账单尚未生成 |
| `reconciliation_open` | `409` | 存在未处置差异，不能关账 |
| `idempotency_conflict` | `409` | 相同幂等键的请求体不同 |
| `request_in_progress` | `409` | 原请求仍在处理 |
| `forbidden_role` | `403` | 角色无权执行该操作 |

错误响应沿用平台统一结构 `{"error":{"code","message","details","request_id"}}`。错误码是稳定契约，语义变更属于破坏性变更。

## 认证、授权与审计

| 角色 | 来源 | 可执行 |
| --- | --- | --- |
| `platform-admin` | Keycloak 现有 realm 角色 | 全部操作和跨账户查询 |
| `finance` | 新增 realm 角色 | 退款审批与执行、开票、红冲、关账、导出 |
| `support` | 新增 realm 角色 | 只读查询、关闭未支付订单、发起查单 |
| 账户成员 | `account_membership` | 查询自己的订单、申请退款、申请开票 |

约束：申请人与审批人不能相同；单笔退款超过 50000 分或走人工转账渠道时需要第二名财务复核；所有写操作记录操作者、原因、旧状态、新状态和 `X-Request-Id`；回调只记录渠道流水摘要，不记录完整报文中的个人敏感字段。

审计事件至少包含：`topup.created`、`topup.paid`、`topup.credited`、`topup.closed`、`topup.review_required`、`refund.requested`、`refund.approved`、`refund.executed`、`refund.succeeded`、`refund.failed`、`invoice.requested`、`invoice.issued`、`invoice.red_flushed`、`reconciliation.closed`、`payment_config.changed`。审计记录与资金记录保留期限一致，不允许物理删除。

对外事件沿用事件信封：`topup.credited`、`refund.succeeded`、`invoice.issued`，必须携带 `event_id`、业务单号、金额和外部交易引用。

## 资金对账

对账按渠道、账期和币种执行，四栏分别为渠道账单、平台充值单、Blnk 流水和已入账金额。日切为 `Asia/Shanghai` 00:00，T+1 上午自动执行，也支持手工重跑同一账期。

| 结论 | 含义 | 处置 |
| --- | --- | --- |
| `matched` | 四栏金额和状态一致 | 无需动作 |
| `missing_ledger_tx` | 渠道已收款，平台未入账 | 补入账，验证不重复 |
| `missing_channel_trade` | 平台有单，渠道无流水 | 关闭订单或人工核实 |
| `orphan_channel_trade` | 渠道有流水，平台无单 | 建差异记录，人工认领，不能自动建单入账 |
| `amount_mismatch` | 金额、币种或手续费不符 | 冻结自动结算，人工核实 |
| `duplicate_ledger_tx` | 同一渠道交易对应多笔入账 | 立即冲正多出部分并升级审计 |
| `state_conflict` | 渠道状态与平台状态矛盾 | 以渠道查单为准，转 `review_required` |
| `manual_review` | 需要人工判断 | 挂起并指派处理人 |

退款对账核对渠道退款单、`refund` 记录和 Blnk 反向交易，结论集合相同。发票与 Lago 按金额汇总核对：账期发票总额必须等于已结算消费减去红冲金额；Lago 账单金额只用于解释差异，不作为开票依据。充值不产生 Lago 用量事件，未消费余额不入账单。

差异只能通过补关联、补事件或冲正修复。禁止删除记录、重建订单或重复入账来“对齐”数字。

### 与消费对账的边界

平台有两种对账，结论集合不能混用。

| 层 | 核对对象 | 回答的问题 | 定义位置 |
| --- | --- | --- | --- |
| 消费对账 | `run`、`usage_event`、Lago 用量、Blnk 扣款 | 一次调用是否被正确计量和扣款 | [用量与收费契约](metering-billing.md) |
| 资金对账 | 渠道账单、`topup_order`、`channel_trade`、Blnk 入账 | 渠道收到的钱是否都正确入账、退款是否闭环 | 本章 |

资金对账不判断服务定价是否合理，消费对账不核对渠道流水。Lago 账单金额只用于解释消费差异，渠道账单金额只用于解释资金差异，两者不平不能互相抵销。

## 安全与合规

1. 商户号、API v3 密钥、私钥和证书只放本机环境变量或密钥管理，不进入 git、日志和前端。
2. 回调地址在开发环境只允许 `localhost`，通过本机模拟或受控内网隧道验证；生产环境必须 HTTPS 且校验来源。
3. 只做收付款，不存卡、不做代扣、不绑卡，PCI 范围保持在渠道侧。
4. 通知处理设置 5 分钟时间窗、`transaction_id` 唯一约束和金额校验，防止重放与篡改。
5. 证书序列号和有效期纳入巡检，到期前告警；轮换期间新旧证书并行验签。
6. 日志脱敏：不记录完整姓名、手机号、证件号和银行卡号，只保留摘要和末四位。
7. 资金操作全部落审计，导出和批量操作单独记录。

## 版本与兼容

- 路径使用 `/payment/v1`。兼容变更可以新增渠道、错误码、响应字段和可选筛选参数，不能删除字段、改变金额单位、改变状态语义或收紧既有合法值。
- 新增渠道不改变 `/payment/v1`，只新增 `/hooks/{channel}` 和 `channel` 枚举值。下线渠道保留历史查询，禁止新建订单。
- 状态机只允许增加不改变既有路径的状态和迁移。给已有状态改名属于破坏性变更，必须新主版本并给出映射表。
- `topup_id`、`refund_id`、`invoice_id` 和 `channel + transaction_id` 的唯一性与语义不能改变。
- 渠道侧接口变更由适配器吸收，不外溢到 `/payment/v1`。废弃接口先标记文档，并返回 `Deprecation` 与 `Sunset`。

## 与现有实现的关系

现有 `payment_checks/wechat.py` 已实现微信 Native 下单、验签通知、查单、关闭和 Blnk 入账雏形，表为 `wechat_orders`。本章是其上位契约，差异按下表迁移。

| 现有状态 | 契约状态 | 说明 |
| --- | --- | --- |
| `creating` | `created` | 订单已建立，尚未取得支付参数 |
| `pending` | `channel_pending` | 已有二维码，等待支付 |
| `paid` | `paid` | 渠道确认收款 |
| `posting` | `crediting` | 入账进行中 |
| `credited_at` 非空 | `credited` | 以入账时间判断终态 |
| `closed` | `closed` | 未支付关闭 |

迁移要求：`wechat_orders` 增加 `channel`、`credited_amount`、`refunded_amount` 和 `review_reason`；`/hooks/wechat` 路径保留；对外接口只输出契约状态；历史订单按上表映射，不改写原始记录。退款、发票和对账目前只有设计，没有实现。

## 验收清单

| 场景 | 期望 | 证据 |
| --- | --- | --- |
| 创建充值单 | `201`，返回二维码和过期时间 | 响应体、`topup.created` 审计 |
| 重复创建 | `409 topup_in_progress`，返回原单 | 响应体 |
| 伪造或过期通知 | `401`，不写业务表 | 日志、无新交易 |
| 通知重放 | 只入账一次，返回成功 | Blnk 单笔流水、唯一约束 |
| 金额不一致 | `review_required`，不入账 | 订单状态、审计 |
| 支付后未收到通知 | 查单补入账 | 查单记录、`topup.credited` |
| 部分退款 | 冻结、渠道受理、扣减、释放正确 | 退款单、Blnk 双向流水 |
| 退款渠道失败 | 解冻，余额不变 | 退款单、Blnk 流水 |
| 已开票后退款 | 先红冲再退款，否则 `409` | 发票状态、退款状态 |
| 开票金额 | 等于已结算消费减红冲 | 发票行与 `charge_id` 对照 |
| 日结对账 | 四栏一致，报告可关闭 | 对账报告、导出 CSV |
| 渠道多出流水 | `orphan_channel_trade`，不自动入账 | 报告明细 |
