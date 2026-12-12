---
title: "collections.Seq"
weight: 20
---

# collections.Seq

返回整数切片，从 1 或给定值开始，按 1 或给定步长递增，直到给定值。

语法
:   collections.Seq LAST
:   collections.Seq FIRST LAST
:   collections.Seq FIRST INCREMENT LAST

返回值
:   []int

别名
:   seq

## 用法

`collections.Seq` 函数返回整数切片，从 1 或给定值开始，按 1 或给定步长递增，直到给定值。返回切片最多包含一百万个元素，否则函数报错。

## 参数

`FIRST`
:   （`int`）序列中的第一个整数。若 `LAST` 为正数，默认值为 `1`；若 `LAST` 为负数，默认值为 `-1`。

`INCREMENT`
:   （`int`）从当前整数得到下一个整数时增加的量。若 `LAST` 大于或等于 `FIRST`，默认值为 `1`，否则为 `-1`。若 `INCREMENT` 为零，或使序列远离 `LAST`，函数报错。

`LAST`
:   （`int`）序列结束的整数。若步长恰好到达 `LAST`，序列包含 `LAST`。若只指定 `LAST` 且其值为零，函数返回空切片。

## 示例

```
{{ collections.Seq 2 }} → [1 2]
{{ collections.Seq 0 2 }} → [0 1 2]
{{ collections.Seq -2 2 }} → [-2 -1 0 1 2]
{{ collections.Seq -2 2 2 }} → [-2 0 2]
```

倒计数：

```
{{ collections.Seq -2 }} → [-1 -2]
{{ collections.Seq 3 1 }} → [3 2 1]
{{ collections.Seq 10 -3 1 }} → [10 7 4 1]
```

遍历整数序列：

```
{{ $product := 1 }}
{{ range collections.Seq 4 }}
  {{ $product = mul $product . }}
{{ end }}
{{ $product }} → 24
```
