---
title: "Site"
---

# Site

返回 `Site` 对象。

语法
:   PAGE.Site

返回值
:   page.siteWrapper

`Page` 对象上的 `Site` 方法返回该页面所属的站点。参见[Site 方法](https://gohugo.io/methods/site/)。

```
{{ .Site.Title }}
```

返回的站点并不总是正在渲染的站点。例如，当你遍历当前页面的翻译版本时，`Site` 方法返回每个翻译版本所属的站点：

```
{{ range .AllTranslations }}
  {{ .Site.Title }}
{{ end }}
```

为简化模板，可使用全局 [`site`](https://gohugo.io/functions/global/site/) 函数访问正在渲染的站点。与 `Site` 方法不同，`site` 函数在任何上下文中都可用。
