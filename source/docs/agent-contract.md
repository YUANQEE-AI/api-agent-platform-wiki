# Agent 与 A2A 契约

Agent 对外仍是 HTTP 产品。A2A 只作为平台内部的运行协议，不把 Kagent 的内部对象直接暴露给调用方。

## 外部 Agent API

Agent 产品至少声明以下操作：

| 操作 | 方法 | 结果 |
| --- | --- | --- |
| 提交任务 | `POST /v1/{agent}/runs` | 同步完成返回 `200`，异步受理返回 `202` 和 `run_id` |
| 查询任务 | `GET /v1/{agent}/runs/{run_id}` | 返回当前状态、结果引用、错误和用量 |
| 取消任务 | `POST /v1/{agent}/runs/{run_id}/cancel` | 返回取消受理或最终状态，必须幂等 |
| 继续会话 | `POST /v1/{agent}/runs` | 请求携带业务会话引用，不复用幂等键 |

任务请求至少包含 `input`、可选 `session_id`、执行约束和业务 `tenant_id` 的服务端绑定。不能由请求体指定模型、工具权限或其他租户资源，除非产品契约明确允许。

## A2A 映射

Platform Core 将外部请求转换为部署版本支持的 A2A binding。外部产品始终保持统一 HTTP 契约，不能把 Kagent 的传输方式、端口或内部对象直接暴露给调用方。适配器启动或刷新 Agent 配置时，应读取 Agent Card 或等价的能力描述，确认支持的输入输出模式、流式能力、任务操作和协议版本。

Kagent 版本可能提供 JSON-RPC over HTTP 或 gRPC binding。采用 JSON-RPC 时使用 `SendMessage` 等 A2A 方法，采用 gRPC 时使用对应的 A2A service。部署要求的 `A2A-Version`、认证元数据和 endpoint 必须由适配器配置或能力发现确定，不能硬编码为某一个发行版的默认值。`run_id` 作为平台调用标识，A2A 的 `messageId` 作为一次内部消息标识，`contextId` 只表示 Agent 会话上下文。

```json
{
  "jsonrpc": "2.0",
  "id": "message-123",
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "message-123",
      "role": "ROLE_USER",
      "parts": [{"text": "任务目标"}],
      "contextId": "session-123"
    },
    "configuration": {"returnImmediately": false}
  }
}
```

上例是 JSON-RPC binding 的示例。它不是外部 API 的格式要求，也不限制 Kagent 使用 gRPC 或其他兼容 binding。Platform Core 必须把不同 binding 的结果归一到平台 `run` 状态和错误结构。

平台将 A2A 结果映射为平台 `run` 的 `accepted`、`running`、`succeeded`、`failed`、`cancelled` 或 `unknown`。A2A 的 `completed`、`success` 等部署方状态统一映射为 `succeeded`，外部 HTTP 契约不暴露另一套终态名称。A2A 连接断开不能直接映射为 `failed`，必须查询或保留 `unknown`。

Agent 输入可以是文本、结构化 JSON 或受控文件引用。文件引用必须先通过业务应用和平台授权校验，Agent 不能根据输入字段自行扩大租户、工具或文件访问范围。异步任务的超时、取消和重试都使用原 `run_id` 与幂等键协调，不能因为重新连接就创建新的逻辑任务。

## 工具和模型边界

Kagent 负责模型、Skill、工具和子 Agent 的编排。MCP 服务负责工具级资源授权。平台 API Key 不直接传给 MCP 工具，工具使用独立服务凭证或受信调用上下文。

每次 Agent Run 至少审计 Agent 版本、模型标识、工具名称、参数摘要、结果状态和时间。提示词、模型响应和文件内容按业务数据保密等级保存。

产品若支持流式输出，必须定义事件序号、重连位置、最终状态事件和错误事件。客户端断开只停止传输，不自动撤销已经提交的任务。模型或工具重试必须在同一个 `run_id` 下记录尝试次数和最终计量结果。
