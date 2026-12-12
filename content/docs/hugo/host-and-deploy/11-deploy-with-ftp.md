---
title: "用 FTP 部署"
weight: 11
---

# 用 FTP 部署

用 FTP 客户端把站点部署到 Web 服务器。

按本说明用 FTP 客户端把站点部署到 Web 服务器。

如果你的托管服务商提供 SSH 访问，请改用 [Rsync](14-deploy-with-rsync/) 或 [Rclone](13-deploy-with-rclone/) 部署。这两个工具都只传输发生变化的文件，并会自动删除孤儿文件。

## 部署约束

部署 Hugo 站点不只是把文件复制到主机。例如，典型的 FTP 客户端不会删除服务器上的孤儿文件，而且按修改时间和大小来比较文件。

- **部署必须删除孤儿文件。** 当你重命名页面、修改其固定链接或删除内容时，Hugo 不会从本地 `public` 目录中移除对应的文件。当页面变成草稿、过期，或发布日期被改为未来日期时，Hugo 也会把该页面的文件留在原处。要移除这些文件，请在构建前清空 `public` 目录，或用 `--cleanDestinationDir` 标志、或启用 `cleanDestinationDir` 配置项来构建。除非你的部署过程也会从主机上移除它们，否则旧页面会继续在线。
- **部署应按校验和比较文件。** Hugo 每次构建都会更新 `public` 目录中所有文件的修改时间，所以按修改时间比较的工具每次都会传输整个站点。而只比较文件大小的工具可能漏掉已更改的文件，因为编辑文本并不总会改变文件大小。

FTP 客户端不满足这些要求。下面的步骤会在每次上传前删除文档根目录的内容以移除孤儿文件，并且在每次部署时上传所有文件。

## 前置条件

继续之前，请完成以下任务：

1. 创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
2. 把项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 设为生产站点的 URL。
3. 获取托管账号的主机名、用户名和密码，以及文档根目录（Web 服务器提供文件的那个目录）的路径。
4. 安装一个支持 SFTP 的 FTP 客户端。

如果你的托管服务商支持 SFTP，请使用它而不是 FTP。FTP 会以不加密的方式发送密码和文件。

## 操作步骤

Step 1
:   从项目根目录构建站点。

```text
hugo build --cleanDestinationDir --gc --minify
```

Step 2
:   用 FTP 客户端连接到 Web 服务器并打开文档根目录。

Step 3
:   删除文档根目录的内容。

Step 4
:   把 `public` 目录的内容上传到文档根目录。

    请上传 `public` 目录**内部**的文件和目录，而不是 `public` 目录本身。例如，首页的 `index.html` 文件必须位于文档根目录的顶层。

从你删除文档根目录内容的那一刻起，直到上传完成之前，你的站点都是不完整的。

## 命令行标志

`hugo build` 命令使用这些标志：

`--cleanDestinationDir`
:   从 `public` 目录中移除孤儿文件。参见[配置构建](https://gohugo.io/configuration/build/)。

`--gc`
:   从文件缓存中移除未使用的文件。参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

`--minify`
:   压缩输出。参见[配置压缩](https://gohugo.io/configuration/minify/)。
