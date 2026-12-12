---
title: "strings.HasPrefix"
weight: 13
---

# strings.HasPrefix

报告给定字符串是否以给定前缀开头。

语法
:   strings.HasPrefix STRING PREFIX

返回值
:   bool

别名
:   hasPrefix

## 用法

`strings.HasPrefix` 函数报告给定字符串是否以给定前缀开头。

## 示例

```
{{ strings.HasPrefix "Hugo" "Hu" }} → true
```
