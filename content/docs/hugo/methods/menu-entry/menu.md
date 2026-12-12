---
title: "Menu"
---

# Menu

返回包含给定菜单项的菜单的标识符。

语法
:   MENUENTRY.Menu

返回值
:   string

```
{{ range site.Menus.main }}
  {{ .Menu }} → main
{{ end }}
```

把此方法与 `Page` 对象上的 [`IsMenuCurrent`](https://gohugo.io/methods/page/ismenucurrent/) 和 [`HasMenuCurrent`](https://gohugo.io/methods/page/hasmenucurrent/) 方法一起使用，可在渲染的条目上设置 “active” 和 “ancestor” 类。参见[此示例](https://gohugo.io/templates/menu/#example)。
