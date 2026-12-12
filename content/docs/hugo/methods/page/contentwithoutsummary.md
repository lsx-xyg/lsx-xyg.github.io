---
title: "ContentWithoutSummary"
---

# ContentWithoutSummary

返回给定页面渲染后的内容，但不含内容摘要部分。

语法
:   PAGE.ContentWithoutSummary

返回值
:   template.HTML

适用于使用手动或自动[内容摘要](https://gohugo.io/content-management/summaries/#manual-summary)的情形，`Page` 对象上的 `ContentWithoutSummary` 方法把 Markdown 和短代码渲染为 HTML，但结果中不含内容摘要。

```
{{ .ContentWithoutSummary }}
```

如果你在 front matter 中定义了内容摘要，`ContentWithoutSummary` 方法返回与 `Content` 相同的内容。

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.ContentWithoutSummary`](https://gohugo.io/methods/page/markup/#contentwithoutsummary)。
