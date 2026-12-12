---
title: "语言"
weight: 11
---

# 配置语言

配置多语言项目中的语言。

## 基础设置

配置以下基础设置：

hugo.

yaml

toml

json

```
defaultContentLanguage: en
defaultContentLanguageInSubdir: false
disableDefaultSiteRedirect: false
disableLanguages: []
```

```
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = false
disableDefaultSiteRedirect = false
disableLanguages = []
```

```
{
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": false,
   "disableDefaultSiteRedirect": false,
   "disableLanguages": []
}
```

`defaultContentLanguage`
:   （`string`）项目的[默认语言](/docs/hugo/quick-reference/05-glossary/#default-language)，符合 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1) 中描述的语法。当定义了一个或多个语言时，此值必须匹配某个定义的[语言键](/docs/hugo/configuration/11-languages/#language-keys)。

`defaultContentLanguageInSubdir`
:   （`bool`）是否把默认内容语言发布到与 [`defaultContentLanguage`](/docs/hugo/configuration/11-languages/#defaultcontentlanguage) 匹配的子目录中。默认为 `false`。

`disableDefaultSiteRedirect`
:   [v0.154.5 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.5)
:   （`bool`）是否禁用生成到[默认站点](/docs/hugo/quick-reference/05-glossary/#default-site)的别名重定向。当 [`defaultContentLanguageInSubdir`](/docs/hugo/configuration/11-languages/#defaultcontentlanguageinsubdir)、[`defaultContentRoleInSubdir`](/docs/hugo/configuration/02-all/#defaultcontentroleinsubdir) 或 [`defaultContentVersionInSubdir`](/docs/hugo/configuration/02-all/#defaultcontentversioninsubdir) 为 `true` 时，这会阻止根目录重定向到默认站点的子目录。反之，当它们为 `false` 时，会阻止子目录重定向回根目录。默认为 `false`。

`disableLanguages`
:   （`[]string]`）表示要在构建过程中禁用的语言的语言键切片。虽然这是可行的，但考虑改用每个语言下的 [`disabled`](/docs/hugo/configuration/11-languages/#disabled) 键。

## 语言设置

在 `languages` 键下配置每种语言：

hugo.

yaml

toml

json

```
languages:
  en:
    direction: ''
    disabled: false
    label: ''
    locale: ''
    title: ''
    weight: 0
```

```
[languages]
  [languages.en]
    direction = ''
    disabled = false
    label = ''
    locale = ''
    title = ''
    weight = 0
```

```
{
   "languages": {
      "en": {
         "direction": "",
         "disabled": false,
         "label": "",
         "locale": "",
         "title": "",
         "weight": 0
      }
   }
}
```

上面，`en` 是[语言键](/docs/hugo/configuration/11-languages/#language-keys)。

`direction`
:   （`string`）语言方向，从左到右（`ltr`）或从右到左（`rtl`）。在模板中用此值设置全局 [`dir`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/dir) HTML 属性。用 `Site` 或 `Page` 对象上的 [`Language.Direction`](/docs/hugo/methods/site/language/#direction) 方法从模板中访问此值。默认为 `ltr`。

`disabled`
:   （`bool`）构建站点时是否禁用此语言。默认为 `false`。

`label`
:   （`string`）语言名称，通常用于渲染语言切换器。用 `Site` 或 `Page` 对象上的 [`Language.Label`](/docs/hugo/methods/site/language/#label) 方法从模板中访问此值。

`languageCode`
:   [v0.158.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`locale`](/docs/hugo/configuration/11-languages/#locale)。

`languageDirection`
:   [v0.158.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`direction`](/docs/hugo/configuration/11-languages/#direction)。

`languageName`
:   [v0.158.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
:   改用 [`label`](/docs/hugo/configuration/11-languages/#label)。

`locale`
:   （`string`）[RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1) 中描述的语言标签。[`lang.Translate`](/docs/hugo/functions/lang/translate/) 函数用此值选择[翻译表](/docs/hugo/functions/lang/translate/#translation-tables)，回退到[语言键](/docs/hugo/configuration/11-languages/#language-keys)。

    Hugo 还用此值本地化日期、货币、数字和百分比。如果未设置或无法识别 locale，Hugo 会依次用语言键、[`defaultContentLanguage`](/docs/hugo/configuration/02-all/#defaultcontentlanguage) 和 `en` 进行本地化。回退到另一个值时 Hugo 不会警告你。

    Hugo 无法识别一些常见的语言标签，如 `zh-CN` 和 `zh-TW`。请使用包含文字子标签的等价标签，如 `zh-Hans-CN` 或 `zh-Hant-TW`。如果更改此值，请确保相应翻译表的基本名称与新值或语言键匹配。

    Hugo 用相同的值（回退到语言键）来填充：

    - [嵌入式别名模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/alias.html)中 `html` 元素的 `lang` 属性
    - [嵌入式 RSS 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/rss.xml)中的 `language` 元素
    - [嵌入式 Open Graph 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/opengraph.html)中的 `locale` 属性

    用 `Site` 或 `Page` 对象上的 [`Language.Locale`](/docs/hugo/methods/site/language/#locale) 方法从模板中访问此值。

`title`
:   （`string`）此语言的站点标题。用 `Site` 对象上的 [`Title`](/docs/hugo/methods/site/title/) 方法从模板中访问此值。

`weight`
:   （`int`）语言[权重](/docs/hugo/quick-reference/05-glossary/#weight)。当设置为非零值时，这是此语言的主要排序标准。

## 排序顺序

Hugo 先按权重升序排列语言，然后按字典序升序排列。这会影响构建顺序和补集选择。

## 本地化设置

某些配置设置可以为每种语言单独定义。例如：

hugo.

yaml

toml

json

```
languages:
  en:
    label: English
    locale: en-US
    pagination:
      path: page
    params:
      subtitle: Reference, Tutorials, and Explanations
    timeZone: America/New_York
    title: Project Documentation
    weight: 1
```

```
[languages]
  [languages.en]
    label = 'English'
    locale = 'en-US'
    timeZone = 'America/New_York'
    title = 'Project Documentation'
    weight = 1
    [languages.en.pagination]
      path = 'page'
    [languages.en.params]
      subtitle = 'Reference, Tutorials, and Explanations'
```

```
{
   "languages": {
      "en": {
         "label": "English",
         "locale": "en-US",
         "pagination": {
            "path": "page"
         },
         "params": {
            "subtitle": "Reference, Tutorials, and Explanations"
         },
         "timeZone": "America/New_York",
         "title": "Project Documentation",
         "weight": 1
      }
   }
}
```

以下配置键可以为每种语言单独定义：

[`baseURL`](/docs/hugo/configuration/02-all/#baseurl)、[`buildDrafts`](/docs/hugo/configuration/02-all/#builddrafts)、[`buildExpired`](/docs/hugo/configuration/02-all/#buildexpired)、[`buildFuture`](/docs/hugo/configuration/02-all/#buildfuture)、[`canonifyURLs`](/docs/hugo/configuration/02-all/#canonifyurls)、[`capitalizeListTitles`](/docs/hugo/configuration/02-all/#capitalizelisttitles)、[`contentDir`](/docs/hugo/configuration/02-all/#contentdir)、[`copyright`](/docs/hugo/configuration/02-all/#copyright)、[`disableAliases`](/docs/hugo/configuration/02-all/#disablealiases)、[`disableHugoGeneratorInject`](/docs/hugo/configuration/02-all/#disablehugogeneratorinject)、[`disableKinds`](/docs/hugo/configuration/02-all/#disablekinds)、[`disableLiveReload`](/docs/hugo/configuration/02-all/#disablelivereload)、[`disablePathToLower`](/docs/hugo/configuration/02-all/#disablepathtolower)、[`enableEmoji`](/docs/hugo/configuration/02-all/#enableemoji)、[`frontmatter`](/docs/hugo/configuration/08-front-matter/)、[`hasCJKLanguage`](/docs/hugo/configuration/02-all/#hascjklanguage)、[`locale`](/docs/hugo/configuration/02-all/#locale)、[`mainSections`](/docs/hugo/configuration/02-all/#mainsections)、[`markup`](/docs/hugo/configuration/12-markup/)、[`mediaTypes`](/docs/hugo/configuration/13-media-types/)、[`menus`](/docs/hugo/configuration/14-menus/)、[`outputFormats`](/docs/hugo/configuration/17-output-formats/)、[`outputs`](/docs/hugo/configuration/18-outputs/)、[`page`](/docs/hugo/configuration/19-page/)、[`pagination`](/docs/hugo/configuration/20-pagination/)、[`params`](/docs/hugo/configuration/21-params/)、[`permalinks`](/docs/hugo/configuration/22-permalinks/)、[`pluralizeListTitles`](/docs/hugo/configuration/02-all/#pluralizelisttitles)、[`privacy`](/docs/hugo/configuration/23-privacy/)、[`refLinksErrorLevel`](/docs/hugo/configuration/02-all/#reflinkserrorlevel)、[`refLinksNotFoundURL`](/docs/hugo/configuration/02-all/#reflinksnotfoundurl)、[`related`](/docs/hugo/configuration/24-related-content/)、[`relativeURLs`](/docs/hugo/configuration/02-all/#relativeurls)、[`removePathAccents`](/docs/hugo/configuration/02-all/#removepathaccents)、[`renderSegments`](/docs/hugo/configuration/02-all/#rendersegments)、[`sectionPagesMenu`](/docs/hugo/configuration/02-all/#sectionpagesmenu)、[`security`](/docs/hugo/configuration/27-security/)、[`services`](/docs/hugo/configuration/30-services/)、[`sitemap`](/docs/hugo/configuration/31-sitemap/)、[`staticDir`](/docs/hugo/configuration/02-all/#staticdir)、[`summaryLength`](/docs/hugo/configuration/02-all/#summarylength)、[`taxonomies`](/docs/hugo/configuration/32-taxonomies/)、[`timeZone`](/docs/hugo/configuration/02-all/#timezone)、[`title`](/docs/hugo/configuration/02-all/#title)、[`titleCaseStyle`](/docs/hugo/configuration/02-all/#titlecasestyle)。

任何未在 `languages` 对象中定义的键都会回退到项目配置根目录中的全局值。

## 语言键

语言键必须符合 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1) 中描述的语法。例如：

hugo.

yaml

toml

json

```
defaultContentLanguage: de
languages:
  de:
    weight: 1
  en-US:
    weight: 2
  pt-BR:
    weight: 3
```

```
defaultContentLanguage = 'de'
[languages]
  [languages.de]
    weight = 1
  [languages.en-US]
    weight = 2
  [languages.pt-BR]
    weight = 3
```

```
{
   "defaultContentLanguage": "de",
   "languages": {
      "de": {
         "weight": 1
      },
      "en-US": {
         "weight": 2
      },
      "pt-BR": {
         "weight": 3
      }
   }
}
```

也支持 [RFC 5646 § 2.2.7](https://datatracker.ietf.org/doc/html/rfc5646#section-2.2.7) 中定义的、带私人使用子标签的人工语言。语言键中省略 `art-x-` 前缀。例如：

hugo.

yaml

toml

json

```
defaultContentLanguage: en
languages:
  en:
    weight: 1
  hugolang:
    weight: 2
```

```
defaultContentLanguage = 'en'
[languages]
  [languages.en]
    weight = 1
  [languages.hugolang]
    weight = 2
```

```
{
   "defaultContentLanguage": "en",
   "languages": {
      "en": {
         "weight": 1
      },
      "hugolang": {
         "weight": 2
      }
   }
}
```

私人使用子标签不得超过 8 个字母数字字符。

## 示例

hugo.

yaml

toml

json

```
defaultContentLanguage: de
defaultContentLanguageInSubdir: true
disableDefaultSiteRedirect: false
languages:
  de:
    contentDir: content/de
    direction: ltr
    disabled: false
    label: Deutsch
    locale: de-DE
    params:
      subtitle: Referenz, Tutorials und Erklärungen
    title: Projekt Dokumentation
    weight: 1
  en:
    contentDir: content/en
    direction: ltr
    disabled: false
    label: English
    locale: en-US
    params:
      subtitle: Reference, Tutorials, and Explanations
    title: Project Documentation
    weight: 2
```

```
defaultContentLanguage = 'de'
defaultContentLanguageInSubdir = true
disableDefaultSiteRedirect = false
[languages]
  [languages.de]
    contentDir = 'content/de'
    direction = 'ltr'
    disabled = false
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
    [languages.de.params]
      subtitle = 'Referenz, Tutorials und Erklärungen'
  [languages.en]
    contentDir = 'content/en'
    direction = 'ltr'
    disabled = false
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
    [languages.en.params]
      subtitle = 'Reference, Tutorials, and Explanations'
```

```
{
   "defaultContentLanguage": "de",
   "defaultContentLanguageInSubdir": true,
   "disableDefaultSiteRedirect": false,
   "languages": {
      "de": {
         "contentDir": "content/de",
         "direction": "ltr",
         "disabled": false,
         "label": "Deutsch",
         "locale": "de-DE",
         "params": {
            "subtitle": "Referenz, Tutorials und Erklärungen"
         },
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "contentDir": "content/en",
         "direction": "ltr",
         "disabled": false,
         "label": "English",
         "locale": "en-US",
         "params": {
            "subtitle": "Reference, Tutorials, and Explanations"
         },
         "title": "Project Documentation",
         "weight": 2
      }
   }
}
```

在上面的例子中，如果[按文件名翻译](/docs/hugo/content-management/12-multilingual/#translation-by-file-name)，请省略 `contentDir`。

## 多主机

Hugo 支持多主机（multihost）配置中的多种语言。这意味着你可以为每种 `language` 配置一个 `baseURL`。

如果你为一种语言定义了 `baseURL`，就必须为所有语言定义唯一的 `baseURL`。

例如：

hugo.

yaml

toml

json

```
defaultContentLanguage: fr
languages:
  en:
    baseURL: https://en.example.org/
    label: English
    title: In English
    weight: 2
  fr:
    baseURL: https://fr.example.org
    label: Français
    title: En Français
    weight: 1
```

```
defaultContentLanguage = 'fr'
[languages]
  [languages.en]
    baseURL = 'https://en.example.org/'
    label = 'English'
    title = 'In English'
    weight = 2
  [languages.fr]
    baseURL = 'https://fr.example.org'
    label = 'Français'
    title = 'En Français'
    weight = 1
```

```
{
   "defaultContentLanguage": "fr",
   "languages": {
      "en": {
         "baseURL": "https://en.example.org/",
         "label": "English",
         "title": "In English",
         "weight": 2
      },
      "fr": {
         "baseURL": "https://fr.example.org",
         "label": "Français",
         "title": "En Français",
         "weight": 1
      }
   }
}
```

使用上述配置，Hugo 会发布两个站点，每个站点都有自己的根目录：

```
public
├── en
└── fr
```
