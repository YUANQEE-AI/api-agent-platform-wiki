# 07　核心关系与适配边界

开源组件分别管理用户登录、API 入口、Agent 运行和计费。它们没有共享的应用、客户、权限或调用模型。平台必须由业务适配服务统一这些关系，再把各组件接入统一的调用链。

## 7.1 关系总览

![平台组件之间的核心关系与适配边界](images/adaptation.svg)

*图 7-1　实线表示调用、写入或查询结果，虚线表示异步投递计量事件。*

图源文件：[下载 Mermaid 源文件](diagrams/adaptation.mmd)。

图中的箭头表示需要定义的接口，不表示开源组件之间存在原生联动。业务适配服务是关系的协调者。平台账本是实时准入和结算的事实源。Lago 是账期计费系统。

本章同时描述当前原型和目标设计。写明“当前原型”的内容以本机代码为准。没有标注的接口名称是目标设计中的抽象边界。

## 7.2 先看一笔请求

先不看接口名。假设一个应用调用一个已经发布的产品，平台会按下面的顺序处理：

1. **应用发请求。** 应用只访问 Gravitee 网关，提交产品路径、订阅 Key、幂等键和业务参数。
2. **网关验身份。** Gravitee 检查 Key 是否属于这个产品。通过后，网关把“这是哪个应用调用的”传给业务适配服务。
3. **适配层查关系。** 业务适配服务根据应用编号查出客户、产品权限和计费账户。目标设计还会关联组织和订阅。它创建本次调用记录，并预留额度。
4. **适配层选执行端。** 普通 API 走后端 HTTP 服务。Agent API 走 kagent。kagent 再按配置调用模型、Skill 和 MCP 工具。
5. **适配层收结果。** 适配服务把后端或 Agent 的结果转换成平台统一响应，并确定调用成功、明确失败或状态未知。
6. **平台记账。** 适配服务结算或释放预留额度，同时写入一条待发送的计量事件。
7. **投递与对账。** 后台把计量事件发送给 Lago。YQ Dev 按调用编号核对账本和 Lago 的记录。

因此，适配层的工作可以概括为四件事：确认“谁在调用”，确认“调用什么”，把请求送到正确的执行端，最后把结果和费用记下来。

## 7.3 为什么需要业务适配服务

这些组件各自只知道自己负责的那一段：

| 组件 | 它知道什么 | 它不知道什么 |
| --- | --- | --- |
| Gravitee | API、Plan、Application、订阅 Key | 客户余额、业务资源权限、最终费用 |
| kagent | Agent、模型、Skill、工具、任务 | API 订阅、客户归属、平台额度 |
| Lago | 计量事件、账期、账单、发票 | 请求是否允许执行、后端是否成功 |
| 业务适配服务 | 应用与客户关系、执行结果、账本状态 | 具体模型推理和具体业务资源实现 |

如果没有适配服务，网关会认为“订阅有效”就放行，Lago 会认为“收到事件”就计费，但没有组件能回答“这个请求属于谁、是否有额度、失败后是否退款”。

## 7.4 适配层要保存哪些关系

这里的“对象”就是平台需要保存的记录。先理解中文含义，再看英文名称。

| 中文记录 | 英文名称 | 用途 | 关联的开源对象 |
| --- | --- | --- | --- |
| 组织 | `Organization` | 目标设计中说明应用属于哪个内部团队或外部客户 | Gravitee 组织；Lago 客户 |
| 应用 | `Application` | 说明哪个程序发起请求 | Gravitee Application；同步的 `owned_apps` 表 |
| 个人账户 | `PersonalAccount` | 根据 Keycloak 用户 ID 确定扣费账户 | `personal_accounts` 表、Lago 客户及其计费订阅 |
| 订阅 | `Subscription` | 说明应用可以调用哪个产品 | Gravitee Subscription、Plan |
| 产品 | `Product` | 说明路径、输入输出、价格和执行端 | Gravitee API；当前原型的产品配置；Lago 指标 |
| Agent 配置 | `Agent` | 说明使用哪个模型、提示词、Skill 和工具 | kagent Agent、Template、ModelConfig |
| 调用记录 | `Run` | 记录一次外部请求从开始到结束的状态 | 当前原型的 `runs` 表；Lago 交易 |
| 会话记录 | `Session` | 关联同一个 Agent 的多轮请求 | 当前原型的 `agent_sessions` 表；未来 Memory 记录 |
| 计量事件 | `UsageEvent` | 把一次调用的费用发送给 Lago | 当前原型的 Outbox 记录；Lago 用量 |

