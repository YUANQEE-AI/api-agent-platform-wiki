# 领域模型

平台的领域模型把身份、访问、执行和账务分开。任何新产品都应复用这些对象，而不是为内部应用重新创建一套账户和调用模型。

## 核心对象

| 对象 | 稳定标识 | 语义 |
| --- | --- | --- |
| `principal` | `issuer + subject`，内部 `principal_id` 不透明 | Keycloak 或其他 OIDC 身份主体 |
| `tenant` | `tenant_id` | 业务数据和资源的隔离边界 |
| `customer_account` | `account_id` | 平台授权和账务归属 |
| `account_membership` | `account_membership_id` | 主体加入客户账户的所有者、管理员或成员关系 |
| `membership` | `membership_id` | 主体加入租户的角色、状态和生效范围 |
| `application` | `application_id` | 调用程序、API Key 和订阅的归属 |
| `product` | `product_id`、主版本 | 可订阅的 HTTP、OCR、模型或 Agent 能力 |
| `subscription` | `subscription_id` | 应用对产品和 Plan 的授权关系 |
| `entitlement` | `entitlement_id` | 应用或租户实际拥有的能力范围 |
| `run` | `run_id` | 一次逻辑调用的执行记录 |
| `usage_event` | `usage_event_id` | 不可变的用量事实 |
| `quote` | `quote_id` | 某个收费项和用量上限的报价 |
| `charge` | `charge_id` | 预留、结算、释放或取消状态机 |
| `topup_order` | `topup_id` | 渠道资金换取平台余额的充值单，金额在创建时固定 |
| `channel_trade` | `channel + transaction_id` | 渠道交易事实的只读副本，是入账和对账的输入 |
| `refund` | `refund_id` | 针对充值单的原路退回，支持部分退款 |
| `invoice` | `invoice_id` | 一个账户在一个账期的开票申请与税务档案 |
| `reconciliation_report` | `reconciliation_report_id` | 渠道、充值单、资金流水和消费的核对结果 |
| `audit_event` | `audit_event_id` | 管理和安全审计事实 |
| `idempotency_record` | 应用、产品、方法、路径和幂等键 | 保存请求摘要、原始 `run_id` 和可重放响应 |
| `outbox_event` | `event_id` | 待投递的不可变平台事件和投递状态 |

## 关系

![领域对象关系图](images/domain-model.svg)

```text
principal → account_membership → customer_account
principal + tenant → membership
customer_account → application
application → subscription → product
application + tenant + request → run
application + principal → entitlement
run → usage_event
run → quote / charge
customer_account → topup_order → refund
topup_order → channel_trade
charge → invoice
topup_order + charge → reconciliation_report
```

一个 `principal` 可以加入多个 `customer_account` 和 `tenant`。一个 `customer_account` 可以有多个主体成员，也可以拥有多个应用。`account_membership` 保存主体与客户账户的所有者、管理员或成员关系，`membership` 保存主体与租户的角色和状态，二者都不能用邮箱或用户名替代。个人账户通常由 `ensure` 幂等创建，组织账户由受控管理流程创建并邀请成员加入。应用是调用凭证和订阅的归属对象，最终客户的业务身份由业务应用保存并映射到平台账户。`entitlement` 记录实际授权范围，不能由订阅名称或客户端字段推断。

一个 `run` 只能属于一个应用范围。一个用量事件只能对应一个 `run`。收费单可以直接由自己的 `run` 产生事件，也可以关联子 `run`，但不能重复上报同一事实。

`topup_order` 记录充值意图，不代表余额。余额只由 Blnk 交易表示，`refund` 只能引用原充值单。`invoice` 按账期汇总已结算收费单，不能按未消费余额开具。`reconciliation_report` 关闭后不可修改，差异通过新增明细和处置记录解决。

## 不变量

1. 请求不能从 JSON、查询参数或客户端身份头指定 `application_id`、`account_id`、`tenant_id` 或付款账户。
2. 应用转让不会改变历史 `run`、`usage_event` 或 `charge` 的归属。
3. 相同应用、产品和幂等键只能对应一个逻辑请求。
4. `run` 终态不可被普通重试改写。冲突重试返回 `409`。
5. 订阅撤销后禁止新调用，历史记录仍可查询和对账。
6. 零价套餐的金额为零，但不能省略用量和审计记录。
7. 平台访问状态和租户成员关系独立保存。撤销一个成员关系不能删除主体，也不能改变历史账务归属。
8. 账户成员关系和租户成员关系独立保存。移除账户成员不会删除主体，也不会自动撤销其在其他账户或租户中的关系。

应用、产品和订阅都必须有显式生命周期状态。至少包括 `active`、`suspended`、`revoked` 和 `archived`。只有 `active` 的应用、产品和订阅可以创建新的 `run`，历史记录不因状态变化而删除。

## 状态

`run` 至少支持 `accepted`、`running`、`succeeded`、`failed`、`cancelled` 和 `unknown`。`unknown` 表示无法确认下游是否执行，不能直接重跑。

`charge` 至少支持 `quoted`、`reserved`、`settling`、`settled`、`cancelling`、`cancelled` 和 `review_required`。执行状态与收费状态独立保存。

`idempotency_record` 和 `outbox_event` 属于平台内部一致性对象。前者保证重复请求返回同一逻辑结果，后者保证业务结果提交后可以重试投递用量和账务事件，二者都不能用“重新执行一次业务”来补偿。

`topup_order` 至少支持 `created`、`channel_pending`、`paid`、`crediting`、`credited`、`closed`、`expired` 和 `review_required`。`refund` 至少支持 `requested`、`approved`、`executing`、`succeeded`、`rejected`、`failed` 和 `review_required`。`invoice` 至少支持 `requested`、`reviewing`、`issuing`、`issued`、`delivered`、`rejected`、`red_flushing`、`red_flushed` 和 `failed`。完整迁移与错误契约见[充值、退款与对账契约](payment-contract.md)。
