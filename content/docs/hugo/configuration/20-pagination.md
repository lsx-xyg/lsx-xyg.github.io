---
title: "分页"
weight: 20
---

# 配置分页

配置分页。

这是默认配置：

hugo.

yaml

toml

json

```
pagination:
  disableAliases: false
  pagerSize: 10
  path: page
```

```
[pagination]
  disableAliases = false
  pagerSize = 10
  path = 'page'
```

```
{
   "pagination": {
      "disableAliases": false,
      "pagerSize": 10,
      "path": "page"
   }
}
```

`disableAliases`
:   （`bool`）是否禁用为第一个分页器生成别名。默认为 `false`。

`pagerSize`
:   （`int`）每个分页器包含的页面数。默认为 `10`。

`path`
:   （`string`）每个分页器 URL 中表示目标页面是分页器的路径段。默认为 `page`。

对于多语言项目，你可以为每种语言定义分页行为：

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
    pagination:
      disableAliases: true
      pagerSize: 20
      path: blatt
    weight: 2
  en:
    contentDir: content/en
    direction: ltr
    label: English
    locale: en-US
    pagination:
      disableAliases: true
      pagerSize: 10
      path: page
    weight: 1
```

```
[languages]
  [languages.de]
    contentDir = 'content/de'
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 2
    [languages.de.pagination]
      disableAliases = true
      pagerSize = 20
      path = 'blatt'
  [languages.en]
    contentDir = 'content/en'
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    weight = 1
    [languages.en.pagination]
      disableAliases = true
      pagerSize = 10
      path = 'page'
```

```
{
   "languages": {
      "de": {
         "contentDir": "content/de",
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "pagination": {
            "disableAliases": true,
            "pagerSize": 20,
            "path": "blatt"
         },
         "weight": 2
      },
      "en": {
         "contentDir": "content/en",
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "pagination": {
            "disableAliases": true,
            "pagerSize": 10,
            "path": "page"
         },
         "weight": 1
      }
   }
}
```
