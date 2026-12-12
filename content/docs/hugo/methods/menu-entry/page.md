---
title: "Page"
---

# Page

返回与给定菜单项关联的 `Page` 对象。

语法
:   MENUENTRY.Page

返回值
:   page.Page

无论你如何[定义菜单条目](/docs/hugo/content-management/11-menus/)，关联到页面的条目都能访问其[方法](/docs/hugo/methods/page/)。

在这个菜单定义中，前两个条目关联到页面，最后一个没有：

hugo.

yaml

toml

json

```
menus:
  main:
  - pageRef: /about
    weight: 10
  - pageRef: /contact
    weight: 20
  - name: Hugo
    url: https://gohugo.io
    weight: 30
```

```
[menus]
  [[menus.main]]
    pageRef = '/about'
    weight = 10
  [[menus.main]]
    pageRef = '/contact'
    weight = 20
  [[menus.main]]
    name = 'Hugo'
    url = 'https://gohugo.io'
    weight = 30
```

```
{
   "menus": {
      "main": [
         {
            "pageRef": "/about",
            "weight": 10
         },
         {
            "pageRef": "/contact",
            "weight": 20
         },
         {
            "name": "Hugo",
            "url": "https://gohugo.io",
            "weight": 30
         }
      ]
   }
}
```

在此示例中，如果菜单条目关联到页面，我们在渲染锚元素时使用页面的 [`RelPermalink`](/docs/hugo/methods/page/relpermalink/) 和 [`LinkTitle`](/docs/hugo/methods/page/linktitle/)。

如果条目未关联到页面，我们使用它的 `url` 和 `name` 属性。

```
<ul>
  {{ range site.Menus.main }}
    {{ with .Page }}
      <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
    {{ else }}
      <li><a href="{{ .URL }}">{{ .Name }}</a></li>
    {{ end }}
  {{ end }}
</ul>
```

更多信息参见[菜单模板](/docs/hugo/templates/07-menu/#page-references)一节。
