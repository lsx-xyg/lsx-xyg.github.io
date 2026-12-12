---
title: "Aliases"
---

# Aliases

返回 front matter 中定义的别名，按当前内容维度解析，形式为站点相对 URL。

语法
:   PAGE.Aliases

返回值
:   []string

`Page` 对象上的 `Aliases` 方法以服务器相对 URL 的形式返回 [`aliases`](https://gohugo.io/content-management/front-matter/#aliases) front matter 字段中定义的值，并根据当前[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)解析。

`Aliases` 方法有利于生成 `_redirects` 文件，该文件为每个别名包含源 URL、目标 URL 和 HTTP 状态码。你可以把 `_redirects` 文件用于 Cloudflare、GitLab Pages 和 Netlify 等托管服务。

## 重定向

默认情况下，Hugo 通过为每个别名路径创建单独的 HTML 文件来处理别名。这些文件包含一个 `meta http-equiv="refresh"` 标签，通过浏览器重定向访问者。

客户端重定向适用于任何托管服务，但生成一个统一的 `_redirects` 文件可让托管服务在服务器级别处理重定向。服务器端重定向更高效，因为浏览器在导航到新 URL 之前无需加载中间 HTML 页面。

你可以用类似的通用方法生成 `.htaccess` 文件。

## 示例

以下示例演示如何配置站点并创建模板，以自动生成 `_redirects` 文件。

### 内容结构

这个多语言示例的内容结构如下：

```
content/
├── examples/
│   ├── a.de.md   aliases = ['a-old']
│   ├── a.en.md   aliases = ['a-old', 'a-older']
│   ├── b.de.md   aliases = ['b-old']
│   └── b.en.md   aliases = ['b-old', 'b-older']
└── _index.md
```

在上面的示例中，别名是[页面相对](https://gohugo.io/quick-reference/glossary/#page-relative)的。要指定[站点相对](https://gohugo.io/quick-reference/glossary/#site-relative)路径，请在条目前加一个斜杠（`/`）。两种形式都会被解析为[服务器相对](https://gohugo.io/quick-reference/glossary/#server-relative)路径。

页面相对路径也可以包含目录遍历：

| 路径类型 | 文件路径 | 别名 | 服务器相对路径 |
| --- | --- | --- | --- |
| 页面相对 | `content/examples/a.en.md` | `a-old` | `/en/examples/a-old` |
| 页面相对 | `content/examples/a.en.md` | `../a-old` | `/en/a-old` |
| 站点相对 | `content/examples/a.en.md` | `/a-old` | `/en/a-old` |

### 项目配置

要实现这一点，你必须把项目配置更新为：

1. 通过把 `disableAliases` 设为 `true` 禁用默认 HTML 重定向文件的生成。
2. 定义一个名为 `text/redirects` 的[媒体类型](https://gohugo.io/configuration/media-types/)来处理该文件格式。
3. 定义一个名为 `redirects` 的自定义[输出格式](https://gohugo.io/configuration/output-formats/)，把文件名设为 `_redirects` 并放置在已发布站点的根目录。
4. 配置首页的[输出](https://gohugo.io/configuration/outputs/)，使其除了 `html` 外还包含 `redirects` 格式。

hugo.

yaml

toml

json

```
baseURL: https://example.org/
defaultContentLanguage: en
defaultContentLanguageInSubdir: true
disableAliases: true
languages:
  de:
    direction: ltr
    locale: de-DE
    name: Deutsch
    title: My Site in German
    weight: 2
  en:
    direction: ltr
    locale: en-US
    name: English
    title: My Site in English
    weight: 1
mediaTypes:
  text/redirects:
    delimiter: ''
outputFormats:
  redirects:
    baseName: _redirects
    isPlainText: true
    mediaType: text/redirects
    root: true
outputs:
  home:
  - html
  - redirects
```

```
baseURL = 'https://example.org/'
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = true
disableAliases = true
[languages]
  [languages.de]
    direction = 'ltr'
    locale = 'de-DE'
    name = 'Deutsch'
    title = 'My Site in German'
    weight = 2
  [languages.en]
    direction = 'ltr'
    locale = 'en-US'
    name = 'English'
    title = 'My Site in English'
    weight = 1
[mediaTypes]
  [mediaTypes.'text/redirects']
    delimiter = ''
[outputFormats]
  [outputFormats.redirects]
    baseName = '_redirects'
    isPlainText = true
    mediaType = 'text/redirects'
    root = true
[outputs]
  home = ['html', 'redirects']
```

```
{
   "baseURL": "https://example.org/",
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": true,
   "disableAliases": true,
   "languages": {
      "de": {
         "direction": "ltr",
         "locale": "de-DE",
         "name": "Deutsch",
         "title": "My Site in German",
         "weight": 2
      },
      "en": {
         "direction": "ltr",
         "locale": "en-US",
         "name": "English",
         "title": "My Site in English",
         "weight": 1
      }
   },
   "mediaTypes": {
      "text/redirects": {
         "delimiter": ""
      }
   },
   "outputFormats": {
      "redirects": {
         "baseName": "_redirects",
         "isPlainText": true,
         "mediaType": "text/redirects",
         "root": true
      }
   },
   "outputs": {
      "home": [
         "html",
         "redirects"
      ]
   }
}
```

### 模板实现

接下来，专门为 `redirects` 输出格式创建一个首页模板。以下模板遍历每种语言中的每个页面并提取其别名。

为确保生成的 `_redirects` 文件有效，模板使用 [`strings.FindRE`](https://gohugo.io/functions/strings/findre/) 函数检查别名字符串中是否包含制表符或换行符等空白。如果检测到空白，Hugo 会抛出错误并使构建失败，以防止生成无效文件。

如果两个或更多页面定义了相同的别名，或某个别名与现有页面的 URL 匹配，模板也会使构建失败。当 `disableAliases` 为 `true` 时，`--printPathWarnings` 标志无法检测这些冲突。如果别名与现有页面的 URL 匹配，某些托管服务会提供该页面，而另一些则会执行重定向。

layouts/home.redirects

```
{{- if site.IsDefault -}}
  {{- $seen := newScratch -}}
  {{- range hugo.Sites -}}
    {{- range $p := .Pages -}}
      {{- $seen.Set (strings.TrimSuffix "/" $p.RelPermalink) $p.String -}}
    {{- end -}}
  {{- end -}}
  {{- range hugo.Sites -}}
    {{- range $p := .Pages -}}
      {{- range $alias := .Aliases -}}
        {{- if findRE `\s` $alias -}}
          {{- errorf "One of the front matter aliases in %q contains whitespace" $p.String -}}
        {{- end -}}
        {{- with $seen.Get (strings.TrimSuffix "/" $alias) -}}
          {{- errorf "The front matter alias %q in %q conflicts with %q" $alias $p.String . -}}
        {{- end -}}
        {{- $seen.Set (strings.TrimSuffix "/" $alias) $p.String -}}
        {{- printf "%s %s 301\n" $alias $p.RelPermalink -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

为跟踪 URL，模板使用 [`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/) 函数而非 [`collections.Merge`](https://gohugo.io/functions/collections/merge/) 函数。向 `Scratch` 对象添加键不会复制 map，而合并会为每个别名复制 map，从而拖慢拥有大量别名的项目的构建。

### 生成的输出

Hugo 处理模板后，会生成一份干净的重定向规则列表。每行遵循所需格式：源 URL、目标 URL 和 HTTP 状态码。

生成的 `_redirects` 文件如下所示：

```
/de/examples/a-old /de/examples/a/ 301
/de/examples/b-old /de/examples/b/ 301
/en/examples/b-old /en/examples/b/ 301
/en/examples/b-older /en/examples/b/ 301
/en/examples/a-old /en/examples/a/ 301
/en/examples/a-older /en/examples/a/ 301
```
