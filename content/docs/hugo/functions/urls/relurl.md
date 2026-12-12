---
title: "urls.RelURL"
weight: 11
---

# urls.RelURL

返回相对 URL。

语法
:   urls.RelURL INPUT

返回值
:   string

别名
:   relURL

## 用法

`urls.RelURL` 函数返回相对 URL。函数根据给定输入和项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 构造 URL：

- 如果输入不以斜杠（`/`）开头，函数把输入追加到 `baseURL` 的路径之后。
- 如果输入以斜杠开头，函数返回输入，忽略 `baseURL` 的路径部分。
- 如果输入是以 `baseURL` 开头的绝对 URL，函数用 `baseURL` 的路径替换该 `baseURL`。
- 如果输入是其他绝对 URL，或以 `//` 开头的协议相对 URL，函数原样返回输入。

多数情况下应省略开头的斜杠，这样结果中才会包含 `baseURL` 的路径部分。

在多语言项目中，若要添加语言前缀，请使用 [`urls.RelLangURL`](https://gohugo.io/functions/urls/rellangurl/) 函数。

## 示例

以下示例的 `baseURL` 为 `https://example.org/`：

```
{{ urls.RelURL "" }}           → /
{{ urls.RelURL "articles" }}   → /articles
{{ urls.RelURL "style.css" }}  → /style.css
{{ urls.RelURL "/" }}          → /
{{ urls.RelURL "/articles" }}  → /articles
{{ urls.RelURL "/style.css" }} → /style.css
```

`baseURL` 为 `https://example.org/docs/` 时：

```
{{ urls.RelURL "" }}           → /docs/
{{ urls.RelURL "articles" }}   → /docs/articles
{{ urls.RelURL "style.css" }}  → /docs/style.css
{{ urls.RelURL "/" }}          → /
{{ urls.RelURL "/articles" }}  → /articles
{{ urls.RelURL "/style.css" }} → /style.css
```

`baseURL` 为 `https://example.org/` 时的绝对 URL：

```
{{ urls.RelURL "https://example.org" }}       → https://example.org
{{ urls.RelURL "https://example.org/" }}      → /
{{ urls.RelURL "https://example.org/docs" }}  → /docs
{{ urls.RelURL "https://example.org/docs/" }} → /docs/
{{ urls.RelURL "https://www.example.org" }}   → https://www.example.org
{{ urls.RelURL "https://www.example.org/" }}  → https://www.example.org/
```

`baseURL` 为 `https://example.org/docs/` 时的绝对 URL：

```
{{ urls.RelURL "https://example.org" }}       → https://example.org
{{ urls.RelURL "https://example.org/" }}      → https://example.org/
{{ urls.RelURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.RelURL "https://example.org/docs/" }} → /docs
{{ urls.RelURL "https://www.example.org" }}   → https://www.example.org
{{ urls.RelURL "https://www.example.org/" }}  → https://www.example.org/
```

协议相对 URL：

```
{{ urls.RelURL "//example.com/a" }} → //example.com/a
```
