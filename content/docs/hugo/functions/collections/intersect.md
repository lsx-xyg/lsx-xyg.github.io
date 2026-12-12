---
title: "collections.Intersect"
weight: 12
---

# collections.Intersect

返回两个给定切片的公共元素，顺序与第一个切片相同。

语法
:   collections.Intersect SLICE1 SLICE2

返回值
:   []any

别名
:   intersect

## 用法

`collections.Intersect` 函数返回两个给定切片的公共元素，顺序与第一个切片相同。返回的切片不含重复元素。

要把过滤条件按逻辑 `AND` 组合，可以把本函数与 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数搭配使用；要按逻辑 `OR` 组合，请使用 [`collections.Union`](https://gohugo.io/functions/collections/union/) 函数。

## 示例

```
{{ collections.Intersect (slice 1 2 3 4) (slice 4 3 5) }} → [3 4]
```

返回内容类型不是 `page` 或 `about`、或者已置顶，并且具有 `images` 参数的普通页面：

```
{{ $pages := where site.RegularPages "Type" "not in" (slice "page" "about") }}
{{ $pages = $pages | union (where site.RegularPages "Params.pinned" true) }}
{{ $pages = $pages | collections.Intersect (where site.RegularPages "Params.images" "!=" nil) }}
```
