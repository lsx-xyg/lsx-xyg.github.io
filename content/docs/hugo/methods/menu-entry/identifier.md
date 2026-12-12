---
title: "Identifier"
---

# Identifier

返回给定菜单项的 `identifier` 属性。

语法
:   MENUENTRY.Identifier

返回值
:   string

`Identifier` 方法返回菜单条目的 `identifier` 属性。如果你[自动定义](https://gohugo.io/content-management/menus/#define-automatically)菜单条目，它返回页面的 section。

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
    weight: 10
  - identifier: contact
    name: Contact
    pageRef: /contact
    weight: 20
```

```
[menus]
  [[menus.main]]
    identifier = 'about'
    name = 'About'
    pageRef = '/about'
    weight = 10
  [[menus.main]]
    identifier = 'contact'
    name = 'Contact'
    pageRef = '/contact'
    weight = 20
```

```
{
   "menus": {
      "main": [
         {
            "identifier": "about",
            "name": "About",
            "pageRef": "/about",
            "weight": 10
         },
         {
            "identifier": "contact",
            "name": "Contact",
            "pageRef": "/contact",
            "weight": 20
         }
      ]
   }
}
```

此示例在多语言项目中查询翻译表时使用 `Identifier` 方法，若翻译表中不存在匹配的键则回退到 `name` 属性：

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}">{{ or (T .Identifier) .Name }}</a></li>
  {{ end }}
</ul>
```

在上面的菜单定义中，注意只有当两个或更多菜单条目同名时，或当使用翻译表本地化名称时，才需要 `identifier` 属性。
