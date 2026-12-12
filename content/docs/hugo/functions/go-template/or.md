---
title: "or"
weight: 11
---

# or

返回第一个真值；若所有参数都为假，则返回最后一个参数。

语法
:   or VALUE...

返回值
:   any

## 用法

`or` 函数返回第一个真值；若所有参数都为假，则返回最后一个参数。函数从左到右依次求值，一旦结果确定就停止。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、长度为 0 的数组、切片、映射和字符串，以及零值 `time.Time`。

其他一切值都为真。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

一个或多个参数为真时：

```
{{ or 0 1 2 }} → 1 (int)
{{ or false "a" 1 }} → a (string)
{{ or 0 true "a" }} → true (bool)
```

所有参数都为假时：

```
{{ or false "" 0 }} → 0 (int)
{{ or 0 "" false }} → false (bool)
```

在求值除零之前就停止：

```
{{ or true (div 1 0) }} → true (bool)
```
