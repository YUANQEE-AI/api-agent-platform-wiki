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

YQ Dev 将外部请求转换为 A2A `SendMessage`。`run_id` 作为平台调用标识，A2A 的 `messageId` 作为一次内部消息标识，`contextId` 只表示 Agent 会话上下文。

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

平台将 A2A 结果映射为 `accepted`、`running`、`completed`、`failed`、`cancelled` 或 `unknown`。A2A 连接断开不能直接映射为 `failed`，必须查询或保留 `unknown`。

## 工具和模型边界

Kagent 负责模型、Skill、工具和子 Agent 的编排。MCP 服务负责工具级资源授权。平台 API Key 不直接传给 MCP 工具，工具使用独立服务凭证或受信调用上下文。

每次 Agent Run 至少审计 Agent 版本、模型标识、工具名称、参数摘要、结果状态和时间。提示词、模型响应和文件内容按业务数据保密等级保存。
