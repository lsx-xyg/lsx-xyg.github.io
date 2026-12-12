---
title: "collections.Append"
weight: 2
---

# collections.Append

把一个或多个元素或另一个切片的元素追加到给定切片末尾，返回新切片。

语法
:   collections.Append ELEMENT [ELEMENT...] SLICE
:   collections.Append ELEMENTS SLICE

返回值
:   []any

别名
:   append

## 用法

`collections.Append` 函数把一个或多个元素或另一个切片的元素追加到给定切片末尾，返回新切片。给定切片 `SLICE` 始终是最后一个参数，因此函数可以用于[链式管道](https://gohugo.io/quick-reference/glossary/#chained-pipeline)。

若 `SLICE` 之前唯一的参数是切片 `ELEMENTS`，函数会把 `ELEMENTS` 的每个元素追加到 `SLICE` 末尾。追加空切片时 `SLICE` 保持不变。在下列情况下，函数把整个切片作为单个元素追加：

- `SLICE` 本身是切片的切片。
- 在 `SLICE` 之前传入了多个参数。

可以追加任意数据类型的元素，包括页面。

## 示例

```
{{ $s := slice "a" "b" }}
{{ $s }} → [a b]

{{ $s = $s | collections.Append "c" }}
{{ $s }} → [a b c]
```

追加两个元素：

```
{{ $s := slice "a" "b" }}
{{ $s = $s | collections.Append "c" "d" }}
{{ $s }} → [a b c d]
```

追加另一个切片的元素，结果与上一个示例相同：

```
{{ $s := slice "a" "b" }}
{{ $s = $s | collections.Append (slice "c" "d") }}
{{ $s }} → [a b c d]
```

从空切片开始：

```
{{ $s := slice }}
{{ $s }} → []

{{ $s = $s | collections.Append "a" }}
{{ $s }} → [a]

{{ $s = $s | collections.Append "b" "c" }}
{{ $s }} → [a b c]

{{ $s = $s | collections.Append (slice "d" "e") }}
{{ $s }} → [a b c d e]
```

追加空切片：

```
{{ $s := slice "a" "b" }}
{{ $s = $s | collections.Append slice }}
{{ $s }} → [a b]
```

把切片追加到切片的切片中：

```
{{ $s := slice (slice "a" "b") }}
{{ $s }} → [[a b]]

{{ $s = $s | collections.Append (slice "c" "d") }}
{{ $s }} → [[a b] [c d]]
```

从空切片开始创建切片的切片：

```
{{ $s := slice }}
{{ $s = $s | collections.Append (slice (slice "a" "b")) }}
{{ $s }} → [[a b]]

{{ $s = $s | collections.Append (slice "c" "d") }}
{{ $s }} → [[a b] [c d]]
```

先渲染最近两篇新闻稿的链接，再渲染最近四篇文章的链接：

```
{{ $p := where site.RegularPages "Type" "press-releases" | first 2 }}
{{ $p = $p | collections.Append (where site.RegularPages "Type" "articles" | first 4) }}

{{ with $p }}
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```
