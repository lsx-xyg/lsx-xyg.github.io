---
title: "math.Mod"
weight: 16
---

# math.Mod

返回两个整数的模。

语法
:   math.Mod VALUE1 VALUE2

返回值
:   int64

别名
:   mod

## 用法

`math.Mod` 函数返回两个整数的模，即 `VALUE1` 除以 `VALUE2` 后的余数。结果与 `VALUE1` 同号。函数在除法前先把两个值转换为整数，去掉小数部分；若 `VALUE2` 为 `0`，函数报错。

## 示例

```
{{ math.Mod 15 3 }} → 0
{{ math.Mod 15 4 }} → 3
```

传入负数：

```
{{ math.Mod -15 4 }} → -3
```
