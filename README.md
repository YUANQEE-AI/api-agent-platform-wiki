# 企业 API 与 Agent 服务平台

GitHub Pages 发布「平台设计说明」和「操作笔记」。操作笔记使用本机演示用户和已隐藏密钥的截图，登录密码仅在本机保管。其余未列入导航的技术参考和运维资料保存在 `source/docs/`。

文档使用 MkDocs Material 构建，架构图使用 Mermaid CLI 生成。GitHub Pages 只托管静态文档。手册中的 `localhost` 指读者自己的计算机。仓库不含运行环境、登录凭据或业务数据文件。

站点目录只在 `source/mkdocs.yml` 的 `nav` 中定义。新增或调整章节时修改该文件。

## 更新站点

规范正文位于 `source/docs/` 中并以 `source/mkdocs.yml` 的 `nav` 为准。主导航包括概念、领域模型、协议、契约、技术选型和应用实现方案。未列入导航的 Markdown 是操作手册、历史参考或实现笔记，不作为平台规范。修改 `source/docs/diagrams/` 中的 Mermaid 图源后，用 Mermaid CLI 11.12.0 和 `source/mermaid.json` 生成对应的 SVG，写入 `source/docs/images/`。

在仓库根目录执行以下命令生成站点。

```sh
uv run --with-requirements source/requirements.txt mkdocs build --strict -f source/mkdocs.yml -d "$PWD/docs"
```

将源稿和生成的 `docs/` 一起推送到 `main`。Pages 的发布目录为 `main` 分支的 `/docs`。

截图 PNG 提交前压缩：`pngquant --quality=80-95 --skip-if-larger --force --ext .png source/docs/images/*.png`。
