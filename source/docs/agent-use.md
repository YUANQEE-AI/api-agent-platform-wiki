# 调用 Agent

企业 Agent 在网关后面运行。它调用内部 MCP 工具，并返回回答。

## 对接应用的请求

| 请求头             | 值                                               |
|--------------------|--------------------------------------------------|
| Content-Type       | application/json                                 |
| X-Gravitee-Api-Key | 本应用对应产品的有效订阅 Key                     |
| Idempotency-Key    | 每次新业务生成唯一编号，例如 UUID，最多 128 字符 |

请求发送到 `http://localhost:18082/v1/agent`，正文为 `{"input":"请读取企业 API 规范"}`。

## 追问同一会话

取上次返回的 `result.session_id`，与新问题一起传入。例如 `{"session_id":"上次得到的值","input":"失败如何处理？"}`。追问仍是新调用，必须使用新的幂等键。

会话续接按客户校验，不具备员工级隔离。测试模型只用于验证工具链，不能用来评估开放式问答质量。

## 在 kagent 中检查

要确认工具返回了什么，先打开 kagent 的 Agent 页面。直接在 kagent 中聊天不会产生本平台的收费流水。

![Agent 返回的工具结果与回答](images/answer.png)

*result 是企业工具的返回值。最下方是测试模型整理的回答。*
