---
title: "hugo.IsMultihost"
weight: 11
---

# hugo.IsMultihost

报告每个已配置的语言是否拥有独立的 base URL。

语法
:   hugo.IsMultihost

返回值
:   bool

## 用法

`hugo.IsMultihost` 函数报告每个已配置的[语言](https://gohugo.io/quick-reference/glossary/#language)是否拥有独立的 base URL，具体见 [multihost](https://gohugo.io/configuration/languages/#multihost) 配置。启用的语言少于两个时，函数返回 `false`。

## 示例

本示例使用以下项目配置：

```
defaultContentLanguage: de
defaultContentLanguageInSubdir: true
languages:
  de:
    baseURL: https://de.example.org/
    label: Deutsch
    locale: de-DE
    title: Projekt Dokumentation
    weight: 1
  en:
    baseURL: https://en.example.org/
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
    baseURL = 'https://de.example.org/'
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    baseURL = 'https://en.example.org/'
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
         "baseURL": "https://de.example.org/",
         "label": "Deutsch",
         "locale": "de-DE",
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "baseURL": "https://en.example.org/",
         "label": "English",
         "locale": "en-US",
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

```
{{ hugo.IsMultihost }} → true
```
