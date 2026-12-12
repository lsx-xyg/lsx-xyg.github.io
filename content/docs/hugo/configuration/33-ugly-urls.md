---
title: "丑陋 URL"
weight: 33
---

# 配置丑陋 URL

配置丑陋 URL（ugly URLs）。

*丑陋 URL*（ugly URL）是包含文件扩展名的 URL。例如：

```
https://example.org/section/article.html
```

在默认配置下，Hugo 生成[漂亮 URL](https://gohugo.io/quick-reference/glossary/#pretty-url)。例如：

```
https://example.org/section/article/
```

这是默认配置：

hugo.

yaml

toml

json

```
uglyURLs: {}
```

```
[uglyURLs]
```

```
{
   "uglyURLs": {}
}
```

要为整个站点生成丑陋 URL：

hugo.

yaml

toml

json

```
uglyURLs: true
```

```
uglyURLs = true
```

```
{
   "uglyURLs": true
}
```

要为站点的特定 section 生成丑陋 URL：

hugo.

yaml

toml

json

```
uglyURLs:
  books: true
  films: false
```

```
[uglyURLs]
  books = true
  films = false
```

```
{
   "uglyURLs": {
      "books": true,
      "films": false
   }
}
```
