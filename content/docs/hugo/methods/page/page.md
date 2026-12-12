---
title: "Page"
---

# Page

返回给定页面的 `Page` 对象。

语法
:   PAGE.Page

返回值
:   page.Page

这是一个便捷方法，在同时被*短代码*和其他模板类型调用的 *partial* 模板中很有用。

layouts/\_shortcodes/foo.html

```
{{ partial "my-partial.html" . }}
```

当*短代码*模板调用 *partial* 模板时，它会传递当前[上下文](https://gohugo.io/quick-reference/glossary/#context)（圆点）。上下文包含 `Page`、`Params`、`Inner` 和 `Name` 等标识符。

layouts/page.html

```
{{ partial "my-partial.html" . }}
```

当*页面*模板调用 *partial* 模板时，它也会传递当前上下文（圆点）。但在此情况下，圆点*就是* `Page` 对象。

layouts/\_partials/my-partial.html

```
The page title is: {{ .Page.Title }}
```

要同时处理两种情况，*partial* 模板必须能通过 `Page.Page` 访问 `Page` 对象。
