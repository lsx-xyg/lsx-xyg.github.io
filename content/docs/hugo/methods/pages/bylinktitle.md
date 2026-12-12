---
title: "ByLinkTitle"
---

# ByLinkTitle

返回按链接标题升序排序的给定页面集合；未定义链接标题时退回标题。

语法
:   PAGES.ByLinkTitle

返回值
:   page.Pages

```
{{ range .Pages.ByLinkTitle }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByLinkTitle.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
