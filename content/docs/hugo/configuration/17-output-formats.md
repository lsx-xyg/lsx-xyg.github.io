---
title: "输出格式"
weight: 17
---

# 配置输出格式

配置输出格式。

*输出格式*（output format）是一组设置的集合，它定义了 Hugo 在构建期间如何渲染一个文件。例如，`html`、`json` 和 `rss` 都是内置的输出格式。

你可以用任意多种格式输出一个页面。可以定义任意数量的输出格式，只要每一个都解析到唯一的文件系统路径。

下面是表格形式的默认输出格式配置：

| type | mediaType | weight | baseName | isHTML | isPlainText | noUgly | notAlternative | path | permalinkable | protocol | rel | root | ugly |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 404 | text/html | 0 |  | true | false | false | true |  | true |  |  | false | true |
| alias | text/html | 0 |  | true | false | false | false |  | false |  |  | false | true |
| amp | text/html | 0 | index | true | false | false | false | amp | true |  | amphtml | false | false |
| calendar | text/calendar | 0 | index | false | true | false | false |  | false | webcal:// | alternate | false | false |
| css | text/css | 0 | styles | false | true | false | true |  | false |  | stylesheet | false | false |
| csv | text/csv | 0 | index | false | true | false | false |  | false |  | alternate | false | false |
| gotmpl | text/x-gotmpl | 0 |  | false | true | false | true |  | false |  |  | false | false |
| html | text/html | 10 | index | true | false | false | false |  | true |  | canonical | false | false |
| json | application/json | 0 | index | false | true | false | false |  | false |  | alternate | false | false |
| markdown | text/markdown | 0 | index | false | true | false | false |  | false |  | alternate | false | false |
| robots | text/plain | 0 | robots | false | true | false | false |  | false |  | alternate | true | false |
| rss | application/rss+xml | 0 | index | false | false | true | false |  | false |  | alternate | false | false |
| sitemap | application/xml | 0 | sitemap | false | false | false | false |  | false |  | sitemap | false | true |
| sitemapindex | application/xml | 0 | sitemap | false | false | false | false |  | false |  | sitemap | true | true |
| webappmanifest | application/manifest+json | 0 | manifest | false | true | false | true |  | false |  | manifest | false | false |

## 默认配置

以下是与上表匹配的默认配置：

hugo.

yaml

toml

json

```
outputFormats:
  '404':
    baseName: ''
    isHTML: true
    isPlainText: false
    mediaType: text/html
    noUgly: false
    notAlternative: true
    path: ''
    permalinkable: true
    protocol: ''
    rel: ''
    root: false
    ugly: true
    weight: 0
  alias:
    baseName: ''
    isHTML: true
    isPlainText: false
    mediaType: text/html
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: ''
    root: false
    ugly: true
    weight: 0
  amp:
    baseName: index
    isHTML: true
    isPlainText: false
    mediaType: text/html
    noUgly: false
    notAlternative: false
    path: amp
    permalinkable: true
    protocol: ''
    rel: amphtml
    root: false
    ugly: false
    weight: 0
  calendar:
    baseName: index
    isHTML: false
    isPlainText: true
    mediaType: text/calendar
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: webcal://
    rel: alternate
    root: false
    ugly: false
    weight: 0
  css:
    baseName: styles
    isHTML: false
    isPlainText: true
    mediaType: text/css
    noUgly: false
    notAlternative: true
    path: ''
    permalinkable: false
    protocol: ''
    rel: stylesheet
    root: false
    ugly: false
    weight: 0
  csv:
    baseName: index
    isHTML: false
    isPlainText: true
    mediaType: text/csv
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: alternate
    root: false
    ugly: false
    weight: 0
  gotmpl:
    baseName: ''
    isHTML: false
    isPlainText: true
    mediaType: text/x-gotmpl
    noUgly: false
    notAlternative: true
    path: ''
    permalinkable: false
    protocol: ''
    rel: ''
    root: false
    ugly: false
    weight: 0
  html:
    baseName: index
    isHTML: true
    isPlainText: false
    mediaType: text/html
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: true
    protocol: ''
    rel: canonical
    root: false
    ugly: false
    weight: 10
  json:
    baseName: index
    isHTML: false
    isPlainText: true
    mediaType: application/json
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: alternate
    root: false
    ugly: false
    weight: 0
  markdown:
    baseName: index
    isHTML: false
    isPlainText: true
    mediaType: text/markdown
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: alternate
    root: false
    ugly: false
    weight: 0
  robots:
    baseName: robots
    isHTML: false
    isPlainText: true
    mediaType: text/plain
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: alternate
    root: true
    ugly: false
    weight: 0
  rss:
    baseName: index
    isHTML: false
    isPlainText: false
    mediaType: application/rss+xml
    noUgly: true
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: alternate
    root: false
    ugly: false
    weight: 0
  sitemap:
    baseName: sitemap
    isHTML: false
    isPlainText: false
    mediaType: application/xml
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: sitemap
    root: false
    ugly: true
    weight: 0
  sitemapindex:
    baseName: sitemap
    isHTML: false
    isPlainText: false
    mediaType: application/xml
    noUgly: false
    notAlternative: false
    path: ''
    permalinkable: false
    protocol: ''
    rel: sitemap
    root: true
    ugly: true
    weight: 0
  webappmanifest:
    baseName: manifest
    isHTML: false
    isPlainText: true
    mediaType: application/manifest+json
    noUgly: false
    notAlternative: true
    path: ''
    permalinkable: false
    protocol: ''
    rel: manifest
    root: false
    ugly: false
    weight: 0
```

