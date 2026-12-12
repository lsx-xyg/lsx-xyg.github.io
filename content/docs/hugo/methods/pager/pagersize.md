---
title: "PagerSize"
---

# PagerSize

返回每个分页器容纳的页面数。

语法
:   PAGER.PagerSize

返回值
:   int

每个分页器的页面数由传给 [`Paginate`](https://gohugo.io/methods/page/paginate/) 方法的可选第二个参数决定，若未提供则回退到[项目配置](https://gohugo.io/templates/pagination/#configuration)中定义的 `pagerSize`。

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ with $paginator }}
  {{ .PagerSize }}
{{ end }}
```
