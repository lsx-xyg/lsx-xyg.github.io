---
title: "多语言模式"
weight: 12
---

# 多语言模式

针对每种语言和区域对项目做本地化，包括译文、图片、日期、货币、数字、百分比和排序规则。Hugo 的多语言框架支持单主机（single-host）和多主机（multihost）配置。

## 配置

参见[配置语言](https://gohugo.io/configuration/languages/)。

## 翻译内容

管理内容译文有两种方式：按文件名或用目录。两者都会为每页分配一种语言。

Hugo 通过页面的翻译键（translation key）把各篇译文关联起来。翻译键是 front matter 中 [`translationKey`](https://gohugo.io/content-management/front-matter/#translationkey) 字段的值（如已设置），否则是页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。逻辑路径不包含语言，因此逻辑路径相同的不同语言页面互为译文。要关联逻辑路径不同的译文，请设置 `translationKey` 字段，参见[绕过默认关联](https://gohugo.io/content-management/multilingual/#bypassing-default-linking)。

### 按文件名翻译

给定以下内容：

```
content/
├── about.en.md
└── about.fr.md
```

Hugo 根据文件名中的语言键 `en` 或 `fr` 为每页分配语言。两页逻辑路径都是 `/about`，因此互为译文。

文件名中的语言键必须小写。例如，用 `about.en-us.md` 而不是 `about.en-US.md`。

如果文件名没有语言键，Hugo 把页面分配给默认语言。

### 按目录翻译

要为每种语言使用不同的内容目录，在项目配置中设置每种语言的 `contentDir`：

hugo.

yaml

toml

json

```
languages:
  en:
    contentDir: content/english
    label: English
    weight: 10
  fr:
    contentDir: content/french
    label: Français
    weight: 20
```

```
[languages]
  [languages.en]
    contentDir = 'content/english'
    label = 'English'
    weight = 10
  [languages.fr]
    contentDir = 'content/french'
    label = 'Français'
    weight = 20
```

```
{
   "languages": {
      "en": {
         "contentDir": "content/english",
         "label": "English",
         "weight": 10
      },
      "fr": {
         "contentDir": "content/french",
         "label": "Français",
         "weight": 20
      }
   }
}
```

`contentDir` 的值可以是任何有效路径，包括绝对路径。各内容目录不得重叠。

用上面的配置和以下内容：

```
content/
├── english/
│   └── about.md
└── french/
    └── about.md
```

Hugo 根据包含页面的内容目录为每页分配语言。页面的逻辑路径相对于其内容目录，因此两页逻辑路径都是 `/about`，互为译文。

### 绕过默认关联

front matter 中 `translationKey` 相同的页面互为译文，无论其逻辑路径如何。

给定以下内容：

```
content/
├── presentation/
│   └── a-propos.fr.md
├── about-us.en.md
└── om.nn.md
```

在三页的 front matter 中设置相同的 `translationKey`：

content/about-us.en.md

yaml

toml

json

```
---
title: About us
translationKey: about
---
```

```
+++
title = 'About us'
translationKey = 'about'
+++
```

```
{
   "title": "About us",
   "translationKey": "about"
}
```

这三页互为译文，尽管它们的逻辑路径分别是 `/about-us`、`/om` 和 `/presentation/a-propos`。

如果你在一个页面上设置了 `translationKey` 字段，就要在它的所有译文上都设置。设置了 `translationKey` 的页面不会与逻辑路径相同但没有 `translationKey` 的页面互为译文。

### 本地化永久链接

默认情况下，逻辑路径相同的译文除了语言前缀外，URL 相同。

要本地化 URL，在 front matter 中设置 [`slug`](https://gohugo.io/content-management/urls/#slug) 或 [`url`](https://gohugo.io/content-management/urls/#url)。

例如，法语译文可以有自己的本地化 slug。

content/about.fr.md

yaml

toml

json

```
---
slug: a-propos
title: A Propos
---
```

```
+++
slug = 'a-propos'
title = 'A Propos'
+++
```

```
{
   "slug": "a-propos",
   "title": "A Propos"
}
```

生成的 URL 将是：

```
content/about.md    → https://example.org/about/
content/about.fr.md → https://example.org/fr/a-propos/
```

两页仍作为彼此的译文保持关联。

[v0.167.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)

当你在 `section`、`taxonomy` 或 `term` 页面上设置 `slug` 时，Hugo 会把它应用到其下页面的 URL。例如，要本地化 `products` section 及其后代的 URL：

content/products/_index.fr.md

yaml

toml

json

```
---
slug: produits
title: Produits
---
```

```
+++
slug = 'produits'
title = 'Produits'
+++
```

```
{
   "slug": "produits",
   "title": "Produits"
}
```

生成的 URL 将是：

```
content/products/_index.fr.md             → https://example.org/fr/produits/
content/products/electronics/_index.fr.md → https://example.org/fr/produits/electronics/
content/products/electronics/tv.fr.md     → https://example.org/fr/produits/electronics/tv/
```

### 页面包

Hugo 为[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)分配语言的方式与为页面分配语言的方式相同：按文件名（如 `header.fr.jpg`）或按内容目录（如 `french/about/header.jpg`）。文件名中没有语言键的页面资源属于所有语言。

为避免重复文件，[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)还包含其译文页面包中的页面资源，内容文件（如 Markdown 文件）除外。例如，给定以下内容：

```
content/
└── about/
    ├── header.en.jpg
    ├── index.de.md
    ├── index.en.md
    ├── index.fr.md
    └── map.fr.jpg
```

德语页面有两个页面资源：`header.en.jpg` 和 `map.fr.jpg`，尽管该页面包中没有任何德语资源。

如果两个或更多译文拥有名称相同（除语言键外）的页面资源，页面会使用自己语言中的那个页面资源。如果自己的语言没有该资源，Hugo 会使用其他某一种语言的页面资源。要控制每种语言使用哪个页面资源，请为每种语言各添加一个。

## 字符串翻译

参见 [`lang.Translate`](https://gohugo.io/functions/lang/translate/) 函数。

## 本地化

以下本地化示例假设项目的主要语言是英语，并翻译成法语和德语。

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
    weight: 3
  en:
    contentDir: content/en
    label: English
    weight: 1
  fr:
    contentDir: content/fr
    label: Français
    weight: 2
```

```
defaultContentLanguage = 'en'
[languages]
  [languages.de]
    contentDir = 'content/de'
    label = 'Deutsch'
    weight = 3
  [languages.en]
    contentDir = 'content/en'
    label = 'English'
    weight = 1
  [languages.fr]
    contentDir = 'content/fr'
    label = 'Français'
    weight = 2
```

```
{
   "defaultContentLanguage": "en",
   "languages": {
      "de": {
         "contentDir": "content/de",
         "label": "Deutsch",
         "weight": 3
      },
      "en": {
         "contentDir": "content/en",
         "label": "English",
         "weight": 1
      },
      "fr": {
         "contentDir": "content/fr",
         "label": "Français",
         "weight": 2
      }
   }
}
```

### 日期

给定如下 front matter：

hugo.

yaml

toml

json

```
date: 2021-11-03T12:34:56+01:00
```

```
date = 2021-11-03T12:34:56+01:00
```

```
{
   "date": "2021-11-03T12:34:56+01:00"
}
```

以及如下模板代码：

```
{{ .Date | time.Format ":date_full" }}
```

渲染后的页面显示：

| 语言 | 值 |
| --- | --- |
| English | Wednesday, November 3, 2021 |
| Français | mercredi 3 novembre 2021 |
| Deutsch | Mittwoch, 3. November 2021 |

详情参见 [`time.Format`](https://gohugo.io/functions/time/format/)。

### 货币

给定如下模板代码：

```
{{ 512.5032 | lang.FormatCurrency 2 "USD" }}
```

渲染后的页面显示：

| 语言 | 值 |
| --- | --- |
| English | $512.50 |
| Français | 512,50 $US |
| Deutsch | 512,50 $ |

详情参见 [lang.FormatCurrency](https://gohugo.io/functions/lang/formatcurrency/) 和 [lang.FormatAccounting](https://gohugo.io/functions/lang/formataccounting/)。

### 数字

给定如下模板代码：

```
{{ 512.5032 | lang.FormatNumber 2 }}
```

渲染后的页面显示：

| 语言 | 值 |
| --- | --- |
| English | 512.50 |
| Français | 512,50 |
| Deutsch | 512,50 |

详情参见 [lang.FormatNumber](https://gohugo.io/functions/lang/formatnumber/) 和 [lang.FormatNumberCustom](https://gohugo.io/functions/lang/formatnumbercustom/)。

### 百分比

给定如下模板代码：

```
{{ 512.5032 | lang.FormatPercent 2 }}
```

渲染后的页面显示：

| 语言 | 值 |
| --- | --- |
| English | 512.50% |
| Français | 512,50 % |
| Deutsch | 512,50 % |

详情参见 [lang.FormatPercent](https://gohugo.io/functions/lang/formatpercent/)。

## 菜单

菜单项的本地化取决于你如何定义它们：

- 当你用 section 页面菜单[自动定义](https://gohugo.io/content-management/menus/#define-automatically)菜单项时，必须用翻译表来本地化每一项。
- 当你在 [front matter](https://gohugo.io/content-management/menus/#define-in-front-matter) 中定义菜单项时，它们已基于 front matter 本身完成本地化。如果 front matter 中的值不够，用翻译表来本地化每一项。
- 当你在[项目配置](https://gohugo.io/content-management/menus/#define-in-project-configuration)中定义菜单项时，必须在每个语言键下创建特定于语言的菜单项。如果菜单项名称不够，用翻译表来本地化每一项。

### 特定于语言的菜单

用单个配置文件，或用配置目录结构来定义特定于语言的菜单项。

#### 单个配置文件

对于条目不多的简单菜单，用单个配置文件。例如：

hugo.

yaml

toml

json

```
languages:
  de:
    label: Deutsch
    locale: de-DE
    menus:
      main:
      - name: Produkte
        pageRef: /products
        weight: 10
      - name: Leistungen
        pageRef: /services
        weight: 20
    weight: 1
  en:
    label: English
    locale: en-US
    menus:
      main:
      - name: Products
        pageRef: /products
        weight: 10
      - name: Services
        pageRef: /services
        weight: 20
    weight: 2
```

```
[languages]
  [languages.de]
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 1
    [languages.de.menus]
      [[languages.de.menus.main]]
        name = 'Produkte'
        pageRef = '/products'
        weight = 10
      [[languages.de.menus.main]]
        name = 'Leistungen'
        pageRef = '/services'
        weight = 20
  [languages.en]
    label = 'English'
    locale = 'en-US'
    weight = 2
    [languages.en.menus]
      [[languages.en.menus.main]]
        name = 'Products'
        pageRef = '/products'
        weight = 10
      [[languages.en.menus.main]]
        name = 'Services'
        pageRef = '/services'
        weight = 20
```

```
{
   "languages": {
      "de": {
         "label": "Deutsch",
         "locale": "de-DE",
         "menus": {
            "main": [
               {
                  "name": "Produkte",
                  "pageRef": "/products",
                  "weight": 10
               },
               {
                  "name": "Leistungen",
                  "pageRef": "/services",
                  "weight": 20
               }
            ]
         },
         "weight": 1
      },
      "en": {
         "label": "English",
         "locale": "en-US",
         "menus": {
            "main": [
               {
                  "name": "Products",
                  "pageRef": "/products",
                  "weight": 10
               },
               {
                  "name": "Services",
                  "pageRef": "/services",
                  "weight": 20
               }
            ]
         },
         "weight": 2
      }
   }
}
```

#### 配置目录

对于更复杂的菜单结构，创建一个[配置目录](https://gohugo.io/configuration/introduction/#configuration-directory)，把菜单项拆分到多个文件中，每种语言一个文件。例如：

```
config/
└── _default/
    ├── menus.de.toml
    ├── menus.en.toml
    └── hugo.toml
```

config/_default/menus.de.toml

yaml

toml

json

```
main:
- name: Produkte
  pageRef: /products
  weight: 10
- name: Leistungen
  pageRef: /services
  weight: 20
```

```
[[main]]
  name = 'Produkte'
  pageRef = '/products'
  weight = 10
[[main]]
  name = 'Leistungen'
  pageRef = '/services'
  weight = 20
```

```
{
   "main": [
      {
         "name": "Produkte",
         "pageRef": "/products",
         "weight": 10
      },
      {
         "name": "Leistungen",
         "pageRef": "/services",
         "weight": 20
      }
   ]
}
```

config/_default/menus.en.toml

yaml

toml

json

```
main:
- name: Products
  pageRef: /products
  weight: 10
- name: Services
  pageRef: /services
  weight: 20
```

```
[[main]]
  name = 'Products'
  pageRef = '/products'
  weight = 10
[[main]]
  name = 'Services'
  pageRef = '/services'
  weight = 20
```

```
{
   "main": [
      {
         "name": "Products",
         "pageRef": "/products",
         "weight": 10
      },
      {
         "name": "Services",
         "pageRef": "/services",
         "weight": 20
      }
   ]
}
```

### 使用翻译表

在渲染每个菜单项中显示的文本时，[示例菜单模板](https://gohugo.io/templates/menu/#example)会这样做：

```
{{ or (T .Identifier) .Name | safeHTML }}
```

它用菜单项的 `identifier` 查询当前语言的翻译表，并返回翻译后的字符串。如果翻译表不存在，或翻译表中没有 `identifier` 键，就回退到 `name`。

`identifier` 取决于你如何定义菜单项：

- 如果你用 section 页面菜单[自动定义](https://gohugo.io/content-management/menus/#define-automatically)菜单项，`identifier` 就是页面的 `.Section`。
- 如果你在[项目配置](https://gohugo.io/content-management/menus/#define-in-project-configuration)或 [front matter](https://gohugo.io/content-management/menus/#define-in-front-matter) 中定义菜单项，把 `identifier` 属性设为想要的值。

例如，如果你在项目配置中定义菜单项：

hugo.

yaml

toml

json

```
menus:
  main:
  - identifier: products
    name: Products
    pageRef: /products
    weight: 10
  - identifier: services
    name: Services
    pageRef: /services
    weight: 20
```

```
[menus]
  [[menus.main]]
    identifier = 'products'
    name = 'Products'
    pageRef = '/products'
    weight = 10
  [[menus.main]]
    identifier = 'services'
    name = 'Services'
    pageRef = '/services'
    weight = 20
```

```
{
   "menus": {
      "main": [
         {
            "identifier": "products",
            "name": "Products",
            "pageRef": "/products",
            "weight": 10
         },
         {
            "identifier": "services",
            "name": "Services",
            "pageRef": "/services",
            "weight": 20
         }
      ]
   }
}
```

在翻译表中创建相应的条目：

i18n/de.yaml

yaml

toml

json

```
products: Produkte
services: Leistungen
```

```
products = 'Produkte'
services = 'Leistungen'
```

```
{
   "products": "Produkte",
   "services": "Leistungen"
}
```

## 缺失的译文

如果某个字符串没有当前语言的译文，Hugo 会使用默认语言的值。如果没有设置默认值，会显示空字符串。

翻译 Hugo 站点时，有一个缺失译文的可视化指示器会很有帮助。[`enableMissingTranslationPlaceholders`](https://gohugo.io/configuration/all/#enablemissingtranslationplaceholders) 配置设置会用占位符 `[i18n] identifier` 标记所有未翻译的字符串，其中 `identifier` 是缺失译文的 id。

Hugo 会用这些缺失译文占位符生成你的网站。这可能不适合生产环境。

要用其他语言的页面填充缺失的内容译文，用 [`lang.Merge`](https://gohugo.io/functions/lang/merge/) 函数。

要查找缺失的翻译字符串，用 `--printI18nWarnings` 标志运行 Hugo：

```
hugo build --printI18nWarnings | grep i18n
i18n|MISSING_TRANSLATION|en|wordCount
```

## 多语言主题支持

要在主题中支持多语言模式，模板中的 URL 需要考虑一些事项。如果有不止一种语言，URL 必须满足以下条件：

- 来自内置的 `.Permalink` 或 `.RelPermalink`
- 用 [`urls.RelLangURL`](https://gohugo.io/functions/urls/rellangurl/) 或 [`urls.AbsLangURL`](https://gohugo.io/functions/urls/abslangurl/) 函数构造，或以 `{{ .LanguagePrefix }}` 为前缀

如果定义了不止一种语言，`LanguagePrefix` 方法返回 `/en`（或当前语言对应的前缀）。如果未启用，它返回空字符串（因此对于单语言 Hugo 站点无害）。

## 生成多语言内容

如果你把译文内容组织在同一目录中：

```
hugo new content post/test.en.md
hugo new content post/test.de.md
```

如果你把译文内容组织在不同目录中：

```
hugo new content content/en/post/test.md
hugo new content content/de/post/test.md
```
