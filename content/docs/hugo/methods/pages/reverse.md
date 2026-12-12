---
title: "Reverse"
---

# Reverse

返回逆序排列的给定页面集合。

语法
:   PAGES.Reverse

返回值
:   page.Pages

```
{{ range .Pages.ByDate.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