```
[outputFormats]
  [outputFormats.404]
    baseName = ''
    isHTML = true
    isPlainText = false
    mediaType = 'text/html'
    noUgly = false
    notAlternative = true
    path = ''
    permalinkable = true
    protocol = ''
    rel = ''
    root = false
    ugly = true
    weight = 0
  [outputFormats.alias]
    baseName = ''
    isHTML = true
    isPlainText = false
    mediaType = 'text/html'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = ''
    root = false
    ugly = true
    weight = 0
  [outputFormats.amp]
    baseName = 'index'
    isHTML = true
    isPlainText = false
    mediaType = 'text/html'
    noUgly = false
    notAlternative = false
    path = 'amp'
    permalinkable = true
    protocol = ''
    rel = 'amphtml'
    root = false
    ugly = false
    weight = 0
  [outputFormats.calendar]
    baseName = 'index'
    isHTML = false
    isPlainText = true
    mediaType = 'text/calendar'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = 'webcal://'
    rel = 'alternate'
    root = false
    ugly = false
    weight = 0
  [outputFormats.css]
    baseName = 'styles'
    isHTML = false
    isPlainText = true
    mediaType = 'text/css'
    noUgly = false
    notAlternative = true
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'stylesheet'
    root = false
    ugly = false
    weight = 0
  [outputFormats.csv]
    baseName = 'index'
    isHTML = false
    isPlainText = true
    mediaType = 'text/csv'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'alternate'
    root = false
    ugly = false
    weight = 0
  [outputFormats.gotmpl]
    baseName = ''
    isHTML = false
    isPlainText = true
    mediaType = 'text/x-gotmpl'
    noUgly = false
    notAlternative = true
    path = ''
    permalinkable = false
    protocol = ''
    rel = ''
    root = false
    ugly = false
    weight = 0
  [outputFormats.html]
    baseName = 'index'
    isHTML = true
    isPlainText = false
    mediaType = 'text/html'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = true
    protocol = ''
    rel = 'canonical'
    root = false
    ugly = false
    weight = 10
  [outputFormats.json]
    baseName = 'index'
    isHTML = false
    isPlainText = true
    mediaType = 'application/json'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'alternate'
    root = false
    ugly = false
    weight = 0
  [outputFormats.markdown]
    baseName = 'index'
    isHTML = false
    isPlainText = true
    mediaType = 'text/markdown'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'alternate'
    root = false
    ugly = false
    weight = 0
  [outputFormats.robots]
    baseName = 'robots'
    isHTML = false
    isPlainText = true
    mediaType = 'text/plain'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'alternate'
    root = true
    ugly = false
    weight = 0
  [outputFormats.rss]
    baseName = 'index'
    isHTML = false
    isPlainText = false
    mediaType = 'application/rss+xml'
    noUgly = true
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'alternate'
    root = false
    ugly = false
    weight = 0
  [outputFormats.sitemap]
    baseName = 'sitemap'
    isHTML = false
    isPlainText = false
    mediaType = 'application/xml'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'sitemap'
    root = false
    ugly = true
    weight = 0
  [outputFormats.sitemapindex]
    baseName = 'sitemap'
    isHTML = false
    isPlainText = false
    mediaType = 'application/xml'
    noUgly = false
    notAlternative = false
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'sitemap'
    root = true
    ugly = true
    weight = 0
  [outputFormats.webappmanifest]
    baseName = 'manifest'
    isHTML = false
    isPlainText = true
    mediaType = 'application/manifest+json'
    noUgly = false
    notAlternative = true
    path = ''
    permalinkable = false
    protocol = ''
    rel = 'manifest'
    root = false
    ugly = false
    weight = 0
```

