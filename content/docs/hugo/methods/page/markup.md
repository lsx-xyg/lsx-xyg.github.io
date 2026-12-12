---
title: "Markup"
---

# Markup

返回用于渲染给定页面内容的 `Markup` 对象，可指定命名作用域。

语法
:   PAGE.Markup [SCOPE]

返回值
:   page.Markup

## 用法

`Page` 对象上的 `Markup` 方法返回一个 `Markup` 对象，可用它渲染页面内容，可选择在命名作用域中渲染。

Hugo 只渲染一次页面内容，然后缓存结果。例如，如果你在首页遍历最近的文章并对每篇文章调用 `Content` 方法，该方法返回 Hugo 为文章页面渲染的同一份缓存内容。你的*短代码*和[渲染钩子](https://gohugo.io/quick-reference/glossary/#render-hook)模板无法在首页产生不同的输出，例如用视频链接代替嵌入的视频播放器。

要用不同的输出再次渲染内容，请带一个作用域名调用 `Markup` 方法。作用域是 Hugo 用来把页面内容与其他渲染分开渲染和缓存的名称。然后在模板中使用 [`hugo.Context.MarkupScope`](https://gohugo.io/functions/hugo/context/) 函数检查作用域并更改输出。参见下面的[示例](https://gohugo.io/methods/page/markup/#examples)。

大多数项目不需要命名作用域。只有当你在多个位置渲染页面的完整内容，且*短代码*或*渲染钩子*模板必须在每个位置产生不同输出时，才需要命名作用域。每个命名作用域都会再次渲染内容，从而增加构建时间。

如果你调用 `Markup` 方法时不带作用域名，Hugo 在默认作用域中渲染内容。`Page` 对象上的 [`Content`](https://gohugo.io/methods/page/content/)、[`ReadingTime`](https://gohugo.io/methods/page/readingtime/) 和 [`WordCount`](https://gohugo.io/methods/page/wordcount/) 等方法是 `Markup` 对象及其返回对象上相应方法的别名，在默认作用域中渲染。例如，`Content` 方法是 `Markup.Render.Content` 的别名。

此图展示这些方法如何嵌套。右列给出每个方法的返回对象，而这些对象的方法列在其下方。

```
PAGE.Markup [SCOPE]                  Markup object
├── Fragments
├── Render                           Content object
│   ├── Content
│   ├── ContentWithoutSummary
│   ├── FuzzyWordCount
│   ├── Len
│   ├── Plain
│   ├── PlainWords
│   ├── ReadingTime
│   ├── Summary                      Summary object
│   │   ├── Text
│   │   ├── Truncated
│   │   └── Type
│   └── WordCount
├── RenderShortcodes
└── RenderString [OPTIONS] MARKUP
```

### 标记方法

在 `Markup` 对象上使用这些方法。

`Fragments`
:   (`tableofcontents.Fragments`) 返回页面内容中片段的数据结构。参见 [`Fragments`](https://gohugo.io/methods/page/fragments/)。

    ```
    {{ .Markup.Fragments.Identifiers }} → [section-1 section-2]
    ```

`Render`
:   (`page.Content`) 渲染页面内容并返回 `Content` 对象。参见[内容方法](https://gohugo.io/methods/page/markup/#content-methods)。

    ```
    {{ with .Markup.Render }}
      {{ .Content }}
      <p>{{ .WordCount }} words</p>
    {{ end }}
    ```

`RenderShortcodes`
:   (`template.HTML`) 返回页面内容并渲染所有短代码，保留周围的标记。参见 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/)。

    ```
    {{ .Markup.RenderShortcodes }}
    ```

`RenderString`
:   (`template.HTML`) 返回给定标记渲染为 HTML 的结果。接受一个可选的 options map，后跟要渲染的标记。参见 [`RenderString`](https://gohugo.io/methods/page/renderstring/)。

    ```
    {{ .Markup.RenderString "An *emphasized* word" }} → An <em>emphasized</em> word
    ```

### 内容方法

在 `Render` 方法返回的 `Content` 对象上使用这些方法。

`Content`
:   (`template.HTML`) 返回渲染后的内容。参见 [`Content`](https://gohugo.io/methods/page/content/)。

    ```
    {{ .Markup.Render.Content }}
    ```

`ContentWithoutSummary`
:   (`template.HTML`) 返回渲染后的内容，不含内容摘要。参见 [`ContentWithoutSummary`](https://gohugo.io/methods/page/contentwithoutsummary/)。

    ```
    {{ .Markup.Render.ContentWithoutSummary }}
    ```

`FuzzyWordCount`
:   (`int`) 返回内容中的词数，向上取整到最接近的 100 的倍数。参见 [`FuzzyWordCount`](https://gohugo.io/methods/page/fuzzywordcount/)。

    ```
    {{ .Markup.Render.FuzzyWordCount }} → 200
    ```

`Len`
:   (`int`) 返回渲染后内容的长度，单位为字节。参见 [`Len`](https://gohugo.io/methods/page/len/)。

    ```
    {{ .Markup.Render.Len }} → 1241
    ```

`Plain`
:   (`string`) 返回渲染后的内容，移除所有 HTML 标签。参见 [`Plain`](https://gohugo.io/methods/page/plain/)。

    ```
    {{ .Markup.Render.Plain }}
    ```

`PlainWords`
:   (`[]string`) 返回通过调用 `Plain` 方法并拆分结果得到的词切片。参见 [`PlainWords`](https://gohugo.io/methods/page/plainwords/)。

    ```
    {{ .Markup.Render.PlainWords }}
    ```

`ReadingTime`
:   (`int`) 返回预计阅读时间，单位为分钟。参见 [`ReadingTime`](https://gohugo.io/methods/page/readingtime/)。

    ```
    {{ .Markup.Render.ReadingTime }} → 1
    ```

`Summary`
:   (`page.Summary`) 以 `Summary` 对象形式返回摘要。打印时渲染摘要文本。参见 [`Summary`](https://gohugo.io/methods/page/summary/)。在 `Summary` 对象上使用这些方法：

    `Text`
    :   (`template.HTML`) 返回渲染后的摘要。

        ```
        {{ .Markup.Render.Summary.Text }} → A <strong>bold</strong> word.
        ```

    `Truncated`
    :   (`bool`) 报告内容长度是否超过摘要长度。

        ```
        {{ .Markup.Render.Summary.Truncated }} → false
        ```

    `Type`
    :   (`string`) 返回[摘要](https://gohugo.io/content-management/summaries/)的定义方式：`manual`、`frontmatter` 或 `auto`。

        ```
        {{ .Markup.Render.Summary.Type }} → frontmatter
        ```

`WordCount`
:   (`int`) 返回内容中的词数。参见 [`WordCount`](https://gohugo.io/methods/page/wordcount/)。

    ```
    {{ .Markup.Render.WordCount }} → 103
    ```

### 作用域

可以把作用域看作一个递归的缓存键。Hugo 对每个作用域与[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)的组合各渲染一次页面内容，之后每次用相同作用域渲染同一页面内容时都返回缓存结果。要以不同方式渲染内容，请使用不同的作用域。

这个键是递归的，因为它也适用于*短代码*所包含的其他页面的内容。例如，如果你在 `home` 作用域中渲染页面 A，而页面 A 包含一个渲染页面 B 内容的*短代码*，那么 Hugo 也会在 `home` 作用域中渲染页面 B。

一旦 Hugo 在命名作用域中渲染内容，其中的一切都使用该作用域。如果页面 A 中的*短代码*用不同的作用域名调用 `Markup` 方法，Hugo 会忽略该名称并使用 `home` 作用域。

在每个*短代码*和[渲染钩子](https://gohugo.io/quick-reference/glossary/#render-hook)模板中，[`hugo.Context.MarkupScope`](https://gohugo.io/functions/hugo/context/) 函数返回当前作用域。

## 参数

`SCOPE`
:   (`string`) 渲染内容所在作用域的名称。名称是你选择的任意字符串，如 `home` 或 `feed`。Hugo 不定义任何自带的作用域名。如果省略此参数，Hugo 在默认作用域中渲染内容，此时 [`hugo.Context.MarkupScope`](https://gohugo.io/functions/hugo/context/) 函数返回空字符串。

## 示例

此示例在名为 `home` 的作用域中渲染每个页面的内容：

layouts/home.html

```
{{ range site.RegularPages | first 10 }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ (.Markup "home").Render.Content }}
{{ end }}
```

当 Hugo 在 `home` 作用域中渲染内容时，改变*短代码*模板的输出：

layouts/\_shortcodes/video.html

```
{{ if eq hugo.Context.MarkupScope "home" }}
  <a href="{{ .Get 0 }}">Watch the video</a>
{{ else }}
  <video src="{{ .Get 0 }}" controls></video>
{{ end }}
```

Hugo 在首页渲染到视频的链接，在每篇文章页渲染嵌入的视频播放器。

不要用 `Page` 对象来确定 Hugo 在何处渲染内容。在*短代码*或*渲染钩子*模板中，`Page` 对象是拥有该内容的页面，而不是正在渲染的页面，因此像 `IsHome`、`Path` 和 `Title` 这样的方法在每个作用域中返回相同的值。
