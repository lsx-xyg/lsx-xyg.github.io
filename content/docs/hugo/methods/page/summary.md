---
title: "Summary"
---

# Summary

返回给定页面的摘要。

语法
:   PAGE.Summary

返回值
:   template.HTML

你可以手动定义[摘要](https://gohugo.io/content-management/summaries/)、在 front matter 中定义，或自动定义。手动摘要优先于 front matter 摘要，front matter 摘要优先于自动摘要。

要获取未经 Markdown 渲染的 front matter 摘要，请使用 `Page` 对象上的 [`RawSummary`](https://gohugo.io/methods/page/rawsummary/) 方法。

列出 section 中的页面，并在每个链接下方显示摘要：

```
{{ range .Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ .Summary }}
{{ end }}
```

根据内容长度和你定义摘要的方式，摘要可能等同于内容本身。要确定内容长度是否超过摘要长度，请使用 `Page` 对象上的 [`Truncated`](https://gohugo.io/methods/page/truncated/) 方法。这有利于有条件地渲染“阅读更多”链接：

```
{{ range .Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ .Summary }}
  {{ if .Truncated }}
    <a href="{{ .RelPermalink }}">Read more...</a>
  {{ end }}
{{ end }}
```

如果你在 front matter 中定义了摘要，`Truncated` 方法返回 `false`。但是，如果内容还包含摘要分隔符，`Truncated` 方法会报告内容是否超出了分隔符。

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.Summary`](https://gohugo.io/methods/page/markup/#summary)。
