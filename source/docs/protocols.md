# 协议基础

本章定义跨产品复用的身份、调用和响应元数据。产品文档只补充业务字段，不重复定义这些基础语义。

## 身份协议

人类用户使用 OIDC Authorization Code 加 PKCE。后端验证签名、`iss`、`aud`、`exp`、`nbf`、`sub`、`azp`、客户端和角色，并按服务端映射解析租户与账户。服务间调用使用 Keycloak Service Account 或平台受控凭证。令牌过期、签名密钥轮换和撤销都由身份提供方的公开元数据与 JWKS 处理，业务应用不得把邮箱或用户名当作身份主键。

平台 API Key 标识调用应用，不证明人类用户身份。平台在后台将密钥关联到应用及有效的访问授权。业务应用的最终客户身份由业务应用保存，并通过可信的服务端关联到 `tenant_id` 或客户账户。

### 认证上下文

网关和身份层完成认证后，平台把调用归一为内部认证上下文。这个上下文由服务端生成，客户端不能在请求体或自定义请求头中提交、覆盖或伪造。

```json
{
  "application_id": "app_docdesk",
  "client_id": "svc_docdesk_worker",
  "principal_id": null,
  "auth_method": "client_credentials",
  "scopes": ["ocr.invoke"],
  "access_grant_id": "grant_123",
  "tenant_id": "tenant_demo",
  "request_id": "req_123"
}
```

字段含义如下：

| 字段 | 来源 | 说明 |
| --- | --- | --- |
| `application_id` | Gravitee 应用绑定或受信服务映射 | 当前调用所属的应用 |
| `client_id` | Keycloak `azp`、Service Account 或 API Key 映射 | 实际发起请求的程序身份 |
| `principal_id` | 已验证的用户令牌和 Platform Core 主体映射 | 人类身份。后台任务没有人类操作者时为 `null` |
| `auth_method` | 验证结果 | 例如 `api_key`、`client_credentials` 或 `jwt` |
| `scopes` | 令牌和访问授权 | 当前调用允许执行的操作 |
| `access_grant_id` | Platform Core 访问授权 | 应用调用产品的授权关系 |
| `tenant_id` | 成员关系、应用绑定或业务上下文 | 服务端解析出的租户范围 |
| `request_id` | 请求头或平台生成 | 链路和审计关联标识 |

`principal_id` 为空表示该次调用缺少已验证的人类操作者，例如开发者程序仅凭 API Key 调用或后台任务使用服务账号运行。此时审计主体使用 `client_id`，应用、访问授权、Run、用量事件和审计事件仍然必须存在。要求用户身份的操作必须验证用户上下文，不能把客户端提交的 `X-User-Id` 当作 `principal_id`。

## 身份与账户协议

Platform Core 提供身份映射和平台账户开通能力，但不保存密码、不签发 OIDC 令牌，也不替代 Keycloak 的注册和登录。

| 操作 | 方法与路径 | 语义 | 典型状态 |
| --- | --- | --- | --- |
| 确保主体 | `POST /v1/identity/principals/ensure` | 根据已验证的 OIDC 主体幂等创建或更新 `principal` 和关联的 `customer_account` | `200`、`202` |
| 查询账户 | `GET /v1/identity/principals/{principal_id}/account` | 返回主体的账户、状态、默认租户和平台访问状态 | `200`、`404` |
| 绑定租户 | `PUT /v1/identity/principals/{principal_id}/memberships/{tenant_id}` | 幂等创建或更新主体与租户的成员关系和角色 | `200`、`201`、`409` |
| 撤销租户成员关系 | `DELETE /v1/identity/principals/{principal_id}/memberships/{tenant_id}` | 撤销成员关系，保留历史调用和账务记录 | `204`、`404` |
| 授予或撤销平台访问 | `PUT /v1/identity/principals/{principal_id}/access` | 设置 `active`、`suspended` 或 `revoked`，用于平台级访问控制 | `200`、`409` |
| 查询成员关系 | `GET /v1/identity/principals/{principal_id}/memberships` | 返回主体所属租户、角色、状态和生效时间 | `200`、`404` |

