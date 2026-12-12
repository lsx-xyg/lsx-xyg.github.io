---
title: "Menus"
---

# Menus

返回给定站点的菜单对象集合。

语法
:   SITE.Menus

返回值
:   navigation.Menus

`Site` 对象上的 `Menus` 方法返回菜单集合，其中每个菜单包含一个或多个条目，可以是扁平的或嵌套的。每个条目指向站点内的页面或外部资源。

菜单可以通过多种方式定义和本地化。完整说明与示例请参见[菜单](https://gohugo.io/content-management/menus/)一节。

一个站点可以有多个菜单。例如，一个主菜单和一个页脚菜单：

hugo.

yaml

toml

json

```
menus:
  footer:
  - name: Legal
    pageRef: /legal
    weight: 10
  - name: Privacy
    pageRef: /privacy
    weight: 20
  main:
  - name: Home
    pageRef: /
    weight: 10
  - name: Books
    pageRef: /books
    weight: 20
  - name: Films
    pageRef: /films
    weight: 30
```

```
[menus]
  [[menus.footer]]
    name = 'Legal'
    pageRef = '/legal'
    weight = 10
  [[menus.footer]]
    name = 'Privacy'
    pageRef = '/privacy'
    weight = 20
  [[menus.main]]
    name = 'Home'
    pageRef = '/'
    weight = 10
  [[menus.main]]
    name = 'Books'
    pageRef = '/books'
    weight = 20
  [[menus.main]]
    name = 'Films'
    pageRef = '/films'
    weight = 30
```

```
{
   "menus": {
      "footer": [
         {
            "name": "Legal",
            "pageRef": "/legal",
            "weight": 10
         },
         {
            "name": "Privacy",
            "pageRef": "/privacy",
            "weight": 20
         }
      ],
      "main": [
         {
            "name": "Home",
            "pageRef": "/",
            "weight": 10
         },
         {
            "name": "Books",
            "pageRef": "/books",
            "weight": 20
         },
         {
            "name": "Films",
            "pageRef": "/films",
            "weight": 30
         }
      ]
   }
}
```

此模板渲染主菜单：

```
{{ with site.Menus.main }}
  <nav class="menu">
    {{ range . }}
      {{ if $.IsMenuCurrent .Menu . }}
        <a class="active" aria-current="page" href="{{ .URL }}">{{ .Name }}</a>
      {{ else }}
        <a href="{{ .URL }}">{{ .Name }}</a>
      {{ end }}
    {{ end }}
  </nav>
{{ end }}
```

查看首页时，结果为：

```
<nav class="menu">
  <a class="active" aria-current="page" href="/">Home</a>
  <a href="/books/">Books</a>
  <a href="/films/">Films</a>
</nav>
```

查看 `books` 页面时，结果为：

```
<nav class="menu">
  <a href="/">Home</a>
  <a class="active" aria-current="page" href="/books/">Books</a>
  <a href="/films/">Films</a>
</nav>
```

你通常会用 *partial* 模板渲染菜单。由于活动菜单条目在每个页面上都不同，请使用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用模板。不要使用 [`partialCached`](https://gohugo.io/functions/partials/includecached/) 函数。

上面的示例很简单。更多信息参见[菜单模板](https://gohugo.io/templates/menu/)一节。
