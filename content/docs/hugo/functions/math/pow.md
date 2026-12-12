---
title: "math.Pow"
weight: 20
---

# math.Pow

返回第一个数字的指定次幂，指数为第二个数字。

语法
:   math.Pow VALUE1 VALUE2

返回值
:   float64

别名
:   pow

## 用法

`math.Pow` 函数返回第一个数字的 `VALUE2` 次幂。

## 示例

```
{{ math.Pow 2 3 }} → 8
```

传入负数或小数指数：

```
{{ math.Pow 2 -1 }} → 0.5
{{ math.Pow 4 0.5 }} → 2
```
