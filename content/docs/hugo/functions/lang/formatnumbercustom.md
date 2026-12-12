---
title: "lang.FormatNumberCustom"
weight: 4
---

# lang.FormatNumberCustom

使用自定义的负号、小数分隔符和分组分隔符，返回数字在指定精度下的数值表示。

语法
:   lang.FormatNumberCustom PRECISION NUMBER [FORMAT] [DELIMITER]

返回值
:   string

## 用法

`lang.FormatNumberCustom` 函数返回 `NUMBER` 的数值表示，四舍五入到 `PRECISION` 位小数，并使用 `FORMAT` 中定义的负号、小数分隔符和分组分隔符。函数对恰好一半的值采用远离零的舍入方式，因此 `PRECISION` 为 `0` 时，`1.5` 变成 `2`，`-1.5` 变成 `-2`。

结果与当前语言和区域无关。要按当前语言和区域格式化数字，请改用 [`lang.FormatNumber`](https://gohugo.io/functions/lang/formatnumber/) 函数。

## 参数

`PRECISION`
:   （`int`）小数位数。

`NUMBER`
:   （`int` 或 `float`）要格式化的数字。

`FORMAT`
:   （`string`）依次为负号、小数分隔符和分组分隔符，彼此用 `DELIMITER` 分隔。若字段少于三个，函数会省略缺失字段对应的字符。默认是 `- . ,`。

`DELIMITER`
:   （`string`）`FORMAT` 中各字段之间的分隔符。若某个字段本身是空格，请改用其他分隔符。默认是空格。

## 示例

```
{{ lang.FormatNumberCustom 2 12345.6789 }} → 12,345.68
{{ lang.FormatNumberCustom 0 -12345.6789 "- . ," }} → -12,346
```

交换小数分隔符与分组分隔符：

```
{{ lang.FormatNumberCustom 2 12345.6789 "- , ." }} → 12.345,68
```

省略分组分隔符：

```
{{ lang.FormatNumberCustom 6 -12345.6789 "- ." }} → -12345.678900
```

用空格作分组分隔符，并指定自定义分隔符：

```
{{ lang.FormatNumberCustom 0 -12345.6789 "-|.| " "|" }} → -12 346
```
