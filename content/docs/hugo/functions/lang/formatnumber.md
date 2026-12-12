---
title: "lang.FormatNumber"
weight: 3
---

# lang.FormatNumber

按当前语言和区域，返回数字在指定精度下的数值表示。

语法
:   lang.FormatNumber PRECISION NUMBER

返回值
:   string

## 用法

`lang.FormatNumber` 函数返回 `NUMBER` 的数值表示，四舍五入到 `PRECISION` 位小数，并按当前语言和区域格式化。

Hugo 使用当前语言的 [`locale`](https://gohugo.io/configuration/all/#locale) 来本地化结果。若 locale 未设置或无法识别，Hugo 依次改用语言键、[`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage)，最后是 `en`。回退到其他值时 Hugo 不会给出警告。

Hugo 无法识别某些常见语言标签，例如 `zh-CN` 和 `zh-TW`。请改用带文字子标签的等效标签，例如 `zh-Hans-CN` 或 `zh-Hant-TW`。

若要用自定义的负号、小数分隔符和分组分隔符格式化数字，请改用 [`lang.FormatNumberCustom`](https://gohugo.io/functions/lang/formatnumbercustom/) 函数。

## 示例

locale 设为 `en-US` 时：

```
{{ lang.FormatNumber 2 512.5032 }} → 512.50
{{ lang.FormatNumber 0 1234567.891 }} → 1,234,568
{{ lang.FormatNumber 2 -1234.5 }} → -1,234.50
```

locale 设为 `de-DE` 时：

```
{{ lang.FormatNumber 2 512.5032 }} → 512,50
{{ lang.FormatNumber 0 1234567.891 }} → 1.234.568
{{ lang.FormatNumber 2 -1234.5 }} → -1.234,50
```
