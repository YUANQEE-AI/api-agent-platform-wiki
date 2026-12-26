# 四种调用场景交互示例

本章用 HTTP、JSON 和内部认证上下文展示四种调用场景。示例用于帮助理解身份、调用程序、访问授权、Run、用量和计费之间的关系。字段和路径以各自的正式协议为准，示例中的标识符不可直接用于生产环境。

四种场景共用以下处理骨架：

```text
调用方
  ↓
Gravitee Gateway
  ├─ 验证 API Key 或 OAuth2 Token
  ├─ 执行网关流量策略
  └─ 转发可信认证信息
        ↓
Platform Core
  ├─ 识别 application 和 client
  ├─ 检查 access_grant
  ├─ 解析 principal、tenant 和 customer_account
  ├─ 创建或查询 run
  ├─ 调用 HTTP 产品或 Agent 产品
  ├─ 写入 usage_event 和 audit_event
  └─ 按产品配置执行或跳过商业计费
```

## 1. 开发者平台 { #1-开发者应用 }

### 适用情况

开发者通过 Keycloak 登录自研控制台，管理应用和访问授权。开发者自己的程序使用 API Key 或应用级 OAuth2 调用平台产品。开通和密钥交付见[开发者平台的实现](developer-platform.md)。

### 交互顺序

```text
开发者浏览器 → 自研控制台 → Keycloak → 自研控制台
控制台后端 → Platform Core → Gravitee 管理接口
开发者程序 → Gravitee Gateway → Platform Core → HTTP 产品或 Agent 产品
```

### 程序调用

```http
POST http://localhost:18082/v1/{product-path} HTTP/1.1
Host: localhost:18082
X-Gravitee-Api-Key: <developer-subscription-key>
Idempotency-Key: dev-request-001
X-Request-Id: req-dev-001
Content-Type: application/json

{"input":"product-defined"}
```

### 平台内部认证上下文

```json
{
  "application_id": "app_developer_demo",
  "client_id": "app_developer_demo",
  "principal_id": null,
  "auth_method": "api_key",
  "scopes": ["product.invoke"],
  "access_grant_id": "grant_developer_product",
  "tenant_id": "tenant_developer_demo",
  "request_id": "req-dev-001"
}
```

开发者登录主要发生在管理面。运行时 API Key 识别调用应用，不能自动证明某个具体开发者正在执行这一次程序调用。应用绑定的客户账户承担产品计费，是否收费由产品计价配置决定。

## 2. 2C 业务应用

### 适用情况

最终客户登录业务应用。业务后端验证客户的 OIDC 身份，再使用 Service Account OAuth2 代表业务应用调用平台。用户身份由业务后端从已验证会话映射为 `principal`、`tenant` 或业务账户上下文。

### 交互顺序

```text
客户浏览器 → 业务应用 → Keycloak
业务后端 → Keycloak 验证用户身份
业务后端 → Gravitee Gateway → Platform Core → 产品运行时
```

### 平台调用

```http
POST http://localhost:18082/v1/{product-path} HTTP/1.1
Host: localhost:18082
Authorization: Bearer <shop-backend-service-token>
Idempotency-Key: order-20261225-001
X-Request-Id: req-shop-001
Content-Type: application/json

{"input":"product-defined"}
```

用户身份不会由浏览器直接伪造到平台请求体中。业务后端先完成身份验证，再由服务端生成可信的用户上下文。

### 平台内部认证上下文

```json
{
  "application_id": "app_shop",
  "client_id": "svc_shop_backend",
  "principal_id": "prn_customer_123",
  "auth_method": "client_credentials",
  "scopes": ["product.invoke"],
  "access_grant_id": "grant_shop_product",
  "tenant_id": "tenant_shop",
  "request_id": "req-shop-001"
}
```

业务应用保存客户、订单、文件和会话的业务关系。平台按照接入时配置的应用、租户或客户账户确定计费归属，请求体不能改变这一归属。业务服务还要单独检查客户是否有权访问具体业务资源。

