---
title: "NumberOfElements"
---

# NumberOfElements

返回当前分页器中的页面数。

语法
:   PAGER.NumberOfElements

返回值
:   int

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ with $paginator }}
  {{ .NumberOfElements }}
{{ end }}
```
