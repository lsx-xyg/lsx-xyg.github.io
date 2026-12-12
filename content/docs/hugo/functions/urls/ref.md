---
title: "urls.Ref"
weight: 8
---

# urls.Ref

返回给定逻辑路径对应页面的绝对 URL。

语法
:   urls.Ref PAGE PATH
:   urls.Ref PAGE OPTIONS

返回值
:   string

别名
:   ref

## 用法

`urls.Ref` 函数返回给定[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)对应页面的绝对 URL。默认返回当前语言下目标页面的 URL。若要获取其他语言或输出格式的 URL，请传入选项映射而不是路径。

若要返回相对 URL，请改用 [`urls.RelRef`](https://gohugo.io/functions/urls/relref/) 函数。

默认情况下，如果无法解析[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)，Hugo 会让构建失败。若只想记录警告，请在项目配置中把 [`refLinksErrorLevel`](https://gohugo.io/configuration/all/#reflinkserrorlevel) 设为 `warning`。若要在无法解析逻辑路径时返回指定的 URL，请设置 [`refLinksNotFoundURL`](https://gohugo.io/configuration/all/#reflinksnotfoundurl)。否则 Hugo 返回空字符串。

`hugo.yaml`

```
refLinksErrorLevel: warning
refLinksNotFoundURL: /not-found/
```

`hugo.toml`

```
refLinksErrorLevel = 'warning'
refLinksNotFoundURL = '/not-found/'
```

`hugo.json`

```
{
   "refLinksErrorLevel": "warning",
   "refLinksNotFoundURL": "/not-found/"
}
```

## 参数

`PAGE`
:   （`page.Page`）用于解析相对路径并确定默认语言的页面。

`PATH`
:   （`string`）目标页面的逻辑路径，详见 `path` 选项。

`OPTIONS`
:   （`map`）目标页面的逻辑路径、语言和输出格式。参见[选项](#选项)。

## 选项

`lang`
:   （`string`）目标页面的语言。默认为当前语言。可选。

`outputFormat`
:   （`string`）目标页面的输出格式。若当前输出格式的 [`permalinkable`](https://gohugo.io/configuration/output-formats/#permalinkable) 设置为 `true` 且目标页面具有该输出格式，则默认为当前输出格式；否则默认为目标页面的[主输出格式](https://gohugo.io/quick-reference/glossary/#primary-output-format)。可选。

`path`
:   （`string`）目标页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。适用[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则。必填。

## 示例

以下示例使用多语言项目中 `en` 站点的一个页面：

```
{{ urls.Ref . "/books/book-1" }} → https://example.org/en/books/book-1/
```

传入选项映射：

```
{{ $opts := dict "path" "/books/book-1" }}
{{ urls.Ref . $opts }} → https://example.org/en/books/book-1/

{{ $opts := dict "path" "/books/book-1" "lang" "de" }}
{{ urls.Ref . $opts }} → https://example.org/de/books/book-1/

{{ $opts := dict "path" "/books/book-1" "lang" "de" "outputFormat" "json" }}
{{ urls.Ref . $opts }} → https://example.org/de/books/book-1/index.json
```
