---
title: "strings.Contains"
weight: 2
---

# strings.Contains

报告给定字符串是否包含给定子串。

语法
:   strings.Contains STRING SUBSTRING

返回值
:   bool

## 用法

`strings.Contains` 函数报告给定字符串是否包含给定子串。此检查区分大小写。

## 示例

```
{{ strings.Contains "Hugo" "go" }} → true
{{ strings.Contains "Hugo" "Go" }} → false
```
