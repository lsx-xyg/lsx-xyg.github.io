---
title: "strings.ContainsAny"
weight: 3
---

# strings.ContainsAny

报告给定字符串是否包含给定字符集中的任意字符。

语法
:   strings.ContainsAny STRING SET

返回值
:   bool

## 用法

`strings.ContainsAny` 函数报告给定字符串是否包含给定字符集中的任意字符。此检查区分大小写。

## 示例

```
{{ strings.ContainsAny "Hugo" "gm" }} → true
{{ strings.ContainsAny "Hugo" "Gm" }} → false
```
