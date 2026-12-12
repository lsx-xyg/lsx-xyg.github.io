---
title: "strings.HasSuffix"
weight: 14
---

# strings.HasSuffix

报告给定字符串是否以给定后缀结尾。

语法
:   strings.HasSuffix STRING SUFFIX

返回值
:   bool

别名
:   hasSuffix

## 用法

`strings.HasSuffix` 函数报告给定字符串是否以给定后缀结尾。

## 示例

```
{{ strings.HasSuffix "Hugo" "go" }} → true
```
