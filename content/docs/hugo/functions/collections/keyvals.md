---
title: "collections.KeyVals"
weight: 14
---

# collections.KeyVals

把给定键与值配对，返回 KeyValues 对象。

语法
:   collections.KeyVals KEY VALUE...

返回值
:   types.KeyValues

别名
:   keyVals

## 用法

`collections.KeyVals` 函数把给定键与值配对，返回 `KeyValues` 对象。可以用本函数设置 `Pages` 对象的 [`Related`](https://gohugo.io/methods/pages/related/) 方法的 `namedSlices` 选项，该方法返回[相关内容](https://gohugo.io/content-management/related-content/)。

可以在 `KeyValues` 对象上使用这些方法：

`Key`
:   （`any`）返回键。

`Values`
:   （`[]any`）返回值。

## 示例

```
{{ $kv := collections.KeyVals "foo" "a" "b" "c" }}
{{ $kv.Key }} → foo
{{ $kv.Values }} → [a b c]
```

设置 `Related` 方法的 `namedSlices` 选项：

```
{{ $opts := dict
  "document" .
  "indices" (slice "tags" "keywords")
  "namedSlices" (slice (collections.KeyVals "tags" "hugo" "rocks"))
}}
{{ range site.RegularPages.Related $opts | first 5 }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```
