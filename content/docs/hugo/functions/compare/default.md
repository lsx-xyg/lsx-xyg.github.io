---
title: "compare.Default"
weight: 2
---

# compare.Default

第二个参数已设置时返回它，否则返回第一个参数。

语法
:   compare.Default DEFAULT INPUT

返回值
:   any

别名
:   default

## 用法

`compare.Default` 函数第二个参数已设置时返回它，否则返回第一个参数。

当第二个参数是布尔值 `false` 时，`compare.Default` 函数返回 `false`，其他所有*假值*都被视为未设置。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、任何长度为 0 的数组、切片、映射或字符串，以及零值 `time.Time`。

除此之外的值都是真值。

若要按真假性设置默认值，请改用 [`or`](https://gohugo.io/functions/go-template/or/) 运算符。

## 示例

第二个参数已设置时，函数返回它：

```
{{ 1             | compare.Default 42 }} → 1
{{ "foo"         | compare.Default 42 }} → foo
{{ dict "k" "v"  | compare.Default 42 }} → map[k:v]
{{ slice "a" "b" | compare.Default 42 }} → [a b]
{{ true          | compare.Default 42 }} → true

<!-- As noted above, the boolean "false" is considered set -->
{{ false         | compare.Default 42 }} → false
```

第二个参数未设置时：

```
{{ 0     | compare.Default 42 }} → 42
{{ ""    | compare.Default 42 }} → 42
{{ dict  | compare.Default 42 }} → 42
{{ slice | compare.Default 42 }} → 42
```
