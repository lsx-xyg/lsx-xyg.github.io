---
title: "PageGroups"
---

# PageGroups

返回当前分页器中的页面分组。

语法
:   PAGER.PageGroups

返回值
:   page.PagesGroup

把 `PageGroups` 方法与任何[分组方法](https://gohugo.io/quick-reference/page-collections/#group)一起使用。

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate ($pages.GroupByDate "Jan 2006") }}

{{ range $paginator.PageGroups }}
  <h2>{{ .Key }}</h2>
  {{ range .Pages }}
    <h3><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h3>
  {{ end }}
{{ end }}

{{ partial "pagination.html" . }}
```
