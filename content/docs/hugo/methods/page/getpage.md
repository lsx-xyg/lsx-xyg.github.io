---
title: "GetPage"
---

# GetPage

按给定路径返回 `Page` 对象。

语法
:   PAGE.GetPage PATH

返回值
:   page.Page

## 用法

`Page` 对象上的 `GetPage` 方法返回具有给定[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的页面，路径相对于当前页面或 `content` 目录。对于 `home`、`section`、`taxonomy` 或 `term` 页面，相对路径相对于页面自身。对于其他页面，相对路径相对于该页面在[逻辑树](https://gohugo.io/quick-reference/glossary/#logical-tree)中的父级。

如果[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则未找到页面，该方法返回 `nil`。与 `Site` 对象上的 [`GetPage`](https://gohugo.io/methods/site/getpage/) 方法不同，此方法不会按基本名称搜索页面，因此当多个页面具有相同基本名称时不会抛出错误。

## 示例

考虑这个内容结构：

```
content/
├── works/
│   ├── paintings/
│   │   ├── _index.md
│   │   ├── starry-night.md
│   │   └── the-mona-lisa.md
│   ├── sculptures/
│   │   ├── _index.md
│   │   ├── david.md
│   │   └── the-thinker.md
│   └── _index.md
└── _index.md
```

以下示例描述渲染 `works/paintings/the-mona-lisa.md` 的结果：

layouts/works/page.html

```
{{ with .GetPage "starry-night" }}
  {{ .Title }} → Starry Night
{{ end }}

{{ with .GetPage "./starry-night" }}
  {{ .Title }} → Starry Night
{{ end }}

{{ with .GetPage "../paintings/starry-night" }}
  {{ .Title }} → Starry Night
{{ end }}

{{ with .GetPage "/works/paintings/starry-night" }}
  {{ .Title }} → Starry Night
{{ end }}

{{ with .GetPage "../sculptures/david" }}
  {{ .Title }} → David
{{ end }}

{{ with .GetPage "/works/sculptures/david" }}
  {{ .Title }} → David
{{ end }}
```
