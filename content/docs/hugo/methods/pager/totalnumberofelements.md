---
title: "TotalNumberOfElements"
---

# TotalNumberOfElements

返回分页器集合中的页面总数。

语法
:   PAGER.TotalNumberOfElements

返回值
:   int

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ with $paginator }}
  {{ .TotalNumberOfElements }}
{{ end }}
```
