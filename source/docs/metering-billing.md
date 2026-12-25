# 用量与收费契约

用量是不可变事实，价格是 Lago 的配置，资金是 Blnk 的账本。YQ Dev 负责把三者按 `run_id` 和固定引用编排起来。

## 用量事件

```json
{
  "usage_event_id": "evt-123",
  "run_id": "run-123",
  "transaction_id": "usage-run-123",
  "external_subscription_id": "lago-sub-123",
  "code": "yq_ocr",
  "timestamp": "2026-12-24T10:00:00Z",
  "properties": {
    "units": 3,
    "unit": "page",
    "product": "ocr",
    "application_id": "app-123",
    "tenant_id": "tenant-123"
  }
}
```

`run_id` 是平台内部逻辑调用编号，`transaction_id` 是投递给 Lago 或其他计量后端的稳定外部交易编号。二者都必须可回溯到同一个 Run。相同 `transaction_id`、指标编码和账期只能产生一个有效事件。Outbox 重试使用原事件编号和原交易编号。Lago 不可用时保留事件，不重新执行业务。

用量事件必须能够回溯到产品版本、应用、租户、订阅、计量单位和 `run_id`。事件一旦写入不可修改，纠错通过冲正或更正事件完成。Lago 的外部事件编号由平台稳定生成，重复投递必须得到同一幂等结果。

## 计量来源

| 产品 | 默认单位 | 可信来源 |
| --- | --- | --- |
| 按次 HTTP | 次 | 明确成功的外层 `run` |
| OCR | 页或图像数 | OCR 响应的 `usage.processed_pages` |
| Agent | 次、Token 或任务单位 | Agent 终态和受信用量字段 |
| 批处理 | 成功单元数 | 产品定义的逐项结果 |

产品必须声明取整、上限、失败是否计量和部分成功规则。内部模型调用和工具调用可以记录成本，但不能在未声明时重复向客户计费。

是否建立 Lago 计费订阅由产品是否计价决定，与调用方是内部应用还是外部应用无关。不建计费订阅的调用仍要记录 `usage_event`，用于配额、审计和容量观察，但不投递 Lago，也不产生账单。

## 资金状态机

启用预付费的收费单使用：

```text
quoted → reserved → settling → settled
                    └→ cancelling → cancelled
                    └→ review_required
```

零价套餐直接执行并产生 `settled` 的零金额结果，跳过 Blnk 冻结和扣款。它仍必须保存收费单、用量事件和审计记录。

零价套餐只用于产品明确需要保留计费链路、但价格为零的场景，不是内部运营调用的默认方式。

报价必须保存价格版本、币种、计量单位、最大用量、有效期和计算摘要。建单时固定引用 `quote_id`，不得在完成时重新读取可能已经变化的价格。收费单必须保存预估金额、实际金额、结算币种、关联订单、`run_id` 和外部交易引用。

## 统一收费接口

启用商业计费的产品后端通过 `/billing/v1` 使用以下操作：

| 方法 | 路径 | 语义 |
| --- | --- | --- |
| `POST` | `/quotes` | 根据收费项和最大用量创建报价 |
| `POST` | `/charges` | 绑定报价、业务订单和用户确认，建立收费单 |
| `GET` | `/charges/{charge_id}` | 查询收费状态和金额 |
| `GET` | `/charges?order_id=...` | 按原业务订单恢复收费单 |
| `POST` | `/charges/{charge_id}/complete` | 提交实际用量和结果 |
| `POST` | `/charges/{charge_id}/cancel` | 取消任务并释放预留 |

写操作必须带 `Idempotency-Key`。报价、建单和用户确认绑定应用、用户、收费项、版本和上限。应用不能在请求中指定付款账户、单价或最终实扣金额。

## 消费对账

平台按 `run_id` 核对四类记录：平台 Run、usage event、Lago 用量和 Blnk 交易。缺少任一记录时保留异常状态，不以重复调用补偿。Lago 多出的事件标记为孤立事件，Blnk 引用不匹配时暂停自动结算。

本章的结论只用于 `run` 级消费核对。渠道账单、充值单和入账流水的核对属于资金对账，使用另一套结论，见[充值、退款与对账契约](payment-contract.md)。两者不平不能互相抵销。

对账结果至少区分 `matched`、`pending`、`missing_usage`、`missing_invoice`、`missing_funds`、`duplicate`、`amount_mismatch` 和 `manual_review`。对账修复只能补发原事件、关联正确引用或生成冲正，不能创建新的业务 Run 伪造历史。

其中 `missing_usage`、`missing_invoice` 和 `missing_funds` 指同一次调用缺少用量事件、Lago 记录或 Blnk 扣款，与资金对账中的 `missing_ledger_tx`（渠道已收款但未入账）不是同一事实。
