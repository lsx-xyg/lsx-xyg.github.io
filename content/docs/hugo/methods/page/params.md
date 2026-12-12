---
title: "Params"
---

# Params

返回给定页面 front matter 中定义的自定义参数映射。

语法
:   PAGE.Params

返回值
:   hmaps.Params

举例来说，考虑这份 front matter：

content/annual-conference.md

yaml

toml

json

```
---
date: 2023-10-17T15:11:37-07:00
params:
  author:
    email: jsmith@example.org
    name: John Smith
  display_related: true
  key-with-hyphens: must use index function
title: Annual conference
---
```

```
+++
date = 2023-10-17T15:11:37-07:00
title = 'Annual conference'
[params]
  display_related = true
  key-with-hyphens = 'must use index function'
  [params.author]
    email = 'jsmith@example.org'
    name = 'John Smith'
+++
```

```
{
   "date": "2023-10-17T15:11:37-07:00",
   "params": {
      "author": {
         "email": "jsmith@example.org",
         "name": "John Smith"
      },
      "display_related": true,
      "key-with-hyphens": "must use index function"
   },
   "title": "Annual conference"
}
```

`title` 和 `date` 字段是保留的[front matter 字段](https://gohugo.io/content-management/front-matter/#fields)，而 `params` 键下的字段是自定义字段。

使用 `Params` 方法访问自定义字段。要访问保留字段，请调用 `Page` 对象上的相应方法，如 [`Title`](https://gohugo.io/methods/page/title/) 或 [`Date`](https://gohugo.io/methods/page/date/)。参见[front matter 字段](https://gohugo.io/content-management/front-matter/#fields)列表，了解每个保留字段对应的方法。

自 [v0.169.0](https://github.com/gohugoio/hugo/releases/tag/v0.169.0) 起已弃用

用 `Params` 方法访问保留字段（如 `.Params.title`）已被弃用。请改用相应的方法，如 `.Title`。要访问 `summary` 字段，请调用 [`RawSummary`](https://gohugo.io/methods/page/rawsummary/) 方法。Hugo 并非在所有情况下都会记录弃用警告。

在需要时通过[链式](https://gohugo.io/quick-reference/glossary/#chain)[标识符](https://gohugo.io/quick-reference/glossary/#identifier)访问自定义字段：

```
{{ .Params.display_related }} → true
{{ .Params.author.email }} → jsmith@example.org
{{ .Params.author.name }} → John Smith
```

在上面的模板示例中，每个键都是有效的标识符。例如，没有任何键包含连字符。要访问不是有效标识符的键，请使用 [`index`](https://gohugo.io/functions/collections/indexfunction/) 函数：

```
{{ index .Params "key-with-hyphens" }} → must use index function
```
