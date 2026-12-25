# 领域模型

平台的领域模型把身份、访问、执行和账务分开。任何新产品都应复用这些对象，而不是为内部应用重新创建一套账户和调用模型。

## 核心对象

| 对象 | 稳定标识 | 语义 |
| --- | --- | --- |
| `principal` | `issuer + subject` | Keycloak 或其他 OIDC 身份主体 |
| `tenant` | `tenant_id` | 业务数据和资源的隔离边界 |
| `customer_account` | `account_id` | 平台授权和账务归属 |
| `application` | `application_id` | 调用程序、API Key 和订阅的归属 |
| `product` | `product_id`、主版本 | 可订阅的 HTTP、OCR、模型或 Agent 能力 |
| `subscription` | `subscription_id` | 应用对产品和 Plan 的授权关系 |
| `entitlement` | `entitlement_id` | 应用或租户实际拥有的能力范围 |
| `run` | `run_id` | 一次逻辑调用的执行记录 |
| `usage_event` | `usage_event_id` | 不可变的用量事实 |
| `quote` | `quote_id` | 某个收费项和用量上限的报价 |
| `charge` | `charge_id` | 预留、结算、释放或取消状态机 |
| `audit_event` | `audit_event_id` | 管理和安全审计事实 |

## 关系

```text
principal → tenant / customer_account
customer_account → application
application → subscription → product
application + tenant + request → run
run → usage_event
run → quote / charge
```

一个 `run` 只能属于一个应用范围。一个用量事件只能对应一个 `run`。收费单可以直接由自己的 `run` 产生事件，也可以关联子 `run`，但不能重复上报同一事实。

## 不变量

1. 请求不能从 JSON、查询参数或客户端身份头指定 `application_id`、`account_id`、`tenant_id` 或付款账户。
2. 应用转让不会改变历史 `run`、`usage_event` 或 `charge` 的归属。
3. 相同应用、产品和幂等键只能对应一个逻辑请求。
4. `run` 终态不可被普通重试改写。冲突重试返回 `409`。
5. 订阅撤销后禁止新调用，历史记录仍可查询和对账。
6. 零价套餐的金额为零，但不能省略用量和审计记录。

## 状态

`run` 至少支持 `accepted`、`running`、`succeeded`、`failed`、`cancelled` 和 `unknown`。`unknown` 表示无法确认下游是否执行，不能直接重跑。

`charge` 至少支持 `quoted`、`reserved`、`settling`、`settled`、`cancelling`、`cancelled` 和 `review_required`。执行状态与收费状态独立保存。
