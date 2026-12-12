---
title: "strings.Substr"
weight: 22
---

# strings.Substr

返回给定字符串的子串，从起始位置开始，长度到给定值为止。

语法
:   strings.Substr STRING [START] [LENGTH]

返回值
:   string

别名
:   substr

## 用法

`strings.Substr` 函数返回给定字符串的子串，从起始位置开始，长度到给定值为止。

## 参数

`STRING`
:   （`string`）要从中提取子串的字符串。

`START`
:   （`int`）从 0 开始的起始位置，`0` 表示字符串的第一个字符。取负值表示从字符串末尾往前计数。

`LENGTH`
:   （`int`）要包含的字符数。取负值表示从字符串末尾去掉相应数量的字符。省略时，子串包含从 `START` 到字符串末尾的所有字符。

## 示例

```
{{ strings.Substr "abcdef" 0 }} → abcdef
{{ strings.Substr "abcdef" 1 }} → bcdef

{{ strings.Substr "abcdef" 0 1 }} → a
{{ strings.Substr "abcdef" 1 1 }} → b

{{ strings.Substr "abcdef" 0 -1 }} → abcde
{{ strings.Substr "abcdef" 1 -1 }} → bcde
```

从字符串末尾开始计数：

```
{{ strings.Substr "abcdef" -1 }} → f
{{ strings.Substr "abcdef" -2 }} → ef

{{ strings.Substr "abcdef" -1 1 }} → f
{{ strings.Substr "abcdef" -2 1 }} → e

{{ strings.Substr "abcdef" -3 -1 }} → de
{{ strings.Substr "abcdef" -3 -2 }} → d
```
