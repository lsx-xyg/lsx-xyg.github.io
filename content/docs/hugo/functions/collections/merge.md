---
title: "collections.Merge"
weight: 16
---

# collections.Merge

合并两个或更多给定映射，返回新映射。

语法
:   collections.Merge MAP MAP...

返回值
:   map[string]any

别名
:   merge

## 用法

`collections.Merge` 函数合并两个或更多给定映射，返回新映射。函数从左到右合并映射。若键已存在，函数更新其值；若键不存在，函数插入该键及其值。

函数会在每一层合并嵌套映射，但不合并切片。后一个映射中的切片会替换前一个映射中的切片。要合并切片，请使用 [`collections.Append`](https://gohugo.io/functions/collections/append/) 函数。

函数匹配键时不区分大小写。

## 示例

这些示例使用以下映射定义：

```
{{ $m1 := dict "x" "foo" }}
{{ $m2 := dict "x" "bar" "y" "wibble" }}
{{ $m3 := dict "x" "baz" "y" "wobble" "z" (dict "a" "huey") }}
```

按 `$m1`、`$m2`、`$m3` 的顺序合并：

```
{{ $merged := collections.Merge $m1 $m2 $m3 }}

{{ $merged.x }}   → baz
{{ $merged.y }}   → wobble
{{ $merged.z.a }} → huey
```

按 `$m3`、`$m2`、`$m1` 的顺序合并：

```
{{ $merged := collections.Merge $m3 $m2 $m1 }}

{{ $merged.x }}   → foo
{{ $merged.y }}   → wibble
{{ $merged.z.a }} → huey
```

按 `$m2`、`$m3`、`$m1` 的顺序合并：

```
{{ $merged := collections.Merge $m2 $m3 $m1 }}

{{ $merged.x }}   → foo
{{ $merged.y }}   → wobble
{{ $merged.z.a }} → huey
```

按 `$m1`、`$m3`、`$m2` 的顺序合并：

```
{{ $merged := collections.Merge $m1 $m3 $m2 }}

{{ $merged.x }}   → bar
{{ $merged.y }}   → wibble
{{ $merged.z.a }} → huey
```

合并嵌套映射与切片：

```
{{ $m1 := dict "a" (dict "b" 1 "c" 1) "s" (slice 1 2) }}
{{ $m2 := dict "a" (dict "b" 2) "s" (slice 3) }}
{{ collections.Merge $m1 $m2 }} → map[a:map[b:2 c:1] s:[3]]
```