```
{
   "outputFormats": {
      "404": {
         "baseName": "",
         "isHTML": true,
         "isPlainText": false,
         "mediaType": "text/html",
         "noUgly": false,
         "notAlternative": true,
         "path": "",
         "permalinkable": true,
         "protocol": "",
         "rel": "",
         "root": false,
         "ugly": true,
         "weight": 0
      },
      "alias": {
         "baseName": "",
         "isHTML": true,
         "isPlainText": false,
         "mediaType": "text/html",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "",
         "root": false,
         "ugly": true,
         "weight": 0
      },
      "amp": {
         "baseName": "index",
         "isHTML": true,
         "isPlainText": false,
         "mediaType": "text/html",
         "noUgly": false,
         "notAlternative": false,
         "path": "amp",
         "permalinkable": true,
         "protocol": "",
         "rel": "amphtml",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "calendar": {
         "baseName": "index",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/calendar",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "webcal://",
         "rel": "alternate",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "css": {
         "baseName": "styles",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/css",
         "noUgly": false,
         "notAlternative": true,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "stylesheet",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "csv": {
         "baseName": "index",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/csv",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "alternate",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "gotmpl": {
         "baseName": "",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/x-gotmpl",
         "noUgly": false,
         "notAlternative": true,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "html": {
         "baseName": "index",
         "isHTML": true,
         "isPlainText": false,
         "mediaType": "text/html",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": true,
         "protocol": "",
         "rel": "canonical",
         "root": false,
         "ugly": false,
         "weight": 10
      },
      "json": {
         "baseName": "index",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "application/json",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "alternate",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "markdown": {
         "baseName": "index",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/markdown",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "alternate",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "robots": {
         "baseName": "robots",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "text/plain",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "alternate",
         "root": true,
         "ugly": false,
         "weight": 0
      },
      "rss": {
         "baseName": "index",
         "isHTML": false,
         "isPlainText": false,
         "mediaType": "application/rss+xml",
         "noUgly": true,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "alternate",
         "root": false,
         "ugly": false,
         "weight": 0
      },
      "sitemap": {
         "baseName": "sitemap",
         "isHTML": false,
         "isPlainText": false,
         "mediaType": "application/xml",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "sitemap",
         "root": false,
         "ugly": true,
         "weight": 0
      },
      "sitemapindex": {
         "baseName": "sitemap",
         "isHTML": false,
         "isPlainText": false,
         "mediaType": "application/xml",
         "noUgly": false,
         "notAlternative": false,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "sitemap",
         "root": true,
         "ugly": true,
         "weight": 0
      },
      "webappmanifest": {
         "baseName": "manifest",
         "isHTML": false,
         "isPlainText": true,
         "mediaType": "application/manifest+json",
         "noUgly": false,
         "notAlternative": true,
         "path": "",
         "permalinkable": false,
         "protocol": "",
         "rel": "manifest",
         "root": false,
         "ugly": false,
         "weight": 0
      }
   }
}
```

`baseName`
:   （`string`）已发布文件的基本名。默认为 `index`。

