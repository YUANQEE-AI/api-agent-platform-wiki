# 07　核心关系与适配边界

开源组件分别管理入口、Agent 运行、计费和报表。它们没有共享的应用、客户、权限或调用模型。平台必须由业务适配服务统一这些关系，再把各组件接入统一的调用链。

## 7.1 关系总览

![平台组件之间的核心关系与适配边界](images/adaptation.svg)

*图 7-1　实线表示调用或数据写入，箭头文字表示需要定义的适配接口。*

图源文件：[下载 Draw.io 源文件](diagrams/adaptation.drawio)。

图中的箭头表示需要定义的接口，不表示开源组件之间存在原生联动。业务适配服务是关系的协调者。平台账本是实时准入和结算的事实源。Lago 是账期计费系统。Superset 只读报表库。

## 7.2 统一对象

各组件使用不同的编号。平台需要维护一套稳定的内部对象，并保存外部编号映射。

| 平台对象 | 关系 | 组件映射 |
| --- | --- | --- |
| 组织 `Organization` | 拥有应用和计费账户 | Gravitee 组织或门户账号组；Lago 客户 |
| 应用 `Application` | 代表一个调用程序 | Gravitee Application；业务应用 |
| 订阅 `Subscription` | 应用获得某个产品的调用资格 | Gravitee Subscription 与 Plan |
| 产品 `Product` | 对外发布的调用契约 | Gravitee API；业务路由；Lago 指标 |
| Agent `Agent` | 产品内部的任务执行配置 | kagent Agent、模板和模型配置 |
| 调用 `Run` | 一次外部逻辑调用 | 网关请求、业务账本记录、Lago 交易 |
| 会话 `Session` | 多次 Agent 调用的上下文范围 | kagent 会话；未来的 Memory 记录 |
| 用量事件 `UsageEvent` | 一次调用的计量事实 | Outbox 事件；Lago 用量事件；报表记录 |

每个 `Run` 只生成一个平台调用编号。重试使用原编号。每个 `UsageEvent` 使用唯一事件编号，并引用 `Run`。Lago 的交易编号和报表记录都保存这两个编号。

## 7.3 Gravitee 到业务适配服务

Gravitee 负责验证订阅和访问方案。它不负责客户余额、业务资源权限或最终收费金额。网关通过受信通道向业务适配服务传递调用上下文。

| 输入 | 适配动作 | 输出 |
| --- | --- | --- |
| API Key、产品路径、请求体 | 验证订阅；查外部应用 ID；清除调用方自带的身份头 | 应用 ID、产品 ID、订阅 ID、请求体、请求 ID |
| OIDC Token（接入后） | 验证签名和声明；提取人员或服务主体 | `principal_id` 与应用上下文 |
| 网关状态或限流结果 | 转换为平台统一错误格式 | `401`、`403` 或 `429`，不进入业务执行 |

应用 ID 必须由网关生成或查询。业务适配服务不能接受请求体中的客户 ID、应用 ID 或计费账户作为可信身份。网关与适配服务之间使用内网 mTLS 或签名令牌。

## 7.4 业务适配服务到执行端

适配服务先创建或读取 `Run`，再选择执行端。普通 API 和 Agent 使用不同连接器，但共享授权、幂等、额度和结算流程。

| 执行端 | 适配输入 | 适配输出 | 必须处理的状态 |
| --- | --- | --- | --- |
| 普通 HTTP 后端 | 方法、路径、参数映射、服务端凭据 | 统一响应体、业务状态、实际用量 | 成功、明确失败、超时未知 |
| kagent | Agent ID、任务目标、会话 ID、超时和取消信息 | A2A 任务状态、结果、会话 ID、工具记录 | `accepted`、`running`、`completed`、`failed`、`cancelled`、`unknown` |
| MCP 工具 | 工具名、结构化参数、授权上下文 | 工具结果或工具错误 | 参数拒绝、权限拒绝、执行失败、超时 |

普通 HTTP 后端的凭据由平台保存和轮换，不向调用方透传。Agent 的 A2A 结果必须映射为平台任务状态。外部请求超时不能直接重试执行；适配服务先用原任务编号查询终态。

## 7.5 账本到 Lago 与 Superset

平台账本和 Lago 不共享数据库事务。账本在在线请求内完成预留和结算，并在同一事务中写入 Outbox。后台投递器使用 `UsageEvent` 的唯一编号向 Lago 重试。

| 系统 | 负责 | 不负责 |
| --- | --- | --- |
| 平台账本 | 实时余额、预留、释放、结算、幂等 | 账期发票和收款 |
| Lago | 计量汇总、账单、发票和钱包 | 在线请求准入和后端执行 |
| Superset | 查询报表库、展示调用和差额 | 修改账本、批准请求或补发事件 |

Lago 返回成功或明确的重复交易时，事件标记为已投递。其他错误进入重试或死信状态。补发事件不能重新执行原业务请求。报表库按 `run_id` 和 `usage_event_id` 对齐账本与 Lago。

## 7.6 适配接口矩阵

下表把每个框架的原生接口和平台适配接口分开。平台适配服务实现“平台接口”一列。

