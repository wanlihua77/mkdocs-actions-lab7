# 实验七：GitHub Actions 自动部署静态文档

运行 `mkdocs build --strict` 验证构建。

四个页面只放信息栏占位文字。不发布姓名、班级、学号或私人邮箱。

推送 `main` 且改动 `docs/**` 或 `mkdocs.yml` 时自动构建。工作流把静态产物保留在 `gh-pages`，并用 GitHub Pages 官方制品流程对外发布。仓库 Pages 来源需设为 GitHub Actions。
