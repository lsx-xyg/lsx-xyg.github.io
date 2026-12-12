---
title: "Related"
---

# Related

返回与给定页面相关的页面集合。

语法
:   PAGES.Related PAGE
:   PAGES.Related OPTIONS

返回值
:   page.Pages

基于 front matter，Hugo 使用多个因素识别与给定页面相关的内容。使用默认的[相关内容配置](https://gohugo.io/configuration/related-content/)，或把结果调整到所需的索引和参数。参见[详情](https://gohugo.io/content-management/related-content/)。

## 用法

传给 `Related` 方法的参数可以是 `Page` 或 options map。例如，传入当前页面：

layouts/page.html

```
{{ with site.RegularPages.Related . | first 5 }}
  <p>Related pages:</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

传入一个 options map：

layouts/page.html

```
{{ $opts := dict
  "document" .
  "indices" (slice "tags" "keywords")
}}
{{ with site.RegularPages.Related $opts | first 5 }}
  <p>Related pages:</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

## 选项

`indices`
:   (`slice`) 要搜索的索引。

`document`
:   (`page`) 要为其查找相关内容的页面。指定 options map 时必填。

`namedSlices`
:   (`slice`) 要搜索的关键词，用 [`keyVals`](https://gohugo.io/functions/collections/keyvals/) 函数表示为 `KeyValues` 切片。

`fragments`
:   (`slice`) 一个特殊关键词列表，用于配置为 “fragments” 类型的索引。它将匹配文档的[片段](https://gohugo.io/quick-reference/glossary/#fragment)标识符。

一个综合以上全部的刻意构造示例：

```
{{ $page := . }}
{{ $opts := dict
  "indices" (slice "tags" "keywords")
  "document" $page
  "namedSlices" (slice (keyVals "tags" "hugo" "rocks") (keyVals "date" $page.Date))
  "fragments" (slice "heading-1" "heading-2")
}}
```
