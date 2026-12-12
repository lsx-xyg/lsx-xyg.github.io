---
title: "collections.Index"
weight: 11
---

# collections.Index

按指定键从给定切片或映射中返回元素或值。

语法
:   collections.Index SLICE|MAP KEY...

返回值
:   any

别名
:   index

## 用法

`collections.Index` 函数按指定键从给定切片或映射中返回元素或值。访问切片元素时使用整数索引，访问映射值时使用键。

访问嵌套值时，可以传入两个或更多键，也可以传入键的切片。每个被索引的项都必须是切片或映射。若映射键不存在，或切片索引越界，函数返回 `nil`。

当键存储在变量中，或键不是合法标识符（例如含连字符）时，请使用本函数访问值。

## 示例

```
{{ $s := slice "a" "b" "c" }}
{{ collections.Index $s 0 }} → a
{{ collections.Index $s 1 }} → b

{{ $m := dict "a" 100 "b" 200 }}
{{ collections.Index $m "b" }} → 200
```

用两个或更多键访问嵌套值：

```
{{ $m := dict "a" 100 "b" 200 "c" (slice 10 20 30) }}
{{ collections.Index $m "c" 1 }} → 20

{{ $m := dict "a" 100 "b" 200 "c" (dict "d" 10 "e" 20) }}
{{ collections.Index $m "c" "e" }} → 20
```

用键的切片访问嵌套值：

```
{{ $m := dict "a" 100 "b" 200 "c" (dict "d" 10 "e" 20) }}
{{ $s := slice "c" "e" }}
{{ collections.Index $m $s }} → 20
```

用存储在变量中的键访问值，等价于 `site.Params.foo`：

```
{{ $k := "foo" }}
{{ collections.Index site.Params $k }}
```
