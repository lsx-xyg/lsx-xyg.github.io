---
title: "urls.RelLangURL"
weight: 9
---

# urls.RelLangURL

返回带语言前缀（如果有）的相对 URL。

语法
:   urls.RelLangURL INPUT

返回值
:   string

别名
:   relLangURL

## 用法

`urls.RelLangURL` 函数返回带语言前缀（如果有）的相对 URL。函数根据给定输入、当前站点的语言前缀以及项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 构造 URL：

- 如果输入不以斜杠（`/`）开头，函数把语言前缀和输入追加到 `baseURL` 的路径之后。
- 如果输入以斜杠开头，函数返回带语言前缀的输入，忽略 `baseURL` 的路径部分。
- 如果输入是以 `baseURL` 开头的绝对 URL，函数用 `baseURL` 的路径和语言前缀替换该 `baseURL`。
- 如果输入是其他绝对 URL，或以 `//` 开头的协议相对 URL，函数原样返回输入。

多数情况下应省略开头的斜杠，这样结果中才会包含 `baseURL` 的路径部分。

语言前缀就是当前站点的语言键。除非在项目配置中把 [`defaultContentLanguageInSubdir`](https://gohugo.io/configuration/all/#defaultcontentlanguageinsubdir) 设为 `true`，否则函数会为[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)省略前缀。如果输入已经以语言前缀开头，函数不会重复添加。在单语言项目或 [multihost](https://gohugo.io/configuration/languages/#multihost) 项目中，本函数的行为与 [`urls.RelURL`](https://gohugo.io/functions/urls/relurl/) 相同。

## 示例

以下示例使用这份项目配置，并给出渲染 `en` 站点时的结果：

项目配置如下，三种写法等价：

`hugo.yaml`

`hugo.toml`

`hugo.json`

```
baseURL: https://example.org/
defaultContentLanguage: en
defaultContentLanguageInSubdir: true
languages:
  en:
    weight: 1
  es:
    weight: 2
```

```
baseURL = 'https://example.org/'
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = true
[languages]
  [languages.en]
    weight = 1
  [languages.es]
    weight = 2
```

```
{
   "baseURL": "https://example.org/",
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": true,
   "languages": {
      "en": {
         "weight": 1
      },
      "es": {
         "weight": 2
      }
   }
}
```

```
{{ urls.RelLangURL "" }}            → /en/
{{ urls.RelLangURL "articles" }}    → /en/articles
{{ urls.RelLangURL "style.css" }}   → /en/style.css
{{ urls.RelLangURL "/" }}           → /en/
{{ urls.RelLangURL "/articles" }}   → /en/articles
{{ urls.RelLangURL "/style.css" }}  → /en/style.css
{{ urls.RelLangURL "en/articles" }} → /en/articles
```

`baseURL` 为 `https://example.org/docs/` 时：

```
{{ urls.RelLangURL "" }}            → /docs/en/
{{ urls.RelLangURL "articles" }}    → /docs/en/articles
{{ urls.RelLangURL "style.css" }}   → /docs/en/style.css
{{ urls.RelLangURL "/" }}           → /en/
{{ urls.RelLangURL "/articles" }}   → /en/articles
{{ urls.RelLangURL "/style.css" }}  → /en/style.css
{{ urls.RelLangURL "en/articles" }} → /docs/en/articles
```

`baseURL` 为 `https://example.org/` 时的绝对 URL：

```
{{ urls.RelLangURL "https://example.org" }}       → https://example.org
{{ urls.RelLangURL "https://example.org/" }}      → /en
{{ urls.RelLangURL "https://example.org/docs" }}  → /en/docs
{{ urls.RelLangURL "https://example.org/docs/" }} → /en/docs/
{{ urls.RelLangURL "https://www.example.org" }}   → https://www.example.org
{{ urls.RelLangURL "https://www.example.org/" }}  → https://www.example.org/
```

`baseURL` 为 `https://example.org/docs/` 时的绝对 URL：

```
{{ urls.RelLangURL "https://example.org" }}       → https://example.org
{{ urls.RelLangURL "https://example.org/" }}      → https://example.org/
{{ urls.RelLangURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.RelLangURL "https://example.org/docs/" }} → /docs/en
{{ urls.RelLangURL "https://www.example.org" }}   → https://www.example.org
{{ urls.RelLangURL "https://www.example.org/" }}  → https://www.example.org/
```

协议相对 URL：

```
{{ urls.RelLangURL "//example.com/a" }} → //example.com/a
```
