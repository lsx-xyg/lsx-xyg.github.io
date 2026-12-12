---
title: "strings.Count"
weight: 5
---

# strings.Count

返回给定子串在给定字符串中不重叠出现的次数。

语法
:   strings.Count SUBSTR STRING

返回值
:   int

## 用法

`strings.Count` 函数返回 `SUBSTR` 在 `STRING` 中不重叠出现的次数。若 `SUBSTR` 为空字符串，函数返回 `STRING` 中 Unicode [码点](https://gohugo.io/quick-reference/glossary/#code-point)数加 1。

## 示例

```
{{ "aaabaab" | strings.Count "a" }} → 5
{{ "aaabaab" | strings.Count "aa" }} → 2
{{ "aaabaab" | strings.Count "aaa" }} → 1
{{ "aaabaab" | strings.Count "" }} → 8
```
