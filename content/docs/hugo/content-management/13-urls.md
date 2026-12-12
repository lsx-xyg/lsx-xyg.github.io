---
title: "URL 管理"
weight: 13
---

# URL 管理

通过 front matter 条目和项目配置中的设置控制 URL 的结构和外观。

## 概述

默认情况下，Hugo 渲染页面时，生成的 URL 与 `content` 目录中的文件路径一致。例如：

```
content/posts/post-1.md → https://example.org/posts/post-1/
```

Hugo 从每个页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)派生 [URL 路径](https://gohugo.io/content-management/organization/#url-paths)，移除某些字符并把结果转换为小写。

你可以用 front matter 值和配置设置改变 URL 的结构和外观。

## Front matter

用以下 front matter 字段覆盖页面的默认 URL。

### Slug

在 front matter 中设置 `slug` 可覆盖路径的最后一段。此 front matter 字段不适用于 `home` 页面。

content/posts/post-1.md

yaml

toml

json

```
---
slug: my-first-post
title: My First Post
---
```

```
+++
slug = 'my-first-post'
title = 'My First Post'
+++
```

```
{
   "slug": "my-first-post",
   "title": "My First Post"
}
```

生成的 URL 为：

```
https://example.org/posts/my-first-post/
```

[v0.167.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)

当你在 `section`、`taxonomy` 或 `term` 页面上设置 `slug` 时，Hugo 会把它应用到其下页面的 URL，包括它们的[页面资源](https://gohugo.io/content-management/page-resources/)。例如：

content/products/\_index.md

yaml

toml

json

```
---
slug: shop
title: Products
---
```

```
+++
slug = 'shop'
title = 'Products'
+++
```

```
{
   "slug": "shop",
   "title": "Products"
}
```

生成的 URL 为：

```
content/products/_index.md             → https://example.org/shop/
content/products/electronics/_index.md → https://example.org/shop/electronics/
content/products/electronics/tv.md     → https://example.org/shop/electronics/tv/
```

匹配的[永久链接模式](https://gohugo.io/configuration/permalinks/)优先于从祖先页面继承的 slug。

### URL

在 front matter 中设置 `url` 可覆盖整个路径。此 front matter 字段不适用于 `home` 页面。

与 `slug` 不同，`section`、`taxonomy` 或 `term` 页面的 `url` 不会影响其下页面的 URL。

Hugo 不会清理 `url` front matter 字段，这使你可以生成：

- 包含操作系统保留字符的文件路径。例如，Windows 上的文件路径不能包含任何这些[保留字符](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file#naming-conventions)。如果文件路径包含当前操作系统保留的字符，Hugo 会抛出错误。
- 包含不允许字符的 URL。例如，URL 中不允许使用小于号（`<`）。

如果你在 front matter 中同时设置了 `slug` 和 `url`，`url` 值优先。

#### 包含冒号

如果你需要在 `url` front matter 字段中包含冒号，用反斜杠字符转义它。如果用单引号包裹字符串，使用一个反斜杠；如果用双引号包裹字符串，使用两个反斜杠。对于 YAML front matter，如果省略引号，使用单个反斜杠。

例如，给定如下 front matter：

content/example.md

yaml

toml

json

```
---
title: Example
url: 'my\:example'
---
```

```
+++
title = 'Example'
url = 'my\:example'
+++
```

```
{
   "title": "Example",
   "url": "my\\:example"
}
```

生成的 URL 为：

```
https://example.org/my:example/
```

如上所述，这在 Windows 上会失败，因为冒号（`:`）是保留字符。

#### 文件扩展名

给定如下 front matter：

content/posts/post-1.md

yaml

toml

json

```
---
title: My First Article
url: articles/my-first-article
---
```

```
+++
title = 'My First Article'
url = 'articles/my-first-article'
+++
```

```
{
   "title": "My First Article",
   "url": "articles/my-first-article"
}
```

生成的 URL 为：

```
https://example.org/articles/my-first-article/
```

如果你包含文件扩展名：

content/posts/post-1.md

yaml

toml

json

```
---
title: My First Article
url: articles/my-first-article.html
---
```

```
+++
title = 'My First Article'
url = 'articles/my-first-article.html'
+++
```

```
{
   "title": "My First Article",
   "url": "articles/my-first-article.html"
}
```

生成的 URL 为：

```
https://example.org/articles/my-first-article.html
```

#### 开头斜杠

对于单语言项目，带或不带开头斜杠的 `url` 值都相对于 [`baseURL`](https://gohugo.io/configuration/all/#baseurl)。对于多语言项目，带开头斜杠的 `url` 值相对于 `baseURL`，而不带开头斜杠的 `url` 值相对于 `baseURL` 加上语言前缀。

| 站点类型 | Front matter `url` | 生成的 URL |
| --- | --- | --- |
| 单语言 | `/about` | `https://example.org/about/` |
| 单语言 | `about` | `https://example.org/about/` |
| 多语言 | `/about` | `https://example.org/about/` |
| 多语言 | `about` | `https://example.org/de/about/` |

#### 标记（Tokens）

设置 `url` 值时也可以使用标记。这通常用于 `cascade` 章节：

content/foo/bar/\_index.md

yaml

toml

json

```
---
cascade:
- url: /:sections[last]/:slug
title: Bar
---
```

```
+++
title = 'Bar'
[[cascade]]
  url = '/:sections[last]/:slug'
+++
```

```
{
   "cascade": [
      {
         "url": "/:sections[last]/:slug"
      }
   ],
   "title": "Bar"
}
```

可使用以下任一标记：

`:year`
:   front matter `date` 字段中定义的 4 位年份。

`:month`
:   front matter `date` 字段中定义的 2 位月份。

`:monthname`
:   front matter `date` 字段中定义的月份名称。

`:day`
:   front matter `date` 字段中定义的 2 位日期。

`:weekday`
:   front matter `date` 字段中定义的一位数的星期几（星期日 = `0`）。

`:weekdayname`
:   front matter `date` 字段中定义的星期几的名称。

`:yearday`
:   front matter `date` 字段中定义的 1 到 3 位的一年中的第几天。

`:section`
:   内容的章节。

`:sectionslug`
:   [v0.149.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.149.0)
:   使用 slug 化章节名称的内容章节。slug 化的章节名称是 front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，再否则是自动标题。

`:sections`
:   内容的章节层级。你可以用*切片语法*选择部分章节：`:sections[1:]` 包含除第一个之外的全部，`:sections[:last]` 包含除最后一个之外的全部，`:sections[last]` 只包含最后一个，`:sections[1:2]` 包含第 2 和第 3 个章节。注意这种切片访问不会抛出越界错误，所以你不必精确。

`:sectionslugs`
:   [v0.149.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.149.0)
:   使用 slug 化章节名称的内容章节层级。slug 化的章节名称是 front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，再否则是自动标题。你可以用*切片语法*选择部分章节：`:sectionslugs[1:]` 包含除第一个之外的全部，`:sectionslugs[:last]` 包含除最后一个之外的全部，`:sectionslugs[last]` 只包含最后一个，`:sectionslugs[1:2]` 包含第 2 和第 3 个章节。注意这种切片访问不会抛出越界错误，所以你不必精确。

`:title`
:   front matter 中定义的 `title`，否则是自动标题。对于没有文件支持的 section、taxonomy 和 term 页面，Hugo 会自动生成标题。

`:slug`
:   front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，再否则是自动标题。对于没有文件支持的 section、taxonomy 和 term 页面，Hugo 会自动生成标题。

`:filename`
:   [v0.144.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   改用 [`:contentbasename`](https://gohugo.io/content-management/urls/#contentbasename) 标记。

`:slugorfilename`
:   [v0.144.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   改用 [`:slugorcontentbasename`](https://gohugo.io/content-management/urls/#slugorcontentbasename) 标记。

`:contentbasename`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   [内容基本名称](https://gohugo.io/methods/page/file/#contentbasename)。

`:slugorcontentbasename`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   front matter 中定义的 `slug`，否则是[内容基本名称](https://gohugo.io/methods/page/file/#contentbasename)。

对于时间相关的值，你还可以使用 Go 的 [`time`](https://pkg.go.dev/time#pkg-constants) 包中定义的布局字符串组件。例如：

hugo.yaml

```
permalinks:
  posts: /:06/:1/:2/:title/
```

hugo.toml

```
[permalinks]
  posts = '/:06/:1/:2/:title/'
```

hugo.json

```
{
   "permalinks": {
      "posts": "/:06/:1/:2/:title/"
   }
}
```

## 项目配置

在项目配置中配置永久链接、URL 外观和后处理。

### 永久链接

参见[配置永久链接](https://gohugo.io/configuration/permalinks/)。

### 外观

参见[配置丑陋 URL](https://gohugo.io/configuration/ugly-urls/)。

### 后处理

Hugo 提供两个互斥的配置设置，用于在渲染页面*之后*修改 URL。

#### 规范 URL

这是一个旧的配置设置，已被模板函数和 Markdown 渲染钩子取代，并且很可能会[在未来版本中移除](https://github.com/gohugoio/hugo/issues/4733)。

如果启用，Hugo 会在渲染页面*之后*执行搜索和替换。它搜索与 `action`、`href`、`src`、`srcset` 和 `url` 属性关联的站点相对 URL（带开头斜杠的那些），然后在前面加上 `baseURL` 以创建绝对 URL。

```
<a href="/about"> → <a href="https://example.org/about/">
<img src="https://gohugo.io/a.gif"> → <img src="https://example.org/a.gif">
```

这是一种不完美的暴力方法，既可能影响内容，也可能影响 HTML 属性。如上所述，这是一个旧的配置设置，很可能会在未来版本中移除。

要启用：

hugo.yaml

```
canonifyURLs: true
```

hugo.toml

```
canonifyURLs = true
```

hugo.json

```
{
   "canonifyURLs": true
}
```

#### 相对 URL

除非你要创建可通过文件系统导航的无服务器站点，否则不要启用此选项。

如果启用，Hugo 会在渲染页面*之后*执行搜索和替换。它搜索与 `action`、`href`、`src`、`srcset` 和 `url` 属性关联的站点相对 URL（带开头斜杠的那些），然后把 URL 转换为相对于当前页面。

例如，在渲染 `content/posts/post-1` 时：

```
<a href="/about"> → <a href="../../about">
<img src="https://gohugo.io/a.gif"> → <img src="../../a.gif">
```

这是一种不完美的暴力方法，既可能影响内容，也可能影响 HTML 属性。如上所述，除非你要创建无服务器站点，否则不要启用此选项。

要启用：

hugo.yaml

```
relativeURLs: true
```

hugo.toml

```
relativeURLs = true
```

hugo.json

```
{
   "relativeURLs": true
}
```

## 别名（Aliases）

别名允许你把旧 URL 重定向到新 URL。这对于防止链接失效、确保现有书签或外部链接在你重命名或移动内容后仍然有效至关重要。

### 定义别名

要给页面添加重定向，可在 front matter 的 [`aliases`](https://gohugo.io/content-management/front-matter/#aliases) 字段中列出以前的路径。Hugo 在构建过程中把这些路径解析为[服务器相对](https://gohugo.io/quick-reference/glossary/#server-relative)路径，会考虑 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 和[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)前缀（如语言、版本或角色）。

content/examples/example-1.en.md

yaml

toml

json

```
---
aliases:
- /old-url
- old-name
- ../old/path
date: '2025-02-02'
title: Example 1
---
```

```
+++
aliases = ['/old-url', 'old-name', '../old/path']
date = 2025-02-02
title = 'Example 1'
+++
```

```
{
   "aliases": [
      "/old-url",
      "old-name",
      "../old/path"
   ],
   "date": "2025-02-02",
   "title": "Example 1"
}
```

如上面的例子所示，你可以使用[站点相对](https://gohugo.io/quick-reference/glossary/#site-relative)路径或[页面相对](https://gohugo.io/quick-reference/glossary/#page-relative)路径。页面相对路径还可以包含目录遍历。以文件 `content/examples/example-1.en.md` 为参考点，Hugo 解释这些不同路径类型的方式如下：

| 路径类型 | 别名 | 服务器相对路径 |
| --- | --- | --- |
| 站点相对 | `/old-url` | `/en/old-url/` |
| 页面相对 | `old-name` | `/en/examples/old-name/` |
| 页面相对 | `../old/path` | `/en/old/path/` |

### 重定向方式

根据托管环境和偏好，有两种实现别名的方式：客户端重定向和服务器端重定向。

别名数据只在 [`isHTML`](https://gohugo.io/configuration/output-formats/#ishtml) 和 [`permalinkable`](https://gohugo.io/configuration/output-formats/#permalinkable) 都为 `true` 的[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)中生成。这既影响客户端重定向文件的创建，也影响服务器端重定向中使用的 [`Aliases`](https://gohugo.io/methods/page/aliases/) 方法返回的结果。

#### 客户端重定向

默认情况下，Hugo 使用客户端重定向，为每个别名生成一个小 HTML 文件。该文件包含一个 `meta http-equiv="refresh"` 标签，指示浏览器导航到新 URL。这种方法可移植到所有托管提供商。

使用此方法时，Hugo 会在每个别名位置创建一个物理目录和一个 `index.html` 文件。例如，如果 `content/posts/new.md` 上的页面有一个页面相对别名 `old-path`，则会在 `public/posts/old-path/index.html` 生成一个文件。

如果两个或更多页面定义了相同的别名，或者某个别名与现有页面的 URL 匹配，Hugo 会把它们都发布到同一路径，结果可能在两次构建之间变化。除非你在构建项目时使用 `--printPathWarnings` 标志，否则 Hugo 不会报告这些冲突。要让冲突发生时构建失败，还需使用 `--panicOnWarning` 标志。

除非你提供自定义模板，否则 Hugo 使用其[内置别名模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/alias.html)生成重定向文件：

```
<!DOCTYPE html>
<html lang="{{ site.Language.Locale }}">
  <head>
    <title>{{ .Permalink }}</title>
    {{ with .OutputFormats.Canonical }}<link rel="{{ .Rel }}" href="{{ .Permalink }}">{{ end }}
    <meta charset="utf-8">
    <meta http-equiv="refresh" content="0; url={{ .Permalink }}">
  </head>
</html>
```

要覆盖它，可在 `layouts` 目录中创建一个名为 `alias.html` 的文件。这个自定义模板可以访问以下上下文：

`Permalink`
:   （`string`）目标页面的绝对 URL。

`Page`
:   （`page.Page`）目标对象的完整 `Page` 对象。

#### 服务器端重定向

或者，你可以通过使用 `Page` 对象上的 [`Aliases`](https://gohugo.io/methods/page/aliases/) 方法生成一个由 Web 服务器处理的配置文件，来实现服务器端重定向。这种方法更高效，因为重定向发生在 HTTP 头级别，在处理任何页面内容之前；而 meta refresh 需要浏览器先下载并解析 HTML 正文后才执行。此外，服务器端重定向改善了构建和部署时间，因为 Hugo 不需要为每个别名写入物理目录和 HTML 文件。

要实现这一点，通常需要创建一个模板，为你的特定主机或服务器生成必要的规则。常见示例包括：

- 用于 Cloudflare、GitLab Pages 和 Netlify 等托管服务的 `_redirects` 文件。
- 用于 Apache 和 LiteSpeed 等 Web 服务器的 `.htaccess` 文件。

关于如何遍历页面生成这些规则的完整示例，参见 [`Aliases`](https://gohugo.io/methods/page/aliases/) 方法页面。

如果你实现了服务器端重定向，应通过项目配置中把 [`disableAliases`](https://gohugo.io/configuration/all/#disablealiases) 设为 `true` 来禁用单个 HTML 文件的生成。此设置只阻止物理 HTML 文件的生成；`Page` 对象上的 `Aliases` 方法在你的配置模板中仍然可用。因为当 `disableAliases` 为 `true` 时 Hugo 不会发布重定向文件，`--printPathWarnings` 标志无法检测别名冲突。