`isHTML`
:   （`bool`）是否把该输出格式归类为 HTML。该值决定 Hugo 何时注入 LiveReload 脚本，并与 [`permalinkable`](#permalinkable) 一起决定 Hugo 是否生成[别名重定向](https://gohugo.io/content-management/urls/#aliases)。默认为 `false`。

`isPlainText`
:   （`bool`）是否把该输出格式的模板输出当作纯文本而不是 HTML 处理。对于 HTML 转义会破坏输出的格式（例如 JSON 或 CSV），应设为 `true`。默认为 `false`。下表显示了该设置如何影响模板。

| 影响 | `false` | `true` |
    | --- | --- | --- |
| Hugo 如何输出值 | Hugo 会转义值，使输出可以安全地用于 HTML。例如 `<` 变成 `&lt;`。 | Hugo 输出值时不转义。 |
| `partials.Include` 和 `partials.IncludeCached` 的返回类型 | `template.HTML` | `string` |
| 用于解析模板的 Go 包 | [`html/template`](https://pkg.go.dev/html/template) | [`text/template`](https://pkg.go.dev/text/template) |

要从可信来源输出值而不转义，请把它声明为 safe。详见 [safe 类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

`mediaType`
:   （`string`）已发布文件的[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)。必须与某个[已配置的媒体类型](https://gohugo.io/configuration/media-types/)匹配。

`notAlternative`
:   （`bool`）是否从 `Page` 对象上 `AlternativeOutputFormats` 方法返回的值中排除此输出格式。默认为 `false`。

`noUgly`
:   （`bool`）当项目配置中启用了 [`uglyURLs`](https://gohugo.io/configuration/ugly-urls/) 时，是否为此输出格式禁用丑陋 URL。默认为 `false`。

`path`
:   （`string`）此输出格式的[发布路径](https://gohugo.io/quick-reference/glossary/#publication-path)和 URL 路径的第一段。例如，如果把 `path` 设为 `feeds`，Hugo 会把 URL 路径为 `/posts/post-1/` 的页面在此输出格式下发布到 `feeds/posts/post-1/index.html`。如果省略，Hugo 会使用与该页面其它输出格式相同的发布路径。

`permalinkable`
:   （`bool`）在调用 `Page` 对象上的 `Permalink` 和 `RelPermalink` 方法时，是否返回渲染此输出格式的结果而不是主输出格式。与 [`isHTML`](#ishtml) 一起，必须为 `true` 才能创建[别名重定向](https://gohugo.io/content-management/urls/#aliases)。默认为 `false`，但 `html`、`amp` 和 `404` 输出格式默认为 `true`。

`protocol`
:   （`string`）此输出格式 URL 的协议（scheme）。例如 `https://` 或 `webcal://`。默认为项目配置中 `baseURL` 参数的 scheme，通常是 `https://`。

`rel`
:   （`string`）此输出格式与当前页面的关系。Hugo 用该属性来确定当前页面的[规范输出格式](https://gohugo.io/quick-reference/glossary/#canonical-output-format)。对于预定义的 `html` 输出格式，默认值为 `canonical`。对于所有其它预定义输出格式，默认值为 `alternate`。

`root`
:   （`bool`）是否把文件发布到 `public` 目录的根目录。默认为 `false`。

`ugly`
:   （`bool`）当项目配置中 [`uglyURLs`](https://gohugo.io/configuration/ugly-urls/) 为 `false` 时，是否为此输出格式启用丑陋 URL。默认为 `false`。

`weight`
:   （`int`）当设为非零值时，Hugo 会把 `weight` 作为排序输出格式的第一判据，否则回退到输出格式的名称。较轻的项浮到顶部，较重的项沉到底部。Hugo 按排序顺序依次渲染输出格式。默认为 `0`，但 `html` 输出格式的默认权重为 `10`。

## 修改输出格式

你可以修改任意默认输出格式。例如，当 Hugo 同时生成 `json` 和 `html` 时，调整 [`weight`](#weight) 让 `json` 排在 `html` 之前渲染：

hugo.

yaml

toml

json

```
outputFormats:
  html:
    weight: 2
  json:
    weight: 1
```

```
[outputFormats]
  [outputFormats.html]
    weight = 2
  [outputFormats.json]
    weight = 1
```

```
{
   "outputFormats": {
      "html": {
         "weight": 2
      },
      "json": {
         "weight": 1
      }
   }
}
```

修改默认输出格式时，你只需定义与默认值不同的那些属性。

## 创建输出格式

你可以按需创建新的输出格式。例如，按以下步骤为 Atom feed 创建一个输出格式。

Step 1
:   每个输出格式都需要一个媒体类型。Atom feed 使用 `application/atom+xml`，它不在[默认媒体类型](https://gohugo.io/configuration/media-types/)之中，因此请先创建它。

    hugo.

    yaml

    toml

    json

```
mediaTypes:
  application/atom+xml:
    suffixes:
    - atom
```

```
[mediaTypes]
  [mediaTypes.'application/atom+xml']
    suffixes = ['atom']
```

```
{
   "mediaTypes": {
      "application/atom+xml": {
         "suffixes": [
            "atom"
         ]
      }
   }
}
```

    更多信息参见[配置媒体类型](https://gohugo.io/configuration/media-types/)。

Step 2
:   创建新的输出格式：

    hugo.

    yaml

    toml

    json

```
outputFormats:
  atom:
    mediaType: application/atom+xml
    noUgly: true
```

```
[outputFormats]
  [outputFormats.atom]
    mediaType = 'application/atom+xml'
    noUgly = true
```

```
{
   "outputFormats": {
      "atom": {
         "mediaType": "application/atom+xml",
         "noUgly": true
      }
   }
}
```

    新输出格式的所有其它属性都使用默认设置。

Step 3
:   指定要为此输出格式渲染的页面 [kind](https://gohugo.io/quick-reference/glossary/#kind)：

    hugo.

    yaml

    toml

    json

```
outputs:
  home:
  - html
  - rss
  - atom
  section:
  - html
  - rss
  - atom
  taxonomy:
  - html
  - rss
  - atom
  term:
  - html
  - rss
  - atom
```

```
[outputs]
  home = ['html', 'rss', 'atom']
  section = ['html', 'rss', 'atom']
  taxonomy = ['html', 'rss', 'atom']
  term = ['html', 'rss', 'atom']
```

```
{
   "outputs": {
      "home": [
         "html",
         "rss",
         "atom"
      ],
      "section": [
         "html",
         "rss",
         "atom"
      ],
      "taxonomy": [
         "html",
         "rss",
         "atom"
      ],
      "term": [
         "html",
         "rss",
         "atom"
      ]
   }
}
```

    更多信息参见[配置输出](https://gohugo.io/configuration/outputs/)。

Step 4
:   创建模板来渲染该输出格式。Atom feed 是列表，因此请创建列表模板。使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)找到正确的模板路径：

```
layouts/list.atom.atom
```

    可以以[内嵌 RSS 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/rss.xml)作为模板的范本。

## 列出输出格式

每个 `Page` 对象提供两个访问输出格式的方法。[`OutputFormats`](https://gohugo.io/methods/page/outputformats/) 方法返回所有输出格式（包括当前格式），[`AlternativeOutputFormats`](https://gohugo.io/methods/page/alternativeoutputformats/) 方法返回除当前格式之外的所有输出格式。例如，用 `AlternativeOutputFormats` 方法在 `head` 元素中为每个替代输出格式创建一个 `link` 元素：

```
{{ range .AlternativeOutputFormats }}
  <link rel="{{ .Rel }}" type="{{ .MediaType.Type }}" href="{{ .Permalink | safeURL }}">
{{ end }}
```

## 链接到输出格式

`Page` 对象的 [`Permalink`](https://gohugo.io/methods/page/permalink/) 和 [`RelPermalink`](https://gohugo.io/methods/page/relpermalink/) 方法返回的 URL 取决于当前输出格式。对于 [`permalinkable`](#permalinkable) 设为 `true` 的输出格式（如 `html` 和 `amp`），这些方法返回该格式自身的 URL。对于所有其它输出格式，方法返回页面的[主输出格式](https://gohugo.io/quick-reference/glossary/#primary-output-format) URL。

例如，在 `page.json` 模板中，这些方法返回以下值：

```
{{ .RelPermalink }} → /that-page/
{{ with .OutputFormats.Get "json" }}
  {{ .RelPermalink }} → /that-page/index.json
{{ end }}
```

要让这些方法返回当前模板输出格式的 URL，请为该格式把 [`permalinkable`](#permalinkable) 设为 `true`。

当 `json` 输出格式的 `permalinkable` 设为 `true` 时，在同一个 `page.json` 模板中，这些方法返回以下值：

```
{{ .RelPermalink }} → /that-page/index.json
{{ with .OutputFormats.Get "html" }}
  {{ .RelPermalink }} → /that-page/
{{ end }}
```

## 模板选择

每个输出格式都需要一个模板。在模板文件名中包含输出格式名，例如 `layouts/section.rss.xml`，Hugo 会使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)来选择模板。
