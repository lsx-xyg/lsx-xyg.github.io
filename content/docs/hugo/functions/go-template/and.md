---
title: "and"
weight: 1
---

# and

返回第一个假值；若所有参数都为真，则返回最后一个参数。

语法
:   and VALUE...

返回值
:   any

## 用法

`and` 函数返回第一个假值；若所有参数都为真，则返回最后一个参数。函数从左到右依次求值，一旦结果确定就停止。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、长度为 0 的数组、切片、映射和字符串，以及零值 `time.Time`。

其他一切值都为真。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

一个或多个参数为假时：

```
{{ and 1 0 "" }} → 0 (int)
{{ and 1 false 0 }} → false (bool)
```

所有参数都为真时：

```
{{ and 1 2 3 }} → 3 (int)
{{ and "a" "b" "c" }} → c (string)
{{ and "a" 1 true }} → true (bool)
```

在求值除零之前就停止：

```
{{ and false (div 1 0) }} → false (bool)
```