这些记录解决的是“同一个请求在多个系统里如何对上”。一个 `Run` 只有一个 `run_id`。原样重试仍使用这个编号。当前原型直接使用 `run_id` 作为 Outbox 主键和 Lago `transaction_id`。目标设计可以再增加独立的 `usage_event_id`，但不能改变 `run_id` 的幂等语义。

## 7.5 第一条适配关系：Gravitee 到业务适配服务

Gravitee 负责“能不能进入”。适配服务负责“进来以后属于谁、能调用什么、扣哪个账户”。

| 步骤 | Gravitee 的功能 | 适配服务的功能 |
| --- | --- | --- |
| 验证 Key | 检查 API Key、产品和 Plan | 接收网关确认后的应用编号 |
| 传递身份 | 通过 Gateway Flow 写入应用标识，并移除调用方提交的身份头 | 校验网关来源和共享密钥，按应用编号查询主所有者和账户 |
| 处理限流 | 按 Plan 返回 `429` | 不执行请求，也不预留额度 |
| 返回拒绝 | 订阅密钥无效时拒绝转发 | 缺少绑定或账户停用返回 `403`，余额不足返回 `402`，无法确认最新归属返回 `503` |

**调用时**，Gravitee Flow 写入 `X-Lab-Application`。适配服务入口核对来源地址，检查应用编号是否为唯一的 UUID，再转发应用编号并附加 `X-Lab-Gateway`。业务处理程序校验共享密钥，查询应用与个人账户的绑定。调用方不能通过请求体指定扣费账户。

**同步归属时**，本机每 5 秒从 Gravitee 的 MongoDB 读取有效应用的 `PRIMARY_OWNER`，用该用户的 `sourceId` 对应 Keycloak 的 `sub`。登录名和显示名都可能变化，关联使用稳定的用户 ID。归属快照超过 30 秒未更新时，暂停新调用。该读取方式依赖 Gravitee 内部字段，升级时须验证字段和角色映射。

## 7.6 第二条适配关系：业务适配服务到执行端

适配服务根据产品配置选择一种执行端。两种执行端共用权限、幂等、额度和结算流程。

### 普通 HTTP 后端

适配服务把平台请求翻译成后端能理解的 HTTP 请求：映射方法、路径、查询参数和请求体，注入后端凭据，再把后端状态码和响应体翻译成平台响应。调用方的 Gravitee Key 不会转发给后端。

| 适配输入 | 后端请求 | 适配输出 |
| --- | --- | --- |
| 产品路径、JSON 参数、服务端凭据 | HTTP method、URL、headers、query、body | 统一响应体、业务状态、实际用量 |

后端返回明确成功或明确失败时可以结算。连接超时而无法知道后端是否执行时，状态为 `unknown`，必须先查询后端终态，不能直接重试。

### kagent Agent

适配服务把平台的 Agent 请求翻译成 A2A `SendMessage`。kagent 再负责模型推理、Skill 加载和 MCP 工具调用。

当前原型通过 kagent 的 JSON-RPC A2A 入口发送 `SendMessage`。平台请求需要转换为下面的内部消息结构：

```json
{
  "jsonrpc": "2.0",
  "id": "request-123",
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "message-123",
      "role": "ROLE_USER",
      "parts": [{"text": "任务目标"}],
      "contextId": "upstream-session-123"
    },
    "configuration": {"returnImmediately": false}
  }
}
```

首次调用省略 `contextId`。继续会话时使用上一次 A2A 返回的上下文编号。当前适配服务等待这次 `SendMessage` 返回任务结果，没有单独实现任务查询接口。目标设计才需要把任务提交、查询和取消拆成独立操作。

目标设计把 A2A 结果转换成平台状态：`submitted` 对应 `accepted`，执行中对应 `running`，完成对应 `completed`，失败或取消对应 `failed` 或 `cancelled`。无法确认终态时返回 `unknown`。当前原型只在同步请求中检查完成、失败和拒绝结果，没有独立的 `accepted`、`running` 或 `unknown` 持久化状态。

## 7.7 第三条适配关系：kagent 到 MCP 工具

kagent 通过 `RemoteMCPServer` 连接工具服务。MCP 客户端用 `tools/list` 发现工具，用 `tools/call` 执行工具。

适配分成两层：

1. **平台层**在发布 Agent 前限制工具白名单，例如只允许 `company_policy`。
2. **工具服务**在执行 `tools/call` 时应检查具体资源权限，并返回结构化结果或错误。本机样本只验证工具发现、调用和审计，没有接入真实资源权限。

