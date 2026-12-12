---
title: "urls.AbsURL"
weight: 2
---

# urls.AbsURL

返回绝对 URL。

语法
:   urls.AbsURL INPUT

返回值
:   string

别名
:   absURL

## 用法

`urls.AbsURL` 函数返回绝对 URL。函数根据给定输入和项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 构造 URL：

- 如果输入不以斜杠（`/`）开头，函数把输入追加到 `baseURL` 之后。
- 如果输入以斜杠开头，函数把输入追加到 `baseURL` 的协议与主机之后，忽略 `baseURL` 的路径部分。
- 如果输入是绝对 URL，或以 `//` 开头的协议相对 URL，函数原样返回输入。

多数情况下应省略开头的斜杠，这样结果中才会包含 `baseURL` 的路径部分。

在多语言项目中，若要添加语言前缀，请使用 [`urls.AbsLangURL`](https://gohugo.io/functions/urls/abslangurl/) 函数。

## 示例

以下示例的 `baseURL` 为 `https://example.org/`：

```
{{ urls.AbsURL "" }}           → https://example.org/
{{ urls.AbsURL "articles" }}   → https://example.org/articles
{{ urls.AbsURL "style.css" }}  → https://example.org/style.css
{{ urls.AbsURL "/" }}          → https://example.org/
{{ urls.AbsURL "/articles" }}  → https://example.org/articles
{{ urls.AbsURL "/style.css" }} → https://example.org/style.css
```

`baseURL` 为 `https://example.org/docs/` 时：

```
{{ urls.AbsURL "" }}           → https://example.org/docs/
{{ urls.AbsURL "articles" }}   → https://example.org/docs/articles
{{ urls.AbsURL "style.css" }}  → https://example.org/docs/style.css
{{ urls.AbsURL "/" }}          → https://example.org/
{{ urls.AbsURL "/articles" }}  → https://example.org/articles
{{ urls.AbsURL "/style.css" }} → https://example.org/style.css
```

`baseURL` 为 `https://example.org/` 时的绝对 URL：

```
{{ urls.AbsURL "https://example.org" }}       → https://example.org
{{ urls.AbsURL "https://example.org/" }}      → https://example.org/
{{ urls.AbsURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.AbsURL "https://example.org/docs/" }} → https://example.org/docs/
{{ urls.AbsURL "https://www.example.org" }}   → https://www.example.org
{{ urls.AbsURL "https://www.example.org/" }}  → https://www.example.org/
```

`baseURL` 为 `https://example.org/docs/` 时的绝对 URL：

```
{{ urls.AbsURL "https://example.org" }}       → https://example.org
{{ urls.AbsURL "https://example.org/" }}      → https://example.org/
{{ urls.AbsURL "https://example.org/docs" }}  → https://example.org/docs
{{ urls.AbsURL "https://example.org/docs/" }} → https://example.org/docs/
{{ urls.AbsURL "https://www.example.org" }}   → https://www.example.org
{{ urls.AbsURL "https://www.example.org/" }}  → https://www.example.org/
```

协议相对 URL：

```
{{ urls.AbsURL "//example.com/a" }} → //example.com/a
```
