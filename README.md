# my-docs

《开源软件开发》实验七——GitHub Actions 自动部署静态文档 的 MkDocs 项目。

## 项目用途

使用 Markdown 编写技术文档，通过 MkDocs 构建为静态网站，并借助 GitHub Actions 工作流在推送到 `main` 分支后自动把构建结果部署到 `gh-pages` 分支，最终由 GitHub Pages 发布。

## 网站地址

https://newhuayu.github.io/my-docs/

## 目录结构

- `docs/` — Markdown 文档源文件（首页、关于、指南、API参考）
- `mkdocs.yml` — 站点名称、主题与导航配置
- `.github/workflows/deploy.yml` — 自动构建与部署工作流
- `README.md` — 项目说明

## 本地运行

```bash
python -m pip install mkdocs-material
mkdocs serve
```
