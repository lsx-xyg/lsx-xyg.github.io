---
title: "模板查找顺序"
weight: 2
---

# 模板查找顺序

了解 Hugo 如何根据文件名和目录结构选择模板。

在渲染页面时，Hugo 会根据模板文件名中的标识符以及模板在 `layouts` 目录中的位置，选择最具体的模板。

## 查找规则

Hugo 在选择模板时会考虑以下标识符，按重要性从高到低排列：

| 标识符 | 描述 |
| --- | --- |
| 自定义布局（Custom layout） | front matter 中 [`layout`](https://gohugo.io/content-management/front-matter/#layout) 字段的值 |
| 页面种类（Page kind） | [页面种类](https://gohugo.io/quick-reference/glossary/#page-kind)，为 `home`、`page`、`section`、`taxonomy`、`term` 之一 |
| 标准布局（Standard layout） | `single` 或 `list` |
| 输出格式（Output format） | [输出格式](https://gohugo.io/quick-reference/glossary/#output-format)的名称，如 `html`、`rss` 或 `json` |
| 标准布局（Standard layout） | `all` 模板 |
| 语言（Language） | 语言键，如 `en` 或 `de` |
| 媒体类型（Media type） | 与输出格式关联的[媒体类型](https://gohugo.io/configuration/media-types/)后缀，如 `html` 或 `xml` |
| 页面路径（Page path） | 模板相对于页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的位置 |
| 内容类型（Content type） | front matter 中 [`type`](https://gohugo.io/content-management/front-matter/#type) 字段的值 |

页面路径和内容类型标识符对应模板在 `layouts` 目录中的位置，如[目录结构](https://gohugo.io/templates/lookup-order/#directory-structure)一节所述。其它标识符是模板文件名的一部分，如[文件名](https://gohugo.io/templates/lookup-order/#file-names)一节所述。

如果某个页面种类没有对应的模板，Hugo 会回退到[标准布局](https://gohugo.io/templates/types/#standard-layout)：先是 *single* 或 *list*，然后是 *all*。

每个页面种类标识符只适用于该页面种类。例如，Hugo 用 `taxonomy.html` 渲染 taxonomy（分类法）页面，但不渲染 term（术语）页面。要渲染 term 页面，需创建 `term.html`、`list.html` 或 `all.html` 模板。

模板可以位于项目的 `layouts` 目录，也可以位于任何[模块](https://gohugo.io/quick-reference/glossary/#module)（包括[主题](https://gohugo.io/quick-reference/glossary/#theme)）的 `layouts` 目录。Hugo 会搜索所有这些位置并选择最具体的模板。如果项目和某个模块提供了同名模板，Hugo 使用项目中的模板。

要覆盖模块提供的模板，可在项目的 `layouts` 目录中的相同目录下创建同名模板。

## 文件名

用点号分隔模板文件名中的标识符，并以媒体类型后缀结束文件名。例如，Hugo 用这些模板渲染 section 页面：

| 模板 | 渲染 |
| --- | --- |
| `layouts/section.html` | `html` 输出格式的 section 页面 |
| `layouts/section.de.html` | `html` 输出格式的 section 页面，德语 |
| `layouts/section.rss.xml` | `rss` 输出格式的 section 页面 |
| `layouts/section.json` | `json` 输出格式的 section 页面 |

当输出格式名称与媒体类型后缀相同时（如 `html` 和 `json` 输出格式），可以省略输出格式名称。例如，`section.json` 与 `section.json.json` 等价。

如果同一目录中的两个模板具有等价的文件名，Hugo 使用文件名中标识符较少的那个，并忽略另一个。例如，Hugo 使用 `section.json` 而不是 `section.json.json`。这同样适用于项目中的模板和模块中的模板：模块的 `page.html` 优先于项目的 `page.html.html`。

如果媒体类型定义了多个后缀，你可以用其中任意一个作为文件名的结尾。例如，`text/html` 媒体类型定义了 `html` 和 `htm` 后缀，因此 Hugo 用 `layouts/page.htm` 渲染 `html` 输出格式的普通页面。如果同一目录中的两个模板具有相同的标识符、仅后缀不同，Hugo 使用后缀在该媒体类型 `suffixes` 列表中排在最前面的那个。例如，Hugo 使用 `page.html.html` 而不是 `page.html.htm`。

命名模板时请遵循以下准则：

- 使用小写标识符。例如，用 `page.en-us.html` 而不是 `page.en-US.html`。
- 不要用点号分隔自定义布局名称或 *partial* 模板名称中的单词。点号用于分隔标识符，因此 Hugo 会把名称的每一部分当作独立的标识符。应使用连字符代替。例如，把模板命名为 `foo-bar.html`，并在 front matter 中把 `layout` 设为 `foo-bar`。

[v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

你也可以在模板文件名中使用带前缀的标识符。带前缀的标识符以下划线开头和结尾，包含一个前缀、一个下划线和对应的值。使用带前缀的标识符可以针对某个[角色](https://gohugo.io/quick-reference/glossary/#role)或[版本](https://gohugo.io/quick-reference/glossary/#version)，或让某个标识符的用途更明确。下表展示了可在模板文件名中使用的带前缀标识符：

| 标识符 | 示例 |
| --- | --- |
| `_kind_<kind>_` | `list._kind_section_.html` |
| `_layout_<layout>_` | `page._layout_contact_.html` |
| `_outputformat_<format>_` | `list._outputformat_rss_.xml` |
| `_language_<key>_` | `page._language_de_.html` |
| `_role_<name>_` | `page._role_member_.html` |
| `_version_<name>_` | `page._version_v1.0.0_.html` |

你可以在一个文件名中组合多个标识符。例如，Hugo 用 `page._version_v1.0.0_.de.html` 渲染 `v1.0.0` 版本的德语页面。

[内容文件](https://gohugo.io/content-management/organization/#file-names)使用 `_language_`、`_role_` 和 `_version_` 标识符把文件分配给某种语言、角色或版本。

## 目录结构

Hugo 还会考虑模板在 `layouts` 目录中的位置。每个名称不以下划线开头的子目录都代表一个逻辑路径的根。你可以把这些目录嵌套到任意深度，Hugo 会从页面的逻辑路径一路向上搜索到 `layouts` 目录的根。

要针对某个页面种类，应把页面种类标识符放在模板的*文件名*中，如 `layouts/section.html`，而不是放在目录名中。像 `layouts/section` 这样的子目录代表的是 `content/section` 目录的逻辑路径。

对于位于 `content` 目录根部的页面，以该页面命名的子目录代表其逻辑路径，例如 `content/about.md` 对应 `layouts/about`。

考虑如下内容结构：

```
content/
├── blog/
│   ├── sub/
│   │   ├── _index.md
│   │   └── post-2.md
│   ├── _index.md
│   └── post-1.md
└── _index.md
```

Hugo 用下面所示的模板渲染这些页面：

```
layouts/
├── blog/
│   ├── sub/
│   │   └── section.html  <-- 渲染 content/blog/sub/_index.md
│   ├── page.html         <-- 渲染 content/blog/post-1.md 和 content/blog/sub/post-2.md
│   └── section.html      <-- 渲染 content/blog/_index.md
├── home.html             <-- 渲染 content/_index.md
├── page.html
└── section.html
```

更靠近页面逻辑路径的模板*不一定*胜出。例如，在渲染 `blog` 章节中的一个德语页面时，Hugo 会选择 `layouts/page.de.html` 而不是 `layouts/blog/page.html`，因为语言标识符的优先级高于页面路径。

同样的规则也适用于[基础模板](https://gohugo.io/templates/03-types/)、`_markup` 目录中的*渲染钩子*模板，以及 `_shortcodes` 目录中的*短代码*模板。你可以把 `_markup` 和 `_shortcodes` 目录放在任意层级，但必须把 `_partials` 目录放在 `layouts` 目录的根部。例如：

```
layouts/
├── _markup/
│   └── render-link.html      <-- 渲染所有其它页面上的链接
├── _partials/
│   └── footer.html
├── _shortcodes/
│   └── example.html          <-- 被所有其它页面使用
├── docs/
│   ├── _markup/
│   │   └── render-link.html  <-- 渲染 docs 及其下页面上的链接
│   ├── _shortcodes/
│   │   └── example.html      <-- 被 docs 及其下页面使用
│   └── baseof.html           <-- docs 及其下页面的基础模板
├── tags/
│   ├── blue/
│   │   └── list.html         <-- 渲染 blue term 页面
│   └── term.html             <-- 渲染 tags 分类法中所有其它 term 页面
├── baseof.html
├── home.html
├── page.html
├── section.html
├── taxonomy.html
└── term.html
```

与其它模板一样，*渲染钩子*和*短代码*模板也可以包含页面种类、自定义布局、输出格式和语言标识符，如 `render-link.section.html`、`render-link.contact.html`、`render-link.rss.xml` 或 `example.de.html`。Hugo 在搜索这些模板时也会使用内容类型。例如，对于内容类型为 `books` 的页面，Hugo 使用 `layouts/books/_markup` 和 `layouts/books/_shortcodes` 中的模板。

## Partial 模板

与其它模板类型不同，Hugo 在搜索匹配的 [partial 模板](https://gohugo.io/templates/types/#partial)时，不考虑当前页面种类、内容类型、逻辑路径、语言或输出格式。不过，它仍然使用与其它模板类型相同的名称匹配逻辑：先尝试找到最精确的匹配，然后再寻找更通用的匹配。

例如，考虑下面这个调用：

layouts/baseof.html

```
{{ partial "footer.section.de.html" . }}
```

Hugo 使用如下查找顺序来寻找匹配的模板：

1. `layouts/_partials/footer.section.de.html`
2. `layouts/_partials/footer.section.html`
3. `layouts/_partials/footer.de.html`
4. `layouts/_partials/footer.html`

## 指定模板

你不能改变查找顺序去定位某个内容页面，但可以改变内容页面去定位某个模板。在 front matter 中设置 [`layout`](https://gohugo.io/content-management/front-matter/#layout)、[`type`](https://gohugo.io/content-management/front-matter/#type)，或两者都设置。

考虑如下内容结构：

```
content/
├── _index.md
├── about.md
└── contact.md
```

要用不同的模板渲染 contact 页面，可在其 front matter 中设置 `layout`：

content/contact.md

yaml

toml

json

```
---
layout: contact
title: Contact
---
```

```
+++
layout = 'contact'
title = 'Contact'
+++
```

```
{
   "layout": "contact",
   "title": "Contact"
}
```

然后创建这些模板：

```
layouts/
├── contact.html  <-- 渲染 content/contact.md
├── home.html     <-- 渲染 content/_index.md
└── page.html     <-- 渲染 content/about.md
```

要把这些页面的模板分组到一个子目录中，可在每个页面的 front matter 中设置 `type`：

content/about.md

yaml

toml

json

```
---
title: About
type: miscellaneous
---
```

```
+++
title = 'About'
type = 'miscellaneous'
+++
```

```
{
   "title": "About",
   "type": "miscellaneous"
}
```

content/contact.md

yaml

toml

json

```
---
layout: contact
title: Contact
type: miscellaneous
---
```

```
+++
layout = 'contact'
title = 'Contact'
type = 'miscellaneous'
+++
```

```
{
   "layout": "contact",
   "title": "Contact",
   "type": "miscellaneous"
}
```

然后把模板放到相应的目录中：

```
layouts/
├── miscellaneous/
│   ├── contact.html  <-- 渲染 content/contact.md
│   └── page.html     <-- 渲染 content/about.md
└── home.html         <-- 渲染 content/_index.md
```

当你在 front matter 中设置 `type` 时，Hugo 在搜索模板时会用内容类型替换页面逻辑路径中的顶层章节。例如，对于 `content/films/action/film-1.md` 这个页面，如果 `type` 设为 `miscellaneous`，Hugo 会搜索 `layouts/miscellaneous/action` 目录，而不是 `layouts/films/action` 目录。

## 示例

下表展示了为实现某个常见目标应把模板放在哪里。每条路径都相对于项目根目录。

| 目标 | 模板 |
| --- | --- |
| 用一个模板渲染所有页面 | `layouts/all.html` |
| 渲染首页 | `layouts/home.html` |
| 用德语渲染首页 | `layouts/home.de.html` |
| 用 `json` 输出格式渲染首页 | `layouts/home.json` |
| 渲染 `blog` 章节中的普通页面 | `layouts/blog/page.html` |
| 用德语渲染 `blog` 章节中的普通页面 | `layouts/blog/page.de.html` |
| 渲染 `blog` 章节页面 | `layouts/blog/section.html` |
| 渲染 `blog/2026` 章节页面 | `layouts/blog/2026/section.html` |
| 渲染 `blog` 章节中的所有页面 | `layouts/blog/all.html` |
| 渲染 `tags` 分类法中的 term 页面 | `layouts/tags/term.html` |
| 渲染 `tags` 分类法中的 `hugo` term 页面 | `layouts/tags/hugo/term.html` |
| 渲染 `content` 目录中根部的 `about` 页面 | `layouts/about/page.html` |
| 渲染 front matter 中 `layout` 设为 `landing` 的页面 | `layouts/landing.html` |
| 渲染 front matter 中 `layout` 设为 `featured` 的普通页面 | `layouts/page.featured.html` |
| 渲染 front matter 中 `layout` 设为 `featured` 的 section 页面 | `layouts/section.featured.html` |
| 渲染 front matter 中 `type` 设为 `miscellaneous` 的页面 | `layouts/miscellaneous/page.html` |
| 对 `docs` 章节中的页面应用不同的*基础*模板 | `layouts/docs/baseof.html` |
| 渲染 `docs` 章节中页面上的链接 | `layouts/docs/_markup/render-link.html` |
| 以 `rss` 输出格式渲染链接 | `layouts/_markup/render-link.rss.xml` |
| 在 `docs` 章节的页面上渲染名为 `note` 的短代码 | `layouts/docs/_shortcodes/note.html` |
