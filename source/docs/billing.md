# 04　用量、套餐与资金结算

Gravitee 决定应用能访问哪个 API，Platform Core 决定调用归属和用量，Lago 管理套餐与用量事件，Blnk 处理启用资金结算的客户账户。

## 内部应用的用量链路

内部技术账户使用 `internal-v1`。当前套餐单价为零，因此内部调用不需要余额。

```text
API Key
  → Gravitee 订阅校验
  → Platform Core 应用归属和服务权限校验
  → HTTP / OCR / Agent 执行
  → 保存 run、审计和结果
  → 向 Lago 投递 yq_* 用量
```

内部调用不会创建 Blnk 冻结或扣款流水。调用失败也会保留调用状态和审计记录。

## 当前服务和计量指标

| 服务 | 执行端 | Lago 指标 | 当前内部套餐用量 |
| --- | --- | --- | --- |
| HTTP 回显 | HTTP 示例服务 | `yq_echo` | 1 次 |
| 文本查询或文本处理 | HTTP 服务 | `yq_query` | 按服务绑定定义 |
| OCR | RapidOCR PP-OCRv6 | `yq_ocr` | 处理页数 |
| Agent | kagent + 模型 + MCP | `yq_agent` | 任务次数，附带任务级 Token 信息 |

服务绑定中的“关联计量”指定指标和数量来源。按次服务的数量字段留空，平台记录 `units = 1`。按量服务从原始响应提取数量，例如 OCR 使用 `usage.processed_pages`。

## 查看内部用量

1. 用 `admin` 打开 [业务运营平台 · 账务对账](http://localhost:18090/#/check)。
2. 按 `run_id` 查询调用记录，确认应用、账户、服务、状态和 Lago 投递状态。
3. 登录 [Lago](http://localhost:8091/login)，在对应客户的订阅中打开 **Usage**。
4. 按 `yq_agent`、`yq_echo` 或 `yq_ocr` 核对累计用量。

当前内部套餐的金额为零，因此 Lago 中可以看到用量，但费用为 `0 CNY`。需要成本分摊时，给 `internal-v1` 配置内部核算价格，并增加应用级配额和告警。

## Lago 暂时不可用

内部账户使用缓存中的套餐和价格。Lago 短暂不可用时，缓存仍在宽限期内可以支持调用，成功调用产生的事件进入 outbox。Lago 恢复后，后台按原交易编号补报事件。

缓存超过约 10 分钟后，平台暂停内部账户的新调用，避免使用过期套餐执行。恢复 Lago 并完成同步后，调用自动恢复。

## 预付费账户 { #external-prepaid }

预付费账户使用 `api-cny-v1`。启用 Blnk 时，Platform Core 在调用前按用量上限冻结余额。调用成功后先向 Lago 投递用量，核对本期累计用量和费用，再通过 Blnk 从冻结款中扣除应收金额并释放余款。详见[一次消费如何结算](metering-billing.md#settlement-flow)。

预付费账户余额不足时返回 `402 insufficient_balance`。充值、退款和真实资金收款当前未开放。本机保留 Blnk 接口和结算代码，用于后续接入真实支付。

## 单笔对账

1. 从调用响应复制 `run_id`。
2. 在 [业务运营平台 · 调用记录](http://localhost:18090/#/runs)搜索该编号。
3. 核对应用、账户、套餐、计量指标、数量和投递状态。
4. 在 Lago 以同一个交易编号查看事件。

补发计量事件时沿用原交易编号，不能重新执行后端请求。

[下一篇　从创建内部账号到首次调用](first-call.md)
