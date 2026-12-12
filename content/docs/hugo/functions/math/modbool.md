---
title: "math.ModBool"
weight: 17
---

# math.ModBool

报告两个整数的模是否等于 0。

语法
:   math.ModBool VALUE1 VALUE2

返回值
:   bool

别名
:   modBool

## 用法

`math.ModBool` 函数报告两个整数的模是否等于 `0`。可用本函数判断 `VALUE1` 能否被 `VALUE2` 整除。函数在除法前先把两个值转换为整数，去掉小数部分；若 `VALUE2` 为 `0`，函数报错。

## 示例

```
{{ math.ModBool 15 3 }} → true
{{ math.ModBool 15 4 }} → false
```
