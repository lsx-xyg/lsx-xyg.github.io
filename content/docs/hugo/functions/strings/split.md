---
title: "strings.Split"
weight: 21
---

# strings.Split

按分隔符拆分给定字符串，返回字符串切片。

语法
:   strings.Split STRING DELIM

返回值
:   []string

别名
:   split

## 用法

`strings.Split` 函数按分隔符拆分给定字符串，返回字符串切片。若 `DELIM` 为空字符串，函数在 `STRING` 的每个字符之后拆分。

`strings.Split` 函数的作用与 [`collections.Delimit`](https://gohugo.io/functions/collections/delimit/) 函数相反：`strings.Split` 把字符串变成切片，`collections.Delimit` 把切片变成字符串。

## 示例

```
{{ strings.Split "tag1,tag2,tag3" "," }} → [tag1 tag2 tag3]
{{ strings.Split "abc" "" }} → [a b c]
```
