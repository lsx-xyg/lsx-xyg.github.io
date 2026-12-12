---
title: "Len"
---

# Len

返回给定页面渲染后内容的长度，单位为字节。

语法
:   PAGE.Len

返回值
:   int

```
{{ .Len }} → 42
```

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.Len`](https://gohugo.io/methods/page/markup/#len)。
