# Hugo Book 官方文档 · 中文翻译

> 本文档翻译自 [Hugo Book 官方网站](https://book.alxs.dev/docs)（原文：Documentation • Hugo Book）。  
> 原文仓库：[alex-shpak/hugo-book](https://github.com/alex-shpak/hugo-book)。译文由 AI 翻译整理，供学习参考。

---

## 简介

Hugo Book 是一个面向 [Hugo](https://gohugo.io) 的**文档主题**。它为技术文档提供简洁、易读的排版，依赖极少，除了 Hugo 本身之外不需要任何构建工具。

### 设计目标

- **极简优先于功能堆砌**：主题只提供大多数文档站点真正需要的东西——侧边栏菜单、搜索和几个短代码。它并不试图覆盖所有使用场景；CSS 全部手写，不依赖任何框架；核心导航功能即使没有 JavaScript 也能工作。
- **主题作为可扩展的基座**：Hugo Book 生来就是让你扩展和改造的。通过「注入」（inject）局部模板、自定义 CSS 以及 Hugo 的模板覆盖机制，你可以修改主题的任意部分而无需改动主题源码，同时 codebase 保持精小。
- **长期可维护**：依赖少意味着出问题的地方少。主题刻意避免使用重量级 JavaScript 库、CSS 框架和复杂的构建流水线。

[开始使用](#创建站点)

### 链接

- [源代码](https://github.com/alex-shpak/hugo-book)
- [Hugo 文档](https://gohugo.io/documentation/)

---

## 创建站点

### 前置要求

- [Hugo](https://gohugo.io/installation/)
- [Git](https://git-scm.com/downloads)（用 Git 子模块安装主题时需要）
- [Go](https://go.dev/dl/)（用 Hugo Modules 安装主题时需要）

### 快速开始

使用[入门仓库](https://github.com/alex-shpak/hugo-book-starter)，几秒钟即可得到一个可运行的站点。它也可以作为 [GitHub 模板](https://github.com/alex-shpak/hugo-book-starter/generate)来创建新仓库。

```shell
git clone https://github.com/alex-shpak/hugo-book-starter documentation
cd documentation
git submodule update --init --remote
hugo server --minify
```

默认情况下，主题会把 `docs/` 章节下的页面渲染为侧边栏菜单。详见[内容组织](#内容组织)。

### 安装方式

**Git 子模块（Git Submodule）** —— 最简单的方式，主题代码直接 vendored 到你的仓库中。

```shell
git init
git submodule add https://github.com/alex-shpak/hugo-book themes/hugo-book
```

在配置中设置主题：

`hugo.toml`

```toml
theme = 'hugo-book'
```

日后更新主题：

```shell
git submodule update --remote --merge
```

**Hugo 模块（Hugo Module）** —— 使用 [Hugo Modules](https://gohugo.io/hugo-modules/)（需要 [Go](https://go.dev/dl/)）。

把站点初始化为模块：

```shell
hugo mod init github.com/user/my-docs
```

在配置中添加主题导入：

`hugo.toml`

```toml
[module]
[[module.imports]]
  path = 'github.com/alex-shpak/hugo-book'
```

日后更新主题：

```shell
hugo mod get -u
```

**手动下载（Manual Download）** —— 从 [GitHub releases](https://github.com/alex-shpak/hugo-book/releases) 下载主题并解压到 `themes/hugo-book`。

在配置中设置主题：

`hugo.toml`

```toml
theme = 'hugo-book'
```

更新时重新下载并解压新版本即可。

### 最小配置

`hugo.toml`

```toml
baseURL = 'https://example.com/'
title = 'My Documentation'
theme = 'hugo-book'

# Mermaid 和 KaTeX 短代码所必需
[markup.goldmark.renderer]
  unsafe = true
```

完整参数列表见[配置](#配置)。

---

## 配置

所有主题参数都设置在站点配置的 `[params]` 段下，且每个参数都是可选的。

### 主题参数

`hugo.toml`

```toml
[params]
# （可选，默认 light）设置配色主题：light、dark 或 auto。
# 'auto' 会根据浏览器/操作系统偏好在深色和浅色模式间切换。
BookTheme = 'light'

# （可选，默认 true）控制页面右侧目录（ToC）的显示。
# 起止标题级别可通过 markup.tableOfContents 全局控制。
# 也可以在页面的 front matter 中按页指定。
BookToC = true

# （可选，默认 false）控制面包屑导航，为 true 时在文档开头显示面包屑。
# 也可以按页在 front matter 中指定。
BookBreadcrumbs = true

# （可选，默认 false）在页面目录旁显示入链和出链。
# 也可以按页在 front matter 中指定。
BookPageLinks = true

# （可选，默认 none）为图书设置 logo 路径。
# 若 logo 位于 /static/logo.png，则路径写 logo.png。
# BookLogo = 'favicon.svg'

# （可选，默认 docs）指定渲染子页面为菜单的根页面。
# 页面通过 .GetPage 函数解析：https://gohugo.io/functions/getpage/
# 为向后兼容可设为 '*'，把所有章节渲染进菜单，效果等同于 '/'。
BookSection = 'docs'

# 为向后兼容而保留，非必需。
# 此处作为示例，演示如何与 BookLastChangeLink 或 BookEditLink 配合使用。
BookRepo = 'https://github.com/alex-shpak/hugo-book/'

# （可选，默认 none）设置页面的提交链接模板。需要 enableGitInfo。
# 启用后会在页面页脚显示「Last Modified」以及指向该提交的链接。
# 该参数作为模板执行，上下文为 .Site、.Page 和 .GitInfo。
BookLastChangeLink = '{{ .Site.Params.BookRepo }}/commit/{{ .GitInfo.Hash }}'

# （可选，默认 none）设置编辑页面链接模板。
# 启用后会在页面页脚显示「Edit this page」链接。
# 该参数作为模板执行，上下文为 .Site、.Page 和 .Path。
# .Path 相对于项目根目录；对于项目外部的模块，则相对于模块根目录。
BookEditLink = '{{ .Site.Params.BookRepo }}/edit/main/exampleSite/{{ .Path }}'

# （可选，默认 'January 2, 2006'）配置页面上使用的日期格式
# - 用于 git 信息
# - 用于博客文章
# https://gohugo.io/functions/time/format/
BookDateFormat = 'January 2, 2006'

# （可选，默认 true）用 MiniSearch 启用搜索功能。
# 索引在运行时构建，因此可能拖慢网站速度。
# 索引配置可在 i18n 文件夹中按语言调整。
BookSearch = true

# （可选，默认 false）在页面上启用评论模板。
# 默认 partials/docs/comments.html 包含 Disqus 模板。
# 参见 https://gohugo.io/content-management/comments/#configure-disqus
# 可被页面 front matter 中的同名参数覆盖。
BookComments = false

# /!\ 实验性功能，随时可能被移除或更改
# （可选，实验性，默认 false）在 markdown 页面中启用可移植链接和链接检查。
# 可移植链接旨在配合文本编辑器使用，让你无需 relref 短代码即可编写 markdown。
# 若 markdown 中引用的页面不存在，Hugo Book 会打印警告或错误。
# 可选值：false | 'warning' | 'error'
BookPortableLinks = 'warning'

# /!\ 实验性功能，随时可能被移除或更改
# （可选，实验性，默认 false）
# 设为 'precache' 时启用 Service Worker，缓存已访问页面和资源以供离线使用。
# 可选值：false | true | 'precache'
BookServiceWorker = 'precache'
```

### 搜索

全文搜索默认使用 [MiniSearch](https://lucaong.github.io/minisearch/) 启用。搜索索引在页面加载时由生成的 JSON 文件构建。

`hugo.toml`

```toml
[params]
  BookSearch = true
```

要把某个页面排除在搜索索引之外，在其 front matter 中设置 `bookSearchExclude: true`。

如果搜索不工作，请检查配置中的 `baseURL` 是否与站点实际部署的 URL 一致——不匹配会导致搜索索引无法加载。

### 网站图标（Favicon）

主题从 `static` 目录链接以下文件：

- `favicon.svg`：现代浏览器
- `favicon.png`：不支持 SVG favicon 的浏览器的回退方案
- `apple-touch-icon.png`：iOS 主屏幕图标

要使用自己的 favicon，把同名文件放到项目的 `static` 目录即可，它们优先于主题自带的文件。

若想使用不同的文件名或格式，请在项目中覆盖 `layouts/_partials/docs/html-head-favicon.html`。

### Hugo 站点配置

以下 Hugo 设置与主题相关：

`hugo.toml`

```toml
# 保留 URL 大小写（推荐）
disablePathToLower = true

# 为页脚的「Last Modified」启用 git 元数据
enableGitInfo = true
```

### 标记语言（Markup）

**Goldmark 渲染器**

`unsafe` 选项是 Mermaid 和 KaTeX 短代码正确渲染的**必需**条件：

`hugo.toml`

```toml
[markup.goldmark.renderer]
  unsafe = true
```

**目录（Table of Contents）**

控制目录中收录的标题级别：

`hugo.toml`

```toml
[markup.tableOfContents]
  startLevel = 1
  endLevel = 6
```

`startLevel` 和 `endLevel` 的值全局生效。单个页面可通过 `bookToC` front matter 参数开关目录。

### 输出格式

主题支持在 HTML 之外同时输出纯文本（plain text），对无障碍访问和大语言模型（LLM）很有用：

`hugo.toml`

```toml
[outputFormats.txt]
  mediaType = 'text/plain'
  baseName = 'source'
  isPlainText = true

[outputs]
  home = ['html', 'txt', 'rss']
  page = ['html', 'txt']
  section = ['html', 'txt']
```

---

## 内容组织

Hugo Book 把某个章节（section）中的页面渲染为侧边栏菜单，默认是 `docs/` 目录。

### 示例目录结构

```
content/
├── docs/
│   ├── _index.md
│   ├── getting-started.md
│   ├── guide/
│   │   ├── _index.md
│   │   ├── install.md
│   │   └── configure.md
│   └── reference/
│       └── _index.md
├── posts/
│   ├── _index.md
│   └── my-post.md
└── _index.md
```

页面先按 `weight` front matter 排序，再按字母顺序排序。章节的 `_index.md` 文件定义了该章节在菜单中的条目。

### 更改菜单章节

默认情况下，`docs/` 下的页面渲染为侧边栏菜单。可通过[配置](#配置)中的 `BookSection` 参数更改；设为 `'/'` 则渲染所有顶层章节。

### 页面布局

主题提供以下几种布局：

| 布局        | 用法                | 说明                |
| --------- | ----------------- | ----------------- |
| （默认）      | 文档页面              | 侧边栏菜单 + 内容 + 可选目录 |
| `landing` | `layout: landing` | 全宽、无侧边栏，用于首页      |
| `book`    | `layout: book`    | 单页视图，列出所有子章节      |
| `posts`   | `posts/` 下的页面     | 博客风格，含日期、标签、分页    |

在 front matter 中设置布局：

`_index.md`

```yaml
---
layout: landing
---
```

front matter 参考见[页面前置元数据](#页面前置元数据)，导航控制见[菜单系统](#菜单系统)。

---

## 页面前置元数据

每个页面都可以使用以下 [front matter](https://gohugo.io/content-management/front-matter/) 参数来控制它在主题中的行为。

**YAML**

`_index.md`

```yaml
---
title: My Page
weight: 10
params:
  bookToC: true
  bookCollapseSection: true
---
```

**TOML**

`_index.md`

```toml
+++
title = 'My Page'
weight = 10
bookToC = true
bookCollapseSection = true
+++
```

**JSON**

`_index.md`

```json
{
  "title": "My Page",
  "weight": 10,
  "bookToC": true,
  "bookCollapseSection": true
}
```

### 导航

这些参数控制页面在侧边栏菜单中的显示方式，在页面 front matter 中设置。

| 参数                    | 默认值     | 说明                         |
| --------------------- | ------- | -------------------------- |
| `weight`              |         | 菜单排序，值越小越靠前。未设置时按字母顺序排序。   |
| `bookHidden`          | `false` | 在侧边栏菜单中隐藏该页面（仍可通过 URL 访问）。 |
| `bookCollapseSection` | `false` | 让章节在侧边栏中可折叠，子章节点击后才显示。     |
| `bookFlatSection`     | `false` | 把子页面显示在同一层级，而非嵌套。          |
| `bookHref`            |         | 用外部 URL 覆盖菜单链接。            |
| `bookIcon`            |         | 在菜单条目旁显示图标。                |

### 内容显示

这些参数控制页面内容的渲染，在页面 front matter 中设置。

| 参数                  | 默认值     | 说明                                      |
| ------------------- | ------- | --------------------------------------- |
| `bookToC`           |         | 显示或隐藏目录，覆盖站点级 `BookToC` 设置。             |
| `bookBreadcrumbs`   |         | 显示或隐藏面包屑，覆盖站点级 `BookBreadcrumbs` 设置。    |
| `bookPageLinks`     |         | 显示或隐藏目录下的关联页面，覆盖站点级 `BookPageLinks` 设置。 |
| `bookComments`      |         | 显示或隐藏评论，覆盖站点级 `BookComments` 设置。        |
| `bookSearchExclude` | `false` | 将该页面排除在搜索索引之外。                          |

文章专属 front matter 见[博客](#博客)。

---

## 菜单系统

Hugo Book 支持两类菜单：由内容结构自动生成的**文件树菜单**，以及用于额外导航的 Hugo **标准菜单系统**。

### 文件树菜单

侧边栏菜单由 `BookSection` 目录（默认 `docs/`）中的页面自动生成，层级结构与目录结构一一对应。

可通过[页面 front matter](#页面前置元数据)控制章节的显示方式。

### Hugo 菜单

主题渲染三个 Hugo 菜单位置：

| 菜单            | 位置                                        |
| ------------- | ----------------------------------------- |
| `menu.before` | 渲染在文件树菜单**上方**                            |
| `menu.after`  | 渲染在文件树菜单**下方**                            |
| `menu.home`   | 渲染在落地页（landing）头部（仅 `layout: landing` 页面） |

**配置**

在站点配置中定义菜单：

`hugo.toml`

```toml
[[menu.before]]
  name = 'Overview'
  url = '/overview/'
  weight = 1

[[menu.after]]
  name = 'Github'
  url = 'https://github.com/user/repo'
  weight = 10

[[menu.after]]
  name = 'Hugo Themes'
  url = 'https://themes.gohugo.io/themes/hugo-book/'
  weight = 20
```

或通过 front matter 把页面加入菜单：

```yaml
---
title: Blog
menu:
  after:
    weight: 5
---
```

**菜单项参数**

菜单项在 `[params]` 下支持以下参数：

`hugo.toml`

```toml
[[menu.after]]
  name = 'Example'
  url = '/example/'
  weight = 10
  [menu.after.params]
    class = 'custom-class'     # 添加到菜单项的 CSS 类
    bookIcon = 'star'          # 菜单项旁显示的图标名
    bookNewTab = true          # 在新标签页打开链接
    bookCollapseSection = true # 折叠子项
```

---


## 博客

Hugo Book 内置了博客风格文章的模板，支持日期、标签和分页。博客功能非常基础。

### 设置

在内容目录中创建 `posts/` 章节：

```
content/
└── posts/
    ├── _index.md
    └── my-first-post.md
```

把博客章节加入菜单，方便读者找到：

```yaml
---
title: Blog
menu:
  after:
    weight: 5
---
```

### 文章前置元数据

```yaml
---
title: "My First Post"
date: 2025-01-15
tags: ["hugo", "documentation"]
categories: ["Guides"]
---
```

### 缩略图

文章可显示缩略图。默认主题会在文章的页面包中查找名为 `thumbnail.*` 的文件。可按文章覆盖该模式：

```yaml
---
bookPostThumbnail: "cover.*"
---
```

### 日期格式

日期显示格式通过 `BookDateFormat` 全站配置，详见[配置](#配置)。

---

## 多语言支持

Hugo Book 支持 Hugo 的[多语言模式](https://gohugo.io/content-management/multilingual/)，按目录区分内容翻译。


### 配置

在站点配置中定义语言：

`hugo.toml`

```toml
[languages]
[languages.en]
  label = 'English'
  contentDir = 'content.en'
  weight = 1

[languages.zh]
  label = 'Chinese'
  contentDir = 'content.zh'
  weight = 2

[languages.he]
  label = 'Hebrew'
  contentDir = 'content.he'
  direction = 'rtl'
  weight = 3
```

配置多种语言后，语言选择器下拉菜单会自动出现。

### RTL 支持

对某种语言设置 `direction = 'rtl'` 即可启用从右到左的布局，包括侧边栏菜单在内的整个页面布局都会自动镜像。

### 翻译下拉菜单

所有配置的语言都会出现在选择器中。若当前页面缺少某语言的译文，则该语言链接指向其首页。

---

## 短代码

Hugo Book 内置了面向常见文档场景的短代码（shortcode）。所有交互式短代码都基于纯 CSS 技术，无需 JavaScript 即可工作。

Hugo 短代码使用两种定界符风格：

- `&#123;&#123;&lt; shortcode &gt;&#125;&#125;`：把内部内容作为**纯 HTML** 渲染，用于不含 markdown 的短代码。
- `&#123;&#123;% shortcode %&#125;&#125;`：把内部内容作为 **markdown** 处理，用于短代码体中包含 markdown 格式的情况。

> 当内容体中含有需要渲染的 markdown 时使用 `&#123;&#123;% shortcode %&#125;&#125;`；`&#123;&#123;&lt; shortcode &gt;&#125;&#125;` 会原样传递内容，不做 markdown 处理。
> 嵌套短代码时（例如分栏中放标签页），外层短代码必须使用 `&#123;&#123;% shortcode %&#125;&#125;`，以便内部的短代码和 markdown 得到处理。

### Asciinema

用 [Asciinema](https://asciinema.org/) 播放器嵌入终端录制。

**语法**

```
&#123;&#123;&lt; asciinema
  cast="recording.cast"
  loop=true
  autoplay=true
  speed=2 &gt;&#125;&#125;
```

`cast` 参数接受页面资源、站点资源或远程 URL。

**参数**

- `cast`：`.cast` 文件的路径，可以是本地资源或远程 URL。

其余所有参数直接传给 Asciinema 播放器。完整选项见 [Asciinema 播放器选项](https://docs.asciinema.org/manual/player/options/)。常用选项：`autoplay`、`loop`、`speed`、`theme`、`cols`、`rows`、`idleTimeLimit`、`preload`。

### 按钮 Buttons

带样式的链接，可指向本地页面或外部 URL，外链会自动在新标签页打开。

**语法**

```
&#123;&#123;&lt; button relref="/" [class="..."] &gt;&#125;&#125;返回首页&#123;&#123;&lt; /button &gt;&#125;&#125;
&#123;&#123;&lt; button href="https://github.com/alex-shpak/hugo-book" &gt;&#125;&#125;Github&#123;&#123;&lt; /button &gt;&#125;&#125;
```

**参数**

- `href`：外部链接的 URL。
- `relref`：内部链接的 Hugo 页面引用。
- `class`：额外的 CSS 类。

### 分栏 Columns

横向组织内容，可把一个 markdown 列表渲染为最多 3 个并排的分栏。

**语法**

```
&#123;&#123;% columns [ratio="1:1"] [class="..."] %&#125;&#125;
- ### 左栏
  内容……

- ### 右栏
  内容……
&#123;&#123;% /columns %&#125;&#125;
```

**自定义比例**

用 `ratio` 参数设置分栏的相对宽度：

```
&#123;&#123;% columns ratio="1:2" %&#125;&#125;
- ### 侧边栏
- ### 内容区
&#123;&#123;% /columns %&#125;&#125;
```

### 折叠面板 Details

使用 HTML5 `<details>` 元素实现可折叠内容。

**语法**

位置参数：

```
&#123;&#123;% details "标题" [open] %&#125;&#125;
Markdown 内容
&#123;&#123;% /details %&#125;&#125;
```

命名参数：

```
&#123;&#123;% details title="标题" open=true %&#125;&#125;
Markdown 内容
&#123;&#123;% /details %&#125;&#125;
```

**参数**

- `title`（或第一个位置参数）：折叠时显示的摘要文字。
- `open`（或第二个位置参数）：初始为展开状态，默认折叠。

### 图片 Images

增强的图片显示，支持点击放大。

**语法**

```
&#123;&#123;&lt; image src="photo.jpg" alt="描述" title="说明文字" loading="lazy" &gt;&#125;&#125;
```

**参数**

- `src`：图片路径，支持页面资源、站点资源和 URL。
- `alt`：无障碍访问的替代文本。
- `title`：显示在图片下方的说明文字。
- `width`：设置图片宽度，高度自动计算。
- `loading`：加载策略：`lazy`、`eager` 或 `auto`。
- `class`：添加到 `<img>` 元素的额外 CSS 类。

### 提示 Hints

用于注释、警告及其他上下文消息的提示块（callout），同时支持标准的 GitHub markdown 警报语法。

**语法**

```
&#123;&#123;% hint [info|success|warning|danger] %&#125;&#125;
Markdown 内容
&#123;&#123;% /hint %&#125;&#125;
```

或使用 markdown 警报：

```
> [!NOTE|TIP|IMPORTANT|WARNING|CAUTION]
> Markdown 内容
```

四种提示类型的用途：

- **Default（默认）**：未指定类型时的提示。
- **Info（信息）**：用于帮助读者的补充信息。
- **Success（成功）**：用于强调推荐做法或正面结果。
- **Warning（警告）**：用于重要提醒或潜在问题。
- **Danger（危险）**：用于关于破坏性变更或数据丢失的严重警告。

**Markdown 警报**

同时支持标准 GitHub markdown 警报语法：

```
> 在配置中设置 disablePathToLower = true 以保留 URL 大小写。
> Mermaid 和 KaTeX 短代码需要 unsafe = true 的 goldmark 设置。
> Service Worker 支持属于实验性功能，未来版本可能变更。
> 启用 BookPortableLinks = 'error' 后，任何缺失的 markdown 链接目标都会导致构建失败。
```

### Mermaid 图表

用 [Mermaid](https://mermaid.js.org/) 渲染图表和图形。库在首次使用时自动加载；默认图表配色跟随站点主题。

> 可在项目中创建 `assets/mermaid.json` 覆盖 Mermaid 初始化配置，其中设置的 `theme` 优先于 CSS 变量。

**语法**

推荐使用围栏代码块，也可用短代码：

````markdown
```mermaid
graph LR
    A --> B
```
````

```
&#123;&#123;&lt; mermaid [class="..."] &gt;&#125;&#125;
graph LR
    A --> B
&#123;&#123;&lt; /mermaid &gt;&#125;&#125;
```

示例（流程图、时序图、饼图、Git 图等）：

````markdown
```mermaid
flowchart TD
    A[内容文件] --> B[Hugo 构建]
    B --> C[HTML 输出]
    B --> D[搜索索引]
    B --> E[RSS 订阅]
```
````

更多图表类型参见 [Mermaid 文档](https://mermaid.js.org/syntax/flowchart.html)。

### 步骤 Steps

把有序列表渲染为带视觉连接线的编号步骤。

**语法**

```
&#123;&#123;% steps %&#125;&#125;
1. ## 步骤标题
   步骤说明……

2. ## 步骤标题
   步骤说明……
&#123;&#123;% /steps %&#125;&#125;
```

**示例**

1. **创建站点**：运行 `hugo new site my-docs` 搭建新的 Hugo 项目。
2. **添加主题**：在 `themes/` 目录中克隆或添加 hugo-book 作为子模块。
3. **编写内容**：在 `content/docs/` 下添加 markdown 文件，每个文件都会成为侧边栏菜单中的一个页面。
4. **部署**：运行 `hugo` 构建站点，输出在 `public/` 目录，可直接用于任何静态托管服务。

### 标签页 Tabs

按场景组织内容，例如为各支持的平台分别展示安装说明。

**语法**

```
&#123;&#123;&lt; tabs &gt;&#125;&#125;
&#123;&#123;% tab "第一个" %&#125;&#125; Markdown 内容 &#123;&#123;% /tab %&#125;&#125;
&#123;&#123;% tab "第二个" %&#125;&#125; Markdown 内容 &#123;&#123;% /tab %&#125;&#125;
&#123;&#123;&lt; /tabs &gt;&#125;&#125;
```

示例：

- macOS：`brew install hugo`
- Linux：`sudo snap install hugo`
- Windows：`choco install hugo`

### KaTeX 数学公式

用 [KaTeX](https://katex.org/) 渲染数学排版。

**激活方式**

首次使用短代码或 `katex` 代码块时，KaTeX 样式会自动包含在页面中。要使用定界符（delimiters），需要配置 [passthrough](#passthrough)。

**块级渲染**

有三种等效的显示数学公式渲染方式：

- **短代码**

  ```
  &#123;&#123;&lt; katex displayMode=true &gt;&#125;&#125;
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  &#123;&#123;&lt; /katex &gt;&#125;&#125;
  ```

- **代码块**

  ````markdown
  ```katex
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  ```
  ````

- **美元符号定界符**

  ```
  $$
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  $$
  ```

**行内渲染**

| 语法 | 输出 |
| --- | --- |
| `&#123;&#123;&lt; katex &gt;&#125;&#125;\pi(x)&#123;&#123;&lt; /katex &gt;&#125;&#125;` | π(x) |
| `\\( \pi(x) \\)` | π(x) |

**参数**

短代码和代码块参数与 `transform.ToMath` 的原始参数相同，见 Hugo [文档](https://gohugo.io/functions/transform/tomath/#options)。

**Passthrough（透传）**

Hugo 提供了一个 hook，可在不使用代码块或短代码的情况下把数学公式作为透传内容渲染，见 Hugo 文档中的[配置示例](https://gohugo.io/functions/transform/tomath/#example)。

`hugo.yaml`

```yaml
markup:
  goldmark:
    extensions:
      passthrough:
        enable: true
        delimiters:
          block:
          - ['\[', '\]']
          - ['$$', '$$']
          inline:
          - ['\(', '\)']
```

`layouts/_markup/render-passthrough.html`

```
{{/*- $opts := dict "displayMode" (eq .Type "block") -*/}}
{{/*- (transform.ToMath .Inner $opts) -*/}}
```

---

## 样式定制

### 内置主题

主题自带一组预定义的配色方案，在站点配置中使用 `BookTheme` 参数：

`hugo.toml`

```toml
[params]
  BookTheme = 'light'  # 或 'dark'、'auto'
```

| 主题 | 说明 |
| --- | --- |
| `light` | 默认。浅色背景配深色文字 |
| `dark` | 深色背景（Nord 配色）配浅色文字 |
| `auto` | 根据操作系统在浅色/深色间切换 |
| `contrast-light` | 高对比度浅色版本 |
| `contrast-dark` | 高对比度深色版本 |
| `contrast-auto` | 高对比度、自动切换 |
| `catppuccin-light` | [Catppuccin](https://catppuccin.com/) Latte 配色 |
| `catppuccin-dark` | Catppuccin Frappe 配色 |
| `catppuccin-auto` | Catppuccin，自动切换 |
| `ayu-light` | [Ayu](https://github.com/ayu-theme) 浅色配色 |
| `ayu-dark` | Ayu mirage 深色配色 |
| `ayu-auto` | Ayu，自动切换 |

除 `light`、`dark`、`auto` 之外的主题列表并非一成不变，未来可能调整。

### 自定义主题

主题本质上就是一组由 `data-theme` 选择的 CSS 变量。你可以在 `assets/styles/custom.css` 中定义自己的主题：

`assets/styles/custom.css`

```css
:root[data-theme="mytheme"] {
  --body-background: #fafafa;
  --body-font-color: #333;
  ...
}
```

然后设置 `BookTheme = 'mytheme'`。

### 自定义样式

`assets/styles/custom.css` 最后加载，因此会覆盖所有主题样式——你可以在不修改主题源码的情况下定制样式：

`assets/styles/custom.css`

```css
.book-page {
  max-width: 60rem;
}

.book-menu nav {
  font-size: 0.9rem;
}
```

### CSS 变量

主题由 CSS 变量驱动：

- 各主题配色：[`assets/styles/themes.css`](https://github.com/alex-shpak/hugo-book/blob/main/assets/styles/themes.css)
- 基础 token（字号、间距等）：[`assets/styles/variables.css`](https://github.com/alex-shpak/hugo-book/blob/main/assets/styles/variables.css)

在 `assets/styles/custom.css` 中覆盖任意变量即可。要调整当前主题而不论激活的是哪一个，可用 `:root` 选择器：

`assets/styles/custom.css`

```css
:root {
  --menu-width: 18rem;
}
```

### 文件覆盖

Hugo 的[查找顺序（lookup order）](https://gohugo.io/templates/lookup-order/)允许你通过在项目中创建同名文件来覆盖任意主题文件：

- `layouts/`：覆盖模板和局部模板
- `assets/`：覆盖 CSS 和 JavaScript
- `static/`：覆盖静态文件（favicon、图片）
- `i18n/`：覆盖或新增翻译

---


## 注入局部模板

主题在页面布局的关键位置提供了空的局部模板（partial）。覆盖这些文件即可注入自定义 HTML，而无需修改基础模板。

在项目的 `layouts/_partials/docs/inject/` 目录中创建对应文件：

| 局部模板 | 位置 |
| --- | --- |
| `inject/head.html` | `<head>` 内，例如 meta 标签、样式表、脚本 |
| `inject/body.html` | `</body>` 之前，例如统计、聊天组件、脚本 |
| `inject/menu-before.html` | 侧边栏菜单之前 |
| `inject/menu-after.html` | 侧边栏菜单之后 |
| `inject/content-before.html` | 页面内容之前 |
| `inject/content-after.html` | 页面内容之后 |
| `inject/toc-before.html` | 目录之前 |
| `inject/toc-after.html` | 目录之后 |
| `inject/footer.html` | 页面页脚内 |

### 示例

要添加 Google Analytics 脚本，创建 `layouts/_partials/docs/inject/head.html`：

```
{{ with .Site.Params.googleAnalytics }}
<script async src="https://www.googletagmanager.com/gtag/js?id={{ . }}"></script>
{{ end }}
```

要在每个页面上方添加自定义横幅，创建 `layouts/_partials/docs/inject/content-before.html`：

```html
<div class="my-banner">
  本文档适用于 2.0 版本。参见 <a href="/v1/">1.0 版本文档</a>。
</div>
```

---

## 附录：Hugo 与 Hugo Book 常用功能总结

### 一、先理清两者关系

| | Hugo | Hugo Book |
| --- | --- | --- |
| 是什么 | 静态站点生成器（SSG），把 Markdown + 模板编译成纯静态 HTML | 基于 Hugo 的**文档主题**（theme） |
| 角色 | 引擎 / 框架 | 一套现成的页面布局与样式 |
| 类比 | 汽车发动机 | 装好发动机的整车外观与内饰 |
| 是否必须 | 用 Hugo Book 必须装 Hugo | 用 Hugo 不一定用 Hugo Book |

一句话：**Hugo 负责"生成网站"，Hugo Book 负责"让这个网站看起来像一本可阅读的技术文档"。**


### 二、Hugo 常用功能

1. **Markdown 写内容 + Front Matter 元数据**：每篇内容是一个 `.md` 文件，顶部用 YAML/TOML/JSON 写标题、日期、权重等元信息，无需数据库。
2. **极速构建**：号称"世界上最快的建站框架"，上千页面几秒生成，适合大型文档站。
3. **章节（Section）与分类法（Taxonomy）**：用目录组织层级，用 tags / categories 做横向归类，自动生成分类页与 RSS。
4. **模板系统与主题机制**：通过 `layouts/` 覆盖模板、`themes/` 复用主题；支持模板查找顺序（lookup order）做精细定制。
5. **短代码（Shortcode）**：在 Markdown 中插入可复用内容块（如图片、提示、图表），用 `&#123;&#123;&lt; &gt;&#125;&#125;` / `&#123;&#123;% %&#125;&#125;` 两种定界符控制是否解析 Markdown。
6. **Hugo Modules**：用 Go module 机制管理主题与组件依赖，可远程引用、版本化、一条命令更新（`hugo mod get -u`）。
7. **Hugo Pipes**：内置资源处理管线——SCSS/SASS 编译、JS 打包压缩、图片裁剪缩放、指纹哈希（cache-busting），无需额外构建工具。
8. **多语言（Multilingual）**：按目录或文件名区分语言，自动生成语言切换，支持 RTL 从右到左排版。
9. **数据与内容管理**：可读取 `data/` 下的 JSON/TOML/YAML/CSV 作为数据源，动态生成页面；支持页面包（page bundle）管理图片等资源。
10. **Markdown 渲染扩展（Goldmark）**：表格、脚注、任务列表、定义列表等；`unsafe = true` 可嵌入原生 HTML/脚本。
11. **部署友好**：输出纯静态文件到 `public/`，可部署到 GitHub Pages、Netlify、Vercel、CDN 等任意静态托管；`hugo server` 本地实时预览，`--minify` 压缩输出。
12. **命令行工作流**：`hugo new` 新建内容、`hugo new site` 建站、`hugo` 构建、`hugo server -D` 预览含草稿。


### 三、Hugo Book 常用功能

1. **文件树侧边栏菜单**：自动按 `content/docs/` 的目录结构生成菜单，用 `weight` 排序；`bookHidden` / `bookCollapseSection` / `bookFlatSection` 控制显隐与折叠。
2. **全文搜索**：默认用 MiniSearch 实现，页面加载时构建索引；用 `bookSearchExclude: true` 排除页面。**注意 `baseURL` 必须与部署地址一致，否则搜索失效。**
3. **多套内置配色主题**：`light` / `dark` / `auto`，另有高对比度、Catppuccin、Ayu 系列；`auto` 跟随系统深浅色。
4. **丰富的文档短代码**（全部无需 JS）：
   - `tabs` 标签页、`columns` 分栏（可设比例）、`details` 折叠面板
   - `hint` 提示块（info/success/warning/danger，兼容 GitHub alert）
   - `steps` 编号步骤、`button` 样式按钮、`image` 可点击放大的图片
   - `mermaid` 图表、`katex` 数学公式、`asciinema` 终端录屏
5. **阅读辅助**：右侧目录（ToC）、面包屑导航、上下页链接，均可按页面用 front matter 单独开关。
6. **四种页面布局**：默认文档页、`landing`（全宽首页）、`book`（单页汇总所有子章节）、`posts`（博客列表）。
7. **博客能力**：`posts/` 目录即博客，支持日期、标签、分类、缩略图、分页（功能较基础）。
8. **多语言 + RTL**：配置多语言后下拉选择器自动出现；`direction = 'rtl'` 自动镜像整个页面布局。
9. **深度可定制**：`assets/styles/custom.css` 覆盖样式、CSS 变量调主题、按 Hugo 查找顺序覆盖任意主题文件，以及在 9 个 `inject` 位置注入自定义 HTML（统计脚本、横幅等）。
10. **工程化集成**：`enableGitInfo` + `BookLastChangeLink` / `BookEditLink` 在页脚显示"最后修改"和"编辑此页"链接，打通文档与 Git 协作流程。
11. **面向未来的输出**：除 HTML 外可输出纯文本（`source.txt`），利于无障碍访问和被 LLM 抓取。
12. **零配置起步**：最小只需 `baseURL` + `title` + `theme` 三项即可运行；官方还提供 starter 仓库一键建站。

### 四、典型使用场景速查

| 你想做的事 | 用什么 |
| --- | --- |
| 搭一个产品/项目文档站 | Hugo + Hugo Book，用 starter 仓库起步 |
| 让文档带侧边目录和搜索 | 默认就有（`BookSection` + `BookSearch`） |
| 在文档里放代码块旁的图表 | Mermaid 短代码（记得 `unsafe = true`） |
| 写带公式的技术文档 | KaTeX 短代码或 passthrough |
| 多平台安装说明 | Tabs 短代码 |
| 中英双语文档 | Hugo 多语言模式 + `direction: rtl` 支持 |
| 自定义品牌配色 | `custom.css` 定义 `:root[data-theme=...]` |
| 加统计/客服脚本 | `inject/head.html`、`inject/body.html` |
| 文档与代码仓库联动 | `enableGitInfo` + 编辑/提交链接 |
| 部署上线 | `hugo --minify` 生成 `public/`，推到任意静态托管 |

### 五、上手避坑提示

- **先开 `unsafe = true`**：否则 Mermaid、KaTeX 无法渲染。
- **`baseURL` 要写对**：写成最终部署的完整地址（含协议和末尾斜杠），否则搜索索引加载失败。
- **嵌套短代码用 `&#123;&#123;% %&#125;&#125;`**：外层用百分号定界符，内层短代码和 Markdown 才能被解析。
- **Mermaid/KaTeX 用代码块最省事**：` ```mermaid ` 和 ` ```katex ` 比短代码更简洁。
- **Hugo 版本 ≥ 0.134**，并建议用 Hugo Extended 版本。
- **升级主题注意版本**：主分支可能含破坏性变更，生产环境建议锁定 release 版本。
