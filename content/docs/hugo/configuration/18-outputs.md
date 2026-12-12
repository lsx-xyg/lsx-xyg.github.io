---
title: "输出"
weight: 18
---

# 配置输出

配置每种页面类型要渲染的输出格式。

*输出格式*（output format）是一组设置，定义 Hugo 在构建期间如何渲染文件。例如，`html`、`json` 和 `rss` 是内置输出格式。你可以创建多个输出格式，并基于[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)控制它们的生成，或者为特定页面启用一个或多个输出格式。

在[配置输出格式](https://gohugo.io/configuration/output-formats/)一节了解更多关于创建和配置输出格式的内容。

## 每种页面类型的输出

以下默认配置决定为每种页面类型生成哪些输出格式：

hugo.

yaml

toml

json

```
outputs:
  home:
  - html
  - rss
  page:
  - html
  rss:
  - rss
  section:
  - html
  - rss
  taxonomy:
  - html
  - rss
  term:
  - html
  - rss
```

```
[outputs]
  home = ['html', 'rss']
  page = ['html']
  rss = ['rss']
  section = ['html', 'rss']
  taxonomy = ['html', 'rss']
  term = ['html', 'rss']
```

```
{
   "outputs": {
      "home": [
         "html",
         "rss"
      ],
      "page": [
         "html"
      ],
      "rss": [
         "rss"
      ],
      "section": [
         "html",
         "rss"
      ],
      "taxonomy": [
         "html",
         "rss"
      ],
      "term": [
         "html",
         "rss"
      ]
   }
}
```

要为 `home` 页面类型渲染内置的 `json` 输出格式，假设你已经创建了必要的模板，请在配置中添加：

hugo.

yaml

toml

json

```
outputs:
  home:
  - html
  - rss
  - json
```

```
[outputs]
  home = ['html', 'rss', 'json']
```

```
{
   "outputs": {
      "home": [
         "html",
         "rss",
         "json"
      ]
   }
}
```

注意，本例中我们只指定了 `home` 页面类型。除非你打算修改其他页面类型的默认输出格式，否则不需要为它们添加条目。

上面数组中输出格式的顺序很重要。第一个元素将成为该页面类型的[主输出格式](https://gohugo.io/quick-reference/glossary/#primary-output-format)，在大多数情况下应该是如图所示的 `html`。

主输出格式决定 `Page` 对象上 [`Permalink`](https://gohugo.io/methods/page/permalink/) 和 [`RelPermalink`](https://gohugo.io/methods/page/relpermalink/) 方法的返回值。对于 [`permalinkable`](https://gohugo.io/configuration/output-formats/#permalinkable) 设为 `true` 的输出格式（如 `html` 和 `amp`），无论其在列表中的位置如何，这些方法都返回该格式自己的 URL。

详情参见[链接到输出格式](https://gohugo.io/configuration/output-formats/#link-to-output-formats)一节。

## 每页的输出

用页面 front matter 中的 `outputs` 字段为页面的渲染添加输出格式。例如，要在某个特定页面渲染的输出格式中包含 `json`：

content/example.md

yaml

toml

json

```
---
outputs:
- json
title: Example
---
```

```
+++
outputs = ['json']
title = 'Example'
+++
```

```
{
   "outputs": [
      "json"
   ],
   "title": "Example"
}
```

在默认配置下，Hugo 会为该页面同时渲染 `html` 和 `json` 输出格式。`outputs` 字段是追加到项目已配置的输出格式上，而不是替换它们。
