---
title: "math.Round"
weight: 23
---

# math.Round

返回最接近的整数，恰好相差 0.5 时远离零舍入

语法
:   math.Round VALUE

返回值
:   float64

## 用法

`math.Round` 函数返回最接近的整数，恰好相差 0.5 时远离零舍入。

## 示例

```
{{ math.Round 1.4 }} → 1
{{ math.Round 1.5 }} → 2
{{ math.Round 2.5 }} → 3
```

传入负数：

```
{{ math.Round -1.5 }} → -2
```
