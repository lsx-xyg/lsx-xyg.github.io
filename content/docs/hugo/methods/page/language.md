---
title: "Language"
---

# Language

返回给定页面的 `Language` 对象。

语法
:   PAGE.Language

返回值
:   langs.Language

`Page` 对象上的 `Language` 方法返回给定页面的 `Language` 对象，它源自项目配置中的语言定义。

你也可以在 `Site` 对象上使用 `Language` 方法。参见[详情](https://gohugo.io/methods/site/language/)。

## 方法

在 `Language` 对象上使用这些方法。

以下示例假定采用如下语言定义。

hugo.

yaml

toml

json

```
languages:
  de:
    direction: ltr
    label: Deutsch
    locale: de-DE
    weight: 2
```

```
[languages]
  [languages.de]
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 2
```

```
{
   "languages": {
      "de": {
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "weight": 2
      }
   }
}
```

`Direction`
:   [v0.158.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   (`string`) 返回语言定义中的 [`direction`](https://gohugo.io/configuration/languages/#direction)。

    ```
    {{ .Language.Direction }} → ltr
    ```

`FormatAccounting`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   (`string`) 按此语言把数字格式化为会计记法的货币。参见 [`lang.FormatAccounting`](https://gohugo.io/functions/lang/formataccounting/)。

    ```
    {{ .Language.FormatAccounting 2 "EUR" -12.3 }} → -12,30 €
    ```

`FormatCurrency`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   (`string`) 按此语言把数字格式化为货币。参见 [`lang.FormatCurrency`](https://gohugo.io/functions/lang/formatcurrency/)。

    ```
    {{ .Language.FormatCurrency 2 "EUR" 12.3 }} → 12,30 €
    ```

`FormatNumber`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   (`string`) 按此语言格式化数字。参见 [`lang.FormatNumber`](https://gohugo.io/functions/lang/formatnumber/)。

    ```
    {{ .Language.FormatNumber 2 1234.5 }} → 1.234,50
    ```

`FormatPercent`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   (`string`) 按此语言把数字格式化为百分比。参见 [`lang.FormatPercent`](https://gohugo.io/functions/lang/formatpercent/)。

    ```
    {{ .Language.FormatPercent 1 12.3 }} → 12,3 %
    ```

`IsDefault`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   (`bool`) 报告这是否为[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)。

    ```
    {{ .Language.IsDefault }} → true
    ```

`Label`
:   [v0.158.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   (`string`) 返回语言定义中的[`label`](https://gohugo.io/configuration/languages/#label)。

    ```
    {{ .Language.Label }} → Deutsch
    ```

`Lang`
:   [自 v0.158.0 起已弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`Name`](https://gohugo.io/methods/page/language/#name)。

`LanguageCode`
:   [自 v0.158.0 起已弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`Locale`](https://gohugo.io/methods/page/language/#locale)。

`LanguageDirection`
:   [自 v0.158.0 起已弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`Direction`](https://gohugo.io/methods/page/language/#direction)。

`LanguageName`
:   [自 v0.158.0 起已弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`Label`](https://gohugo.io/methods/page/language/#label)。

`Locale`
:   [v0.158.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   (`string`) 返回语言定义中的 [`locale`](https://gohugo.io/configuration/languages/#locale)，若未定义则回退到 [`Name`](https://gohugo.io/methods/page/language/#name)。

    ```
    {{ .Language.Locale }} → de-DE
    ```

`Name`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   (`string`) 返回 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646) 定义的语言标签。这是语言定义中小写的键。

    ```
    {{ .Language.Name }} → de
    ```

`Translate`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   (`string`) 使用此语言的翻译表翻译字符串。参见 [`lang.Translate`](https://gohugo.io/functions/lang/translate/)。

    ```
    {{ .Language.Translate "hello" }} → Hallo
    ```

    用这个把字符串翻译成当前页面可用的每种语言：

    ```
    {{ range .AllTranslations }}
      {{ .Language.Translate "hello" }}
    {{ end }}
    ```

`Weight`
:   [自 v0.158.0 起已弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)

## 示例

用下面的代码创建一个语言选择器，让用户在当前页面的不同翻译版本之间导航。

layouts/\_partials/language-selector.html

```
{{ with .Rotate "language" }}
  <nav class="language-selector">
    <ul>
      {{ range . }}
        {{ if eq .Language $.Language }}
          <li class="active">
            <a aria-current="page" href="{{ .Permalink }}" hreflang="{{ .Language.Locale }}">{{ .Language.Label }}</a>
          </li>
        {{ else }}
          <li>
            <a href="{{ .Permalink }}" hreflang="{{ .Language.Locale }}">{{ .Language.Label }}</a>
          </li>
        {{ end }}
      {{ end }}
    </ul>
  </nav>
{{ end }}
```
