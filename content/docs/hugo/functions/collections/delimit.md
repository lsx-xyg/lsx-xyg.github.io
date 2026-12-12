---
title: "collections.Delimit"
weight: 6
---

# collections.Delimit

用分隔符连接给定切片或映射中的值，返回字符串。

语法
:   collections.Delimit SLICE|MAP DELIMITER [LAST]

返回值
:   string

别名
:   delimit

## 用法

`collections.Delimit` 函数用分隔符连接给定切片或映射中的值，返回字符串。若提供可选的 `LAST` 参数，函数会在最后两个值之间使用它，而不是 `DELIMITER`。

传入映射时，函数先按键排序，再连接各值。

## 示例

```
{{ $s := slice "b" "a" "c" }}
{{ collections.Delimit $s ", " }} → b, a, c
{{ collections.Delimit $s ", " " and " }} → b, a and c
```

传入映射：

```
{{ $m := dict "b" 2 "a" 1 "c" 3 }}
{{ collections.Delimit $m ", " }} → 1, 2, 3
{{ collections.Delimit $m ", " " and " }} → 1, 2 and 3
```
