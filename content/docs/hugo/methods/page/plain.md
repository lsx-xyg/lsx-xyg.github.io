---
title: "Plain"
---

# Plain

返回给定页面渲染后的内容，并去除所有 HTML 标签。

语法
:   PAGE.Plain

返回值
:   string

`Page` 对象上的 `Plain` 方法把 Markdown 和[短代码](https://gohugo.io/quick-reference/glossary/#shortcode)渲染为 HTML，然后剥离 HTML [标签](https://developer.mozilla.org/en-US/docs/Glossary/Tag)。它不会剥离 HTML [实体](https://developer.mozilla.org/en-US/docs/Glossary/Entity)。

要防止 Go 的 [`html/template`](https://pkg.go.dev/html/template) 包转义 HTML 实体，请把结果传给 [`htmlUnescape`](https://gohugo.io/functions/transform/htmlunescape/) 函数。

```
{{ .Plain | htmlUnescape }}
```

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.Plain`](https://gohugo.io/methods/page/markup/#plain)。
