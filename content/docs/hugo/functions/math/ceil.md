---
title: "math.Ceil"
weight: 7
---

# math.Ceil

返回大于或等于给定数字的最小整数值

语法
:   math.Ceil VALUE

返回值
:   float64

## 用法

`math.Ceil` 函数返回大于或等于给定数字的最小整数值。

## 示例

```
{{ math.Ceil 2.1 }} → 3
```

传入负数：

```
{{ math.Ceil -2.1 }} → -2
```
