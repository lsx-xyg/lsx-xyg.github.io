---
title: "RelPermalink"
---

# RelPermalink

返回给定页面的相对永久链接。

语法
:   PAGE.RelPermalink

返回值
:   string

## 用法

`Page` 对象上的 `RelPermalink` 方法返回给定页面的[服务器相对](https://gohugo.io/quick-reference/glossary/#server-relative) URL。Hugo 根据页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)、front matter 中的 `slug` 和 `url` 字段以及项目配置创建[URL 路径](https://gohugo.io/content-management/organization/#url-paths)。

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
{{ $page.RelPermalink }} → /docs/about/
```
