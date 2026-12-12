---
title: "Params"
---

# Params

返回项目配置中定义的自定义参数映射。

语法
:   SITE.Params

返回值
:   hmaps.Params

使用这份项目配置：

hugo.

yaml

toml

json

```
params:
  author:
    email: jsmith@example.org
    name: John Smith
  copyright-year: '2023'
  layouts:
    rfc_1123: Mon, 02 Jan 2006 15:04:05 MST
    rfc_3339: '2006-01-02T15:04:05-07:00'
  subtitle: The Best Widgets on Earth
```

```
[params]
  copyright-year = '2023'
  subtitle = 'The Best Widgets on Earth'
  [params.author]
    email = 'jsmith@example.org'
    name = 'John Smith'
  [params.layouts]
    rfc_1123 = 'Mon, 02 Jan 2006 15:04:05 MST'
    rfc_3339 = '2006-01-02T15:04:05-07:00'
```

```
{
   "params": {
      "author": {
         "email": "jsmith@example.org",
         "name": "John Smith"
      },
      "copyright-year": "2023",
      "layouts": {
         "rfc_1123": "Mon, 02 Jan 2006 15:04:05 MST",
         "rfc_3339": "2006-01-02T15:04:05-07:00"
      },
      "subtitle": "The Best Widgets on Earth"
   }
}
```

通过[链式](https://gohugo.io/quick-reference/glossary/#chain)[标识符](https://gohugo.io/quick-reference/glossary/#identifier)访问自定义参数：

```
{{ site.Params.subtitle }} → The Best Widgets on Earth
{{ site.Params.author.name }} → John Smith

{{ $layout := site.Params.layouts.rfc_1123 }}
{{ site.Lastmod.Format $layout }} → Tue, 17 Oct 2023 13:21:02 PDT
```

在上面的模板示例中，每个键都是有效的标识符。例如，没有任何键包含连字符。要访问不是有效标识符的键，请使用 [`index`](https://gohugo.io/functions/collections/indexfunction/) 函数：

```
{{ index site.Params "copyright-year" }} → 2023
```
