# 企业 API 与 Agent 服务平台

本仓库只保留企业 API 与 Agent 服务平台的设计说明。文档使用 MkDocs Material 构建，架构图使用 Mermaid CLI 生成。

## 设计章节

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

站点只发布以上平台设计章节。其他历史稿件仍保留在源码目录中，暂不纳入站点导航。

## 更新站点

正文位于 `source/docs/`。站点目录由 `source/mkdocs.yml` 定义。修改 `source/docs/diagrams/` 中的 Mermaid 图源后，用 Mermaid CLI 11.12.0 和 `source/mermaid.json` 生成对应的 SVG，写入 `source/docs/images/`。

在仓库根目录执行以下命令生成站点。

```sh
uv run --with-requirements source/requirements.txt mkdocs build --strict -f source/mkdocs.yml -d "$PWD/docs"
```

将源稿和生成的 `docs/` 一起推送到 `main`。Pages 的发布目录为 `main` 分支的 `/docs`。
