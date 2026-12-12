---
title: "Page"
---

# Page

返回该分类法的分类法页面；若没有任何术语则返回 nil。

语法
:   TAXONOMY.Page

返回值
:   page.Page

如果分类法没有术语，这个 `TAXONOMY` 方法返回 `nil`，因此你必须编写防御性代码：

```
{{ with site.Taxonomies.tags.Page }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```

渲染结果为：

```
<a href="/tags/">Tags</a>
```
