---
title: "模板类型"
weight: 3
---

# 模板类型

创建不同类型的模板来渲染你的内容、资源和数据。

## 结构

在项目根部的 `layouts` 目录中创建模板。

虽然你的站点可能不需要每一种模板，但下面的示例是一个中等复杂度站点的典型结构。

```
layouts/
├── _markup/
│   ├── render-image.html   <-- 渲染钩子
│   └── render-link.html    <-- 渲染钩子
├── _partials/
│   ├── footer.html
│   └── header.html
├── _shortcodes/
│   ├── audio.html
│   └── video.html
├── books/
│   ├── page.html
│   └── section.html
├── films/
│   ├── _views/
│   │   └── card.html       <-- 视图模板
│   ├── page.html
│   └── section.html
├── baseof.html
├── home.html
├── page.html
├── section.html
├── taxonomy.html
└── term.html
```

Hugo 的[模板查找顺序](https://gohugo.io/templates/lookup-order/)决定了模板路径，使你能为任意页面创建独特的模板。Hugo 根据模板类型、页面种类、内容类型、章节、语言和输出格式来选择模板。

下面的小节描述每种模板类型的用途。[页面种类](https://gohugo.io/templates/types/#page-kind)和[标准布局](https://gohugo.io/templates/types/#standard-layout)两节按 Hugo 选择模板所用的标识符对渲染页面的模板进行了分组。

## 基础模板（Base）

*基础*模板是其它模板在其之上构建的模板。它通常定义 HTML 的公共结构，如 `html`、`head` 和 `body` 元素。它常常包含站点许多页面上都会出现的功能，如页头、页脚、导航和脚本。在*基础*模板中定义这些一次，可以避免重复、保持页面一致，并使站点更易于维护。

Hugo 可以把*基础*模板应用到以下模板类型：[home](https://gohugo.io/templates/types/#home)、[page](https://gohugo.io/templates/types/#page)、[section](https://gohugo.io/templates/types/#section)、[taxonomy](https://gohugo.io/templates/types/#taxonomy)、[term](https://gohugo.io/templates/types/#term)、[single](https://gohugo.io/templates/types/#single)、[list](https://gohugo.io/templates/types/#list) 和 [all](https://gohugo.io/templates/types/#all)。当 Hugo 解析上述任一模板类型时，只有在被解析的模板满足以下条件时才会应用*基础*模板：

- 它必须包含至少一个 [`define`](https://gohugo.io/functions/go-template/define/) [动作](https://gohugo.io/quick-reference/glossary/#action)。
- 它只能包含 `define` 动作、空白和[模板注释](https://gohugo.io/templates/introduction/#comments)，不允许有其它内容。

如果某个模板不满足所有这些条件，Hugo 会完全按原样执行它，不应用*基础*模板。

当 Hugo 应用*基础*模板时，它会用被应用*基础*模板的那个模板中相应的 `define` 动作的内容，替换基础模板中的 [`block`](https://gohugo.io/functions/go-template/block/) 动作。

例如，下面的*基础*模板调用 [`partials.Include`](https://gohugo.io/functions/partials/include/) 函数来引入 `head`、`header` 和 `footer` 元素。`block` 动作充当占位符，Hugo 会用被应用模板中匹配的 `define` 动作的内容替换它。

layouts/baseof.html

```
<!DOCTYPE html>
<html lang="{{ site.Language.Locale }}" dir="{{ or site.Language.Direction `ltr` }}">
<head>
  {{ partial "head.html" . }}
</head>
<body>
  <header>
    {{ partial "header.html" . }}
  </header>
  <main>
    {{ block "main" . }}
      This will be replaced with content from the
      corresponding "define" action found in the template
      to which this _base_ template is applied.
    {{ end }}
  </main>
  <footer>
    {{ partial "footer.html" . }}
  </footer>
</body>
</html>
```

layouts/home.html

```
{{ define "main" }}
  This will replace the content of the "block" action
  found in the _base_ template.
{{ end }}
```

要为某些模板使用不同的*基础*模板，可在 `baseof` 之后给文件名添加标识符，或把*基础*模板放在 `layouts` 目录的子目录中。Hugo 选择*基础*模板时使用与其它模板相同的查找顺序。例如：

```
layouts/
├── docs/
│   └── baseof.html     <-- 渲染 docs 章节中的页面时应用到 page.html
├── baseof.de.html      <-- 渲染德语页面时应用到 home.html 和 page.html
├── baseof.html         <-- 渲染所有其它页面时应用到 home.html 和 page.html
├── baseof.section.html <-- 应用到 section.html
├── home.html
├── page.html
└── section.html
```

在上面的例子中，页面种类标识符和语言标识符的优先级高于页面路径。Hugo 对 docs 章节页面应用 `baseof.section.html`，对 docs 章节中的德语页面应用 `baseof.de.html`，而不是 `docs/baseof.html`。

Hugo 把*基础*模板文件名中的页面种类和布局标识符与被渲染模板的*文件名*匹配，而不是与页面匹配。例如，Hugo 把 `baseof.section.html` 应用到 `section.html`，但不应用到 `list.html`，即使 `list.html` 渲染的是 section 页面。

## 页面种类（Page kind）

使用这些模板渲染特定[页面种类](https://gohugo.io/quick-reference/glossary/#page-kind)的页面。每个模板只适用于它自己的页面种类。例如，Hugo 用*taxonomy* 模板渲染 taxonomy 页面，但不渲染 term 页面。

### Home

*home* 模板渲染站点的首页。

例如，Hugo 对下面的 *home* 模板应用*基础*模板，然后渲染页面内容和站点普通页面的列表。

layouts/home.html

```
{{ define "main" }}
  {{ .Content }}
  {{ range site.RegularPages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

[页面集合参考指南](https://gohugo.io/quick-reference/page-collections/)描述了用于过滤、排序和分组页面集合的方法与函数。

### Page

*page* 模板渲染普通页面。

例如，Hugo 对下面的 *page* 模板应用*基础*模板，然后渲染页面标题和页面内容。

layouts/page.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
{{ end }}
```

### Section

*section* 模板渲染一个[章节](https://gohugo.io/quick-reference/glossary/#section)内的页面列表。

例如，Hugo 对下面的 *section* 模板应用*基础*模板，然后渲染页面标题、页面内容和当前章节内的页面列表。

layouts/section.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

[页面集合参考指南](https://gohugo.io/quick-reference/page-collections/)描述了用于过滤、排序和分组页面集合的方法与函数。

### Taxonomy

*taxonomy* 模板渲染一个[分类法](https://gohugo.io/quick-reference/glossary/#taxonomy)中的术语列表。

例如，Hugo 对下面的 *taxonomy* 模板应用*基础*模板，然后渲染页面标题、页面内容和当前分类法中的[术语](https://gohugo.io/quick-reference/glossary/#term)列表。

layouts/taxonomy.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

[页面集合参考指南](https://gohugo.io/quick-reference/page-collections/)描述了用于过滤、排序和分组页面集合的方法与函数。

在 *taxonomy* 模板中，[`Data`](https://gohugo.io/methods/page/data/) 对象提供了[分类法专用方法](https://gohugo.io/methods/page/data/#in-a-taxonomy-template) `Singular`、`Plural` 和 `Terms`。

[`Terms`](https://gohugo.io/methods/page/data/#terms) 方法返回一个[分类法对象](https://gohugo.io/quick-reference/glossary/#taxonomy-object)，使你可以调用它的任意方法，包括 [`Alphabetical`](https://gohugo.io/methods/taxonomy/alphabetical/) 和 [`ByCount`](https://gohugo.io/methods/taxonomy/bycount/)。例如，使用 `ByCount` 方法渲染一个按每个术语关联页面数量排序的术语列表：

layouts/taxonomy.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Data.Terms.ByCount }}
    <h2><a href="{{ .Page.RelPermalink }}">{{ .Page.LinkTitle }}</a> ({{ .Count }})</h2>
  {{ end }}
{{ end }}
```

### Term

*term* 模板渲染与某个[术语](https://gohugo.io/quick-reference/glossary/#term)关联的页面列表。

例如，Hugo 对下面的 *term* 模板应用*基础*模板，然后渲染页面标题、页面内容和与当前术语关联的页面列表。

layouts/term.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

[页面集合参考指南](https://gohugo.io/quick-reference/page-collections/)描述了用于过滤、排序和分组页面集合的方法与函数。

在 *term* 模板中，[`Data`](https://gohugo.io/methods/page/data/) 对象提供了[术语专用方法](https://gohugo.io/methods/page/data/#in-a-term-template) `Singular`、`Plural` 和 `Term`。

## 标准布局（Standard layout）

把这些模板用作[页面种类](https://gohugo.io/templates/types/#page-kind)模板的回退。如果某个页面种类没有对应模板，Hugo 会寻找 *single* 或 *list* 模板，然后是 *all* 模板。

### Single

*single* 模板是 *page* 模板的回退。如果 *page* 模板不存在，Hugo 会寻找 *single* 模板。

例如，Hugo 对下面的 *single* 模板应用*基础*模板，然后渲染页面标题和页面内容。

layouts/single.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
{{ end }}
```

### List

*list* 模板是 [home](https://gohugo.io/templates/types/#home)、[section](https://gohugo.io/templates/types/#section)、[taxonomy](https://gohugo.io/templates/types/#taxonomy) 和 [term](https://gohugo.io/templates/types/#term) 模板的回退。如果其中某种模板类型不存在，Hugo 会寻找 *list* 模板。

例如，Hugo 对下面的 *list* 模板应用*基础*模板，然后渲染页面标题、页面内容和页面列表。

layouts/list.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

### All

*all* 模板是 [home](https://gohugo.io/templates/types/#home)、[page](https://gohugo.io/templates/types/#page)、[section](https://gohugo.io/templates/types/#section)、[taxonomy](https://gohugo.io/templates/types/#taxonomy)、[term](https://gohugo.io/templates/types/#term)、[single](https://gohugo.io/templates/types/#single) 和 [list](https://gohugo.io/templates/types/#list) 模板的回退。如果其中某种模板类型不存在，Hugo 会寻找 *all* 模板。

例如，Hugo 对下面的 *all* 模板应用*基础*模板，然后根据页面种类有条件地渲染页面。

layouts/all.html

```
{{ define "main" }}
  {{ if eq .Kind "home" }}
    {{ .Content }}
    {{ range site.RegularPages }}
      <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
    {{ end }}
  {{ else if eq .Kind "page" }}
    <h1>{{ .Title }}</h1>
    {{ .Content }}
  {{ else if in (slice "section" "taxonomy" "term") .Kind }}
    <h1>{{ .Title }}</h1>
    {{ .Content }}
    {{ range .Pages }}
      <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
    {{ end }}
  {{ else }}
    {{ errorf "Unsupported page kind: %s" .Kind }}
  {{ end }}
{{ end }}
```

## Partial

使用 *partial* 模板渲染站点的某个组件，或返回一个值。

例如，下面的 *partial* 模板渲染版权信息：

layouts/\_partials/footer.html

```
<p>Copyright {{ now.Year }}. All rights reserved.</p>
```

通过调用 [`partials.Include`](https://gohugo.io/functions/partials/include/) 或 [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数来执行 *partial* 模板，可以选择把上下文作为第二个参数传入：

layouts/baseof.html

```
{{ partial "footer.html" . }}
```

与其它模板类型不同，Hugo 根据你传给函数的*名称*来选择 *partial* 模板，而不是根据当前页面，如 [partial 模板查找](https://gohugo.io/templates/lookup-order/#partial-templates)规则所述。

## 行内 Partial

你也可以在另一个模板内部定义一个 *partial* 模板。Hugo 会全局注册行内 *partial* 模板，因此你可以从任意模板调用它。给每个行内 *partial* 模板一个唯一的名称以避免冲突。

```
Value: {{ partial "my-inline-partial.html" . }}

{{ define "_partials/my-inline-partial.html" }}
  {{ $value := 32 }}
  {{ return $value }}
{{ end }}
```

## View

*view* 模板与 *partial* 模板类似。通过调用 `Page` 对象上的 [`Render`](https://gohugo.io/methods/page/render/) 方法来执行它。下表对比了两者。

| `Render` 方法 | `partials.Include` 函数 |
| --- | --- |
| 默认情况下，`Page` 对象是上下文。你可以传入可选的 `CONTEXT` 参数来替换它，从而可以传入对象、切片、映射和标量的组合。 | 没有默认上下文。你可以传入可选的 `CONTEXT` 参数，从而可以传入对象、切片、映射和标量的组合。 |
| Hugo 通过[模板查找顺序](https://gohugo.io/templates/lookup-order/)自动解析模板，可针对任意页面种类、内容类型、逻辑路径、语言或输出格式。 | Hugo 在搜索匹配模板时不考虑当前页面种类、内容类型、逻辑路径、语言或输出格式。 |
| 你可以把模板放在 `layouts` 目录内的任意层级。 | 你必须把模板放在 `layouts/_partials` 目录内。 |
| 没有缓存版本。 | [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数是缓存版本。 |

例如，Hugo 对下面的 *home* 模板应用*基础*模板，然后渲染页面内容以及站点 `films` 章节内每个页面的卡片组件。

layouts/home.html

```
{{ define "main" }}
  {{ .Content }}
  <ul>
    {{ range where site.RegularPages "Section" "films" }}
      {{ .Render "_views/card" }}
    {{ end }}
  </ul>
{{ end }}
```

layouts/films/\_views/card.html

```
<div class="card">
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ .Summary }}
</div>
```

关于命名和组织 *view* 模板的指导，参见 [`Render`](https://gohugo.io/methods/page/render/) 方法文档。

## 渲染钩子（Render hook）

*渲染钩子*模板会覆盖 Markdown 到 HTML 的转换过程。

例如，下面的*渲染钩子*模板为每个标题的右侧添加一个锚点链接。

layouts/\_markup/render-heading.html

```
<h{{ .Level }} id="{{ .Anchor }}" {{- with .Attributes.class }} class="{{ . }}" {{- end }}>
  {{ .Text }}
  <a href="#{{ .Anchor }}">#</a>
</h{{ .Level }}>
```

了解更多关于[渲染钩子模板](https://gohugo.io/render-hooks/)的内容。

## 短代码（Shortcode）

使用 *短代码*模板渲染站点的某个组件。与 *partial* 或 *view* 模板不同，你是从内容页面中调用 *短代码*模板的。

例如，下面的 *短代码*模板从[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)渲染一个 audio 元素。

layouts/\_shortcodes/audio.html

```
{{ with resources.Get (.Get "src") }}
  <audio controls preload="auto" src="{{ .RelPermalink }}"></audio>
{{ end }}
```

然后从内容页面调用这个短代码：

content/example.md

```
{{</* audio src=/audio/test.mp3 */>}}
```

了解更多关于[短代码模板](https://gohugo.io/templates/shortcode/)的内容。

## 行内短代码

你也可以在内容中定义*短代码*模板。Hugo 的安全模型信任模板作者但不信任内容作者，因此 Hugo 默认禁用行内短代码。要启用它们，在项目配置中把 [`enableInlineShortcodes`](https://gohugo.io/configuration/security/#enableinlineshortcodes) 设为 `true`。

content/example.md

```
Today is
{{</* date.inline ":date_medium" */>}}
  {{- now | time.Format (.Get 0) -}}
{{</* /date.inline */>}}.
```

了解更多关于[行内短代码](https://gohugo.io/content-management/shortcodes/#inline)的内容。

## 其它

使用其它专用模板来创建这些文件：

- [Sitemap](https://gohugo.io/templates/sitemap/)
- [RSS 订阅源](https://gohugo.io/templates/rss/)
- [404 错误页面](https://gohugo.io/templates/404/)
- [robots.txt 文件](https://gohugo.io/templates/robots/)
