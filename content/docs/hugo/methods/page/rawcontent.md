---
title: "RawContent"
---

# RawContent

返回给定页面的原始内容。

语法
:   PAGE.RawContent

返回值
:   string

`Page` 对象上的 `RawContent` 方法返回原始内容。原始内容不含 front matter。

```
{{ .RawContent }}
```

在以纯文本[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)渲染页面时，这很有用。

内容中的[短代码](https://gohugo.io/quick-reference/glossary/#shortcode)不会被渲染。要获取渲染了短代码的原始内容，请使用 `Page` 对象上的 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法。
