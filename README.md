# 企业 API 与 Agent 服务平台

本仓库包含平台设计、操作说明、技术参考和部署手册。文档使用 MkDocs Material 构建，架构图使用 Mermaid CLI 生成。

| 分册 | 内容 |
| --- | --- |
| [平台设计说明](source/docs/index.md) | 内部应用与外部应用、操作类型、总体架构和扩展设计 |
| [平台使用手册](source/docs/login.md) | 本地环境中的登录、订阅、调用和费用核对 |
| [技术参考手册](source/docs/gravitee.md) | 组件职责、接口契约、交易和计量 |
| [部署与运维手册](source/docs/operations.md) | 本地拓扑、启动、恢复和维护 |

GitHub Pages 只托管静态文档。手册中的 `localhost` 指读者自己的计算机。文档仓库不含运行环境、登录凭据或业务数据文件。

## 更新站点

正文位于 `source/docs/`。站点目录由 `source/mkdocs.yml` 定义。修改 `source/docs/diagrams/` 中的 Mermaid 图源后，用 Mermaid CLI 11.12.0 和 `source/mermaid.json` 生成对应的 SVG，写入 `source/docs/images/`。

在仓库根目录执行以下命令生成站点。

```sh
uv run --with-requirements source/requirements.txt mkdocs build --strict -f source/mkdocs.yml -d "$PWD/docs"
```

将源稿和生成的 `docs/` 一起推送到 `main`。Pages 的发布目录为 `main` 分支的 `/docs`。
