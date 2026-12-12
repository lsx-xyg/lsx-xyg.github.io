---
title: "常见问题"
weight: 3
---

# 常见问题

这里收录新用户最常问的问题的答案。

Hugo 的[论坛](https://discourse.gohugo.io)是一个活跃的用户与开发者社区，他们会回答问题、分享知识、提供示例。快速搜索超过 20,000 个主题，往往就能找到答案。在提出第一个问题之前，请先阅读[如何请求帮助](https://discourse.gohugo.io/t/requesting-help/9132)。

以下是新用户最常问的问题。

访问首页时看到"Page Not Found"（页面未找到）怎么办？
:   检查 `content/_index.md` 文件的 front matter：

    - `draft` 是否设为 `true`？
    - `date` 是否在未来？
    - `publishDate` 是否在未来？
    - `expiryDate` 是否已过？

    如果以上任一问题的答案是"是"，请修改字段值，或使用这些命令行标志之一：`--buildDrafts`、`--buildFuture` 或 `--buildExpired`。

为什么某个页面没有被发布？
:   检查 `content/section/page.md` 文件或 `content/section/page/index.md` 文件的 front matter：

    - `draft` 是否设为 `true`？
    - `date` 是否在未来？
    - `publishDate` 是否在未来？
    - `expiryDate` 是否已过？

    如果以上任一问题的答案是"是"，请修改字段值，或使用这些命令行标志之一：`--buildDrafts`、`--buildFuture` 或 `--buildExpired`。

为什么我看不到某个页面的任何后代页面？
:   你可能用了 `index.md` 文件而不是 `_index.md` 文件。Hugo 不会从叶子包（leaf bundle）中的内容文件创建页面，包括其子目录中的内容文件。

`index.md` 文件和 `_index.md` 文件有什么区别？
:   包含 `index.md` 文件的目录是[叶子包](https://gohugo.io/quick-reference/glossary/#leaf-bundle)。包含 `_index.md` 文件的目录是[分支包](https://gohugo.io/quick-reference/glossary/#branch-bundle)。两者都是[页面包](https://gohugo.io/content-management/organization/#page-bundles)的类型。

为什么我的 *partial* 模板没有按预期渲染？
:   你可能在调用 *partial* 模板时忘了传递必需的[上下文](https://gohugo.io/quick-reference/glossary/#context)。例如：

```go
{{/* 错误 */}}
{{ partial "pagination.html" }}

{{/* 正确 */}}
{{ partial "pagination.html" . }}
```

在模板中给变量赋值时，`:=` 和 `=` 有什么区别？
:   用 `:=` 初始化一个变量，用 `=` 给一个先前已初始化的变量赋值，详见 [Go 模板文档](https://pkg.go.dev/text/template#hdr-Variables)。

对列表页分页时，为什么页面集合没有按指定条件过滤？
:   你可能在同一个页面上多次调用了 [`Paginate`](https://gohugo.io/methods/page/paginate/) 或 [`Paginator`](https://gohugo.io/methods/page/paginator/) 方法。请只调用一次，详见[分页](https://gohugo.io/templates/pagination/)。

为什么调用短代码有两种方式？
:   如果 *shortcode* 模板、或短代码起止标签之间的内容包含 Markdown，请使用 `{{%/* shortcode */%}}` 记法。否则使用 `{{</* shortcode */>}}` 记法，详见[短代码记法](https://gohugo.io/content-management/shortcodes/#notation)。

可以用环境变量控制配置吗？
:   可以。你可以用[环境变量](https://gohugo.io/configuration/introduction/#environment-variables)设置任何配置值。

为什么两次构建的输出不一致？
:   最常见的原因是页面冲突和并发的副作用。当 Hugo 把两个页面发布到同一路径时，就发生了页面冲突。用 `--printPathWarnings` 命令行标志检查页面冲突；如果你怀疑是并发问题，请在论坛上创建主题讨论。

为什么 Hugo 的开发服务器检测不到文件变更？
:   在默认配置下，Hugo 的文件监视器在以下情况可能检测不到文件变更：

    - 在 Windows Subsystem for Linux（WSL/WSL2）中运行 Hugo，而项目文件位于 Windows 分区
    - 在本地运行 Hugo，而项目文件位于可移动驱动器
    - 在本地运行 Hugo，而项目文件位于通过 NFS、SMB 或 CIFS 协议访问的存储服务器

    在这些情况下，请改用 `--poll` 命令行标志，而不是监视原生文件系统事件。例如，每 700 毫秒轮询一次项目文件：`--poll 700ms`。

为什么我的页面 `Store` 缺少某个值？
:   `Page` 对象上的 [`Store`](https://gohugo.io/methods/page/store/) 方法会创建一个持久数据结构，用于在给定页面上存储和操作带键的值。你经常在 *shortcode* 模板、由 *shortcode* 模板调用的 *partial* 模板、或 *render hook* 模板中设置这些值。在这三种情况下，直到 Hugo 渲染页面内容，存储的值才确定。

    如果你需要从父模板访问已存储的值，而父模板尚未渲染页面内容，可以通过把返回值赋给一个 [noop](https://gohugo.io/quick-reference/glossary/#noop) 变量来触发内容渲染：

```go
{{ $noop := .Content }}
{{ .Store.Get "mykey" }}
```

    其它方法也会触发内容渲染，见下一问。

哪些页面方法会触发内容渲染？
:   `Page` 对象上的以下方法会触发内容渲染：`Content`、`ContentWithoutSummary`、`FuzzyWordCount`、`Len`、`Plain`、`PlainWords`、`ReadingTime`、`Summary`、`Truncated` 和 `WordCount`。

其它问题请访问论坛。
