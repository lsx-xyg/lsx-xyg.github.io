---
title: "GroupByParam"
---

# GroupByParam

返回按指定参数分组、分组内升序排列的给定页面集合。

语法
:   PAGES.GroupByParam PARAM [SORT]

返回值
:   page.PagesGroup

对于可选的排序顺序，指定 `asc` 表示升序，或 `desc` 表示降序。

使用 `GroupByParam` 方法按自定义字段分组。要按保留字段分组，请把相应 `Page` 方法的名称传给 [`GroupBy`](https://gohugo.io/methods/pages/groupby/) 方法。

自 [v0.169.0](https://github.com/gohugoio/hugo/releases/tag/v0.169.0) 起已弃用

把保留字段的名称（如 `title`）传给 `GroupByParam` 方法已被弃用。请改用相应的分组方法，如 `GroupBy "Title"`。Hugo 并非在所有情况下都会记录弃用警告。

```
{{ range .Pages.GroupByParam "color" }}
  <p>{{ .Key | title }}</p>
  <ul>
    {{ range .Pages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

按降序对分组排序：

```
{{ range .Pages.GroupByParam "color" "desc" }}
  <p>{{ .Key | title }}</p>
  <ul>
    {{ range .Pages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```
