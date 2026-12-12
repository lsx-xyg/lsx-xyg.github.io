---
title: "Slug"
---

# Slug

返回给定页面在 front matter 中定义的 URL slug。

语法
:   PAGE.Slug

返回值
:   string

content/recipes/spicy-tuna-hand-rolls.md

yaml

toml

json

```
---
slug: sushi
title: How to make spicy tuna hand rolls
---
```

```
+++
slug = 'sushi'
title = 'How to make spicy tuna hand rolls'
+++
```

```
{
   "slug": "sushi",
   "title": "How to make spicy tuna hand rolls"
}
```

此页面的提供地址为：

```
https://example.org/recipes/sushi
```

在模板中获取 slug 值：

```
{{ .Slug }} → sushi
```
