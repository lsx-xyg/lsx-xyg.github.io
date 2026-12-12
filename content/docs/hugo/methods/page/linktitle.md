---
title: "LinkTitle"
---

# LinkTitle

返回给定页面的链接标题。

语法
:   PAGE.LinkTitle

返回值
:   string

`LinkTitle` 方法返回 front matter 中定义的 `linkTitle` 字段，若未定义则回退到 [`Title`](https://gohugo.io/methods/page/title/) 方法返回的值。

content/articles/healthy-desserts.md

yaml

toml

json

```
---
linkTitle: Dessert recipes
title: Seventeen delightful recipes for healthy desserts
---
```

```
+++
linkTitle = 'Dessert recipes'
title = 'Seventeen delightful recipes for healthy desserts'
+++
```

```
{
   "linkTitle": "Dessert recipes",
   "title": "Seventeen delightful recipes for healthy desserts"
}
```

```
{{ .LinkTitle }} → Dessert recipes
```

如上所示，当页面标题很长时，在 front matter 中定义链接标题很有好处。在模板中生成锚元素时使用它：

```
<a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
```
