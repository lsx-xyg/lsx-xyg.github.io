---
title: "strings.Trim"
weight: 26
---

# strings.Trim

返回给定字符串，删除 cutset 中指定的首尾字符。

语法
:   strings.Trim STRING CUTSET

返回值
:   string

别名
:   trim

## 用法

`strings.Trim` 函数返回给定字符串，删除 cutset 中指定的首尾字符。

## 示例

```
{{ strings.Trim "++foo--" "+-" }} → foo
```
