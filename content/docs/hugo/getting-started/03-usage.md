---
title: "基本用法"
weight: 3
---

# 基本用法

使用命令行界面（CLI）执行基本任务。

## 测试你的安装

[安装](https://gohugo.io/installation/) Hugo 后，运行以下命令测试安装是否成功：

```
hugo version
```

## 显示可用命令

要查看可用命令和标志的列表：

```
hugo help
```

要获取某个子命令的帮助，使用 `--help` 标志。例如：

```
hugo server --help
```

## 构建你的项目

要构建项目，先 `cd` 进入项目目录，然后运行：

```
hugo build
```

[`hugo build`](https://gohugo.io/commands/hugo/) 命令会构建你的项目，将文件发布到 `public` 目录。要将项目发布到其他目录，可使用 [`--destination`](https://gohugo.io/commands/hugo/#options) 标志，或在项目配置中设置 [`publishDir`](https://gohugo.io/configuration/all/#publishdir)。

Hugo 在构建项目之前不会清空 `public` 目录。现有文件会被覆盖，但不会被删除。这样做的目的是防止意外移除你在构建后可能添加到 `public` 目录中的文件。因此，`public` 目录可能包含来自上一次构建的草稿、未来或过期内容。

根据你的需求，你可能希望在每次构建前手动清空 `public` 目录的内容，或使用 `--cleanDestinationDir` 命令行标志或 [`cleanDestinationDir`](https://gohugo.io/configuration/build/#clean-destination-directory) 配置选项，让 Hugo 自动移除陈旧文件。

## 草稿、未来和过期内容

Hugo 允许你在内容的 [front matter](https://gohugo.io/content-management/front-matter/) 中设置 `draft`、`date`、`publishDate` 和 `expiryDate`。默认情况下，在以下情况下 Hugo 不会发布内容：

- `draft` 值为 `true`
- `date` 在未来
- `publishDate` 在未来
- `expiryDate` 在过去

Hugo 会发布草稿、未来和过期[分支](https://gohugo.io/quick-reference/glossary/#branch)页面的后代页面。要阻止这些后代页面被发布，可使用 [`cascade`](https://gohugo.io/content-management/front-matter/#cascade) front matter 字段，将[构建选项](https://gohugo.io/content-management/build-options/)级联到后代页面。

你可以在运行 `hugo build` 或 `hugo server` 时使用命令行标志覆盖默认行为：

```
hugo build --buildDrafts    # 或 -D
hugo build --buildExpired   # 或 -E
hugo build --buildFuture    # 或 -F
```

虽然你也可以在项目配置中设置这些值，但除非所有内容作者都了解并理解这些设置，否则可能会导致不想要的结果。

## 开发和测试你的站点

要在开发模板或创建内容时查看站点，先 `cd` 进入项目目录，然后运行：

```
hugo server
```

[`hugo server`](https://gohugo.io/commands/hugo_server/) 命令会构建你的项目，并使用一个最小的 HTTP 服务器提供页面服务。当你运行 `hugo server` 时，它会显示本地站点的 URL：

```
Web Server is available at http://localhost:1313/
```

服务器运行期间，它会监视项目目录中资源、配置、内容、数据、模板、翻译和静态文件的更改。当检测到更改时，服务器会重新构建项目，并使用 [LiveReload](https://github.com/livereload/livereload-js) 刷新浏览器。

大多数 Hugo 构建都非常快，除非你正盯着浏览器看，否则可能都注意不到变化。

### LiveReload

服务器运行期间，Hugo 会向生成的 HTML 页面注入 JavaScript。LiveReload 脚本通过 web socket 在浏览器和服务器之间建立连接。你无需安装任何软件或浏览器插件，也无需任何配置。

### 自动重定向

编辑内容时，如果你希望浏览器自动重定向到你最后修改的页面，运行：

```
hugo server --navigateToChanged
```

## 部署你的站点

当你准备好部署站点时，运行：

```
hugo
```

这会构建你的项目，将构建产物写入 `public` 目录。目录结构大致如下：

```
public/
├── categories/
│   ├── index.html
│   └── index.xml  <-- 此分区的 RSS 订阅
├── posts/
│   ├── my-first-post/
│   │   └── index.html
│   ├── index.html
│   └── index.xml  <-- 此分区的 RSS 订阅
├── tags/
│   ├── index.html
│   └── index.xml  <-- 此分区的 RSS 订阅
├── index.html
├── index.xml      <-- 站点的 RSS 订阅
└── sitemap.xml
```

在简单的托管环境中，你通常使用 `ftp`、`rsync` 或 `scp` 将文件传输到虚拟主机的根目录，`public` 目录中的内容就是你所需要的一切。

我们大多数用户将站点部署到 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台，向远程 Git 仓库推送[注 1](#fn:1) 会触发构建和部署。更多信息请参阅[托管与部署](https://gohugo.io/host-and-deploy/)章节。

---

1. Git 仓库包含整个项目目录，通常不包括 `public` 目录，因为项目是在推送*之后*才构建的。[↩︎](#fnref:1)
