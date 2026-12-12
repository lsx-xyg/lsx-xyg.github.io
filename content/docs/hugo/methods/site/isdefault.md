---
title: "IsDefault"
---

# IsDefault

报告给定站点是否为所有维度下的默认站点。

语法
:   SITE.IsDefault

返回值
:   bool

[v0.156.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.156.0)

`Site` 对象上的 `IsDefault` 方法报告给定站点在所有维度上是否为[默认站点](https://gohugo.io/quick-reference/glossary/#default-site)：[语言](https://gohugo.io/quick-reference/glossary/#language)、[版本](https://gohugo.io/quick-reference/glossary/#version)和[角色](https://gohugo.io/quick-reference/glossary/#role)。这有利于确保一段代码每次构建只执行一次，而不管你的[维度](https://gohugo.io/quick-reference/glossary/#dimension)生成了多少个[站点](https://gohugo.io/quick-reference/glossary/#site)。

例如，以下配置定义了一个跨语言和版本维度的站点矩阵。

hugo.

yaml

toml

json

```
languages:
  de:
    contentDir: content/de
    direction: ltr
    label: Deutsch
    locale: de-DE
    title: Projekt Dokumentation
    weight: 1
  en:
    contentDir: content/en
    direction: ltr
    label: English
    locale: en-US
    title: Project Documentation
    weight: 2
versions:
  v1.0.0: {}
  v2.0.0: {}
  v3.0.0: {}
```

```
[languages]
  [languages.de]
    contentDir = 'content/de'
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    contentDir = 'content/en'
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
[versions]
  [versions.'v1.0.0']
  [versions.'v2.0.0']
  [versions.'v3.0.0']
```

```
{
   "languages": {
      "de": {
         "contentDir": "content/de",
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "contentDir": "content/en",
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "title": "Project Documentation",
         "weight": 2
      }
   },
   "versions": {
      "v1.0.0": {},
      "v2.0.0": {},
      "v3.0.0": {}
   }
}
```

如果你调用初始化 *partial* 模板来处理一次性构建逻辑或全局变量设置，请用此函数把该调用包裹在一个 [`if`](https://gohugo.io/functions/go-template/if/) 语句中。这可防止该逻辑对每个维度变体都执行。

```
{{ if site.IsDefault }}
  {{ partial "init.html" . }}
{{ end }}
```

在此设置中，代码块只对英文版本 v3.0.0 站点执行。选择英文是因为 [`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage) 设置未定义，使英文成为[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)。选择 v3.0.0 是因为 [`defaultContentVersion`](https://gohugo.io/configuration/all/#defaultcontentversion) 设置未定义，使 v3.0.0 成为[默认版本](https://gohugo.io/quick-reference/glossary/#default-version)。
