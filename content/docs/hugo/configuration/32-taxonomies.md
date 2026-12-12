---
title: "分类法"
weight: 32
---

# 配置分类法

配置分类法（taxonomies）。

默认配置定义了两个[分类法](https://gohugo.io/quick-reference/glossary/#taxonomy)：`categories` 和 `tags`。

hugo.

yaml

toml

json

```
taxonomies:
  category: categories
  tag: tags
```

```
[taxonomies]
  category = 'categories'
  tag = 'tags'
```

```
{
   "taxonomies": {
      "category": "categories",
      "tag": "tags"
   }
}
```

创建分类法时：

- 键使用单数形式（例如 `category`）。
- 值使用复数形式（例如 `categories`）。

然后在 front matter 中把值用作键：

content/example.md

yaml

toml

json

```
---
categories:
- vegetarian
- gluten-free
tags:
- appetizer
- main course
title: Example
---
```

```
+++
categories = ['vegetarian', 'gluten-free']
tags = ['appetizer', 'main course']
title = 'Example'
+++
```

```
{
   "categories": [
      "vegetarian",
      "gluten-free"
   ],
   "tags": [
      "appetizer",
      "main course"
   ],
   "title": "Example"
}
```

如果你不打算为某个内容页面分配来自给定分类法的多个[术语](https://gohugo.io/quick-reference/glossary/#term)，可以对键和值都使用单数形式：

hugo.

yaml

toml

json

```
taxonomies:
  author: author
```

```
[taxonomies]
  author = 'author'
```

```
{
   "taxonomies": {
      "author": "author"
   }
}
```

然后在 front matter 中：

content/example.md

yaml

toml

json

```
---
author:
- Robert Smith
title: Example
---
```

```
+++
author = ['Robert Smith']
title = 'Example'
+++
```

```
{
   "author": [
      "Robert Smith"
   ],
   "title": "Example"
}
```

上面的例子说明，即使只有一个术语，值仍然以数组形式提供。

添加新分类法时，你必须显式定义默认分类法以保留它们：

hugo.

yaml

toml

json

```
taxonomies:
  author: author
  category: categories
  tag: tags
```

```
[taxonomies]
  author = 'author'
  category = 'categories'
  tag = 'tags'
```

```
{
   "taxonomies": {
      "author": "author",
      "category": "categories",
      "tag": "tags"
   }
}
```

要禁用分类法系统，请在项目配置根目录使用 [`disableKinds`](https://gohugo.io/configuration/all/#disablekinds) 设置来禁用 `taxonomy` 和 `term` 页面[类型](https://gohugo.io/quick-reference/glossary/#kind)。

hugo.

yaml

toml

json

```
disableKinds:
- taxonomy
- term
```

```
disableKinds = ['taxonomy', 'term']
```

```
{
   "disableKinds": [
      "taxonomy",
      "term"
   ]
}
```

更多信息参见[分类法](https://gohugo.io/content-management/taxonomies/)一节。
