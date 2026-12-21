# API 参考

本页汇总本实验中常用的 Git、SSH 与 MkDocs 命令，便于查阅。

## Git 常用命令

| 命令 | 作用 |
| --- | --- |
| `git --version` | 查看 Git 版本 |
| `git config --global user.name "名称"` | 配置全局提交用户名 |
| `git config --global user.email "邮箱"` | 配置全局提交邮箱 |
| `git init` | 初始化本地仓库 |
| `git add .` | 暂存全部改动 |
| `git commit -m "说明"` | 创建提交 |
| `git branch -M main` | 重命名当前分支为 main |
| `git remote add origin <SSH地址>` | 关联远程仓库 |
| `git push -u origin main` | 首次推送并建立关联 |

## SSH 常用命令

| 命令 | 作用 |
| --- | --- |
| `ls -al ~/.ssh` | 查看已有密钥 |
| `ssh-keygen -t ed25519 -C "邮箱"` | 生成 Ed25519 密钥 |
| `eval "$(ssh-agent -s)"` | 启动 SSH 代理 |
| `ssh-add ~/.ssh/id_ed25519` | 添加私钥到代理 |
| `ssh -T git@github.com` | 测试 GitHub 认证 |

## MkDocs 常用命令

| 命令 | 作用 |
| --- | --- |
| `python -m pip install mkdocs-material` | 安装 MkDocs 与 Material 主题 |
| `mkdocs serve` | 启动本地预览服务器 |
| `mkdocs build` | 构建静态站点到 `site/` |

## 工作流关键配置

- `on.push.branches: main`：仅在推送 main 分支时触发；
- `on.push.paths: docs/**`、`mkdocs.yml`：仅在相关文件变化时触发；
- `permissions.contents: write`：授予工作流写权限，以便推送 gh-pages；
- `JamesIves/github-pages-deploy-action@v4`：把 `site/` 部署到 `gh-pages` 分支。

---

- 班级：计算机科学与技术202401班（24计科1班）
- 姓名：刘宏義
- 学号：202403050128
