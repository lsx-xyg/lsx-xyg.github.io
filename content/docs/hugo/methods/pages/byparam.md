---
title: "ByParam"
---

# ByParam

返回按指定参数升序排序的给定页面集合。

语法
:   PAGES.ByParam PARAM

返回值
:   page.Pages

如果给定参数不在 front matter 中，Hugo 会使用项目配置中对应的参数（如果存在）。

使用 `ByParam` 方法按自定义字段排序。要按保留字段排序，请使用相应的排序方法，如 [`ByWeight`](https://gohugo.io/methods/pages/byweight/)，或把相应 `Page` 方法的名称传给 [`collections.Sort`](https://gohugo.io/functions/collections/sort/) 函数。

自 [v0.169.0](https://github.com/gohugoio/hugo/releases/tag/v0.169.0) 起已弃用

把保留字段的名称（如 `weight`）传给 `ByParam` 方法已被弃用。请改用相应的排序方法，如 `ByWeight`。Hugo 并非在所有情况下都会记录弃用警告。

```
{{ range .Pages.ByParam "author" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range (.Pages.ByParam "author").Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

如果目标参数是嵌套的，请用点表示法访问字段：

```
{{ range .Pages.ByParam "author.last_name" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
