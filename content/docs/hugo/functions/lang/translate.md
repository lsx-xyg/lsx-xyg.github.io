---
title: "lang.Translate"
weight: 7
---

# lang.Translate

使用 i18n 目录中的翻译表返回翻译后的字符串。

语法
:   lang.Translate KEY [CONTEXT]

返回值
:   string

别名
:   T
:   i18n

## 用法

`lang.Translate` 函数先在当前语言的[翻译表](https://gohugo.io/functions/lang/translate/#translation-tables)中查找给定键，再去 [`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage) 的翻译表中查找，返回对应的值。若都找不到，函数返回空字符串。

要列出缺失的译文与回退使用的译文，可在项目配置中把 [`printI18nWarnings`](https://gohugo.io/configuration/all/#printi18nwarnings) 设为 `true`，或在构建项目时使用 `--printI18nWarnings` 参数。

要为缺失和回退的译文渲染占位符，可在项目配置中把 [`enableMissingTranslationPlaceholders`](https://gohugo.io/configuration/all/#enablemissingtranslationplaceholders) 设为 `true`。

### 翻译表

*翻译表*是 `i18n` 目录中的 JSON、TOML 或 YAML 文件，按 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646) 命名，保存单一语言的译文。

例如：

```
i18n/en.toml
i18n/pt-BR.toml
```

Hugo 按以下基础名称顺序查找匹配的翻译表：

1. 当前语言的 [`locale`](https://gohugo.io/configuration/all/#locale)
2. 当前语言的[键](https://gohugo.io/configuration/languages/#language-keys)
3. `defaultContentLanguage` 的 locale
4. `defaultContentLanguage` 的键

Hugo 也支持 [RFC 5646 § 2.2.7](https://datatracker.ietf.org/doc/html/rfc5646#section-2.2.7) 中定义、带私人使用子标签的人造语言。为简洁起见可以省略 `art-x-` 前缀。例如：

```
i18n/art-x-hugolang.toml
i18n/hugolang.toml
```

私人使用子标签不得超过 8 个字母数字字符。

翻译表既可以包含简单译文，也可以包含带复数形式的译文。

### 复数形式

要翻译带复数形式的字符串，请为该键定义一张表，按该语言使用的每种复数形式各写一个条目。Unicode 的 [CLDR 复数规则表](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html)描述了各语言的复数形式。

然后把一个数字，或一个含 `count` 键的映射，作为 `CONTEXT` 参数传入。函数用该数字选择复数形式，并把 `CONTEXT` 作为模板数据传给译文。

### 保留键

Hugo 使用 [`nicksnyder/go-i18n`](https://github.com/nicksnyder/go-i18n) 包在翻译表中查找值。该包把以下键保留供内部使用：

`id`
:   （`string`）唯一标识该消息。

`description`
:   （`string`）描述该消息，为译者提供可能与翻译相关的额外背景。

`hash`
:   （`string`）唯一标识该消息所译自的原文内容。

`leftdelim`
:   （`string`）Go 模板的左定界符。

`rightdelim`
:   （`string`）Go 模板的右定界符。

`zero`
:   （`string`）CLDR 复数形式 “zero” 的消息内容。

`one`
:   （`string`）CLDR 复数形式 “one” 的消息内容。

`two`
:   （`string`）CLDR 复数形式 “two” 的消息内容。

`few`
:   （`string`）CLDR 复数形式 “few” 的消息内容。

`many`
:   （`string`）CLDR 复数形式 “many” 的消息内容。

`other`
:   （`string`）CLDR 复数形式 “other” 的消息内容。

如果翻译表把某个保留键当作简单译文使用，同时又包含其他键，构建会报错：

```
failed to load translations: reserved keys [description] mixed with unreserved keys [privacy]: see the lang.Translate documentation for a list of reserved keys
```

要为保留键提供译文，请把该译文定义为一个含 `other` 键的表：

```
description:
  other: descripción
few:
  other: pocos
many:
  other: muchos
one:
  other: uno
other:
  other: otro
two:
  other: dos
zero:
  other: cero
```

```
[description]
  other = 'descripción'
[few]
  other = 'pocos'
[many]
  other = 'muchos'
[one]
  other = 'uno'
[other]
  other = 'otro'
[two]
  other = 'dos'
[zero]
  other = 'cero'
```

```
{
   "description": {
      "other": "descripción"
   },
   "few": {
      "other": "pocos"
   },
   "many": {
      "other": "muchos"
   },
   "one": {
      "other": "uno"
   },
   "other": {
      "other": "otro"
   },
   "two": {
      "other": "dos"
   },
   "zero": {
      "other": "cero"
   }
}
```

然后用该保留键调用函数：

```
{{ lang.Translate "description" }} → descripción
{{ lang.Translate "few" }} → pocos
{{ lang.Translate "many" }} → muchos
{{ lang.Translate "one" }} → uno
{{ lang.Translate "two" }} → dos
{{ lang.Translate "zero" }} → cero
{{ lang.Translate "other" }} → otro
```

另一种做法是在键前加下划线：

```
_description: descripción
_few: pocos
_many: muchos
_one: uno
_other: otro
_two: dos
_zero: cero
```

```
_description = 'descripción'
_few = 'pocos'
_many = 'muchos'
_one = 'uno'
_other = 'otro'
_two = 'dos'
_zero = 'cero'
```

```
{
   "_description": "descripción",
   "_few": "pocos",
   "_many": "muchos",
   "_one": "uno",
   "_other": "otro",
   "_two": "dos",
   "_zero": "cero"
}
```

然后用带前缀的键调用函数：

```
{{ lang.Translate "_description" }} → descripción
{{ lang.Translate "_few" }} → pocos
{{ lang.Translate "_many" }} → muchos
{{ lang.Translate "_one" }} → uno
{{ lang.Translate "_two" }} → dos
{{ lang.Translate "_zero" }} → cero
{{ lang.Translate "_other" }} → otro
```

## 参数

`KEY`
:   （`string`）要在翻译表中查找的键。

`CONTEXT`
:   （`any`）传给译文的数据，在译文中以点（`.`）的形式存在。若 `CONTEXT` 是数字，函数用它选择[复数形式](https://gohugo.io/functions/lang/translate/#pluralization)；若 `CONTEXT` 是含 `count` 键的映射，或带有 `Count` 方法的值，函数用该值选择复数形式。

## 示例

以下示例使用这份支持英语和波兰语的项目的翻译表。

```
i18n/
├── en.toml
└── pl.toml
```

英语翻译表：

```
age:
  one: '{{ .name }} is {{ .count }} year old.'
  other: '{{ .name }} is {{ .count }} years old.'
month:
  one: month
  other: months
month_with_count:
  one: '{{ . }} month'
  other: '{{ . }} months'
privacy: privacy
security: security
```

```
privacy = 'privacy'
security = 'security'
[age]
  one = '{{ .name }} is {{ .count }} year old.'
  other = '{{ .name }} is {{ .count }} years old.'
[month]
  one = 'month'
  other = 'months'
[month_with_count]
  one = '{{ . }} month'
  other = '{{ . }} months'
```

```
{
   "age": {
      "one": "{{ .name }} is {{ .count }} year old.",
      "other": "{{ .name }} is {{ .count }} years old."
   },
   "month": {
      "one": "month",
      "other": "months"
   },
   "month_with_count": {
      "one": "{{ . }} month",
      "other": "{{ . }} months"
   },
   "privacy": "privacy",
   "security": "security"
}
```

波兰语翻译表：

```
month:
  few: miesiące
  many: miesięcy
  one: miesiąc
  other: miesiąca
month_with_count:
  few: '{{ . }} miesiące'
  many: '{{ . }} miesięcy'
  one: '{{ . }} miesiąc'
  other: '{{ . }} miesiąca'
privacy: prywatność
security: bezpieczeństwo
```

```
privacy = 'prywatność'
security = 'bezpieczeństwo'
[month]
  few = 'miesiące'
  many = 'miesięcy'
  one = 'miesiąc'
  other = 'miesiąca'
[month_with_count]
  few = '{{ . }} miesiące'
  many = '{{ . }} miesięcy'
  one = '{{ . }} miesiąc'
  other = '{{ . }} miesiąca'
```

```
{
   "month": {
      "few": "miesiące",
      "many": "miesięcy",
      "one": "miesiąc",
      "other": "miesiąca"
   },
   "month_with_count": {
      "few": "{{ . }} miesiące",
      "many": "{{ . }} miesięcy",
      "one": "{{ . }} miesiąc",
      "other": "{{ . }} miesiąca"
   },
   "privacy": "prywatność",
   "security": "bezpieczeństwo"
}
```

浏览英语站点时：

```
{{ lang.Translate "privacy" }} → privacy
{{ lang.Translate "security" }} → security
```

浏览波兰语站点时：

```
{{ lang.Translate "privacy" }} → prywatność
{{ lang.Translate "security" }} → bezpieczeństwo
```

使用复数形式，浏览英语站点时：

```
{{ lang.Translate "month" 0 }} → months
{{ lang.Translate "month" 1 }} → month
{{ lang.Translate "month" 2 }} → months
{{ lang.Translate "month" 5 }} → months

{{ lang.Translate "month_with_count" 0 }} → 0 months
{{ lang.Translate "month_with_count" 1 }} → 1 month
{{ lang.Translate "month_with_count" 2 }} → 2 months
{{ lang.Translate "month_with_count" 5 }} → 5 months
```

使用复数形式，浏览波兰语站点时：

```
{{ lang.Translate "month" 0 }} → miesięcy
{{ lang.Translate "month" 1 }} → miesiąc
{{ lang.Translate "month" 2 }} → miesiące
{{ lang.Translate "month" 5 }} → miesięcy

{{ lang.Translate "month_with_count" 0 }} → 0 miesięcy
{{ lang.Translate "month_with_count" 1 }} → 1 miesiąc
{{ lang.Translate "month_with_count" 2 }} → 2 miesiące
{{ lang.Translate "month_with_count" 5 }} → 5 miesięcy
```

传入含 `count` 键的映射，浏览英语站点时：

```
{{ lang.Translate "age" (dict "name" "Will" "count" 1) }} → Will is 1 year old.
{{ lang.Translate "age" (dict "name" "John" "count" 3) }} → John is 3 years old.
```
