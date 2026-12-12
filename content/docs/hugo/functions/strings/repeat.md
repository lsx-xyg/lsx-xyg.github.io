---
title: "strings.Repeat"
weight: 15
---

# strings.Repeat

返回给定字符串重复给定次数的结果。

语法
:   strings.Repeat COUNT STRING

返回值
:   string

## 用法

`strings.Repeat` 函数返回 `STRING` 重复 `COUNT` 次的结果。若 `COUNT` 为负数，函数报错。

## 示例

```
{{ strings.Repeat 3 "yo" }} → yoyoyo
```
