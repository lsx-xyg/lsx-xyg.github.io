---
title: "Limit"
---

# Limit

返回给定页面集合中的前 N 个页面。

语法
:   PAGES.Limit N

返回值
:   page.Pages

```
{{ range .Pages.Limit 3 }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
