# 技术选型与自研范围

## 选型结论

| 领域 | 选型 | 采用原因 |
| --- | --- | --- |
| 身份 | Keycloak | OIDC、用户生命周期、组、角色和 Service Account |
| API 管理 | Gravitee APIM | API、Plan、Subscription、API Key、Gateway Policy 和开发者门户 |
| Agent 运行 | Kagent + Kubernetes | Agent 定义、模型、工具、Skill 和运行调度 |
| HTTP 适配 | FastAPI | 轻量业务 API、后端适配和产品原型 |
| 用量计费 | Lago | 指标、套餐、订阅、价格、事件和账单 |
| 资金账本 | Blnk | 钱包、冻结、扣款、释放和流水 |
| 平台控制层 | YQ Dev | 统一维护跨组件关系、调用状态、幂等、收费和对账 |

## 协议落点

| 协议或能力 | 主要组件 | 结论 | 必要的自研边界 |
| --- | --- | --- | --- |
| OIDC、Authorization Code、PKCE、Service Account | Keycloak、业务应用 | 支持 | 应用验证令牌并把 `issuer + subject` 映射到平台主体 |
| API Key、OAuth2、JWT、Plan、Subscription | Gravitee、Keycloak | 支持 | YQ Dev 关联应用、订阅、客户账户和产品授权 |
| 统一 HTTP API | Gravitee、FastAPI、YQ Dev | 支持 | YQ Dev 提供 `run_id`、幂等、错误、计量和资源级授权 |
| A2A Agent 调用 | Kagent、YQ Dev | 支持，需适配部署版本 | YQ Dev 读取 Agent Card，适配 JSON-RPC 或 gRPC binding，并归一任务状态 |
| 用量事件与账单 | Lago、YQ Dev | 支持 | YQ Dev 负责 Outbox、事件幂等、`run_id` 关联和对账 |
| 资金冻结、扣款、释放 | Blnk、YQ Dev | 支持 | YQ Dev 固定报价快照并编排收费状态，Blnk 保存资金事实 |
| 在线充值、退款、发票与对账 | 渠道适配器、Blnk、Lago、YQ Dev | 支持 | YQ Dev 自研渠道适配层、退款状态机、开票档案和四栏对账，不修改渠道 SDK 和开源核心 |

这套技术选型支持 Wiki 定义的协议组合，但支持形式是“开源组件提供基础协议，YQ Dev 提供平台统一契约”。它不要求侵入 Keycloak、Gravitee、Kagent、Lago 或 Blnk 的核心实现。A2A 是当前最需要做版本兼容测试的一层，其他组件的主要工作是 API 配置、身份映射和业务适配。

## 自研边界

YQ Dev 自研以下平台语义：

- 身份映射与账户开通 API，包括 `principal`、账户成员关系、租户成员关系和平台访问状态
- `principal`、`tenant`、`customer_account`、`application` 和 `subscription` 的关联
- 产品执行端绑定和资源级授权
- Run、幂等、状态机和请求结果保存
- Usage Event Outbox、Lago 投递和用量对账
- 报价、收费单、Blnk 交易编排和统一收费接口
- 在线充值的渠道适配、退款审批与执行、税务发票档案和资金对账
- 运营审计、异常处理和跨系统关联

平台不重新实现 Keycloak 登录、Gravitee 网关、Kagent 编排、Lago 计费或 Blnk 钱包。接入通过公开 API、协议和配置完成，不修改开源核心。

## 运行限制

当前使用 SQLite、单进程 Worker 和本地文件卷。它们是工程阶段的实现限制，不是领域契约。升级到 PostgreSQL、消息队列、对象存储和多实例时，必须保持 `run_id`、幂等键、usage event 和收费状态机不变。

组件许可、商业插件和模型权重的使用条款需要在每次发布前单独审查。平台规范不替代法律审查。
