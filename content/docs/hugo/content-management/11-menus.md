---
title: "菜单"
weight: 11
---

# 菜单

通过定义条目、本地化每个条目并渲染结果数据结构来创建菜单。

## 概述

要为站点创建菜单：

1. 定义菜单条目
2. [本地化](https://gohugo.io/content-management/multilingual/#menus)每个条目
3. 用[模板](https://gohugo.io/templates/menu/)渲染菜单

可以创建多个菜单，扁平或嵌套均可。例如，为页头创建一个主菜单，为页脚创建一个单独的菜单。

定义菜单条目有三种方式：

1. 自动定义
2. 在 front matter 中定义
3. 在项目配置中定义

虽然在定义菜单时可以组合使用这些方法，但如果全站统一使用一种方法，菜单会更容易理解和维护。

## 自动定义

要为站点的每个顶层[章节](https://gohugo.io/quick-reference/glossary/#section)自动定义菜单条目，可在项目配置中启用章节页面菜单：

hugo.yaml

```
sectionPagesMenu: main
```

hugo.toml

```
sectionPagesMenu = 'main'
```

hugo.json

```
{
   "sectionPagesMenu": "main"
}
```

这会创建一个菜单结构，你可以在模板中用 `site.Menus.main` 访问它。详见[菜单模板](https://gohugo.io/templates/menu/)。

## 在 front matter 中定义

要把一个页面加入 "main" 菜单：

content/about.md

yaml

toml

json

```
---
menus: main
title: About
---
```

```
+++
menus = 'main'
title = 'About'
+++
```

```
{
   "menus": "main",
   "title": "About"
}
```

在模板中用 `site.Menus.main` 访问该条目。详见[菜单模板](https://gohugo.io/templates/menu/)。

要把一个页面加入 "main" 和 "footer" 菜单：

content/contact.md

yaml

toml

json

```
---
menus:
- main
- footer
title: Contact
---
```

```
+++
menus = ['main', 'footer']
title = 'Contact'
+++
```

```
{
   "menus": [
      "main",
      "footer"
   ],
   "title": "Contact"
}
```

在模板中用 `site.Menus.main` 和 `site.Menus.footer` 访问该条目。详见[菜单模板](https://gohugo.io/templates/menu/)。

上面例子中的配置键是 `menus`。`menu`（单数）配置键是 `menus` 的别名。

### 属性

在 front matter 中定义菜单条目时可使用以下属性：

`identifier`
:   （`string`）当两个或更多菜单条目具有相同的 `name`，或使用翻译表本地化 `name` 时必需。必须以字母开头，后跟字母、数字或下划线。

`name`
:   （`string`）渲染菜单条目时显示的文本。

`params`
:   （`map`）菜单条目的用户自定义属性。

`parent`
:   （`string`）父菜单条目的 `identifier`。如果未定义 `identifier`，则使用 `name`。嵌套菜单中的子条目必需。

`post`
:   （`string`）渲染菜单条目时追加的 HTML。

`pre`
:   （`string`）渲染菜单条目时前置的 HTML。

`title`
:   （`string`）渲染后菜单条目的 HTML `title` 属性。

`weight`
:   （`int`）一个非零整数，表示该条目相对于菜单根部的位置，对于子条目则相对于其父级。权重较轻的条目浮在顶部，较重的条目沉到底部。

### 示例

这个 front matter 菜单条目演示了一些可用属性：

content/products/software.md

yaml

toml

json

```
---
menus:
  main:
    params:
      class: center
    parent: Products
    pre: <i class="fa-solid fa-code"></i>
    weight: 20
title: Software
---
```

```
+++
title = 'Software'
[menus]
  [menus.main]
    parent = 'Products'
    pre = '<i class="fa-solid fa-code"></i>'
    weight = 20
    [menus.main.params]
      class = 'center'
+++
```

```
{
   "menus": {
      "main": {
         "params": {
            "class": "center"
         },
         "parent": "Products",
         "pre": "\u003ci class=\"fa-solid fa-code\"\u003e\u003c/i\u003e",
         "weight": 20
      }
   },
   "title": "Software"
}
```

在模板中用 `site.Menus.main` 访问该条目。详见[菜单模板](https://gohugo.io/templates/menu/)。

## 在项目配置中定义

参见[配置菜单](https://gohugo.io/configuration/menus/)。

## 本地化

Hugo 提供两种本地化菜单条目的方法。参见[多语言](https://gohugo.io/content-management/multilingual/#menus)。

## 渲染

参见[菜单模板](https://gohugo.io/templates/menu/)。
