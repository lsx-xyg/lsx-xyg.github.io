---
title: "strings.SliceString"
weight: 20
---

# strings.SliceString

返回给定字符串的子串，从起始位置开始，到结束位置之前结束。

语法
:   strings.SliceString STRING [START] [END]

返回值
:   string

别名
:   slicestr

## 用法

`strings.SliceString` 函数返回给定字符串的子串，从起始位置开始，到结束位置之前结束。`START` 与 `END` 位置从 0 开始计数，`0` 表示字符串的第一个字符。省略 `START` 时子串从位置 `0` 开始；省略 `END` 时子串直到最后一个字符之后。

`START` 与 `END` 参数表示半开[区间](https://gohugo.io/quick-reference/glossary/#interval)的两个端点，初次接触可能不太容易理解。你可能觉得 [`strings.Substr`](https://gohugo.io/functions/strings/substr/) 函数更好懂。

## 示例

```
{{ strings.SliceString "BatMan" }} → BatMan
{{ strings.SliceString "BatMan" 3 }} → Man
{{ strings.SliceString "BatMan" 0 3 }} → Bat
```
