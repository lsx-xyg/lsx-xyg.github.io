---
title: "Site"
---

# Site

返回 `Site` 对象。

语法
:   SHORTCODE.Site

返回值
:   page.siteWrapper

参见 [Site 方法](https://gohugo.io/methods/site/)。

```
{{ .Site.Title }}
```

为简化模板，请改用全局 [`site`](https://gohugo.io/functions/global/site/) 函数。与 `Site` 方法不同，`site` 函数在任何上下文中都可用。
