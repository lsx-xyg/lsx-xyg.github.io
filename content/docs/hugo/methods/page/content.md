---
title: "Content"
---

# Content

返回给定页面渲染后的内容。

语法
:   PAGE.Content

返回值
:   template.HTML

`Page` 对象上的 `Content` 方法把 Markdown 和短代码渲染为 HTML。

```
{{ .Content }}
```

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.Content`](https://gohugo.io/methods/page/markup/#content)。
