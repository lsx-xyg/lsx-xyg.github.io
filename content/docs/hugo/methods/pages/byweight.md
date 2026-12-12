---
title: "ByWeight"
---

# ByWeight

返回按权重升序排序的给定页面集合。

语法
:   PAGES.ByWeight

返回值
:   page.Pages

用 front matter 中的 `weight` 字段为页面分配[权重](https://gohugo.io/quick-reference/glossary/#weight)。权重必须是非零整数。较轻的项浮到顶部，较重的项沉到底部。未加权或权重为零的页面放在集合末尾。

```
{{ range .Pages.ByWeight }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByWeight.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