面向已登录用户的业务应用应优先使用等价的当前主体路由，避免把可猜测的 `principal_id` 暴露给浏览器：

| 操作 | 方法与路径 | 语义 |
| --- | --- | --- |
| 查询当前账户 | `GET /v1/identity/me/account` | 从已验证令牌解析主体并返回账户与访问状态 |
| 查询当前成员关系 | `GET /v1/identity/me/memberships` | 返回当前主体有权查看的账户和租户成员关系 |

`/principals/{principal_id}` 路由用于受控后端和管理端。普通用户只能访问 `me` 路由，租户管理员只能访问自己租户范围，平台管理员才能跨租户访问。

### 请求与响应示例

`ensure` 的请求体只携带资料提示和业务默认值，主体主键从已验证的 OIDC 上下文取得：

```http
POST /v1/identity/principals/ensure HTTP/1.1
Authorization: Bearer <service-or-user-token>
Idempotency-Key: ensure-01J...
Content-Type: application/json

{"display_name":"Ada","default_tenant_id":"tenant-demo"}
```

```json
{
  "principal": {
    "principal_id": "prn_123",
    "issuer": "http://localhost:8080/realms/platform",
    "subject": "kc-subject",
    "status": "active"
  },
  "account": {
    "account_id": "acct_123",
    "account_type": "person",
    "status": "active"
  },
  "provisioning_state": "ready",
  "request_id": "req_123"
}
```

首次开通允许返回 `202 Accepted`，并将 `provisioning_state` 设为 `pending`。同一幂等键必须返回同一主体和账户，不得因为重试创建第二个账户。

成员关系写入的最小请求体如下：

```json
{"role":"member","status":"active","reason":"customer_onboarding"}
```

平台访问变更的最小请求体如下：

```json
{"status":"suspended","reason":"security_review"}
```

账户访问变更至少支持 `active`、`suspended` 和 `revoked`。`revoked` 只能由平台管理员或账户所有者在受控流程中设置，恢复访问必须产生新的审计事件。

`ensure` 的主体标识必须来自已验证令牌的 `iss` 和 `sub`，或来自受信的内部签名上下文。服务端忽略请求体中同名的 `issuer`、`subject`、`account_id` 和 `tenant_id` 字段。邮箱、用户名和显示名称只能作为资料提示，不能改变主体归属。

所有写操作都要求受控用户令牌或受控服务凭证，并带 `Idempotency-Key`。成员绑定、平台访问变更和撤销必须记录操作者、原因、旧状态、新状态和 `X-Request-Id`。普通用户只能确保自己的主体并读取自己的账户，租户管理员只能操作自己租户，平台管理员才能跨租户管理。任何操作都不能自行授予更高角色或绕过订阅授权。

身份上下文按以下顺序解析：令牌的 `iss`、`sub` 和 `azp` 是可信来源，网关注入的应用标识用于确定 `application_id`，租户和账户必须从服务端成员关系与订阅状态推导。请求体、查询参数和客户端自定义身份头不能覆盖这些值。

账户开通可以是同步完成，也可以返回 `202` 和 `provisioning_state=pending`。调用方使用主体或账户查询接口轮询，不得通过重复创建请求推进开通。开通失败返回稳定错误码，不能创建半成品账户后静默继续调用。

## 请求元数据

| 名称 | 方向 | 要求 |
| --- | --- | --- |
| `X-API-Key` | 调用方 → Gateway | 平台公共接口使用 API Key 认证时必填。只允许出现在受控客户端或后端 |
| `Authorization` | 调用方 → Gateway | OAuth/JWT 或统一收费用户授权时使用 |
| `Idempotency-Key` | 调用方 → Gateway | 所有有副作用或可计费操作必填，最长 128 字符 |
| `X-Request-Id` | 调用方 ↔ 平台 | 可选的链路标识。平台缺失时生成 |
| `X-Platform-Run-Id` | 平台 → 调用方 | 平台生成的逻辑调用编号，写入响应和审计 |
| `traceparent` | 调用方 ↔ 平台 | 遵循 W3C Trace Context 的链路追踪上下文 |
| `Content-Type` | 调用方 → 平台 | 有请求体时声明媒体类型，默认只接受 `application/json` |
| `Accept` | 调用方 → 平台 | 声明响应媒体类型，默认 `application/json` |

