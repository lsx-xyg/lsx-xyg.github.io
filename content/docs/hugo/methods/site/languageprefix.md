---
title: "LanguagePrefix"
---

# LanguagePrefix

返回给定站点在 URL 中的语言前缀，如果有。

语法
:   SITE.LanguagePrefix

返回值
:   string

考虑这份项目配置：

hugo.

yaml

toml

json

```
defaultContentLanguage: de
defaultContentLanguageInSubdir: false
languages:
  de:
    direction: ltr
    label: Deutsch
    locale: de-DE
    title: Projekt Dokumentation
    weight: 1
  en:
    direction: ltr
    label: English
    locale: en-US
    title: Project Documentation
    weight: 2
```

```
defaultContentLanguage = 'de'
defaultContentLanguageInSubdir = false
[languages]
  [languages.de]
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
```

```
{
   "defaultContentLanguage": "de",
   "defaultContentLanguageInSubdir": false,
   "languages": {
      "de": {
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

访问德语语言站点时：

```
{{ site.LanguagePrefix }} → ""
```

访问英语语言站点时：

```
{{ site.LanguagePrefix }} → /en
```

如果你把 `defaultContentLanguageInSubdir` 改为 `true`，访问德语语言站点时：

```
{{ site.LanguagePrefix }} → /de
```

你可以把 `LanguagePrefix` 方法同时用于单语言和多语言项目。
