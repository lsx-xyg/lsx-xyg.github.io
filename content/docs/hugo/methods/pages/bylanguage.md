---
title: "ByLanguage"
---

# ByLanguage

返回按语言排序的给定页面集合。

语法
:   PAGES.ByLanguage

返回值
:   page.Pages

按语言排序时，Hugo 使用以下优先级对页面集合排序：

1. 语言权重（升序）
2. 日期（降序）
3. LinkTitle（升序）

几乎从不需要此方法。已经包含多种语言的页面集合，例如 `Page` 对象上 [`Rotate`](https://gohugo.io/methods/page/rotate/)、[`Translations`](https://gohugo.io/methods/page/translations/) 或 [`AllTranslations`](https://gohugo.io/methods/page/alltranslations/) 方法返回的集合，已经按语言权重排序。

这个刻意构造的示例聚合所有站点的页面，然后按语言排序：

```
{{ $p := slice }}
{{ range hugo.Sites }}
  {{ range .Pages }}
    {{ $p = $p | append . }}
  {{ end }}
{{ end }}

{{ range $p.ByLanguage }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range $p.ByLanguage.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
