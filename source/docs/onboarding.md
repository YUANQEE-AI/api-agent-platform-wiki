# 06　服务接入与权限验收

当前本机已发布普通 HTTP、OCR 和 Agent 服务。所有服务都通过 Gravitee 暴露，Platform Core 根据服务绑定选择执行端并关联 Lago 用量指标。

## 已发布服务

| 服务 | 执行端 | 计量指标 | 内部应用 | 外部应用 |
| --- | --- | --- | --- | --- |
| `POST /v1/echo` | HTTP 示例服务 | `yq_echo`，按次 | 可调用 | 按订阅和余额 |
| OCR 服务 | RapidOCR PP-OCRv6 | `yq_ocr`，按处理页数 | 可调用 | 按订阅和余额 |
| Agent 服务 | kagent + `Qwen4-35B-A3B` | `yq_agent`，按任务次数 | 可调用 | 按订阅和余额 |

Agent 当前连接三个 MCP 工具：`list_products`、`get_product` 和 `search_yuanqee`。Agent 任务由 kagent 组织模型推理和工具调用，调用方仍然通过普通 HTTP API 访问。

## 6.1 服务绑定的配置

管理员在 [业务运营平台 · 服务绑定](http://localhost:18090/#/services)中维护以下内容：

| 配置项 | 作用 |
| --- | --- |
| Gravitee API | 选择应用调用的网关产品 |
| 执行目标 | 指定 HTTP 后端或 kagent Agent |
| 请求映射 | 将公开请求字段映射为后端字段 |
| 开放范围 | 所有订阅应用或仅内部应用 |
| 关联计量 | 选择 Lago 指标和用量数量来源 |
| 超时 | 限制后端或 Agent 执行时间 |

按次服务的数量字段留空，平台自动记录 `units = 1`。OCR 等按量服务填写原始响应字段，例如 `usage.processed_pages`。

## 6.2 运行检查

在服务绑定中点击**检查变更**，确认：

1. Gravitee API 和 Plan 已存在；
2. HTTP 后端或 Agent Card 可以访问；
3. 请求映射字段有效；
4. Lago 指标存在并属于当前套餐；
5. 内部服务使用 `internal-v1`，外部服务使用 `api-cny-v1`。

再点击**试运行并验证用量**。试运行只验证执行端和响应映射，不扣账户余额，也不作为正式用量事件。

## 6.3 内部应用验收

使用 `robotdog-internel` 的应用密钥调用内部服务，确认：

- API Key 和订阅有效；
- 内部应用标记生效；
- 余额为零仍可调用；
- Platform Core 记录 `billing_mode = internal`；
- Lago 收到 `yq_*` 用量事件；
- Blnk 没有冻结和扣款流水。

## 6.4 外部应用验收

使用外部应用的有效 API Key 调用同一服务，确认：

- 有效订阅可以进入 Platform Core；
- 余额不足时返回 `402 insufficient_balance`；
- 余额充足时进入预付费链路；
- 调用成功后产生 Lago 用量并进入 Blnk 结算。

## 6.5 Agent 和 MCP 验收

在 [kagent](http://localhost:8082/) 中确认 Agent 和 MCP Server 状态为 Ready，再通过 Agent API 调用任务。核对：

- Agent 返回任务状态和结果；
- Agent 产生工具调用记录；
- MCP Server 返回结构化工具结果；
- Platform Core 的 `run_id` 与 Lago 用量事件关联；
- 同一个会话可以继续多轮调用。

当前已经验证 Platform Core 和网关重启后的会话关系恢复。kagent Pod 重建、模型服务故障转移和生产级长任务恢复仍需单独验收。

[返回平台总体设计](index.md) · [查看完整首次调用流程](first-call.md)
