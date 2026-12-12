---
title: "Param"
---

# Param

返回指定键的页面参数；若页面未设置，则退回同名站点参数。

语法
:   PAGE.Param KEY

返回值
:   any

`Page` 对象上的 `Param` 方法在页面参数中查找给定 `KEY` 并返回相应的值。如果在页面参数中找不到 `KEY`，它会在站点参数中查找 `KEY`。如果两处都找不到，`Param` 方法返回 `nil`。

使用 `Param` 方法访问自定义字段。要访问保留字段，请调用 `Page` 对象上的相应方法，如 [`Description`](https://gohugo.io/methods/page/description/)。要在保留字段为空时回退到站点参数，请使用 [`or`](https://gohugo.io/functions/go-template/or/) 函数：

```
{{ or .Description site.Params.description }}
```

自 [v0.169.0](https://github.com/gohugoio/hugo/releases/tag/v0.169.0) 起已弃用

把保留字段的名称（如 `description`）传给 `Param` 方法已被弃用。请改用相应的方法，如 `.Description`，并结合 `or` 函数回退到站点参数。

站点和主题开发者通常在站点级别设置参数，让内容作者可以在页面级别覆盖这些参数。

例如，要在每个页面上显示目录，但允许作者按需隐藏目录：

配置：

hugo.

yaml

toml

json

```
params:
  display_toc: true
```

```
[params]
  display_toc = true
```

```
{
   "params": {
      "display_toc": true
   }
}
```

内容：

content/example.md

yaml

toml

json

```
---
date: '2023-01-01'
draft: false
params:
  display_toc: false
title: Example
---
```

```
+++
date = 2023-01-01
draft = false
title = 'Example'
[params]
  display_toc = false
+++
```

```
{
   "date": "2023-01-01",
   "draft": false,
   "params": {
      "display_toc": false
   },
   "title": "Example"
}
```

Template:

```
{{ if .Param "display_toc" }}
  {{ .TableOfContents }}
{{ end }}
```

`Param` 方法返回与给定 `KEY` 关联的值，无论该值是真值还是假值。如果需要忽略假值，请改用下面的写法：

```
{{ or .Params.foo site.Params.foo }}
```
