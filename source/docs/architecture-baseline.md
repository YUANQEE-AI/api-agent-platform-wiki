# 架构与边界

本章定义平台的长期边界。它不绑定某个演示应用，也不把内部应用和外部应用拆成两套架构。

## 组件定版

| 组件 | 平台职责 | 不承担的职责 |
| --- | --- | --- |
| Keycloak | 用户注册、登录、会话、组、角色、OIDC Token、Service Account | 业务文件、租户资源和平台账务 |
| Gravitee | API 发布、版本、Plan、订阅、API Key、OAuth/JWT 校验、网关策略、限流 | 业务资源授权和客户账务 |
| YQ Dev | 身份关联、客户账户、应用绑定、产品执行、幂等、Run、用量、统一收费和对账 | 重新实现身份系统、网关和资金账本 |
| Kagent | Agent 定义、模型工具绑定和 Agent 运行 | 平台订阅、业务资源授权和收费 |
| FastAPI | HTTP 产品、业务应用和适配器 | 跨组件身份与资金一致性 |
| Lago | 计量指标、套餐、订阅、价格和账单 | API 入口、用户登录和钱包资金 |
| Blnk | 钱包、冻结、扣款、释放和资金流水 | API 产品和业务流程 |

平台通过 OIDC、HTTP API、Gateway、A2A、Lago API、Blnk API 和配置适配这些组件，不修改开源组件核心。

## 控制层与运行层

```mermaid
flowchart TB
    USER[客户 / 开发者 / 运营人员] --> KC[Keycloak]
    USER --> PORTAL[Gravitee Portal]
    APP[业务应用 / BFF] --> GW[Gravitee Gateway]
    PORTAL --> GW
    KC --> APP
    SA[Service Account] --> GW
    GW --> YQ[YQ Dev 控制与适配层]
    YQ --> HTTP[HTTP Runtime]
    YQ --> OCR[OCR Runtime]
    YQ --> AGENT[Kagent Agent Runtime]
    YQ --> LAGO[Lago]
    YQ --> BLNK[Blnk]
```

控制层管理身份关联、应用、产品、订阅、授权、调用、用量和收费。运行层执行 HTTP、OCR、模型或 Agent。业务应用自己管理最终客户、业务订单、文件和业务会话。

## 两类调用入口

### 开发者应用

开发者登录 Keycloak，在 Gravitee 创建应用并订阅产品。程序使用 API Key 调用 Gateway。API Key 代表应用，不代表人类用户。

### 2C 或内部业务应用

客户通过业务应用登录。业务后端验证 OIDC 身份，再使用 Service Account 和平台 API Key 调用 Gateway。业务应用保存最终客户与 `run_id` 的关联。内部技术账户是一个特殊的平台客户，可以拥有应用、订阅和零价套餐。

## 边界规则

- `issuer + subject` 是外部身份稳定键。邮箱、用户名和显示名称不是关联键。
- `application_id` 是 API Key、订阅和调用程序的归属键。
- `tenant_id` 是业务数据隔离键，不能由请求体伪造。
- 产品订阅只表示能力访问权，资源级权限由后端再次校验。
- 用户密码不能作为服务凭证，服务端使用 Service Account。
- 平台 API Key 只保存在后端或受控运行环境中。
