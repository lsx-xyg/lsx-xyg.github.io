---
title: "math.Floor"
weight: 11
---

# math.Floor

返回小于或等于给定数字的最大整数值

语法
:   math.Floor VALUE

返回值
:   float64

## 用法

`math.Floor` 函数返回小于或等于给定数字的最大整数值。

## 示例

```
{{ math.Floor 1.9 }} → 1
```

传入负数：

```
{{ math.Floor -1.9 }} → -2
```
