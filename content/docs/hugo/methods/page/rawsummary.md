---
title: "RawSummary"
---

# RawSummary

返回给定页面在 front matter 中定义的摘要，不渲染 Markdown。

语法
:   PAGE.RawSummary

返回值
:   string

[v0.169.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.169.0)

## 用法

`Page` 对象上的 `RawSummary` 方法返回 front matter 中定义的给定页面摘要，不渲染 Markdown。

你可以手动、在 front matter 中或自动定义[摘要](https://gohugo.io/content-management/summaries/)。`RawSummary` 方法只返回 front matter 摘要。如果摘要是手动或自动定义的，该方法返回空字符串。无论摘要如何定义都要渲染它，请使用 `Page` 对象上的 [`Summary`](https://gohugo.io/methods/page/summary/) 方法。

## 示例

这些示例使用这份 front matter：

content/example.md

yaml

toml

json

```
---
summary: A **bold** word.
title: Example
---
```

```
+++
summary = 'A **bold** word.'
title = 'Example'
+++
```

```
{
   "summary": "A **bold** word.",
   "title": "Example"
}
```

```
{{ .RawSummary }} → A **bold** word.
```

用 [`transform.Markdownify`](https://gohugo.io/functions/transform/markdownify/) 函数渲染 Markdown，显示原始 HTML 输出：

```
{{ .RawSummary | markdownify }} → A <strong>bold</strong> word.
```

当 front matter 中未定义摘要时，回退到页面描述：

```
{{ with .RawSummary }}
  {{ . | markdownify }}
{{ else }}
  {{ .Description }}
{{ end }}
```
