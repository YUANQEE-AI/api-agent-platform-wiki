# 企业 API 与 Agent 平台规范

本 Wiki 是平台的规范入口。它记录概念、领域模型、协议、接口契约和技术选型。运行手册只说明如何在本机操作，不定义平台语义。

## 规范范围

平台向开发者应用、内部应用和普通 2C 业务应用提供统一的 HTTP 产品入口。平台能力可以是普通 HTTP API、OCR、模型推理或 Agent。它们共用身份关联、应用订阅、授权、幂等、Run、用量和收费语义。

| 调用方 | 人类身份 | 程序凭证 | 平台计费归属 |
| --- | --- | --- | --- |
| 开发者应用 | Keycloak 登录开发者 | Gravitee API Key 或应用级 OAuth | 应用绑定的客户账户 |
| 2C 业务应用 | Keycloak OIDC 登录客户 | 后端 Service Account 加平台 API Key | 应用、租户或最终客户，按绑定决定 |
| 内部应用 | Keycloak 登录用户或服务账号 | 后端凭证和平台订阅 | 内部技术账户或用户授权账户 |

浏览器不持有平台 API Key，也不直接访问 YQ Dev、Kagent、Lago、Blnk 或平台数据库。

## 规范原则

1. 身份、应用、租户、客户账户、订阅和收费归属保持独立。
2. 网关负责入口认证和流量策略，YQ Dev 负责平台业务语义。
3. 每个产品必须声明 HTTP 方法、输入输出、状态、幂等、计量和错误契约。
4. 业务服务负责资源级授权，产品订阅不等于资源访问权。
5. 结果、用量和收费通过同一个 `run_id` 关联，重试不能重复执行或重复计量。
6. 零价套餐跳过资金动作，但仍保留 Run、审计和用量事件。
7. 充值、退款、税务发票和资金对账各有唯一事实来源。渠道只收款，Blnk 只记账，Lago 只计价，开票不改资金状态。

## 规范目录

- [架构与边界](architecture-baseline.md)
- [领域模型](domain-model.md)
- [协议基础](protocols.md)
- [HTTP API 契约](http-contract.md)
- [Agent 与 A2A 契约](agent-contract.md)
- [用量与收费契约](metering-billing.md)
- [充值、退款与对账契约](payment-contract.md)
- [技术选型与自研范围](selection.md)
- [演进约束](evolution.md)

操作步骤见[操作手册](login.md)。
