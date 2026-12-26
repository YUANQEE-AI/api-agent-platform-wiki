# 技术选型与自研范围

## 选型结论

| 领域 | 选型 | 采用原因 |
| --- | --- | --- |
| 身份 | Keycloak | OIDC、用户生命周期、组、角色和 Service Account |
| API 管理 | Gravitee APIM | 通过管理接口维护应用、Plan、访问授权和 API Key，通过 Gateway 执行入口策略 |
| Agent 运行 | Kagent + Kubernetes | Agent 定义、模型、工具、Skill 和运行调度 |
| HTTP 适配 | FastAPI | 轻量业务 API、后端适配和产品原型 |
| 用量计费 | Lago | 指标、套餐、订阅、价格、事件和账单 |
| 资金账本 | Blnk | 钱包、冻结、扣款、释放和流水 |
| 平台核心服务 | [Platform Core](architecture-baseline.md#platform-core)（自研） | 管理平台对象及其关系，执行授权、调用与交易规则 |

## 协议落点

| 协议或能力 | 主要组件 | 结论 | 必要的自研边界 |
| --- | --- | --- | --- |
| OIDC、Authorization Code、PKCE、Service Account | Keycloak、业务应用 | 支持 | 应用验证令牌并把 `issuer + subject` 映射到平台主体 |
| API Key、OAuth2、JWT、Plan、Subscription | Gravitee、Keycloak | 支持 | Platform Core 关联应用、订阅、客户账户和产品授权 |
| 统一 HTTP API | Gravitee、FastAPI、Platform Core | 支持 | Platform Core 提供 `run_id`、幂等、错误、计量和平台资源授权 |
| A2A Agent 调用 | Kagent、Platform Core | 支持，需适配部署版本 | Platform Core 读取 Agent Card，适配 JSON-RPC 或 gRPC binding，并归一任务状态 |
| 用量事件与账单 | Lago、Platform Core | 支持 | Platform Core 负责 Outbox、事件幂等、`run_id` 关联和对账 |
| 资金冻结、扣款、释放 | Blnk、Platform Core | 支持 | Platform Core 固定报价快照并编排收费状态，Blnk 保存资金事实 |
| 在线充值、退款、发票与对账 | 渠道适配器、Blnk、Lago、Platform Core | 支持 | Platform Core 自研渠道适配层、退款状态机、开票档案和四栏对账，不修改渠道 SDK 和开源核心 |

这套技术选型支持 Wiki 定义的协议组合，但支持形式是“开源组件提供基础协议，Platform Core 提供平台统一契约”。它不要求侵入 Keycloak、Gravitee、Kagent、Lago 或 Blnk 的核心实现。A2A 是当前最需要做版本兼容测试的一层，其他组件的主要工作是 API 配置、身份映射和业务适配。

## 自研边界

客户在我们自研的开发者工作台管理应用和服务。开发者平台后端通过 Platform Core 接入 Gravitee 管理接口，开发者的程序直接请求网关。开通流程、密钥交付和验收条件见[开发者平台的实现](developer-platform.md)。

Platform Core 负责以下平台能力：

- 身份映射与账户开通 API，包括 `principal`、账户成员关系、租户成员关系和平台访问状态
- `principal`、`tenant`、`customer_account`、`application` 和 `subscription` 的关联
- 产品执行端绑定和平台资源授权；文件、订单等业务资源由持有它们的服务授权
- Run、幂等、状态机和请求结果保存
- Usage Event Outbox、Lago 投递和用量对账
- 报价、收费单、Blnk 交易编排和统一收费接口
- 在线充值的渠道适配、退款审批与执行、税务发票档案和资金对账
- 运营审计、异常处理和跨系统关联

平台不重新实现 Keycloak 登录、Gravitee 网关、Kagent 编排、Lago 计费或 Blnk 钱包。接入通过公开 API、协议和配置完成，不修改开源核心。

## 运行限制

当前使用 SQLite、单进程 Worker 和本地文件卷。替换存储、执行器或供应商时，必须保持标识唯一性、租户隔离、幂等结果、用量单位和对账引用不变。接口与事件变更遵循[版本协议](protocols.md#版本协议)。

组件许可、商业插件和模型权重的使用条款需要在每次发布前单独审查。平台规范不替代法律审查。
