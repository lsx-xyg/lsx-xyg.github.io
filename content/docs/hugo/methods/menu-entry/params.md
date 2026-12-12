---
title: "Params"
---

# Params

返回给定菜单项的 `params` 属性。

语法
:   MENUENTRY.Params

返回值
:   hmaps.Params

当你在[项目配置](https://gohugo.io/content-management/menus/)或[front matter](https://gohugo.io/content-management/menus/#define-in-front-matter)中定义菜单条目时，可以包含 `params` 键为条目附加额外信息。例如：

hugo.

yaml

toml

json

```
menus:
  main:
  - name: About
    pageRef: /about
    weight: 10
  - name: Contact
    pageRef: /contact
    weight: 20
  - name: Hugo
    params:
      rel: external
    url: https://gohugo.io
    weight: 30
```

```
[menus]
  [[menus.main]]
    name = 'About'
    pageRef = '/about'
    weight = 10
  [[menus.main]]
    name = 'Contact'
    pageRef = '/contact'
    weight = 20
  [[menus.main]]
    name = 'Hugo'
    url = 'https://gohugo.io'
    weight = 30
    [menus.main.params]
      rel = 'external'
```

```
{
   "menus": {
      "main": [
         {
            "name": "About",
            "pageRef": "/about",
            "weight": 10
         },
         {
            "name": "Contact",
            "pageRef": "/contact",
            "weight": 20
         },
         {
            "name": "Hugo",
            "params": {
               "rel": "external"
            },
            "url": "https://gohugo.io",
            "weight": 30
         }
      ]
   }
}
```

使用这个模板：

```
<ul>
  {{ range site.Menus.main }}
    <li>
      <a href="{{ .URL }}" {{ with .Params.rel }}rel="{{ . }}"{{ end }}>
        {{ .Name }}
      </a>
    </li>
  {{ end }}
</ul>
```

Hugo 渲染结果：

```
<ul>
  <li><a href="/about/">About</a></li>
  <li><a href="/contact/">Contact</a></li>
  <li><a href="https://gohugo.io" rel="external">Hugo</a></li>
</ul>
```

更多信息参见[菜单模板](https://gohugo.io/templates/menu/#menu-entry-parameters)一节。