| 关系 | 框架原生接口 | 平台适配接口 | 适配服务必须完成的转换 |
| --- | --- | --- | --- |
| 调用方 → Gravitee | HTTP、`X-Gravitee-Api-Key`、Plan | `POST /v1/{product}` | 统一请求头、错误体和 `run_id` |
| Gravitee → 适配服务 | API Gateway Flow、`X-Lab-Application` | `CallerContext` | 应用 ID、产品 ID、订阅 ID 和主体映射 |
| 适配服务 → 普通后端 | HTTP method、URL、JSON、服务凭据 | `HttpConnector.invoke()` | 参数映射、超时、状态码和响应体转换 |
| 适配服务 → kagent | A2A `SendMessage` | `AgentConnector.submit()`、`AgentConnector.get_status()` | 任务目标、会话、取消和任务状态映射 |
| kagent → MCP Server | MCP `tools/list`、`tools/call` | `ToolPolicy` | 工具白名单、参数约束和授权上下文 |
| 适配服务 → 账本 | 事务数据库操作 | `RunRepository.reserve/settle/release()` | 预留、结算、释放、幂等和状态持久化 |
| Outbox → Lago | Lago `POST /api/v1/events` | `UsagePublisher.publish()` | 事件格式、交易编号、重试和重复事件处理 |
| 报表库 → Superset | PostgreSQL 只读连接 | `run_detail`、`usage_reconciliation` 视图 | 字段规范、脱敏和账本/Lago 对齐 |

## 7.7 关键接口结构

### 可信调用上下文

Gravitee 验证订阅后，通过网关 Flow 写入应用标识。适配服务只接受网关产生的上下文，不接受调用方在请求体中提交的客户或应用标识。

```json
{
  "application_id": "gravitee-app-123",
  "product_id": "agent-v1",
  "subscription_id": "subscription-456",
  "organization_id": "org-789",
  "principal_id": null,
  "request_id": "req-abc",
  "trace_id": "trace-def"
}
```

当前原型使用 `X-Lab-Application` 传递应用标识。生产实现应把该头放入网关到适配服务的受信请求中，并使用 mTLS 或签名令牌保护。适配服务收到请求后删除外部身份头，再生成内部 `CallerContext`。

### Agent 连接器

`AgentConnector.submit()` 负责把平台请求映射为 A2A `SendMessage`。至少传递 Agent 标识、任务目标、会话标识和超时约束。

```json
{
  "agent": "api-lab-agent",
  "message": {"role": "user", "parts": [{"text": "请读取企业 API 规范"}]},
  "context_id": "session-123"
}
```

连接器把 A2A 任务状态映射为平台状态：`TASK_STATE_SUBMITTED` → `accepted`，执行中 → `running`，`TASK_STATE_COMPLETED` → `completed`，失败或取消 → `failed` 或 `cancelled`。超时但无法确认终态时返回 `unknown`，不能自动再次执行。

### MCP 工具连接

kagent 通过 `RemoteMCPServer` 连接工具服务。适配服务负责在 Agent 配置发布前检查工具白名单；工具服务负责在 `tools/call` 时检查资源权限。工具结果必须保留工具名、参数摘要、结果状态和调用时间，写入 Agent 审计记录。

本机样本使用 Streamable HTTP MCP Server，工具名为 `company_policy`。它验证了 `tools/list` 发现和 `tools/call` 执行。MCP Server 不接收 Gravitee API Key；需要传递调用主体时，使用独立的服务凭据或受信调用上下文。

### 账本与 Lago

`RunRepository.reserve()`、执行、`settle()` 或 `release()` 必须在平台数据库中形成明确状态转换。结算成功后，适配服务在同一事务写入 Outbox。

```json
{
  "transaction_id": "run-123",
  "external_subscription_id": "partner-a",
  "code": "api_cost_cents",
  "timestamp": 1797386360,
  "properties": {
    "units": 3,
    "cost_cents": 6,
    "product": "ocr",
    "price_version": "v1"
  }
}
```

Outbox Worker 调用 Lago `POST /api/v1/events`。成功或明确的重复交易标记为 `delivered`。其他响应保留 `pending` 并重试。补投只发送事件，不重新调用后端或 kagent。

### Superset 报表接口

同步任务把账本和 Lago 明细写入 PostgreSQL。Superset 只读以下视图：

| 视图 | 最小字段 | 用途 |
| --- | --- | --- |
| `run_detail` | `run_id`、应用、产品、状态、费用、创建时间 | 查询一次调用 |
| `usage_reconciliation` | `run_id`、账本金额、Lago 金额、事件状态 | 对账和补投定位 |

Superset 不调用在线适配接口，不修改账本，也不触发补投。

## 7.8 适配服务的实现边界

业务适配服务需要实现这些接口和状态转换：

1. `CallerContext`：应用、组织、订阅和主体映射。
2. `HttpConnector`：普通 HTTP 后端的请求构造、凭据注入和响应转换。
3. `AgentConnector`：A2A `SendMessage`、任务查询、会话续接和取消。
4. `ToolPolicy`：Agent 可用 MCP 工具的白名单和参数约束。
5. `RunRepository`：幂等键、调用状态、额度预留、结算和释放。
6. `UsagePublisher`：Outbox 到 Lago 的事件投递、重试、死信和去重。
7. 报表同步：账本与 Lago 明细的字段映射和差异视图。

Gravitee、kagent、MCP、Lago 和 Superset 只负责各自的原生功能。配置中心可以生成路由、Agent 引用、计价参数和报表字段，但不能替代上述接口实现。新增执行协议时，必须增加连接器、状态映射和契约测试。

## 7.9 验证顺序

每接入一个组件，按以下顺序验证关系：

1. 用一个允许的应用和一个拒绝的应用验证身份与产品权限。
2. 验证首次调用、原样重试和内容冲突的 `Run` 结果。
3. 验证成功、明确失败、超时未知三种执行终态。
4. 验证预留、结算、释放与余额的事务结果。
5. 停止下游系统，恢复后验证 Outbox 补投和唯一计费。
6. 按 `run_id` 对比账本、Lago 和报表库。
