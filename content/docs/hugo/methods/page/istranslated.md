---
title: "IsTranslated"
---

# IsTranslated

报告给定页面是否有一个或多个翻译版本。

语法
:   PAGE.IsTranslated

返回值
:   bool

使用这份项目配置：

hugo.

yaml

toml

json

```
defaultContentLanguage: en
languages:
  de:
    contentDir: content/de
    label: Deutsch
    locale: de-DE
    weight: 2
  en:
    contentDir: content/en
    label: English
    locale: en-US
    weight: 1
```

```
defaultContentLanguage = 'en'
[languages]
  [languages.de]
    contentDir = 'content/de'
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 2
  [languages.en]
    contentDir = 'content/en'
    label = 'English'
    locale = 'en-US'
    weight = 1
```

```
{
   "defaultContentLanguage": "en",
   "languages": {
      "de": {
         "contentDir": "content/de",
         "label": "Deutsch",
         "locale": "de-DE",
         "weight": 2
      },
      "en": {
         "contentDir": "content/en",
         "label": "English",
         "locale": "en-US",
         "weight": 1
      }
   }
}
```

以及这些内容：

```
content/
├── de/
│   ├── books/
│   │   └── book-1.md
│   └── _index.md
├── en/
│   ├── books/
│   │   ├── book-1.md
│   │   └── book-2.md
│   └── _index.md
└── _index.md
```

渲染 `content/en/books/book-1.md` 时：

```
{{ .IsTranslated }} → true
```

渲染 `content/en/books/book-2.md` 时：

```
{{ .IsTranslated }} → false
```
