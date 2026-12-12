---
title: "Weight"
---

# Weight

返回给定页面在 front matter 中定义的权重。

语法
:   PAGE.Weight

返回值
:   int

`Page` 对象上的 `Weight` 方法返回 front matter 中定义的给定页面的[权重](https://gohugo.io/quick-reference/glossary/#weight)。

content/recipes/sushi.md

yaml

toml

json

```
---
title: How to make spicy tuna hand rolls
weight: 42
---
```

```
+++
title = 'How to make spicy tuna hand rolls'
weight = 42
+++
```

```
{
   "title": "How to make spicy tuna hand rolls",
   "weight": 42
}
```

页面权重控制页面在按权重排序的集合中的位置。用非零整数分配权重。较轻的项浮到顶部，较重的项沉到底部。未加权或权重为零的元素放在集合末尾。

虽然模板中很少使用，但你可以通过以下方式访问该值：

```
{{ .Weight }} → 42
```
