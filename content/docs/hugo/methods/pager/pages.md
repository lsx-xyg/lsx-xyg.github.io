---
title: "Pages"
---

# Pages

返回当前分页器中的页面。

语法
:   PAGER.Pages

返回值
:   page.Pages

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ partial "pagination.html" . }}
```