## 3. 内部应用 · 人工操作

### 适用情况

内部员工登录内部业务应用。后端使用 Service Account OAuth2 调用平台，员工身份用于业务授权和审计。内部运营能力默认不建立商业计费订阅。

### 交互顺序

```text
内部员工浏览器 → 内部业务应用 → Keycloak
内部业务后端 → Gravitee Gateway → Platform Core → HTTP 产品或 Agent 产品
```

### 平台调用

```http
POST http://localhost:18082/v1/{product-path} HTTP/1.1
Host: localhost:18082
Authorization: Bearer <internal-app-service-token>
Idempotency-Key: internal-manual-001
X-Request-Id: req-internal-user-001
Content-Type: application/json

{"input":"product-defined"}
```

### 平台内部认证上下文

```json
{
  "application_id": "app_internal_console",
  "client_id": "svc_internal_console",
  "principal_id": "prn_employee_42",
  "auth_method": "client_credentials",
  "scopes": ["product.invoke"],
  "access_grant_id": "grant_internal_product",
  "tenant_id": "tenant_company",
  "request_id": "req-internal-user-001"
}
```

这次调用同时记录调用程序和操作员工。员工身份用于业务权限和审计，Service Account 用于程序鉴权。默认不产生商业报价、收费单或账单，平台仍记录 `run`、`usage_event` 和 `audit_event`。

## 4. 内部应用 · 后台任务

### 适用情况

定时任务、队列消费者或系统自动化程序在没有人类操作者的情况下调用平台。后台程序使用 Service Account OAuth2，审计主体使用服务账号。

### 交互顺序

```text
调度器或队列 → 后台 Worker
后台 Worker → Gravitee Gateway → Platform Core → HTTP 产品或 Agent 产品
```

### 平台调用

```http
POST http://localhost:18082/v1/{product-path} HTTP/1.1
Host: localhost:18082
Authorization: Bearer <worker-service-token>
Idempotency-Key: worker-job-20261225-001
X-Request-Id: req-worker-001
Content-Type: application/json

{"input":"product-defined"}
```

### 平台内部认证上下文

```json
{
  "application_id": "app_docdesk",
  "client_id": "svc_docdesk_worker",
  "principal_id": null,
  "auth_method": "client_credentials",
  "scopes": ["ocr.invoke"],
  "access_grant_id": "grant_docdesk_ocr",
  "tenant_id": "tenant_company",
  "request_id": "req-worker-001"
}
```

`principal_id` 为空表示这次调用没有人类操作者。它仍然有 `application_id`、`client_id`、访问授权、`run`、用量和审计。内部后台任务默认不建立商业计费订阅，也不需要 API Key。需要商业计费的产品可以单独启用计费配置。

## 四种场景的共同结果

无论是哪一种场景，平台都应能得到以下关系：

```json
{
  "application_id": "app_example",
  "access_grant_id": "grant_example",
  "run_id": "run_example",
  "usage_event_id": "usage_example",
  "audit_event_id": "audit_example"
}
```

场景之间变化的是人类身份、程序凭证和商业计费配置。访问授权、Run、用量和审计语义保持一致。只有产品明确启用商业计费时，平台才继续生成报价、收费单或账单。

## 示例的规范边界

- 示例中的 HTTP 路径表示统一产品入口，具体产品必须在自己的契约中声明真实路径和字段。
- `principal_id`、`tenant_id` 和客户账户归属由服务端认证上下文和平台状态推导，客户端不能覆盖。
- API Key 和 Service Account Token 只出现在受控程序或后端，浏览器不持有平台调用凭证。
- 认证上下文示例用于说明内部关联，不是客户端可以直接提交的请求体。
- 正式字段、状态码、错误码、幂等和重试规则以[协议基础](protocols.md)、[HTTP API 契约](http-contract.md)和[Agent 与 A2A 契约](agent-contract.md)为准。
