---
title: "Title"
---

# Title

返回给定菜单项的 `title` 属性。

语法
:   MENUENTRY.Title

返回值
:   string

`Title` 方法返回给定菜单条目的 `title` 属性。如果未定义 `title` 且菜单条目解析到页面，则 `Title` 返回页面的 [`Title`](https://gohugo.io/methods/page/title/)。

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}" title="{{ .Title }}>{{ .Name }}</a></li>
  {{ end }}
</ul>
```
