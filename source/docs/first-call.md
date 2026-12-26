# 05　从内部账号到首次调用

本章使用当前本机的 `robotdog-internel` 和应用 `YQ Internal · RobotDog`。该应用使用 `internal-v1`，余额为零也可以调用内部服务。

## 5.1 登录开发者门户

打开 [Gravitee 开发者门户](http://localhost:18085/user/login)，选择 **Keycloak**，使用 `robotdog-internel` 登录。

进入 **Applications → My applications**，找到 `YQ Internal · RobotDog`。

如果应用还没有订阅，打开应用的 **Subscriptions**，订阅 HTTP 回显 API 的本地 API Key Plan。确认状态为 **Accepted** 后，在 API Keys 区域复制密钥。

API Key 只属于这个应用。不要使用 Gravitee 管理密钥，也不要把其他应用的密钥用于本次调用。

## 5.2 核对应用与账户的绑定 { #52-核对-yq-dev-绑定 }

用 `admin` 打开 [业务运营平台 · 应用绑定](http://localhost:18090/#/bindings)，搜索 `YQ Internal · RobotDog`。

确认以下字段：

| 字段 | 期望值 |
| --- | --- |
| 主所有者 | `robotdog-internel` |
| 账户 | `robotdog-internel` |
| 应用类型 | 内部应用 |
| Lago 套餐 | `internal-v1` |
| API 订阅 | HTTP 回显服务的有效 API Key 订阅 |

“确认为内部应用”控制内部 API 的访问资格。服务绑定中的“关联计量”控制用量上报，两者是不同配置。

## 5.3 调用 HTTP 回显服务

应用向 Gravitee 网关发送请求。每次新请求使用新的幂等键，重试同一次请求时沿用原幂等键。

```http
POST http://localhost:18082/v1/echo
X-Gravitee-Api-Key: <YQ Internal · RobotDog 的订阅密钥>
Idempotency-Key: robotdog-demo-001
Content-Type: application/json

{"input":"hello-yq"}
```

预期结果：

- HTTP 状态为 `200`；
- 响应包含 `run_id`；
- `usage.units` 为 `1`；
- `usage.price_cents` 和 `usage.cost_cents` 为 `0`；
- 账户余额和冻结额度保持为 `0`。

调用方也可以使用终端发送请求。将密钥粘贴到本地变量，不要写入文档或提交到代码库。

```zsh
read -rs 'API_KEY?API Key: '
echo
curl -sS http://localhost:18082/v1/echo \
  -H "X-Gravitee-Api-Key: $API_KEY" \
  -H 'Idempotency-Key: robotdog-demo-001' \
  -H 'Content-Type: application/json' \
  -d '{"input":"hello-yq"}' | jq .
```

## 5.4 核对调用和 Lago 用量

1. 复制响应中的 `run_id`。
2. 在 [业务运营平台 · 调用记录](http://localhost:18090/#/runs)搜索该编号。
3. 确认状态为成功，账户为 `robotdog-internel`，计费模式为 `internal`，费用为 `¥0.00`。
4. 打开 [账务对账](http://localhost:18090/#/check)，确认 Lago 事件已经投递。
5. 在 [Lago](http://localhost:8091/login) 的客户订阅 Usage 中查看 `yq_echo` 用量增加 `1`。

Lago 短暂不可用时，Platform Core 会把事件放入 outbox。恢复后再次打开账务对账页面，确认事件已经补报。

## 5.5 验证幂等重放

沿用相同的 API Key、请求体和 `Idempotency-Key` 再次发送请求。预期结果：

- HTTP 状态仍为 `200`；
- `run_id` 与第一次相同；
- 不产生第二条调用记录；
- Lago 不增加第二个用量事件。

如果保持相同幂等键但修改请求体，平台返回 `409 idempotency_payload_conflict`。

## 5.6 外部应用的差异

外部应用仍使用 `api-cny-v1`。它们经过同一网关、服务绑定和 Lago 计量流程，但调用前需要可用余额。余额为零时返回 `402 insufficient_balance`，不会执行后端服务。

[返回登录账号与权限](login.md) · [查看用量和内部套餐](billing.md)
