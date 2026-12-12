---
title: "搜索"
weight: 26
---

# 配置搜索

配置 Hugo 内置的客户端搜索索引。

[v0.172.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.172.0)

Hugo 可以为项目中的每个[站点](https://gohugo.io/quick-reference/glossary/#site)生成静态的、分块的客户端搜索索引，并配以一个嵌入式 JavaScript 搜索客户端。

内置搜索处于实验阶段。该功能会长期保留，但配置设置和 JavaScript 客户端 API 在稳定之前可能会发生变化。

## 配置

以下是默认的搜索配置设置：

hugo.

yaml

toml

json

```
search:
  chunkSize: 81920
  enable: false
  excludes: null
  facets: null
  fields:
    content: 1
    description: 2
    keywords: 3
    summary: 2
    title: 5
  fragments: false
  includes: null
  outputFormat: html
  path: _search
  positions: true
```

```
[search]
  chunkSize = 81920
  enable = false
  fragments = false
  outputFormat = 'html'
  path = '_search'
  positions = true
  [search.fields]
    content = 1
    description = 2
    keywords = 3
    summary = 2
    title = 5
```

```
{
   "search": {
      "chunkSize": 81920,
      "enable": false,
      "excludes": null,
      "facets": null,
      "fields": {
         "content": 1,
         "description": 2,
         "keywords": 3,
         "summary": 2,
         "title": 5
      },
      "fragments": false,
      "includes": null,
      "outputFormat": "html",
      "path": "_search",
      "positions": true
   }
}
```

本文档站点的搜索使用 Hugo 内置搜索。你可以在页眉中试用它，或查看 [Hugo 文档搜索实现](https://github.com/gohugoio/hugoDocs/blob/master/assets/js/alpinejs/data/search.js)（一个使用 Alpine.js 的可运行示例）。

`chunkSize`
:   （`int`）每个倒排索引分块的目标原始 JSON 大小（字节）。当完整索引适合此限制时，Hugo 会把它内联到 `meta.json` 中。默认为 `81920`。

`enable`
:   （`bool`）是否生成搜索索引并启用 `Site` 对象上的 [`SearchClient`](https://gohugo.io/methods/site/searchclient/) 方法。默认为 `false`。

`excludes`
:   （`[]map`）一个[页面匹配器](https://gohugo.io/configuration/search/#page-matcher)切片，把匹配的页面排除在索引之外。排除优先于 `includes`。

`facets`
:   （`[]string`）一个分类法或页面参数名称的切片，作为可筛选的 facet 暴露在索引中。

`fields`
:   （`map`）页面字段名到排序权重的映射。支持的内置字段有 `title`、`linktitle`、`summary`、`description`、`keywords`、`content` 和 `headings`。其他键匹配页面参数。把某字段的权重设为 `0` 可省略它。

`fragments`
:   （`bool`）是否把渲染后的 HTML 内容在带锚点的标题（带 `id` 属性的 `h1` 到 `h6`）和带 `id` 属性的 `dt` 元素处拆分为子页面记录。默认为 `false`。

`includes`
:   （`[]map`）一个[页面匹配器](https://gohugo.io/configuration/search/#page-matcher)切片，选择要包含哪些页面。为空时，Hugo 索引 `page`、`section` 和 `home` 类型的页面。

`outputFormat`
:   （`string`）要索引的[规范输出格式](https://gohugo.io/quick-reference/glossary/#canonical-output-format)。默认为 `html`。

`path`
:   （`string`）在每个站点根目录下，Hugo 发布搜索索引文件和客户端模块的目录路径。默认为 `_search`。

`positions`
:   （`bool`）是否在索引中存储单词位置以支持短语搜索和邻近度排序。默认为 `true`。

## 页面匹配器

用 `includes` 和 `excludes` 选择 Hugo 要索引的页面。

*页面匹配器*按逻辑路径、页面类型、环境或站点筛选页面。可以用下列任意关键字的组合来指定筛选条件。

`environment`
:   （`string`）匹配构建[环境](https://gohugo.io/quick-reference/glossary/#environment)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{staging,production}`。

`kind`
:   （`string`）匹配[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{taxonomy,term}`。

`lang`
:   [v0.153.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   改用 [`sites`](https://gohugo.io/configuration/search/#sites) 设置。

`path`
:   （`string`）匹配页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{/books,/books/**}`。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）匹配任意[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)（包括语言、版本和角色）组合的[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)。

## 设置

在项目配置中启用搜索，并选择要索引的页面。此例启用片段索引并把索引限制为普通页面：

hugo.

yaml

toml

json

```
search:
  enable: true
  fragments: true
  includes:
  - kind: page
```

```
[search]
  enable = true
  fragments = true
  [[search.includes]]
    kind = 'page'
```

```
{
   "search": {
      "enable": true,
      "fragments": true,
      "includes": [
         {
            "kind": "page"
         }
      ]
   }
}
```

用 `Site` 对象上的 [`SearchClient`](https://gohugo.io/methods/site/searchclient/) 方法发布当前站点的嵌入式 ES 模块。在多语言项目中，每个站点都会获得自己的客户端模块，并预配置该站点的语言词干分析器和索引路径。不要将搜索客户端打包进你的主脚本或为每种语言构建单独的包，而是在运行时通过 HTML data 属性传递客户端 URL，并用动态 `import()` 语句加载它：

layouts/_partials/search.html

```
{{ with site.SearchClient }}
  {{ $client := . }}
  {{ if not hugo.IsDevelopment }}
    {{ $client = $client | minify | fingerprint }}
  {{ end }}
  <input type="search" data-search-client="{{ $client.RelPermalink }}" placeholder="Search">
{{ end }}
```

在你的共享 JavaScript 包中，当访问者与搜索输入框交互时按需导入客户端模块：

assets/js/main.js

```
const input = document.querySelector('[data-search-client]');
if (input) {
  let clientPromise;
  const getClient = () => {
    if (!clientPromise) {
      clientPromise = import(input.dataset.searchClient).then(async ({ createSearch }) => {
        const client = createSearch();
        await client.init();
        return client;
      });
    }
    return clientPromise;
  };

  input.addEventListener('focus', () => getClient(), { once: true });
  input.addEventListener('input', async () => {
    const client = await getClient();
    const { results } = await client.search(input.value, { limit: 20 });
    // Render results.
  });
}
```
