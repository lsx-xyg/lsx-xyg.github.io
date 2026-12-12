---
title: "菜单模板"
weight: 7
---

# 菜单模板

创建模板来渲染一个或多个菜单。

## 概述

在[定义菜单条目](https://gohugo.io/content-management/menus/)之后，使用[菜单方法](https://gohugo.io/methods/menu/)来渲染菜单。

有三个因素决定如何渲染菜单：

1. 定义菜单条目的方法：[自动定义](https://gohugo.io/content-management/menus/#define-automatically)、在 [front matter 中定义](https://gohugo.io/content-management/menus/#define-in-front-matter)，或在[项目配置中定义](https://gohugo.io/content-management/menus/#define-in-project-configuration)
2. 菜单结构：扁平或嵌套
3. [本地化菜单条目](https://gohugo.io/content-management/multilingual/#menus)的方法：项目配置或翻译表

下面的例子处理每一种组合。

## 示例

这个 *partial* 模板递归地"遍历"菜单结构，渲染一个本地化的、可访问的嵌套列表。

layouts/\_partials/menu.html

```
{{- $page := .page }}
{{- $menuID := .menuID }}

{{- with index site.Menus $menuID }}
  <nav>
    <ul>
      {{- partial "inline/menu/walk.html" (dict "page" $page "menuEntries" .) }}
    </ul>
  </nav>
{{- end }}

{{- define "_partials/inline/menu/walk.html" }}
  {{- $page := .page }}
  {{- range .menuEntries }}
    {{- $attrs := dict "href" .URL }}
    {{- if $page.IsMenuCurrent .Menu . }}
      {{- $attrs = merge $attrs (dict "class" "active" "aria-current" "page") }}
    {{- else if $page.HasMenuCurrent .Menu .}}
      {{- $attrs = merge $attrs (dict "class" "ancestor" "aria-current" "true") }}
    {{- end }}
    {{- $name := .Name }}
    {{- with .Identifier }}
      {{- with T . }}
        {{- $name = . }}
      {{- end }}
    {{- end }}
    <li>
      <a
        {{- range $k, $v := $attrs }}
          {{- with $v }}
            {{- printf " %s=%q" $k $v | safeHTMLAttr }}
          {{- end }}
        {{- end -}}
      >{{ $name }}</a>
      {{- with .Children }}
        <ul>
          {{- partial "inline/menu/walk.html" (dict "page" $page "menuEntries" .) }}
        </ul>
      {{- end }}
    </li>
  {{- end }}
{{- end }}
```

调用上面的 *partial* 模板，在上下文中传入一个菜单 ID 和当前页面。

layouts/page.html

```
{{ partial "menu.html" (dict "menuID" "main" "page" .) }}
{{ partial "menu.html" (dict "menuID" "footer" "page" .) }}
```

## 页面引用

无论你如何[定义菜单条目](https://gohugo.io/content-management/menus/)，与页面关联的条目都可以访问页面上下文。

这个简单的例子在每个条目的 `name` 旁边渲染一个名为 `version` 的页面参数。要防御性地编写代码，使用 `with` 或 `if` 来处理以下情况的条目：(a) 条目指向外部资源，或 (b) `version` 参数未定义。

layouts/page.html

```
{{- range site.Menus.main }}
  <a href="{{ .URL }}">
    {{ .Name }}
    {{- with .Page }}
      {{- with .Params.version -}}
        ({{ . }})
      {{- end }}
    {{- end }}
  </a>
{{- end }}
```

## 菜单条目参数

当你在[项目配置](https://gohugo.io/content-management/menus/#define-in-project-configuration)或 [front matter](https://gohugo.io/content-management/menus/#define-in-front-matter) 中定义菜单条目时，可以包含一个 `params` 键，如下面这些例子所示：

- [在项目配置中定义的菜单条目](https://gohugo.io/configuration/menus/)
- [在 front matter 中定义的菜单条目](https://gohugo.io/content-management/menus/#example)

这个简单的例子为每个锚点元素渲染一个 `class` 属性。要防御性地编写代码，使用 `with` 或 `if` 来处理 `params.class` 未定义的条目。

layouts/\_partials/menu.html

```
{{- range site.Menus.main }}
  <a {{ with .Params.class -}} class="{{ . }}" {{ end -}} href="{{ .URL }}">
    {{ .Name }}
  </a>
{{- end }}
```

## 本地化

Hugo 提供两种本地化菜单条目的方法。参见[多语言](https://gohugo.io/content-management/multilingual/#menus)。
