---
title: "配置"
weight: 3
---

# 配置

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
BookLastChangeLink = '&#123;&#123; .Site.Params.BookRepo &#125;&#125;/commit/&#123;&#123; .GitInfo.Hash &#125;&#125;'

# （可选，默认 none）设置编辑页面链接模板。
# 启用后会在页面页脚显示「Edit this page」链接。
# 该参数作为模板执行，上下文为 .Site、.Page 和 .Path。
# .Path 相对于项目根目录；对于项目外部的模块，则相对于模块根目录。
BookEditLink = '&#123;&#123; .Site.Params.BookRepo &#125;&#125;/edit/main/exampleSite/&#123;&#123; .Path &#125;&#125;'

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
