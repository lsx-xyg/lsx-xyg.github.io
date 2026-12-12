---
title: "GetTerms"
---

# GetTerms

返回给定页面在指定分类法中定义的术语页面集合，顺序与它们在 front matter 中出现的顺序一致。

语法
:   PAGE.GetTerms TAXONOMY

返回值
:   page.Pages

给定这份 front matter：

content/books/les-miserables.md

yaml

toml

json

```
---
tags:
- historical
- classic
- fiction
title: Les Misérables
---
```

```
+++
tags = ['historical', 'classic', 'fiction']
title = 'Les Misérables'
+++
```

```
{
   "tags": [
      "historical",
      "classic",
      "fiction"
   ],
   "title": "Les Misérables"
}
```

这段模板代码：

```
{{ with .GetTerms "tags" }}
  <p>Tags</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

渲染为：

```
<p>Tags</p>
<ul>
  <li><a href="/tags/historical/">historical</a></li>
  <li><a href="/tags/classic/">classic</a></li>
  <li><a href="/tags/fiction/">fiction</a></li>
</ul>
```
