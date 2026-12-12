---
title: "SearchClient"
---

# SearchClient

返回当前站点内嵌的 JavaScript 搜索客户端资源；未启用搜索时返回 nil。

语法
:   SITE.SearchClient

返回值
:   resource.Resource

[v0.172.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.172.0)

## 用法

`Site` 对象上的 `SearchClient` 方法返回当前站点内置的 JavaScript 搜索客户端[资源](https://gohugo.io/quick-reference/glossary/#resource)，若[搜索](https://gohugo.io/configuration/search/)被禁用则返回 `nil`。

内置搜索处于实验阶段。该功能会保留，但配置设置和 JavaScript 客户端 API 在稳定前可能会变化。

每个站点都会获得一个 ES 模块，该模块预配置了对应站点的语言词干分析器和搜索索引路径。当你调用模块的 `RelPermalink` 或 `Permalink` 方法时，Hugo 会延迟发布该模块，你可以用[资源流水线](https://gohugo.io/quick-reference/glossary/#asset-pipeline)函数（如 `resources.Minify` 和 `resources.Fingerprint`）对它进行变换。

该模块导出一个 `createSearch` 函数，返回一个具有以下方法的客户端对象：

`init`
:   为当前站点加载 `meta.json`。如需，`search` 也会初始化客户端。

`search`
:   对索引执行查询并返回一个 promise，解析为一个具有 `total` 和 `results` 属性的对象。接受查询字符串和可选的 options 对象（`limit`、`offset`、`filters` 和 `groupByPage`）。

`filters`
:   返回一个 promise，当配置了 `facets` 时解析为可用的分面值和文档计数。

## 示例

此示例把当前站点的搜索客户端 URL 暴露在一个 HTML 元素上，让单个共享的 JavaScript 包在运行时加载匹配语言的客户端：

layouts/\_partials/search.html

```
{{ with site.SearchClient }}
  {{ $client := . }}
  {{ if not hugo.IsDevelopment }}
    {{ $client = $client | minify | fingerprint }}
  {{ end }}
  <input type="search" data-search-client="{{ $client.RelPermalink }}" placeholder="Search">
{{ end }}
```

用动态 `import()` 语句按需加载客户端：

assets/js/main.js

```
const input = document.querySelector('[data-search-client]');
if (input) {
  const { createSearch } = await import(input.dataset.searchClient);
  const client = createSearch();
  const { results } = await client.search('shortcodes', { limit: 10 });
}
```

本文档站的搜索使用 Hugo 内置搜索。你可以在页眉中试用，或查看[使用 Alpine.js 的 Hugo 文档搜索实现](https://github.com/gohugoio/hugoDocs/blob/master/assets/js/alpinejs/data/search.js)作为可运行的示例。
