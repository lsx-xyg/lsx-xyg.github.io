---
title: "math.Rand"
weight: 22
---

# math.Rand

返回半开区间 [0.0, 1.0) 内的伪随机数。

语法
:   math.Rand

返回值
:   float64

## 用法

`math.Rand` 函数返回半开[区间](https://gohugo.io/quick-reference/glossary/#interval) `[0.0, 1.0)` 内的伪随机数。可以把它与其他函数组合，在给定区间内生成随机整数或浮点数，见[示例](https://gohugo.io/functions/math/rand/#examples)。

## 示例

```
{{ math.Rand }} → 0.6312770459590062
```

闭区间 `[0, 5]` 内的随机整数：

```
{{ math.Rand | mul 6 | math.Floor }}
```

闭区间 `[1, 6]` 内的随机整数：

```
{{ math.Rand | mul 6 | math.Ceil }}
```

闭区间 `[0, 4.9]` 内的随机浮点数，保留一位小数：

```
{{ div (math.Rand | mul 50 | math.Floor) 10 }}
```

闭区间 `[0.1, 5.0]` 内的随机浮点数，保留一位小数：

```
{{ div (math.Rand | mul 50 | math.Ceil) 10 }}
```