MCP Server 不接收 Gravitee API Key。当前样本没有向 MCP 工具传递调用主体，工具服务只返回固定的验证结果。生产接入需要传递独立的服务凭据或受信调用上下文。工具审计至少保存工具名、参数摘要、结果状态和调用时间。

## 7.8 第四条适配关系：平台账本与 Lago

平台账本在调用时结算费用。Lago 异步接收计量事件，按客户和账期汇总。

| 系统 | 在线请求时做什么 | 不做什么 |
| --- | --- | --- |
| 平台账本 | 预留、结算、释放、幂等 | 生成账期发票 |
| Lago | 接收用量、汇总账期、生成账单 | 判断请求能否执行 |

结算和 Outbox 必须在同一个平台数据库事务中提交。Outbox Worker 调用 Lago `POST /api/v1/events`。成功或明确的重复交易标记为已投递，其他错误保留待重试。补投事件不能重新执行原业务请求。

[首次调用](first-call.md#ledger)对应的计量事件节选如下。

```json
{
  "transaction_id": "34610f7d6699ce47d209bb2cf28662bb",
  "external_subscription_id": "user-7f2cdcad650f5783a209952ceb6e45ff",
  "code": "api_cost_cents",
  "properties": {"units": 1, "cost_cents": 1, "currency": "CNY", "product": "echo"}
}
```

YQ Dev 的「账务对账」调用 Lago `GET /api/v1/events`，按 `transaction_id` 匹配平台的 `run_id`。对账检查订阅、应用、产品、币种和金额，区分待投递、缺少事件、重复事件和明细不符。

## 7.9 适配接口名称

理解完请求流程后，再看接口名称：

| 接口名称 | 中文作用 | 对接对象 |
| --- | --- | --- |
| `CallerContext` | 保存“谁在调用”的可信信息 | 校验 `X-Lab-Gateway` 后，用 `X-Lab-Application` 查询应用归属和个人账户 |
| `HttpConnector.invoke()` | 把平台请求发给普通 HTTP 后端 | 当前样本的回显和 OCR 在适配服务进程内执行；独立后端连接器属于目标设计 |
| `AgentConnector.submit()` | 把平台任务提交给 kagent | 当前由 `agent_call()` 直接发送 JSON-RPC `SendMessage`；目标设计抽象为连接器 |
| `AgentConnector.get_status()` | 查询 A2A 任务最终状态 | 当前未单独实现；当前请求等待 `SendMessage` 完成，目标设计需要补充 |
| `ToolPolicy` | 限制 Agent 可以发现和调用哪些工具 | 当前由 kagent `AgentTemplate` 的工具列表实现；适配层策略接口属于目标设计 |
| `RunRepository.reserve()` | 创建调用并冻结预计额度 | 当前由 `business()` 中的 SQLite 事务实现；目标设计可抽象为仓储接口 |
| `RunRepository.settle()` | 按最终结果扣除实际费用 | 当前由 `business()` 中的 SQLite 事务实现；目标设计可抽象为仓储接口 |
| `RunRepository.release()` | 失败或取消时释放冻结额度 | 当前由 `business()` 和启动恢复逻辑实现；目标设计可抽象为仓储接口 |
| `UsagePublisher.publish()` | 把已结算调用发送给 Lago | 当前由 `outbox_worker()` 直接调用 Lago API；目标设计可抽象为发布接口 |

这些名称是平台拟定义的内部接口，不是 Gravitee、kagent 或 Lago 自动提供的 API。当前原型有对应的代码路径，但没有全部封装成这些接口。它们用于后续把多个框架的具体调用与平台业务规则分开。

## 7.10 适配服务的实现边界

业务适配服务需要实现：

1. 应用、组织、订阅、产品和计费账户的映射。
2. 可信调用上下文和伪造身份头防护。
3. 普通 HTTP、A2A 和 MCP 的请求与状态转换。
4. 幂等、额度预留、结算、释放和调用记录。
5. Outbox 到 Lago 的投递、重试、死信和去重。
6. 平台账本与 Lago 计量事件的字段映射与差异查询。

配置中心可以生成路由、Agent 引用、计价参数和计量字段，但不能替代这些运行时接口。新增执行协议时，必须增加连接器、状态映射和契约测试。

## 7.11 验证顺序

每接入一个组件，按以下顺序验证关系：

1. 用一个允许的应用和一个拒绝的应用验证身份与产品权限。
2. 验证首次调用、原样重试和内容冲突的 `Run` 结果。
3. 验证成功、明确失败、超时未知三种执行终态。
4. 验证预留、结算、释放与余额的事务结果。
5. 停止下游系统，恢复后验证 Outbox 补投和唯一计费。
6. 按 `run_id` 对比平台账本与 Lago 计量事件。
