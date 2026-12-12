---
title: "collections.Union"
weight: 25
---

# collections.Union

返回两个给定切片中的唯一元素。

语法
:   collections.Union SLICE1 SLICE2

返回值
:   []any

别名
:   union

## 用法

`collections.Union` 函数返回两个给定切片中的唯一元素。返回切片先包含第一个切片的元素，再包含第二个切片中未出现在第一个切片里的元素。若任意一个参数为 `nil`，函数返回另一个参数中的唯一元素。

要把过滤条件按逻辑 `OR` 组合，可以把本函数与 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数搭配使用；要按逻辑 `AND` 组合，请使用 [`collections.Intersect`](https://gohugo.io/functions/collections/intersect/) 函数。

## 示例

```
{{ collections.Union (slice 1 2 3) (slice 3 4 5) }} → [1 2 3 4 5]
{{ collections.Union (slice 1 2 3) nil }}           → [1 2 3]
{{ collections.Union nil (slice 1 2 3) }}           → [1 2 3]
{{ collections.Union nil nil }}                     → []
```

返回内容类型不是 `page` 或 `about`、或者已置顶，并且具有 `images` 参数的普通页面：

```
{{ $pages := where site.RegularPages "Type" "not in" (slice "page" "about") }}
{{ $pages = $pages | collections.Union (where site.RegularPages "Params.pinned" true) }}
{{ $pages = $pages | intersect (where site.RegularPages "Params.images" "!=" nil) }}
```
