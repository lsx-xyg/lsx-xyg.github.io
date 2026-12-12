---
title: "参数"
weight: 21
---

# 配置参数

创建自定义站点参数。

用 `params` 键设置自定义参数：

hugo.

yaml

toml

json

```
baseURL: https://example.org/
locale: en-US
params:
  contact:
    email: info@example.org
    phone: +1 206-555-1212
  subtitle: Reference, Tutorials, and Explanations
title: Project Documentation
```

```
baseURL = 'https://example.org/'
locale = 'en-US'
title = 'Project Documentation'
[params]
  subtitle = 'Reference, Tutorials, and Explanations'
  [params.contact]
    email = 'info@example.org'
    phone = '+1 206-555-1212'
```

```
{
   "baseURL": "https://example.org/",
   "locale": "en-US",
   "params": {
      "contact": {
         "email": "info@example.org",
         "phone": "+1 206-555-1212"
      },
      "subtitle": "Reference, Tutorials, and Explanations"
   },
   "title": "Project Documentation"
}
```

用 `Site` 对象上的 [`Params`](https://gohugo.io/methods/site/params/) 方法从模板中访问自定义参数：

```
{{ site.Params.subtitle }} → Reference, Tutorials, and Explanations
{{ site.Params.contact.email }} → info@example.org
```

键名应使用 camelCase 或 snake_case。虽然 TOML、YAML 和 JSON 允许 kebab-case 键，但它们不是有效的[标识符](https://gohugo.io/quick-reference/glossary/#identifier)，在[链接](https://gohugo.io/quick-reference/glossary/#chain)标识符时不能使用。

例如，下面两种都可以：

```
{{ site.Params.camelCase.foo }}
{{ site.Params.snake_case.foo }}
```

但下面这样不行：

```
{{ site.Params.kebab-case.foo }}
```

## 多语言项目

对于多语言项目，在每种语言下创建 `params` 键：

hugo.

yaml

toml

json

```
baseURL: https://example.org/
defaultContentLanguage: en
languages:
  de:
    direction: ltr
    label: Deutsch
    locale: de-DE
    params:
      contact:
        email: info@de.example.org
        phone: +49 30 1234567
      subtitle: Referenz, Tutorials und Erklärungen
    title: Projekt Dokumentation
    weight: 1
  en:
    direction: ltr
    label: English
    locale: en-US
    params:
      contact:
        email: info@example.org
        phone: +1 206-555-1212
      subtitle: Reference, Tutorials, and Explanations
    title: Project Documentation
    weight: 2
```

```
baseURL = 'https://example.org/'
defaultContentLanguage = 'en'
[languages]
  [languages.de]
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
    [languages.de.params]
      subtitle = 'Referenz, Tutorials und Erklärungen'
      [languages.de.params.contact]
        email = 'info@de.example.org'
        phone = '+49 30 1234567'
  [languages.en]
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
    [languages.en.params]
      subtitle = 'Reference, Tutorials, and Explanations'
      [languages.en.params.contact]
        email = 'info@example.org'
        phone = '+1 206-555-1212'
```

```
{
   "baseURL": "https://example.org/",
   "defaultContentLanguage": "en",
   "languages": {
      "de": {
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "params": {
            "contact": {
               "email": "info@de.example.org",
               "phone": "+49 30 1234567"
            },
            "subtitle": "Referenz, Tutorials und Erklärungen"
         },
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "params": {
            "contact": {
               "email": "info@example.org",
               "phone": "+1 206-555-1212"
            },
            "subtitle": "Reference, Tutorials, and Explanations"
         },
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

## 命名空间

为防止命名冲突，[模块](https://gohugo.io/quick-reference/glossary/#module)开发者应为其模块特有的任何自定义参数设置命名空间。这适用于所有模块，包括[主题](https://gohugo.io/quick-reference/glossary/#theme)。

hugo.

yaml

toml

json

```
params:
  modules:
    myModule:
      colors:
        background: '#efefef'
        font: '#222222'
```

```
[params]
  [params.modules]
    [params.modules.myModule]
      [params.modules.myModule.colors]
        background = '#efefef'
        font = '#222222'
```

```
{
   "params": {
      "modules": {
         "myModule": {
            "colors": {
               "background": "#efefef",
               "font": "#222222"
            }
         }
      }
   }
}
```

要访问模块设置：

```
{{ $cfg := site.Params.module.mymodule }}

{{ $cfg.colors.background }} → #efefef
{{ $cfg.colors.font }} → #222222
```
