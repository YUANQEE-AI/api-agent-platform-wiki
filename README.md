# 企业 API 与 Agent 服务平台

本仓库包含平台设计、操作说明、技术参考和部署手册。文档使用 MkDocs Material 构建，架构图使用 Mermaid CLI 生成。

| 分册 | 内容 |
| --- | --- |
| [平台设计说明](source/docs/index.md) | 内部应用与外部应用、操作类型、总体架构和扩展设计 |
| [平台使用手册](source/docs/login.md) | 本地环境中的登录、订阅、调用和费用核对 |
| [技术参考手册](source/docs/gravitee.md) | 组件职责、接口契约、交易和计量 |
| [部署与运维手册](source/docs/operations.md) | 本地拓扑、启动、恢复和维护 |

GitHub Pages 只托管静态文档。手册中的 `localhost` 指读者自己的计算机。文档仓库不含运行环境、登录凭据或业务数据文件。

## 全部章节

### 平台设计说明

- [01 · 平台总体设计](source/docs/index.md)
- [02 · 服务类型与职责边界](source/docs/scope.md)
- [03 · 服务发布、订阅与访问控制](source/docs/approach.md)
- [04 · Agent 服务设计](source/docs/assistant.md)
- [05 · 逻辑架构与数据一致性](source/docs/logic.md)
- [06 · 开源组件选型与自研范围](source/docs/selection.md)
- [07 · 总体架构与组件集成](source/docs/integration.md)
- [08 · 接口契约与调用语义](source/docs/scenarios.md)
- [09 · 实现范围与验证边界](source/docs/evidence.md)
- [10 · 服务扩展与运行设计](source/docs/extensions.md)

### 平台使用手册

- [登录与账号](source/docs/login.md)
- [用预置应用试用](source/docs/first-call.md)
- [调用普通 HTTP API](source/docs/http-call.md)
- [浏览产品目录](source/docs/catalog.md)
- [用自己的应用订阅](source/docs/apps.md)
- [发布已有 API](source/docs/publish.md)
- [创建与发布 Agent](source/docs/create-agent.md)
- [读懂助手结果](source/docs/agent-use.md)
- [管理客户与授权](source/docs/customers.md)
- [核对本次费用](source/docs/billing.md)
- [按错误码排查](source/docs/troubleshoot.md)

### 技术参考手册

- [Gravitee 门户与网关](source/docs/gravitee.md)
- [Kubernetes 与运行依赖](source/docs/storage.md)
- [kagent 与企业工具](source/docs/kagent.md)
- [工具、模型与记忆接入](source/docs/resources.md)
- [一次 Agent 调用](source/docs/agent-flow.md)
- [业务适配服务](source/docs/services.md)
- [Lago 计费](source/docs/lago.md)
- [Superset 对账](source/docs/reporting.md)
- [OCR 失败与重试](source/docs/flow.md)
- [结算与事件投递](source/docs/settlement.md)
- [兼容层接口与迁移](source/docs/contract.md)

### 部署与运维手册

- [环境与启动顺序](source/docs/operations.md)
- [本机拓扑与兼容层](source/docs/compatibility.md)
- [维护、恢复与升级](source/docs/maintenance.md)

## 更新站点

正文位于 `source/docs/`。站点目录由 `source/mkdocs.yml` 定义。修改 `source/docs/diagrams/` 中的 Mermaid 图源后，用 Mermaid CLI 11.12.0 和 `source/mermaid.json` 生成对应的 SVG，写入 `source/docs/images/`。

在仓库根目录执行以下命令生成站点。

```sh
uv run --with-requirements source/requirements.txt mkdocs build --strict -f source/mkdocs.yml -d "$PWD/docs"
```

将源稿和生成的 `docs/` 一起推送到 `main`。Pages 的发布目录为 `main` 分支的 `/docs`。
