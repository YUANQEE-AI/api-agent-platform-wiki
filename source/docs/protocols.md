# 协议基础

本章定义跨产品复用的身份、调用和响应元数据。产品文档只补充业务字段，不重复定义这些基础语义。

## 身份协议

人类用户使用 OIDC Authorization Code 加 PKCE。后端验证签名、`iss`、`aud`、`exp`、`sub`、客户端和角色。服务间调用使用 Keycloak Service Account 或平台受控凭证。

平台 API Key 由 Gravitee 订阅生成，只标识调用应用。业务应用的最终客户身份由业务应用保存，并通过可信的服务端关联到 `tenant_id` 或客户账户。

## 请求元数据

| 名称 | 方向 | 要求 |
| --- | --- | --- |
| `X-Gravitee-Api-Key` | 调用方 → Gateway | 使用 API Key 订阅时必填。只允许出现在受控客户端或后端 |
| `Authorization` | 调用方 → Gateway | OAuth/JWT 或统一收费用户授权时使用 |
| `Idempotency-Key` | 调用方 → Gateway | 所有有副作用或可计费操作必填，最长 128 字符 |
| `X-Request-Id` | 调用方 ↔ 平台 | 可选的链路标识。平台缺失时生成 |
| `X-Platform-Run-Id` | 平台 → 调用方 | 平台生成的逻辑调用编号，写入响应和审计 |
| `Content-Type` | 调用方 → 平台 | 有请求体时声明媒体类型，默认只接受 `application/json` |
| `Accept` | 调用方 → 平台 | 声明响应媒体类型，默认 `application/json` |

网关生成的应用标识属于可信元数据。业务适配层必须清除客户端提交的同名身份头，再使用网关签名或内部共享凭证校验来源。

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

## 版本协议

外部路径使用 `/v1/` 这样的主版本。兼容变更可以增加可选字段和错误详情，不能删除字段、改变字段含义或收紧既有合法值。破坏性变更发布新的主版本和产品订阅。
