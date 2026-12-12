---
title: "KeyName"
---

# KeyName

返回给定菜单项的 `identifier` 属性；若未设置则退回其 `name` 属性。

语法
:   MENUENTRY.KeyName

返回值
:   string

在这个菜单定义中，第二个条目不含 `identifier`，因此 `Identifier` 方法返回它的 `name` 属性：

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
  - name: Contact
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
            "name": "Contact",
            "pageRef": "/contact",
            "weight": 20
         }
      ]
   }
}
```

此示例在多语言项目中查询翻译表时使用 `KeyName` 方法，若翻译表中不存在匹配的键则回退到 `name` 属性：

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}">{{ or (T (.KeyName | lower)) .Name }}</a></li>
  {{ end }}
</ul>
```

在上面的示例中，我们需要把 `.KeyName` 返回的值传给 [`strings.ToLower`](https://gohugo.io/functions/strings/tolower/) 函数，因为翻译表中的键是小写的。
