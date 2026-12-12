---
title: "URL"
---

# URL

返回与给定菜单项关联页面的相对永久链接，没有则返回其 `url` 属性。

语法
:   MENUENTRY.URL

返回值
:   string

对于关联到页面的菜单条目，`URL` 方法返回页面的 [`RelPermalink`](https://gohugo.io/methods/page/relpermalink/)，否则返回条目的 `url` 属性。

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```
