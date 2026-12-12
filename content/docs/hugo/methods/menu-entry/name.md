---
title: "Name"
---

# Name

返回给定菜单项的 `name` 属性。

语法
:   MENUENTRY.Name

返回值
:   string

如果你[自动定义](https://gohugo.io/content-management/menus/#define-automatically)菜单条目，`Name` 方法返回页面的 [`LinkTitle`](https://gohugo.io/methods/page/linktitle/)，若未定义则回退到 [`Title`](https://gohugo.io/methods/page/title/)。

如果你在[front matter](https://gohugo.io/content-management/menus/#define-in-front-matter)或[项目配置](https://gohugo.io/content-management/menus/#define-in-project-configuration)中定义菜单条目，`Name` 方法返回给定菜单条目的 `name` 属性。如果未定义 `name` 且菜单条目解析到页面，则 `Name` 返回页面的 [`LinkTitle`](https://gohugo.io/methods/page/linktitle/)，若未定义则回退到 [`Title`](https://gohugo.io/methods/page/title/)。

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```
