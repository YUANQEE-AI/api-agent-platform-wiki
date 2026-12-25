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

## 自研边界

YQ Dev 自研以下平台语义：

- `principal`、`tenant`、`customer_account`、`application` 和 `subscription` 的关联
- 产品执行端绑定和资源级授权
- Run、幂等、状态机和请求结果保存
- Usage Event Outbox、Lago 投递和用量对账
- 报价、收费单、Blnk 交易编排和统一收费接口
- 运营审计、异常处理和跨系统关联

平台不重新实现 Keycloak 登录、Gravitee 网关、Kagent 编排、Lago 计费或 Blnk 钱包。接入通过公开 API、协议和配置完成，不修改开源核心。

## 运行限制

当前使用 SQLite、单进程 Worker 和本地文件卷。它们是工程阶段的实现限制，不是领域契约。升级到 PostgreSQL、消息队列、对象存储和多实例时，必须保持 `run_id`、幂等键、usage event 和收费状态机不变。

组件许可、商业插件和模型权重的使用条款需要在每次发布前单独审查。平台规范不替代法律审查。
