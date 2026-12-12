---
title: "Permalink"
---

# Permalink

返回给定页面的永久链接。

语法
:   PAGE.Permalink

返回值
:   string

## 用法

`Page` 对象上的 `Permalink` 方法返回给定页面的绝对 URL。Hugo 根据页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)、front matter 中的 `slug` 和 `url` 字段以及项目配置创建[URL 路径](https://gohugo.io/content-management/organization/#url-paths)。

## 示例

考虑这份项目配置：

hugo.

yaml

toml

json

```
baseURL: https://example.org/docs/
title: Documentation
```

```
baseURL = 'https://example.org/docs/'
title = 'Documentation'
```

```
{
   "baseURL": "https://example.org/docs/",
   "title": "Documentation"
}
```

```
{{ $page := site.GetPage "/about" }}
{{ $page.Permalink }} → https://example.org/docs/about/
```
