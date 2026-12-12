---
title: "相关内容"
weight: 8
---

# 相关内容

在"另请参见"（See Also）部分列出相关内容。

Hugo 根据 front matter 参数使用一组因素来识别页面的相关内容。可以调整这些因素，得到期望的索引和参数集合。

## 列出相关内容

要列出最多 5 个相关页面（共享相同的 `date` 或 `keyword` 参数），可引入类似下面这样的 *partial* 模板：

layouts/\_partials/related.html

```
{{ with site.RegularPages.Related . | first 5 }}
  <p>Related content:</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

`Related` 方法接受一个参数，可以是 `Page` 或选项映射。选项映射有以下选项：

`indices`
:   （`slice`）要搜索的索引。

`document`
:   （`page`）要为其查找相关内容的页面。指定选项映射时必需。

`namedSlices`
:   （`slice`）要搜索的关键词，用 [`keyVals`](https://gohugo.io/functions/collections/keyvals/) 函数表示为 `KeyValues` 的切片。

`fragments`
:   （`slice`）一个特殊关键词列表，用于配置为 "fragments" 类型的索引。它将匹配文档的[片段](https://gohugo.io/quick-reference/glossary/#fragment)标识符。

一个使用上述所有选项的虚构示例：

```
{{ $page := . }}
{{ $opts := dict
  "indices" (slice "tags" "keywords")
  "document" $page
  "namedSlices" (slice (keyVals "tags" "hugo" "rocks") (keyVals "date" $page.Date))
  "fragments" (slice "heading-1" "heading-2")
}}
```

## 索引内容标题

Hugo 可以索引你内容中的标题，并用它来查找相关内容。可通过在 `related` 配置中添加一个 `fragments` 类型的索引来启用此功能：

hugo.yaml

```
related:
  includeNewer: true
  indices:
  - applyFilter: true
    name: fragmentrefs
    type: fragments
    weight: 80
  threshold: 20
  toLower: false
```

hugo.toml

```
[related]
  includeNewer = true
  threshold = 20
  toLower = false
  [[related.indices]]
    applyFilter = true
    name = 'fragmentrefs'
    type = 'fragments'
    weight = 80
```

hugo.json

```
{
   "related": {
      "includeNewer": true,
      "indices": [
         {
            "applyFilter": true,
            "name": "fragmentrefs",
            "type": "fragments",
            "weight": 80
         }
      ],
      "threshold": 20,
      "toLower": false
   }
}
```

- `name` 映射到一个可选的 front matter 切片属性，可用于从页面级链接到片段/标题级。
- 如果启用了 `applyFilter`，结果中每个页面上的 `.HeadingsFiltered` 将反映过滤后的标题。如果你想在相关内容列表中显示标题，这很有用：

```
{{ $related := site.RegularPages.Related . | first 5 }}
{{ with $related }}
  <h2>See Also</h2>
  <ul>
    {{ range $i, $p := . }}
      <li>
        <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
        {{ with .HeadingsFiltered }}
          <ul>
            {{ range . }}
              {{ $link := printf "%s#%s" $p.RelPermalink .ID | safeURL }}
              <li>
                <a href="{{ $link }}">{{ .Title }}</a>
              </li>
            {{ end }}
          </ul>
        {{ end }}
      </li>
    {{ end }}
  </ul>
{{ end }}
```

## 配置

参见[配置相关内容](https://gohugo.io/configuration/related-content/)。
