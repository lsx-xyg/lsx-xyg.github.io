---
title: "cast.ToFloat"
weight: 1
---

# cast.ToFloat

把给定值转换为十进制浮点数（基 10）。

语法
:   cast.ToFloat INPUT

返回值
:   float64

别名
:   float

## 用法

`cast.ToFloat` 函数把给定值转换为十进制浮点数（基 10）。

可以传入二进制、八进制或十六进制写法的数字，但不能传入这类数字的字符串表示。函数按十进制读取字符串，忽略前导零；若字符串含二进制、八进制或十六进制前缀，函数报错。

若输入为 `nil` 或空字符串，函数返回 `0`。

## 示例

```
{{ cast.ToFloat 11 }} → 11 (float64)
{{ cast.ToFloat "11" }} → 11 (float64)

{{ cast.ToFloat 11.1 }} → 11.1 (float64)
{{ cast.ToFloat "11.1" }} → 11.1 (float64)

{{ cast.ToFloat 11.9 }} → 11.9 (float64)
{{ cast.ToFloat "11.9" }} → 11.9 (float64)
```

二进制（基 2）输入：

```
{{ cast.ToFloat 0b11 }} → 3 (float64)
```

八进制（基 8）输入：

```
{{ cast.ToFloat 011 }} → 9 (float64)
{{ cast.ToFloat 0o11 }} → 9 (float64)
```

十六进制（基 16）输入：

```
{{ cast.ToFloat 0x11 }} → 17 (float64)
```

带前导零的字符串：

```
{{ cast.ToFloat "011" }} → 11 (float64)
```

`nil` 或空字符串输入：

```
{{ cast.ToFloat nil }} → 0 (float64)
{{ cast.ToFloat "" }} → 0 (float64)
```
