---
title: "服务"
weight: 30
---

# 配置服务

配置嵌入模板。

Hugo 提供[嵌入模板](https://gohugo.io/quick-reference/glossary/#embedded-template)以简化站点和内容创建。其中一些模板是可配置的。例如，嵌入的 Google Analytics 模板需要一个 Google 标签 ID。

这是默认配置：

hugo.

yaml

toml

json

```
services:
  disqus:
    shortname: ''
  googleAnalytics:
    id: ''
  rss:
    limit: -1
  x:
    disableInlineCSS: false
```

```
[services]
  [services.disqus]
    shortname = ''
  [services.googleAnalytics]
    id = ''
  [services.rss]
    limit = -1
  [services.x]
    disableInlineCSS = false
```

```
{
   "services": {
      "disqus": {
         "shortname": ""
      },
      "googleAnalytics": {
         "id": ""
      },
      "rss": {
         "limit": -1
      },
      "x": {
         "disableInlineCSS": false
      }
   }
}
```

`disqus.shortname`
:   （`string`）与 Disqus 评论系统一起使用的 `shortname`。参见[详情](https://gohugo.io/templates/embedded/#disqus)。要从模板中访问此值：

```
{{ site.Config.Services.Disqus.Shortname }}
```

`googleAnalytics.id`
:   （`string`）Google Analytics 4 资产的 Google 标签 ID。参见[详情](https://gohugo.io/templates/embedded/#google-analytics)。要从模板中访问此值：

```
{{ site.Config.Services.GoogleAnalytics.ID }}
```

`rss.limit`
:   （`int`）RSS 订阅中包含的最大条目数。设为 `-1` 表示无限制。默认为 `-1`。参见[详情](https://gohugo.io/templates/rss/)。要从模板中访问此值：

```
{{ site.Config.Services.RSS.Limit }}
```

`x.disableInlineCSS`
:   （`bool`）是否禁用嵌入的 `x` 短代码渲染的内联 CSS。参见[详情](https://gohugo.io/shortcodes/x/#usage)。默认为 `false`。要从模板中访问此值：

```
{{ site.Config.Services.X.DisableInlineCSS }}
```
