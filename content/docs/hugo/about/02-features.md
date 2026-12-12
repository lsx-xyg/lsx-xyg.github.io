---
title: "特性"
weight: 2
---

# 特性

探索 Hugo 提供的框架和工具，用它们创建几秒内——通常更短——即可构建完成的静态站点。

## 框架

[多平台](/docs/hugo/installation/)
:   Hugo 的单一可执行文件可安装在 Linux、macOS、Windows 等平台上。

[多语言](/docs/hugo/content-management/12-multilingual/)
:   针对每种语言和地区对项目进行本地化，包括翻译、图片、日期、货币、数字、百分比和排序规则。Hugo 的多语言框架支持单主机和多主机配置。

[输出格式](/docs/hugo/configuration/17-output-formats/)
:   将项目的每个页面渲染为一种或多种输出格式，并按页面种类、分区和路径进行精细控制。HTML 是默认输出格式，你还可以添加 JSON、RSS、CSV 等。例如，创建一个 REST API 来访问内容。

[模板](/docs/hugo/templates/01-introduction/)
:   使用变量、函数和方法来创建模板，将内容、资源和数据转换为已发布的页面。HTML 模板最常见，但你可以为任何输出格式创建模板。

[主题](https://themes.gohugo.io/)
:   使用 Hugo 社区贡献的数百个主题之一，减少开发时间和成本。主题涵盖企业站点、文档项目、图片作品集、着陆页、简历、履历、个人和专业博客等。

[模块](/docs/hugo/hugo-modules/)
:   通过创建或导入 archetype、资源、内容、数据、模板、翻译表、静态文件或配置设置的打包组合，减少开发时间和成本。模块既可作为新项目的基础，也可用于增强现有项目。

[隐私](/docs/hugo/configuration/23-privacy/)
:   对项目进行配置，帮助遵守地区性隐私法规。

[安全](/docs/hugo/about/03-security/)
:   Hugo 的安全模型基于这样一个前提：模板和配置的作者是可信的，而内容作者是不可信的。在此模型下，Hugo 生成的 HTML 输出可以安全地抵御代码注入。其他保护措施可防止 Hugo 运行任意可执行文件、限制对特定环境变量的访问、阻止连接任意远程数据源等。

## 内容创作

[内容格式](/docs/hugo/content-management/02-formats/)
:   使用 Markdown、HTML、AsciiDoc、Emacs Org Mode、Pandoc 或 reStructuredText 创建内容。Markdown 是默认格式，遵循 [CommonMark](https://spec.commonmark.org/current/) 和 [GitHub Flavored Markdown](https://github.github.com/gfm/) 规范。

[Markdown 属性](/docs/hugo/content-management/15-markdown-attributes/)
:   为 Markdown 图片以及块引用、围栏代码块、标题、水平线、列表、段落和表格等块级元素应用 `class`、`id` 等 HTML 属性。

[Markdown 扩展](/docs/hugo/configuration/12-markup/#extensions)
:   使用内置的 Markdown 扩展来创建表格、定义列表、脚注、任务列表、插入文本、标记文本、下标、上标等。

[Markdown 渲染钩子](/docs/hugo/render-hooks/01-introduction/)
:   在渲染块引用、围栏代码块、标题、图片、链接和表格时，覆盖 Markdown 到 HTML 的转换。例如，将每张独立的图片渲染为 HTML 的 `figure` 元素。

[图表](/docs/hugo/content-management/17-diagrams/)
:   使用围栏代码块和 Markdown 渲染钩子，在内容中包含图表。

[数学公式](/docs/hugo/content-management/18-mathematics/)
:   使用 LaTeX 标记在 Markdown 中加入数学方程和表达式。

[语法高亮](/docs/hugo/content-management/16-syntax-highlighting/)
:   使用 Hugo 内置的语法高亮器突出显示代码示例，Markdown 中的围栏代码块默认启用。该高亮器支持数百种代码语言和数十种样式。

[短代码](/docs/hugo/content-management/07-shortcodes/)
:   使用 Hugo 内置的短代码，或创建自己的短代码，来插入复杂内容。例如，用短代码包含 `audio` 和 `video` 元素、从本地或远程数据源渲染表格、插入来自其他页面的片段等。

## 内容管理

[多维内容模型](/docs/hugo/quick-reference/05-glossary/#sites-matrix)
:   从单一来源生成跨语言、版本和角色任意组合的页面。将单条内容发布到项目中的多个[站点](/docs/hugo/quick-reference/05-glossary/#site)，而无需为不同受众或版本复制文件。

[内容适配器](/docs/hugo/content-management/20-content-adapters/)
:   创建内容适配器，在构建项目时动态添加内容。例如，使用内容适配器从 JSON、TOML、YAML 或 XML 等远程数据源创建页面。

[分类法](/docs/hugo/content-management/10-taxonomies/)
:   对内容进行分类，在页面之间建立简单或复杂的逻辑关系。例如，创建一个作者分类法，为每个页面指定一个或多个作者。分类法系统还提供倒排加权索引，用于按相关性排序渲染相关页面列表等其他用途。

[数据](/docs/hugo/content-management/19-data-sources/)
:   使用本地或远程数据源（包括 CSV、JSON、TOML、YAML 和 XML）增强内容。例如，创建一个短代码，从远程 CSV 文件渲染 HTML 表格。

[菜单](/docs/hugo/content-management/11-menus/)
:   通过 Hugo 的菜单系统提供对内容的快速访问，可自动配置、全局配置或逐页配置。菜单系统是 Hugo 多语言架构的关键组件。

[URL 管理](/docs/hugo/content-management/13-urls/)
:   通过全局配置或逐页配置，从任意路径提供任意页面的访问。

## 资源管线

[CSS 处理](/docs/hugo/functions/css/build/)
:   打包、转换、压缩、生成 source map、执行 SRI 哈希，并与 PostCSS 集成。

[图片处理](/docs/hugo/content-management/06-image-processing/)
:   转换、缩放、裁剪、旋转、调整颜色、应用滤镜、叠加文字和图片，以及提取元数据。

[JavaScript 打包](/docs/hugo/functions/js/build/)
:   将 TypeScript 和 JSX 转译为 JavaScript，进行打包、摇树优化（tree shake）、压缩、生成 source map 和执行 SRI 哈希。

[Sass 处理](/docs/hugo/functions/css/sass/)
:   将 Sass 转译为 CSS，进行打包、摇树优化、压缩、生成 source map、执行 SRI 哈希，并与 PostCSS 集成。

[Tailwind CSS 处理](/docs/hugo/functions/css/tailwindcss/)
:   将 Tailwind CSS 工具类编译为标准 CSS，进行打包、摇树优化、优化、压缩、执行 SRI 哈希，并与 PostCSS 集成。

## 性能

[缓存](/docs/hugo/functions/partials/includecached/)
:   通过只渲染一次 *partial* 模板并缓存结果（全局或在给定上下文中），减少构建时间和成本。例如，缓存资源管线的结果，避免在每次渲染页面时重复处理。

[分段](/docs/hugo/configuration/28-segments/)
:   通过将站点划分为多个段来减少构建时间和成本。例如，每小时渲染首页和新闻分区，每周渲染整个项目一次。

[压缩（Minification）](/docs/hugo/configuration/15-minify/)
:   压缩 HTML、CSS 和 JavaScript，以减小文件大小、带宽消耗和加载时间。
