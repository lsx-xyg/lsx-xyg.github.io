---
title: "site"
weight: 2
---

# site

返回正在渲染的站点的 `Site` 对象，可在任意上下文中访问。

语法
:   site

返回值
:   page.siteWrapper

## 用法

`site` 函数返回正在渲染的站点的 `Site` 对象，可在任意上下文中访问。

为简化模板，无论当前上下文中是否已有 `Site` 对象，都可以统一使用全局 `site` 函数。

[局部模板](https://gohugo.io/quick-reference/glossary/#partial-template)只能拿到传给它的数据。有了全局 `site` 函数，你不必传入 `Page` 对象也能在局部模板中访问 `Site` 对象：

layouts/page.html

```
{{ partial "foo.html" (dict "color" "red") }}
```

layouts/\_partials/foo.html

```
{{ site.Title }}
{{ .color }}
```

## 示例

下列示例展示一个常见的坑以及规避方式。

项目配置如下：

```
languages:
  de:
    title: Projekt Dokumentation
    weight: 1
  en:
    title: Project Documentation
    weight: 2
```

```
[languages]
  [languages.de]
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    title = 'Project Documentation'
    weight = 2
```

```
{
   "languages": {
      "de": {
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

主页模板中的代码如下：

layouts/home.html

```
{{ range hugo.Sites }}
  {{ site.Title }}
{{ end }}
```

英文主页的渲染结果为：

```
Project Documentation
Project Documentation
```

上例中，全局 `site` 函数访问的是正在渲染的站点，而不是被遍历站点的 `Site` 对象。要访问被遍历的站点，请使用点：

layouts/home.html

```
{{ range hugo.Sites }}
  {{ .Title }}
{{ end }}
```
