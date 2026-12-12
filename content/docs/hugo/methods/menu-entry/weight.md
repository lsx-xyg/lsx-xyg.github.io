---
title: "Weight"
---

# Weight

返回给定菜单项的 `weight` 属性。

语法
:   MENUENTRY.Weight

返回值
:   int

如果你[自动定义](https://gohugo.io/content-management/menus/#define-automatically)菜单条目，`Weight` 方法返回页面的[`Weight`](https://gohugo.io/methods/page/weight/)。

如果你在[front matter](https://gohugo.io/content-management/menus/#define-in-front-matter)或[项目配置](https://gohugo.io/content-management/menus/#define-in-project-configuration)中定义菜单条目，`Weight` 方法返回 `weight` 属性，若未定义则回退到页面的 `Weight`。

在这个刻意构造的示例中，我们根据权重限制菜单条目数量：

```
<ul>
  {{ range site.Menus.main }}
    {{ if le .Weight 42 }}
      <li><a href="{{ .URL }}">{{ .Name }}</a></li>
    {{ end }}
  {{ end }}
</ul>
```
