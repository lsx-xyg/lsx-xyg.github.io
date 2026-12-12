---
title: "collections.Apply"
weight: 3
---

# collections.Apply

使用指定函数和参数转换给定切片中的每个元素，返回新切片。

语法
:   collections.Apply SLICE FUNCTION PARAM...

返回值
:   []any

别名
:   apply

## 用法

`collections.Apply` 函数使用指定函数和参数转换给定切片中的每个元素，返回新切片。Hugo 会对每个元素调用一次该函数，并把 `PARAM` 作为参数传入。

无论所应用函数返回何种数据类型，返回的切片始终为 `[]any` 类型。

## 参数

`SLICE`
:   （`slice`）要转换的切片。

`FUNCTION`
:   （`string`）要应用的函数名称，例如 `strings.ToUpper`。也可以使用函数别名，例如 `upper`。

`PARAM`
:   （`any`）传给函数的参数。用字符串 `"."` 表示当前元素。

## 示例

下面的示例使用 `"."` 把元素作为参数传入，依次对切片中的每个元素应用两个函数：

```
{{ $s := slice "hello" "world" }}

{{ $s = collections.Apply $s "strings.FirstUpper" "." }}
{{ $s }} → [Hello World]

{{ $s = collections.Apply $s "strings.Replace" "." "l" "_" }}
{{ $s }} → [He__o Wor_d]
```

使用函数别名：

```
{{ collections.Apply (slice "a" "b") "upper" "." }} → [A B]
```
