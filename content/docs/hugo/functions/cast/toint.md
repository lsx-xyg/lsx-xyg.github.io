---
title: "cast.ToInt"
weight: 2
---

# cast.ToInt

把给定值转换为十进制整数（基 10）。

语法
:   cast.ToInt INPUT

返回值
:   int

别名
:   int

## 用法

`cast.ToInt` 函数把给定值转换为十进制整数（基 10）。转换浮点数时，函数去掉小数部分而非四舍五入。

可以传入二进制、八进制或十六进制写法的数字，也可以传入这类数字的字符串表示。

若输入为 `nil` 或空字符串，函数返回 `0`。

带前导零的值是八进制（基 8）。转换十进制（基 10）数字的字符串表示时，请先去掉前导零，做法见[示例](https://gohugo.io/functions/cast/toint/#examples)。

## 示例

```
{{ cast.ToInt 11 }} → 11 (int)
{{ cast.ToInt "11" }} → 11 (int)

{{ cast.ToInt 11.1 }} → 11 (int)
{{ cast.ToInt "11.1" }} → 11 (int)

{{ cast.ToInt 11.9 }} → 11 (int)
{{ cast.ToInt "11.9" }} → 11 (int)
```

二进制（基 2）输入：

```
{{ cast.ToInt 0b11 }} → 3 (int)
{{ cast.ToInt "0b11" }} → 3 (int)
```

八进制（基 8）输入：

```
{{ cast.ToInt 011 }} → 9 (int)
{{ cast.ToInt "011" }} → 9 (int)

{{ cast.ToInt 0o11 }} → 9 (int)
{{ cast.ToInt "0o11" }} → 9 (int)
```

十六进制（基 16）输入：

```
{{ cast.ToInt 0x11 }} → 17 (int)
{{ cast.ToInt "0x11" }} → 17 (int)
```

去掉十进制数字字符串的前导零：

```
{{ strings.TrimLeft "0" "0011" | cast.ToInt }} → 11 (int)
```

`nil` 或空字符串输入：

```
{{ cast.ToInt nil }} → 0 (int)
{{ cast.ToInt "" }} → 0 (int)
```
