---
title: "ByPublishDate"
---

# ByPublishDate

返回按发布日期升序排序的给定页面集合。

语法
:   PAGES.ByPublishDate

返回值
:   page.Pages

按发布日期排序时，取值由你的[项目配置](https://gohugo.io/configuration/front-matter/#dates)决定，默认为 front matter 中的 `publishDate` 字段。

```
{{ range .Pages.ByPublishDate }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按降序排序：

```
{{ range .Pages.ByPublishDate.Reverse }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
