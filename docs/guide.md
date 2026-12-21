# 使用指南

本页记录本地编写与预览文档、以及自动部署的操作流程。

## 一、本地环境准备

1. 安装 Python 3.11 及以上版本；
2. 安装 MkDocs 与 Material 主题：

```bash
python -m pip install mkdocs-material
```

## 二、本地预览与构建

启动本地预览服务器：

```bash
mkdocs serve
```

构建静态站点（结果输出到 `site/` 目录）：

```bash
mkdocs build
```

## 三、提交与自动部署

1. 修改 `docs/` 目录下的 Markdown 文件；
2. 提交并推送到 `main` 分支：

```bash
git add .
git commit -m "更新文档"
git push origin main
```

3. 推送后，GitHub Actions 工作流自动运行：检出代码 → 配置 Python → 安装 MkDocs → 构建站点 → 部署到 `gh-pages`；
4. 等待 1—2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 查看结果。

## 四、目录结构

```text
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/workflows/deploy.yml
├── mkdocs.yml
└── README.md
```

---

- 班级：计算机科学与技术202401班（24计科1班）
- 姓名：刘宏義
- 学号：202403050128
