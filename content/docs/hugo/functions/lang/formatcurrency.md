---
title: "lang.FormatCurrency"
weight: 2
---

# lang.FormatCurrency

按当前语言和区域，返回数字在指定币种与精度下的货币表示。

语法
:   lang.FormatCurrency PRECISION CURRENCY NUMBER

返回值
:   string

## 用法

`lang.FormatCurrency` 函数返回 `NUMBER` 的货币表示，四舍五入到 `PRECISION` 位小数，并按当前语言和区域格式化。

把 `CURRENCY` 设为 [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) 币种代码，例如 `USD` 或 `EUR`，代码不区分大小写。货币符号及其位置由当前语言和区域决定；若该 locale 未定义该币种的符号，结果中改用币种代码。

要按会计记法格式化负数（某些 locale 会用括号括起），请改用 [`lang.FormatAccounting`](https://gohugo.io/functions/lang/formataccounting/) 函数。

Hugo 使用当前语言的 [`locale`](https://gohugo.io/configuration/all/#locale) 来本地化结果。若 locale 未设置或无法识别，Hugo 依次改用语言键、[`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage)，最后是 `en`。回退到其他值时 Hugo 不会给出警告。

Hugo 无法识别某些常见语言标签，例如 `zh-CN` 和 `zh-TW`。请改用带文字子标签的等效标签，例如 `zh-Hans-CN` 或 `zh-Hant-TW`。

## 示例

locale 设为 `en-US` 时：

```
{{ lang.FormatCurrency 2 "USD" 512.5032 }} → $512.50
{{ lang.FormatCurrency 2 "EUR" 1234.5 }} → €1,234.50
{{ lang.FormatCurrency 0 "USD" 1234.5 }} → $1,235

{{ lang.FormatCurrency 2 "USD" -512.5032 }} → -$512.50
{{ lang.FormatCurrency 2 "EUR" -1234.5 }} → -€1,234.50
{{ lang.FormatCurrency 0 "USD" -1234.5 }} → -$1,235
```

locale 设为 `de-DE` 时：

```
{{ lang.FormatCurrency 2 "USD" 512.5032 }} → 512,50 $
{{ lang.FormatCurrency 2 "EUR" 1234.5 }} → 1.234,50 €
{{ lang.FormatCurrency 0 "USD" 1234.5 }} → 1.235 $

{{ lang.FormatCurrency 2 "USD" -512.5032 }} → -512,50 $
{{ lang.FormatCurrency 2 "EUR" -1234.5 }} → -1.234,50 €
{{ lang.FormatCurrency 0 "USD" -1234.5 }} → -1.235 $
```
