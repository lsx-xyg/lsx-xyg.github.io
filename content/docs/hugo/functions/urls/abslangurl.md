---
title: "urls.AbsLangURL"
weight: 1
---

# urls.AbsLangURL

返回带语言前缀（如果有）的绝对 URL。

语法
:   urls.AbsLangURL INPUT

返回值
:   string

别名
:   absLangURL

## 用法

`urls.AbsLangURL` 函数返回带语言前缀（如果有）的绝对 URL。函数根据给定输入、当前站点的语言前缀以及项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 构造 URL：

- 如果输入不以斜杠（`/`）开头，函数把语言前缀和输入追加到 `baseURL` 之后。
- 如果输入以斜杠开头，函数把语言前缀和输入追加到 `baseURL` 的协议与主机之后，忽略 `baseURL` 的路径部分。
- 如果输入是绝对 URL，或以 `//` 开头的协议相对 URL，函数原样返回输入。

多数情况下应省略开头的斜杠，这样结果中才会包含 `baseURL` 的路径部分。

语言前缀就是当前站点的语言键。除非在项目配置中把 [`defaultContentLanguageInSubdir`](https://gohugo.io/configuration/all/#defaultcontentlanguageinsubdir) 设为 `true`，否则函数会为[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)省略前缀。如果输入已经以语言前缀开头，函数不会重复添加。在单语言项目或 [multihost](https://gohugo.io/configuration/languages/#multihost) 项目中，本函数的行为与 [`urls.AbsURL`](https://gohugo.io/functions/urls/absurl/) 相同。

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
{{ urls.AbsLangURL "" }}            → https://example.org/en/
{{ urls.AbsLangURL "articles" }}    → https://example.org/en/articles
{{ urls.AbsLangURL "style.css" }}   → https://example.org/en/style.css
{{ urls.AbsLangURL "/" }}           → https://example.org/en/
{{ urls.AbsLangURL "/articles" }}   → https://example.org/en/articles
{{ urls.AbsLangURL "/style.css" }}  → https://example.org/en/style.css
{{ urls.AbsLangURL "en/articles" }} → https://example.org/en/articles
```

`baseURL` 为 `https://example.org/docs/` 时：

```
{{ urls.AbsLangURL "" }}            → https://example.org/docs/en/
{{ urls.AbsLangURL "articles" }}    → https://example.org/docs/en/articles
{{ urls.AbsLangURL "style.css" }}   → https://example.org/docs/en/style.css
{{ urls.AbsLangURL "/" }}           → https://example.org/en/
{{ urls.AbsLangURL "/articles" }}   → https://example.org/en/articles
{{ urls.AbsLangURL "/style.css" }}  → https://example.org/en/style.css
{{ urls.AbsLangURL "en/articles" }} → https://example.org/docs/en/articles
```

`baseURL` 为 `https://example.org/` 时的绝对 URL：

```
{{ urls.AbsLangURL "https://example.org" }}       → https://example.org
{{ urls.AbsLangURL "https://example.org/" }}      → https://example.org/
{{ urls.AbsLangURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.AbsLangURL "https://example.org/docs/" }} → https://example.org/docs/
{{ urls.AbsLangURL "https://www.example.org" }}   → https://www.example.org
{{ urls.AbsLangURL "https://www.example.org/" }}  → https://www.example.org/
```

`baseURL` 为 `https://example.org/docs/` 时的绝对 URL：

```
{{ urls.AbsLangURL "https://example.org" }}       → https://example.org
{{ urls.AbsLangURL "https://example.org/" }}      → https://example.org/
{{ urls.AbsLangURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.AbsLangURL "https://example.org/docs/" }} → https://example.org/docs/
{{ urls.AbsLangURL "https://www.example.org" }}   → https://www.example.org
{{ urls.AbsLangURL "https://www.example.org/" }}  → https://www.example.org/
```

协议相对 URL：

```
{{ urls.AbsLangURL "//example.com/a" }} → //example.com/a
```
