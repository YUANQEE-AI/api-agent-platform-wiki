# 企业 API 与 Agent 服务平台

GitHub Pages 当前只发布「平台设计说明」一册：面向汇报与评审的正式设计文档。平台使用手册、技术参考和部署运维内容保留在 `source/docs/`，未列入站点导航。

文档使用 MkDocs Material 构建，架构图使用 Mermaid CLI 生成。GitHub Pages 只托管静态文档。手册中的 `localhost` 指读者自己的计算机。仓库不含运行环境、登录凭据或业务数据文件。

站点目录只在 `source/mkdocs.yml` 的 `nav` 中定义。新增或调整章节时修改该文件。

## 更新站点

正文位于 `source/docs/`。修改 `source/docs/diagrams/` 中的 Mermaid 图源后，用 Mermaid CLI 11.12.0 和 `source/mermaid.json` 生成对应的 SVG，写入 `source/docs/images/`。

在仓库根目录执行以下命令生成站点。

```sh
uv run --with-requirements source/requirements.txt mkdocs build --strict -f source/mkdocs.yml -d "$PWD/docs"
```

将源稿和生成的 `docs/` 一起推送到 `main`。Pages 的发布目录为 `main` 分支的 `/docs`。

截图 PNG 提交前压缩：`pngquant --quality=80-95 --skip-if-larger --force --ext .png source/docs/images/*.png`。
