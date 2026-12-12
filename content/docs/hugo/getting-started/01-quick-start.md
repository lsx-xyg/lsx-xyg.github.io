---
title: "快速开始"
weight: 1
---

# 快速开始

创建你的第一个 Hugo 项目。

在本教程中，你将：

1. 创建项目
2. 添加内容
3. 配置项目
4. 发布项目

## 前置条件

在开始本教程之前，你必须：

1. [安装 Hugo](https://gohugo.io/installation/)（任意版本，v0.158.0 或更高）
2. [安装 Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

你还必须能够熟练使用命令行。

## 创建项目

使用以下命令创建一个新的 Hugo 项目。

### 命令

如果你是 Windows 用户：

- 不要使用命令提示符（Command Prompt）
- 不要使用 Windows PowerShell
- 请在 [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows) 或 POSIX shell（如 WSL 或 Git Bash 中的 Bash）中运行这些命令

PowerShell 和 Windows PowerShell [是不同的应用程序](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell?view=powershell-7.3)。

确认你已安装 Hugo v0.158.0 或更高版本。

```
hugo version
```

运行以下命令，创建一个使用 [Ananke](https://github.com/theNewDynamic/gohugo-theme-ananke) 主题的 Hugo 项目。下一节将解释每条命令。

```
hugo new project quickstart
cd quickstart
git init
git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
echo "theme = 'ananke'" >> hugo.toml
hugo server
```

在终端显示的 URL 处查看你的项目。按 `Ctrl + C` 停止 Hugo 的开发服务器。

### 命令解释

在 `quickstart` 目录中为你的项目创建[项目骨架](https://gohugo.io/getting-started/directory-structure/#project-skeleton)。

```
hugo new project quickstart
```

将当前目录切换到项目的根目录。

```
cd quickstart
```

在当前目录中初始化一个空的 Git 仓库。

```
git init
```

将 [Ananke](https://github.com/theNewDynamic/gohugo-theme-ananke) 主题克隆到 `themes` 目录，并作为 [Git 子模块](https://git-scm.com/book/en/v2/Git-Tools-Submodules)添加到你的项目中。

```
git submodule add https://github.com/gohugo-ananke/ananke themes/ananke
```

在你的项目配置文件中追加一行，指明当前主题。

```
echo "theme = 'ananke'" >> hugo.toml
```

启动 Hugo 的开发服务器。

```
hugo server
```

按 `Ctrl + C` 停止 Hugo 的开发服务器。

## 添加内容

向你的项目添加一个新页面。

```
hugo new content content/posts/my-first-post.md
```

Hugo 在 `content/posts` 目录中创建了这个文件。用你的编辑器打开它。

```
+++
title = 'My First Post'
date = 2024-01-14T07:07:07+01:00
draft = true
+++
```

注意 [front matter](https://gohugo.io/content-management/front-matter/) 中的 `draft` 值为 `true`。默认情况下，构建项目时 Hugo 不会发布草稿内容。进一步了解[草稿、未来和过期内容](https://gohugo.io/getting-started/usage/#draft-future-and-expired-content)。

在文章正文添加一些 [Markdown](https://daringfireball.net/projects/markdown)，但不要更改 `draft` 值。

```
+++
title = 'My First Post'
date = 2024-01-14T07:07:07+01:00
draft = true
+++
## Introduction

This is **bold** text, and this is *emphasized* text.

Visit the [Hugo](https://gohugo.io) website!
```

保存文件，然后启动 Hugo 的开发服务器。你可以运行以下任一命令来包含草稿内容。

```
hugo server --buildDrafts
hugo server -D
```

在终端显示的 URL 处查看你的项目。在继续添加和更改内容时，保持开发服务器运行。

当你对新内容感到满意时，将 front matter 中的 `draft` 参数设为 `false`。

Hugo 的渲染引擎遵循 CommonMark [规范](https://spec.commonmark.org/)。CommonMark 组织提供了一个由参考实现驱动的有用的[在线测试工具](https://spec.commonmark.org/dingus/)。

## 配置项目

用编辑器打开项目目录根部的[项目配置](https://gohugo.io/configuration/)文件：

hugo.toml

```
baseURL = 'https://example.org/'
locale = 'en-us'
title = 'My New Hugo Project'
theme = 'ananke'
```

进行以下更改：

1. 设置项目的 `baseURL`。此值必须以协议开头并以斜杠结尾，如上所示。
2. 将 `locale` 设置为你的语言区域。
3. 设置项目的 `title`。

启动 Hugo 的开发服务器以查看更改，记得包含草稿内容。

```
hugo server -D
```

现在你已经安装了 Ananke 主题，可以查看它的[文档](https://ananke-documentation.netlify.app/)和[演示站点](https://ananke-theme.netlify.app/)，了解如何配置和自定义它。

## 发布项目

在这一步中，你将*发布*你的项目，但不会*部署*它。

当你发布项目时，Hugo 会将所有构建产物渲染到项目根部的 `public` 目录。这包括每个站点的 HTML 文件，以及图片、CSS 和 JavaScript 等资源。命令很简单。

```
hugo
```

要了解如何*部署*你的项目，请参阅[托管与部署](https://gohugo.io/host-and-deploy/)章节。

## 寻求帮助

Hugo 的[论坛](https://discourse.gohugo.io/)是一个由用户和开发者组成的活跃社区，他们回答问题、分享知识并提供示例。快速搜索超过 20,000 个主题通常就能解答你的问题。在提出第一个问题之前，请务必阅读关于[请求帮助](https://discourse.gohugo.io/t/requesting-help/9132)的说明。
