---
title: "托管与部署"
bookCollapseSection: true
weight: 60
---

# 托管与部署

本分类一比一翻译自 Hugo 官方文档 Host and deploy 章节。

部署 Hugo 站点有两条路线：**推送到 Git 仓库，由平台自动构建部署**；或者**本地构建后把产物传输到主机**。选一条路线，然后按对应工具或平台的指南操作。

## 推送到 Git 仓库

把源码推送到 Git 仓库，每次推送时由托管平台构建并部署你的站点。如果你使用 Git、又不想自己管理服务器（即想要 CI/CD），选这种方式。

- [AWS Amplify](01-deploy-to-aws-amplify/)
- [Azure Static Web Apps](02-deploy-to-azure-static-web-apps/)
- [Cloudflare](03-deploy-to-cloudflare/)
- [Codeberg Pages](04-deploy-to-codeberg-pages/)
- [Firebase](05-deploy-to-firebase/)
- [GitHub Pages](06-deploy-to-github-pages/)
- [GitLab Pages](07-deploy-to-gitlab-pages/)
- [Netlify](08-deploy-to-netlify/)
- [Render](09-deploy-to-render/)
- [Vercel](10-deploy-to-vercel/)

## 本地构建后传输

在本地机器或自己的环境中构建站点，然后用命令行工具或图形客户端（例如 FTP 客户端）把生成的文件传输到主机。如果你要部署到 Web 服务器、共享主机账号或云存储桶，或者不想使用 Git，选这种方式。

- [FTP](11-deploy-with-ftp/)
- [Hugo](12-deploy-with-hugo/)（`hugo deploy` 命令，直传云存储桶）
- [Rclone](13-deploy-with-rclone/)
- [Rsync](14-deploy-with-rsync/)

## 方法对比

- [部署方法总览](15-deployment-methods/) —— 两条路线的选择依据

> **部署的核心约束**：无论用哪种方式，都必须①删除"孤儿文件"（重命名、改 permalink、删内容后残留的旧文件），②按校验和而非修改时间比较文件。Hugo 每次构建都会更新 `public` 下所有文件的修改时间，所以按时间比较的工具每次都会全量传输。
