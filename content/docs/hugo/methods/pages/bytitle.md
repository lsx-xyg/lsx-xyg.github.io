---
title: "ByTitle"
---

# ByTitle

返回按标题升序排序的给定页面集合。

语法
:   PAGES.ByTitle

返回值
:   page.Pages

```
{{ range .Pages.ByTitle }}
  <h2><a href="{{ .RelPermalink }}">{{ .Title }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByTitle.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .Title }}</a></h2>
{{ end }}
```
