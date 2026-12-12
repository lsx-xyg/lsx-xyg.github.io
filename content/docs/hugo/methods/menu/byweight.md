---
title: "ByWeight"
---

# ByWeight

返回给定菜单，其菜单项依次按权重、名称、标识符排序。

语法
:   MENU.ByWeight

返回值
:   navigation.Menu

`ByWeight` 方法返回给定菜单，其条目先按[`weight`](https://gohugo.io/quick-reference/glossary/#weight)排序，再按 `name`，最后按 `identifier`。这是默认排序顺序。

考虑这个菜单定义：

hugo.

yaml

toml

json

```
menus:
  main:
  - identifier: about
    name: About
    pageRef: /about
    weight: 20
  - identifier: services
    name: Services
    pageRef: /services
    weight: 10
  - identifier: contact
    name: Contact
    pageRef: /contact
    weight: 30
```

```
[menus]
  [[menus.main]]
    identifier = 'about'
    name = 'About'
    pageRef = '/about'
    weight = 20
  [[menus.main]]
    identifier = 'services'
    name = 'Services'
    pageRef = '/services'
    weight = 10
  [[menus.main]]
    identifier = 'contact'
    name = 'Contact'
    pageRef = '/contact'
    weight = 30
```

```
{
   "menus": {
      "main": [
         {
            "identifier": "about",
            "name": "About",
            "pageRef": "/about",
            "weight": 20
         },
         {
            "identifier": "services",
            "name": "Services",
            "pageRef": "/services",
            "weight": 10
         },
         {
            "identifier": "contact",
            "name": "Contact",
            "pageRef": "/contact",
            "weight": 30
         }
      ]
   }
}
```

按 `weight`、再按 `name`、最后按 `identifier` 排序条目：

```
<ul>
  {{ range site.Menus.main.ByWeight }}
    <li><a href="{{ .URL }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```

Hugo 渲染结果为：

```
<ul>
  <li><a href="/services/">Services</a></li>
  <li><a href="/about/">About</a></li>
  <li><a href="/contact">Contact</a></li>
</ul>
```

在上面的菜单定义中，注意只有当两个或更多菜单条目同名时，或当使用翻译表本地化名称时，才需要 `identifier` 属性。

你也可以使用 [`sort`](https://gohugo.io/functions/collections/sort/) 函数对菜单条目排序。例如，按 `weight` 降序排序：

```
<ul>
  {{ range sort site.Menus.main "Weight" "desc" }}
    <li><a href="{{ .URL }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```

对菜单条目使用 sort 函数时，可指定以下任一键：`Identifier`、`Name`、`Parent`、`Post`、`Pre`、`Title`、`URL` 或 `Weight`。
