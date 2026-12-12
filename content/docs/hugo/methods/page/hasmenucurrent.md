---
title: "HasMenuCurrent"
---

# HasMenuCurrent

报告给定 `Page` 对象是否与指定菜单中某个菜单项下的子菜单项所关联的 `Page` 对象匹配。

语法
:   PAGE.HasMenuCurrent MENU MENUENTRY

返回值
:   bool

如果与菜单项关联的 `Page` 对象是 section，则对该 section 的任何后代，此方法也返回 `true`。

```
{{ $currentPage := . }}
{{ range site.Menus.main }}
  {{ if $currentPage.IsMenuCurrent .Menu . }}
    <a class="active" aria-current="page" href="{{ .URL }}">{{ .Name }}</a>
  {{ else if $currentPage.HasMenuCurrent .Menu . }}
    <a class="ancestor" aria-current="true" href="{{ .URL }}">{{ .Name }}</a>
  {{ else }}
    <a href="{{ .URL }}">{{ .Name }}</a>
  {{ end }}
{{ end }}
```

完整示例参见[菜单模板](https://gohugo.io/templates/menu/#example)。

使用此方法时，你必须在 front matter 中定义菜单条目，或在项目配置中定义菜单条目时指定 `pageRef` 属性。
