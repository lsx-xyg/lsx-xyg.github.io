---
title: "strings.TrimSuffix"
weight: 31
---

# strings.TrimSuffix

返回给定字符串，从结尾删除指定后缀。

语法
:   strings.TrimSuffix SUFFIX STRING

返回值
:   string

## 用法

`strings.TrimSuffix` 函数返回给定字符串，从结尾删除后缀。若 `STRING` 不以 `SUFFIX` 结尾，函数原样返回 `STRING`。

## 示例

```
{{ strings.TrimSuffix "a" "aabbaa" }} → aabba
{{ strings.TrimSuffix "aa" "aabbaa" }} → aabb
{{ strings.TrimSuffix "aaa" "aabbaa" }} → aabbaa
```
