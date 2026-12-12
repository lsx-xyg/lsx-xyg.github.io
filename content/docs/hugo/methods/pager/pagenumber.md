---
title: "PageNumber"
---

# PageNumber

返回当前分页器在分页器集合中的编号。

语法
:   PAGER.PageNumber

返回值
:   int

使用 `PageNumber` 方法在分页器之间构建导航。

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ with $paginator }}
  <ul>
    {{ range .Pagers }}
      <li><a href="{{ .URL }}">{{ .PageNumber }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```
