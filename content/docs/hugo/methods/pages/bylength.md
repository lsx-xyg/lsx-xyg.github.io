---
title: "ByLength"
---

# ByLength

返回按内容长度升序排序的给定页面集合。

语法
:   PAGES.ByLength

返回值
:   page.Pages

```
{{ range .Pages.ByLength }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByLength.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
