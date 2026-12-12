---
title: "RSS 模板"
weight: 6
---

# RSS 模板

使用内置 RSS 模板，或创建你自己的模板。

## 配置

默认情况下，当你构建项目时，Hugo 会为 home、section、taxonomy 和 term 页面生成 RSS 订阅源。可在项目配置中控制订阅源的生成。例如，只为 home 和 section 页面生成订阅源，而不为 taxonomy 和 term 页面生成：

hugo.yaml

```
outputs:
  home:
  - html
  - rss
  section:
  - html
  - rss
  taxonomy:
  - html
  term:
  - html
```

hugo.toml

```
[outputs]
  home = ['html', 'rss']
  section = ['html', 'rss']
  taxonomy = ['html']
  term = ['html']
```

hugo.json

```
{
   "outputs": {
      "home": [
         "html",
         "rss"
      ],
      "section": [
         "html",
         "rss"
      ],
      "taxonomy": [
         "html"
      ],
      "term": [
         "html"
      ]
   }
}
```

要为所有[页面种类](https://gohugo.io/quick-reference/glossary/#page-kind)禁用订阅源生成：

hugo.yaml

```
disableKinds:
- rss
```

hugo.toml

```
disableKinds = ['rss']
```

hugo.json

```
{
   "disableKinds": [
      "rss"
   ]
}
```

默认情况下，每个订阅源中的条目数不受限制。要限制条目数，修改项目配置：

hugo.yaml

```
services:
  rss:
    limit: 42
```

hugo.toml

```
[services]
  [services.rss]
    limit = 42
```

hugo.json

```
{
   "services": {
      "rss": {
         "limit": 42
      }
   }
}
```

把 `limit` 设为 `-1` 可为每个订阅源生成无限数量的条目。

如果项目配置中存在以下值，内置 RSS 模板会渲染它们：

hugo.yaml

```
copyright: © 2023 ABC Widgets, Inc.
params:
  author:
    email: jdoe@example.org
    name: John Doe
```

hugo.toml

```
copyright = '© 2023 ABC Widgets, Inc.'
[params]
  [params.author]
    email = 'jdoe@example.org'
    name = 'John Doe'
```

hugo.json

```
{
   "copyright": "© 2023 ABC Widgets, Inc.",
   "params": {
      "author": {
         "email": "jdoe@example.org",
         "name": "John Doe"
      }
   }
}
```

## 引入订阅源引用

要在渲染页面的 `head` 元素中包含订阅源引用，可把下面这段放在模板的 `head` 元素内：

```
{{ with .OutputFormats.Get "rss" }}
  {{ printf `<link rel=%q type=%q href=%q title=%q>` .Rel .MediaType.Type .Permalink site.Title | safeHTML }}
{{ end }}
```

Hugo 将其渲染为：

```
<link rel="alternate" type="application/rss+xml" href="https://example.org/index.xml" title="ABC Widgets">
```

## 覆盖内置模板

通过创建一个或多个自己的模板来覆盖 Hugo 的[内置 RSS 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/rss.xml)。Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)选择 RSS 模板。要对所有订阅源使用一个模板，创建 `layouts/rss.xml`。要为 home、section、taxonomy 和 term 页面使用不同的模板，创建这些模板：

```
layouts/
├── home.rss.xml
├── section.rss.xml
├── taxonomy.rss.xml
└── term.rss.xml
```

RSS 模板在上下文中接收一个 `Page` 对象。
