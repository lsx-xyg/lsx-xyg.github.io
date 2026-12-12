---
title: "Truncated"
---

# Truncated

报告内容长度是否超过摘要长度。

语法
:   PAGE.Truncated

返回值
:   bool

你可以手动定义[摘要](https://gohugo.io/content-management/summaries/)、在 front matter 中定义，或自动定义。手动摘要优先于 front matter 摘要，front matter 摘要优先于自动摘要。

如果内容长度超过摘要长度，`Truncated` 方法返回 `true`。这有利于有条件地渲染“阅读更多”链接：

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

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.Summary.Truncated`](https://gohugo.io/methods/page/markup/#truncated)。
