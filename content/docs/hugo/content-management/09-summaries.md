---
title: "内容摘要"
weight: 9
---

# 内容摘要

创建并渲染内容摘要。

你可以手动定义摘要、在 front matter 中定义，或自动生成。手动摘要优先于 front matter 摘要，front matter 摘要优先于自动摘要。

请查看下面的[对比表](https://gohugo.io/content-management/summaries/#comparison)，了解每种摘要类型的特点。

## 手动摘要

使用 `<!--more-->` 分隔符表示摘要的结束。Hugo 不会渲染分隔符本身。

content/example.md

```
+++
title: 'Example'
date: 2024-05-26T09:10:33-07:00
+++

This is the first paragraph.

<!--more-->

This is the second paragraph.
```

把摘要分隔符单独放在一行。不要把它与其它内容放在同一行。

正确放置：

content/example.md

```
---
title: 'Example'
---

This is an example of **strong text** in a sentence. This is another sentence.

<!--more-->

This is another paragraph.
```

错误放置：

content/example.md

```
---
title: 'Example'
---

This is an example of **strong text** <!--more--> in a sentence. This is another sentence.

This is another paragraph.
```

使用 Emacs Org Mode [内容格式](https://gohugo.io/content-management/formats/)时，使用 `# more` 分隔符表示摘要的结束。

## Front matter 摘要

使用 front matter 定义一个与内容无关的摘要。

content/example.md

```
+++
title: 'Example'
date: 2024-05-26T09:10:33-07:00
summary: 'This summary is independent of the content.'
+++

This is the first paragraph.

This is the second paragraph.
```

## 自动摘要

如果你没有手动或在 front matter 中定义摘要，Hugo 会根据项目配置中的 [`summaryLength`](https://gohugo.io/configuration/all/#summarylength) 自动定义摘要。

content/example.md

```
+++
title: 'Example'
date: 2024-05-26T09:10:33-07:00
+++

This is the first paragraph.

This is the second paragraph.

This is the third paragraph.
```

例如，`summaryLength` 为 7 时，自动摘要为：

```
<p>This is the first paragraph.</p>
<p>This is the second paragraph.</p>
```

如果摘要会在 `blockquote` 或列表项等容器元素内部结束，Hugo 会把摘要扩展到该元素的末尾。

## 对比

每种摘要类型有不同的特点：

| 类型 | 优先级 | 渲染 Markdown | 渲染短代码 | 用 `<p>` 包裹单行 |
| --- | --- | --- | --- | --- |
| 手动 | 1 | ✔️ | ✔️ | ✔️ |
| Front matter | 2 | ✔️ | ❌ | ❌ |
| 自动 | 3 | ✔️ | ✔️ | ✔️ |

## 渲染

在模板中调用 `Page` 对象上的 [`Summary`](https://gohugo.io/methods/page/summary/) 方法来渲染摘要。

```
{{ range site.RegularPages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  <div class="summary">
    {{ .Summary }}
    {{ if .Truncated }}
      <a href="{{ .RelPermalink }}">More ...</a>
    {{ end }}
  </div>
{{ end }}
```

## 替代方案

除了调用 `Page` 对象上的 `Summary` 方法，你还可以使用 [`strings.Truncate`](https://gohugo.io/functions/strings/truncate/) 函数来精细控制摘要长度。例如：

```
{{ range site.RegularPages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  <div class="summary">
    {{ .Content | strings.Truncate 42 }}
  </div>
{{ end }}
```
