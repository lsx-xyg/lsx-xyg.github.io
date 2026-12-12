---
title: "安全模型"
weight: 3
---

# 安全模型

了解 Hugo 的安全模型，包括其信任边界以及运行时、依赖项和 Web 应用方面的保护措施。

## 安全边界

Hugo 的安全模型定义了以下信任边界：

- `layouts` 目录中的模板是可信的。
- `archetypes`、`assets`、`data`、`i18n`、`resources` 和 `static` 目录中的文件是可信的。
- `content` 目录中的内容是不可信的，包括[内容适配器](https://gohugo.io/content-management/content-adapters/)生成的内容。对于内容适配器，这适用于适配器的结果。例外情况是当你启用了[行内短代码](https://gohugo.io/templates/types/#inline-shortcode)。
- 开发服务器 `hugo server` 及其 LiveReload 脚本是可信的，且仅用于*本地*开发。
- Hugo 不是在线生产服务器，因此导致构建失败的畸形输入（如畸形的 front matter）不构成拒绝服务（DoS）。这也适用于导致运行时错误的输入，例如 `fatal error: stack overflow`。请将这些问题作为 [bug](https://github.com/gohugoio/hugo/issues) 报告。

## 运行时安全

Hugo 生成静态网站，因此最终输出在浏览器中运行，并与任何集成的 API 交互。在开发期间以及构建项目时，`hugo` 可执行文件就是运行环境。

保护运行环境是一项复杂的任务。Hugo 通过沙箱机制和严格的[安全策略](https://gohugo.io/configuration/security/)（附带默认保护）来解决这一问题。以下是关键特性：

- 虚拟文件系统：Hugo 使用虚拟文件系统来限制文件访问。只有项目本身（而非其模块）可以访问项目根目录之外的文件或目录。Hugo 不会跟随会绕过这些限制的[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)。
- 只读访问：项目组件（如模板）对文件系统具有只读访问权限，从而防止意外更改。
- 受控的外部可执行文件：Hugo 会为某些功能（如 Asciidoctor 支持）运行外部可执行文件，但这些文件带有特定标志且预先定义，默认处于禁用状态。安全策略描述了这些限制。
- 不执行任意命令：Hugo 不提供允许你运行任意操作系统命令的通用函数。
- 务实的默认值：默认安全策略在安全性与可用性之间取得平衡。它默认启用常见工作流，而你必须主动选择加入更敏感的功能。未来版本可能会收紧这些默认值。每个项目都有责任审查策略，并对其进行调整以匹配自身的信任模型和需求。

沙箱机制与严格默认值的组合，降低了构建项目时潜在的安全漏洞。

## 依赖安全

Hugo 使用 [Go modules](https://go.dev/ref/mod) 管理其依赖项，并编译为静态二进制文件。Go modules 会创建一个 `go.sum` 文件，这是一项关键的安全特性。该文件存储所有依赖项（包括传递依赖项，即间接需要的依赖项）的预期加密校验和。

[模块](https://gohugo.io/hugo-modules/)扩展了 Go modules 的功能，同样会创建一个 `go.sum` 文件。为确保依赖完整性，请将这个 `go.sum` 文件提交到版本控制中。如果 Hugo 检测到校验和不匹配，构建将失败，这表明可能有人试图[篡改项目的依赖项](https://go.dev/ref/mod#authenticating)。

## Web 应用安全

Hugo 的安全理念基于既定的安全标准，并与 [OWASP](https://owasp.org/) 定义的威胁保持一致。对于 HTML 输出，Hugo 使用清晰的信任模型。该模型假定模板和配置作者（即开发人员）是可信的，而提供给这些模板的数据是不可信的。理解这一区别，对于理解 Hugo 如何处理潜在安全风险至关重要。

Hugo 仅在生成 HTML 输出的模板中对数据进行转义。它不会对生成纯文本输出格式（如 CSS、CSV、JSON 或 Markdown）的模板中的数据转义，也不会对由 [`resources.ExecuteAsTemplate`](https://gohugo.io/functions/resources/executeastemplate/) 函数执行的模板中的数据转义。如果这些模板打印来自内容文件的数据，你需要自行转义这些数据。

为防止对开发人员知道是安全的数据进行意外转义，Hugo 提供了 [`safe`](https://gohugo.io/functions/safe/) 函数，例如 `safe.HTML`。开发人员使用这些函数将数据标记为可信，从而绕过默认转义。当数据来自可靠来源时，这是必不可少的。如果你启用了行内短代码，你就信任短代码中的逻辑以及内容文件中的数据。

由于 Hugo 是静态站点生成器，它通过消除动态用户输入的复杂性和漏洞来缩小攻击面。与动态网站不同，Hugo 生成静态 HTML 文件，从而降低了实时攻击的风险。Hugo 默认的 Markdown 渲染器经过[配置，可清理](https://gohugo.io/configuration/markup/#rendererunsafe)潜在不安全的内容，移除或转义潜在的恶意代码或脚本。如果你确信内容来源是安全的，可以更改此设置。

Hugo 通过在开发人员与数据之间建立清晰的信任边界，优先考虑安全的输出。默认情况下，Hugo 会清理潜在不安全的内容并对数据进行转义。开发人员可以通过 `safe` 函数和配置设置更改这些默认值，但这样做之前必须理解其安全影响。

## 配置

在项目配置中调整安全策略，以允许或拒绝对外部可执行文件、环境变量、远程资源等的访问。
