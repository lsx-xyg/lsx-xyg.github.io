---
title: "strings.Chomp"
weight: 1
---

# strings.Chomp

返回给定字符串，删除末尾所有换行符与回车符。

语法
:   strings.Chomp STRING

返回值
:   any

别名
:   chomp

## 用法

`strings.Chomp` 函数返回给定字符串，删除末尾所有换行符与回车符。若 `STRING` 的类型为 `template.HTML`，函数返回 `template.HTML`，否则返回 `string`。

## 示例

```
{{ strings.Chomp "foo\n" }} → foo
{{ strings.Chomp "foo\n\n" }} → foo

{{ strings.Chomp "foo\r\n" }} → foo
{{ strings.Chomp "foo\r\n\r\n" }} → foo
```
