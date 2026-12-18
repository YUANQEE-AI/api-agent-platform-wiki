# 调用普通 HTTP API

应用直接向 Gravitee 网关发送 HTTP 请求。普通接口不需要 Agent、模型、会话编号或 A2A 消息。下面的请求与响应取自本机回显接口。

## 1　确认地址与凭据

1. 在开发者门户打开目标产品，查看 `Access URL` 和接口文档。
2. 在 `My subscriptions` 中选择调用应用和目标产品。取得该产品的有效订阅密钥。参见[应用与订阅](apps.md)。
3. 确认管理员已完成[账户绑定和产品授权](customers.md)。首次成功调用消耗 1 美分测试额度。

本机网关地址为 `http://localhost:18082`。GitHub Pages 只托管文档。远程应用必须使用实际部署环境的网关地址。下列路径、请求体与费用均针对本机回显产品。

## 2　发送请求

在 HTTP 客户端中选择 `POST`，设置以下字段。将尖括号内的占位符替换为实际值。

```http
POST /v1/echo HTTP/1.1
Host: localhost:18082
X-Gravitee-Api-Key: <回显产品的订阅密钥>
Idempotency-Key: <本次请求的唯一编号>
Content-Type: application/json

{"input":"hello"}
```

密钥标识订阅。幂等键标识一次逻辑调用。应用不提交客户编号、内部认证头或后端地址。

### cURL 示例

以下示例适用于 macOS 的 zsh。输入密钥时终端不显示字符。第一段生成新的幂等键，第二段执行请求。

```zsh
GATEWAY_URL='http://localhost:18082'
read -rs 'TRIAL_KEY?输入回显产品的订阅密钥：'
printf '\n'
REQUEST_ID=$(uuidgen)
```

```zsh
curl -i "$GATEWAY_URL/v1/echo" \
  -H "X-Gravitee-Api-Key: $TRIAL_KEY" \
  -H "Idempotency-Key: $REQUEST_ID" \
  -H 'Content-Type: application/json' \
  --data '{"input":"hello"}'
```

## 3　读取响应

本机首次请求返回 `HTTP 200`。以下为实际响应，后续新请求的 `run_id` 会不同。

```json
{
  "run_id": "b09c9e0a0f23adce361f452109d57ec5",
  "product": "echo",
  "result": {
    "echo": {"input": "hello"},
    "service": "internal-http-demo"
  },
  "usage": {"units": 1, "price_cents": 1, "cost_cents": 1}
}
```

应用读取 `result.echo` 获取回显内容。`run_id` 用于[核对费用](billing.md)。`usage.cost_cents` 为本次调用的费用。其他普通接口的结果字段由各自的产品契约定义。

## 4　验证重试与错误

在同一终端里只重复执行第二段命令。平台识别相同的幂等键和请求体，返回原调用记录。

| 本机测试条件 | 实测 HTTP 响应 | 调用方处理 |
| --- | --- | --- |
| 首次请求 | `200`，返回新的 `run_id` | 保存编号和结果 |
| 原键、原内容重试 | `200`，`Idempotency-Replayed: true`，`run_id` 与费用均不变 | 复用原结果，不重复累计费用 |
| 原键、不同内容 | `409`，`idempotency_payload_conflict` | 重试时恢复原内容。独立的新请求使用新键。 |
| 省略订阅密钥 | `401 Unauthorized` | 核对产品订阅和密钥 |

新调用前重新执行 `REQUEST_ID=$(uuidgen)`。测试结束后执行 `unset TRIAL_KEY REQUEST_ID GATEWAY_URL` 清除临时变量。

## 5　执行边界

本机回显逻辑在业务适配服务内执行。接入独立 HTTP 后端时，适配服务还要按路由配置构造上游请求。参见[普通 HTTP API 调用时序](integration.md#http-api)。只有[Agent 任务路径](agent-flow.md)使用 A2A。
