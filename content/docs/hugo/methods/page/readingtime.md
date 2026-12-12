---
title: "ReadingTime"
---

# ReadingTime

返回给定页面的预估阅读时间，单位为分钟。

语法
:   PAGE.ReadingTime

返回值
:   int

Hugo 通过以下方式计算预计阅读时间：把 `.WordCount` 转为浮点数，除以阅读速度后向上取整到最接近的整数。

对于 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 语言的内容，请在项目配置中把 [`hasCJKLanguage`](https://gohugo.io/configuration/all/#hascjklanguage) 设为 `true`。启用后，Hugo 会对包含 CJK 字符的页面应用 CJK 词数规则和每分钟 500 词的阅读速度。要在特定页面上覆盖此行为，请在其 front matter 中设置 [`isCJKLanguage`](https://gohugo.io/content-management/front-matter/#iscjklanguage) 字段。

```
{{ printf "Estimated reading time: %d minutes" .ReadingTime }}
```

阅读速度因语言而异。在你的多语言项目中，可用站点参数设置特定语言的预计阅读时间。

hugo.

yaml

toml

json

```
languages:
  de:
    contentDir: content/de
    label: Deutsch
    locale: de-DE
    params:
      reading_speed: 179
    weight: 2
  en:
    contentDir: content/en
    label: English
    locale: en-US
    params:
      reading_speed: 228
    weight: 1
```

```
[languages]
  [languages.de]
    contentDir = 'content/de'
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 2
    [languages.de.params]
      reading_speed = 179
  [languages.en]
    contentDir = 'content/en'
    label = 'English'
    locale = 'en-US'
    weight = 1
    [languages.en.params]
      reading_speed = 228
```

```
{
   "languages": {
      "de": {
         "contentDir": "content/de",
         "label": "Deutsch",
         "locale": "de-DE",
         "params": {
            "reading_speed": 179
         },
         "weight": 2
      },
      "en": {
         "contentDir": "content/en",
         "label": "English",
         "locale": "en-US",
         "params": {
            "reading_speed": 228
         },
         "weight": 1
      }
   }
}
```

在你的模板中：

```
{{ $readingTime := div (float .WordCount) site.Params.reading_speed }}
{{ $readingTime = math.Ceil $readingTime }}
```

我们把 `.WordCount` 转换为浮点数，这样除以阅读速度时得到浮点数，然后向上取整到最接近的整数。

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.ReadingTime`](https://gohugo.io/methods/page/markup/#readingtime)。
