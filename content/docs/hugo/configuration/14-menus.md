---
title: "菜单"
weight: 14
---

# 配置菜单

集中为一个或多个菜单定义菜单项。

要理解 Hugo 的菜单系统，参见[菜单](https://gohugo.io/content-management/menus/)页面。

定义菜单项有三种方式：

1. [自动定义](https://gohugo.io/content-management/menus/#define-automatically)
2. 在 [front matter](https://gohugo.io/content-management/menus/#define-in-front-matter) 中定义
3. 在项目配置中定义

本页介绍项目配置方式。

## 示例

要为 "main" 菜单定义条目：

hugo.

yaml

toml

json

```
menus:
  main:
  - name: Home
    pageRef: /
    weight: 10
  - name: Products
    pageRef: /products
    weight: 20
  - name: Services
    pageRef: /services
    weight: 30
```

```
[menus]
  [[menus.main]]
    name = 'Home'
    pageRef = '/'
    weight = 10
  [[menus.main]]
    name = 'Products'
    pageRef = '/products'
    weight = 20
  [[menus.main]]
    name = 'Services'
    pageRef = '/services'
    weight = 30
```

```
{
   "menus": {
      "main": [
         {
            "name": "Home",
            "pageRef": "/",
            "weight": 10
         },
         {
            "name": "Products",
            "pageRef": "/products",
            "weight": 20
         },
         {
            "name": "Services",
            "pageRef": "/services",
            "weight": 30
         }
      ]
   }
}
```

这会创建一个菜单结构，你可以用 `Site` 对象上的 [`Menus`](https://gohugo.io/methods/site/menus/) 方法访问它：

```
{{ range site.Menus.main }}
  ...
{{ end }}
```

详细示例参见[菜单模板](https://gohugo.io/templates/menu/)。

要为 "footer" 菜单定义条目：

hugo.

yaml

toml

json

```
menus:
  footer:
  - name: Terms
    pageRef: /terms
    weight: 10
  - name: Privacy
    pageRef: /privacy
    weight: 20
```

```
[menus]
  [[menus.footer]]
    name = 'Terms'
    pageRef = '/terms'
    weight = 10
  [[menus.footer]]
    name = 'Privacy'
    pageRef = '/privacy'
    weight = 20
```

```
{
   "menus": {
      "footer": [
         {
            "name": "Terms",
            "pageRef": "/terms",
            "weight": 10
         },
         {
            "name": "Privacy",
            "pageRef": "/privacy",
            "weight": 20
         }
      ]
   }
}
```

以同样的方式访问此菜单结构：

```
{{ range site.Menus.footer }}
  ...
{{ end }}
```

## 属性

菜单项通常至少包含三个属性：`name`、`weight`，以及 `pageRef` 或 `url` 之一。内部页面目标用 `pageRef`，外部目标用 `url`。

以下是可用的菜单项属性：

`identifier`
:   （`string`）当两个或更多菜单项具有相同的 `name`，或用翻译表本地化 `name` 时必需。必须以字母开头，后跟字母、数字或下划线。

`name`
:   （`string`）渲染菜单项时显示的文本。

`params`
:   （`map`）菜单项的用户自定义属性。

`parent`
:   （`string`）父菜单项的 `identifier`。如果未定义 `identifier`，用 `name`。嵌套菜单中的子条目必需。

`post`
:   （`string`）渲染菜单项时追加的 HTML。

`pre`
:   （`string`）渲染菜单项时前置的 HTML。

`title`
:   （`string`）渲染后菜单项的 HTML `title` 属性。

`weight`
:   （`int`）一个非零整数，表示该条目相对于菜单根（对于子条目则是相对于其父级）的位置。较轻的条目浮到顶部，较重的条目沉到底部。

`pageRef`
:   （`string`）目标页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。`Site.GetPage` 方法的[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则适用。例如：

    | 页面类型 | pageRef |
    | --- | --- |
    | home | `/` |
    | page | `/books/book-1` |
    | section | `/books` |
    | taxonomy | `/tags` |
    | term | `/tags/foo` |

`url`
:   （`string`）目标 URL。仅对外部目标使用此属性。

## 嵌套菜单

这个嵌套菜单演示了一些可用属性：

hugo.

yaml

toml

json

```
menus:
  main:
  - name: Products
    pageRef: /products
    weight: 10
  - name: Hardware
    pageRef: /products/hardware
    parent: Products
    weight: 1
  - name: Software
    pageRef: /products/software
    parent: Products
    weight: 2
  - name: Services
    pageRef: /services
    weight: 20
  - name: Hugo
    params:
      rel: external
    pre: <i class="fa fa-heart"></i>
    url: https://gohugo.io/
    weight: 30
```

```
[menus]
  [[menus.main]]
    name = 'Products'
    pageRef = '/products'
    weight = 10
  [[menus.main]]
    name = 'Hardware'
    pageRef = '/products/hardware'
    parent = 'Products'
    weight = 1
  [[menus.main]]
    name = 'Software'
    pageRef = '/products/software'
    parent = 'Products'
    weight = 2
  [[menus.main]]
    name = 'Services'
    pageRef = '/services'
    weight = 20
  [[menus.main]]
    name = 'Hugo'
    pre = '<i class="fa fa-heart"></i>'
    url = 'https://gohugo.io/'
    weight = 30
    [menus.main.params]
      rel = 'external'
```

```
{
   "menus": {
      "main": [
         {
            "name": "Products",
            "pageRef": "/products",
            "weight": 10
         },
         {
            "name": "Hardware",
            "pageRef": "/products/hardware",
            "parent": "Products",
            "weight": 1
         },
         {
            "name": "Software",
            "pageRef": "/products/software",
            "parent": "Products",
            "weight": 2
         },
         {
            "name": "Services",
            "pageRef": "/services",
            "weight": 20
         },
         {
            "name": "Hugo",
            "params": {
               "rel": "external"
            },
            "pre": "\u003ci class=\"fa fa-heart\"\u003e\u003c/i\u003e",
            "url": "https://gohugo.io/",
            "weight": 30
         }
      ]
   }
}
```
