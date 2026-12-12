---
title: "ByDate"
---

# ByDate

返回按日期升序排序的给定页面集合。

语法
:   PAGES.ByDate

返回值
:   page.Pages

按日期排序时，取值由你的[项目配置](https://gohugo.io/configuration/front-matter/#dates)决定，默认为 front matter 中的 `date` 字段。

```
{{ range .Pages.ByDate }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByDate.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
