---
title: "strings.TrimPrefix"
weight: 28
---

# strings.TrimPrefix

返回给定字符串，从开头删除指定前缀。

语法
:   strings.TrimPrefix PREFIX STRING

返回值
:   string

## 用法

`strings.TrimPrefix` 函数返回给定字符串，从开头删除前缀。若 `STRING` 不以 `PREFIX` 开头，函数原样返回 `STRING`。

## 示例

```
{{ strings.TrimPrefix "a" "aabbaa" }} → abbaa
{{ strings.TrimPrefix "aa" "aabbaa" }} → bbaa
{{ strings.TrimPrefix "aaa" "aabbaa" }} → aabbaa
```
