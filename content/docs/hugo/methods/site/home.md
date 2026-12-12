---
title: "Home"
---

# Home

返回给定站点的首页 `Page` 对象。

语法
:   SITE.Home

返回值
:   page.Page

`Site` 对象上的 `Home` 方法是访问首页的便捷方式，功能上等价于：

```
{{ site.GetPage "/" }}
```

因为它返回一个 `Page` 对象，你可以通过链式调用任何可用的[页面方法](https://gohugo.io/methods/page/)。例如：

```
{{ site.Home.Store.Set "greeting" "Hello" }}
```

此方法常用于生成指向首页的链接。例如：

项目配置：

hugo.

yaml

toml

json

```
baseURL: https://example.org/docs/
```

```
baseURL = 'https://example.org/docs/'
```

```
{
   "baseURL": "https://example.org/docs/"
}
```

Template:

```
{{ site.Home.Permalink }} → https://example.org/docs/
{{ site.Home.RelPermalink }} → /docs/
```
