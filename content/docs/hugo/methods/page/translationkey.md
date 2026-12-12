---
title: "TranslationKey"
---

# TranslationKey

返回给定页面的翻译键。

语法
:   PAGE.TranslationKey

返回值
:   string

## 用法

`Page` 对象上的 `TranslationKey` 方法返回给定页面的翻译键。Hugo 用翻译键把同一页面的不同翻译版本关联起来。具有同一翻译键的不同语言页面互为翻译版本。

翻译键是 front matter 中 [`translationKey`](https://gohugo.io/content-management/front-matter/#translationkey) 字段的值（如果设置），否则为页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。由于逻辑路径不包含语言，具有同一逻辑路径的不同语言页面互为翻译版本。要在 front matter 中设置 `translationKey` 字段以关联具有不同逻辑路径的翻译版本，例如文件名被翻译的页面。

## 示例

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
│   │   ├── buch-1.md
│   │   └── book-2.md
│   └── _index.md
└── en/
    ├── books/
    │   ├── book-1.md
    │   └── book-2.md
    └── _index.md
```

Book 1 的英文版和德文版具有不同的逻辑路径 `/books/book-1` 和 `/books/buch-1`，因此各自的 front matter 设置了相同的翻译键：

content/en/books/book-1.md

yaml

toml

json

```
---
title: Book 1
translationKey: book-1
---
```

```
+++
title = 'Book 1'
translationKey = 'book-1'
+++
```

```
{
   "title": "Book 1",
   "translationKey": "book-1"
}
```

content/de/books/buch-1.md

yaml

toml

json

```
---
title: Buch 1
translationKey: book-1
---
```

```
+++
title = 'Buch 1'
translationKey = 'book-1'
+++
```

```
{
   "title": "Buch 1",
   "translationKey": "book-1"
}
```

渲染 Book 1 的任一版本时：

```
{{ .TranslationKey }} → book-1
```

渲染 Book 2 的任一版本时，它在两种语言中具有相同的逻辑路径且 front matter 中没有 `translationKey` 字段：

```
{{ .TranslationKey }} → /books/book-2
```
