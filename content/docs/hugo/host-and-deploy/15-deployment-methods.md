---
title: "部署方法"
weight: 15
---

# 部署方法

为你的站点选择一种部署方式。

部署站点有两种方式：把源码推送到 Git 仓库，让托管平台构建并部署；或者在本地构建，把文件传输到你的主机。请在下面选择一种方式，然后按对应工具或平台的指南操作。

## 推送到 Git 仓库

把源码推送到 Git 仓库，托管平台会在你每次推送时构建并部署站点。如果你使用 Git、并且希望在无需管理服务器的情况下获得 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd)，请选择这种方式。请按你的托管平台的指南操作：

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

在本地机器或自己的环境中构建站点，然后用命令行工具或图形客户端（例如 FTP 客户端）把生成的文件传输到你的主机。如果你要部署到 Web 服务器、共享主机账号或云存储桶，或者不想使用 Git，请选择这种方式。请按你的传输工具的指南操作：

- [FTP](11-deploy-with-ftp/)
- [Hugo](12-deploy-with-hugo/)
- [Rclone](13-deploy-with-rclone/)
- [Rsync](14-deploy-with-rsync/)
