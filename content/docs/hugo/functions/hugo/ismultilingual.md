---
title: "hugo.IsMultilingual"
weight: 12
---

# hugo.IsMultilingual

报告已配置的语言是否为两个或更多。

语法
:   hugo.IsMultilingual

返回值
:   bool

## 用法

`hugo.IsMultilingual` 函数报告已配置的[语言](https://gohugo.io/quick-reference/glossary/#language)是否为两个或更多。

## 示例

本示例使用以下项目配置：

```
defaultContentLanguage: de
defaultContentLanguageInSubdir: true
languages:
  de:
    label: Deutsch
    locale: de-DE
    title: Projekt Dokumentation
    weight: 1
  en:
    label: English
    locale: en-US
    title: Project Documentation
    weight: 2
```

```
defaultContentLanguage = 'de'
defaultContentLanguageInSubdir = true
[languages]
  [languages.de]
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
```

```
{
   "defaultContentLanguage": "de",
   "defaultContentLanguageInSubdir": true,
   "languages": {
      "de": {
         "label": "Deutsch",
         "locale": "de-DE",
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "label": "English",
         "locale": "en-US",
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

```
{{ hugo.IsMultilingual }} → true
```