`X-API-Key` 是目标公共契约，尚未切换本机网关。既有客户端迁移前保留原入口，旧请求头仅用于兼容；同一请求携带新旧两种密钥头时拒绝处理。不能把密钥放进 URL 或日志。

网关生成的应用标识属于可信元数据。业务适配层必须清除客户端提交的同名身份头，再使用网关签名或内部共享凭证校验来源。

平台不得把客户端自定义的 `X-User-Id`、`X-Tenant-Id`、`X-Account-Id` 或等价头直接当作授权依据。需要向下游传递调用上下文时，使用内部签名的上下文或服务端查询结果。

## 事件与回调协议

异步产品可以通过状态查询提供结果，也可以向受控回调地址投递事件。回调不是业务成功的唯一依据，调用方仍可使用 `run_id` 查询最终状态。

事件信封至少包含 `event_id`、`event_type`、`event_version`、`occurred_at`、`run_id`、`tenant_id`、`application_id` 和 `data`。事件编号全局唯一且不可复用，投递方使用签名请求头和时间戳防重放，接收方按 `event_id` 幂等处理。

平台至少保留以下事件类型：`run.accepted`、`run.succeeded`、`run.failed`、`usage.recorded`、`charge.settled` 和 `charge.review_required`。投递失败按指数退避重试，超过策略上限进入死信或人工处理，不能重新执行原业务 Run。

充值、退款和发票的对外事件为 `topup.credited`、`refund.succeeded` 和 `invoice.issued`，字段与状态见[充值、退款与对账契约](payment-contract.md)。

### 入站回调

平台自身也会接收第三方回调，例如支付渠道通知。入站回调与平台对外事件方向相反，规则如下。

1. 在读取业务字段前完成签名验证。验签失败返回 `401`，不写业务表。
2. 按 `channel + transaction_id` 或等价的外部事件编号去重。重复投递返回相同应答，不产生第二次副作用。
3. 在对方要求的时限内应答，支付渠道通常为 5 秒。业务处理可以异步，但应答前必须完成持久化去重。
4. 只保存脱敏摘要，不保存完整卡号、证件号和敏感个人字段。
5. 回调不是唯一事实来源，必须保留主动查单或对账补偿路径。

每个公开产品必须同时发布 OpenAPI 3.1 文档和可复用的 JSON Schema。文档至少覆盖路径、参数、请求与响应模型、`securitySchemes`、状态码、错误码、幂等要求、分页、异步状态查询和回调定义。示例可以使用本机地址，但不能把本机地址写进可部署的默认配置。

## 统一响应元数据

成功或失败响应都应返回 `X-Request-Id`。已经创建或受理逻辑调用的响应应返回 `run_id`。异步结果必须提供查询地址或等价的状态查询字段。

错误响应使用统一结构：

```json
{
  "error": {
    "code": "idempotency_conflict",
    "message": "request body differs from the original request",
    "details": {"field": "document_id"},
    "request_id": "req-123"
  }
}
```

`code` 是稳定机器可读值，`message` 可以本地化。调用方不得根据自然语言判断业务分支。

错误码至少按认证、授权、参数、幂等、资源状态、额度、下游依赖和内部故障分类。新增错误码可以兼容，改变既有错误码语义属于破坏性变更。

## 版本协议

外部路径使用 `/v1/` 这样的主版本。兼容变更可以增加可选字段和错误详情，不能删除字段、改变字段含义或收紧既有合法值。破坏性变更发布新的主版本和产品订阅。

废弃接口必须先标记文档状态，并在响应中提供 `Deprecation` 或 `Sunset` 信息。事件和异步结果也遵循同样的版本兼容规则。
