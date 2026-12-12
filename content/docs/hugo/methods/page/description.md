---
title: "Description"
---

# Description

返回给定页面在 front matter 中定义的描述。

语法
:   PAGE.Description

返回值
:   string

页面描述与[内容摘要](https://gohugo.io/content-management/summaries/)在概念上不同，它通常用于描述页面的元数据中。

content/recipes/sushi.md

yaml

toml

json

```
---
description: Instructions for making spicy tuna hand rolls.
title: How to make spicy tuna hand rolls
---
```

```
+++
description = 'Instructions for making spicy tuna hand rolls.'
title = 'How to make spicy tuna hand rolls'
+++
```

```
{
   "description": "Instructions for making spicy tuna hand rolls.",
   "title": "How to make spicy tuna hand rolls"
}
```

layouts/baseof.html

```
<head>
  <meta name="description" content="{{ .Description }}">
</head>
```
