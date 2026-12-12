---
title: "Keywords"
---

# Keywords

返回 front matter 中定义的关键词切片。

语法
:   PAGE.Keywords

返回值
:   []string

默认情况下，Hugo 在创建[相关内容](https://gohugo.io/content-management/related-content/)集合时会评估关键词。

content/recipes/sushi.md

yaml

toml

json

```
---
keywords:
- tuna
- sriracha
- nori
- rice
title: How to make spicy tuna hand rolls
---
```

```
+++
keywords = ['tuna', 'sriracha', 'nori', 'rice']
title = 'How to make spicy tuna hand rolls'
+++
```

```
{
   "keywords": [
      "tuna",
      "sriracha",
      "nori",
      "rice"
   ],
   "title": "How to make spicy tuna hand rolls"
}
```

在模板中列出关键词：

```
{{ range .Keywords }}
  {{ . }}
{{ end }}
```

或者使用 [`delimit`](https://gohugo.io/functions/collections/delimit/) 函数：

```
{{ delimit .Keywords ", " ", and " }} → tuna, sriracha, nori, and rice
```

关键词也是一种有用的[分类法](https://gohugo.io/content-management/taxonomies/)：

hugo.

yaml

toml

json

```
taxonomies:
  category: categories
  keyword: keywords
  tag: tags
```

```
[taxonomies]
  category = 'categories'
  keyword = 'keywords'
  tag = 'tags'
```

```
{
   "taxonomies": {
      "category": "categories",
      "keyword": "keywords",
      "tag": "tags"
   }
}
```
