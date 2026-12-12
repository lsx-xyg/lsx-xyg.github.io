---
title: "Ref"
---

# Ref

返回逻辑路径为给定值的页面的绝对 URL。

语法
:   SHORTCODE.Ref OPTIONS

返回值
:   string

## 用法

`Shortcode` 对象上的 `Ref` 方法返回具有给定[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的页面的绝对 URL。默认情况下，URL 指向当前语言的目标页面。要返回其他语言或输出格式的 URL，请设置 `lang` 或 `outputFormat` 选项。

与 [`urls.Ref`](https://gohugo.io/functions/urls/ref/) 函数不同，`Ref` 方法只接受 options map，不接受路径。要返回相对 URL，请改用 [`RelRef`](https://gohugo.io/methods/shortcode/relref/) 方法。

默认情况下，如果 Hugo 无法解析[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)，构建会失败。要改为记录警告，请在项目配置中把 [`refLinksErrorLevel`](https://gohugo.io/configuration/all/#reflinkserrorlevel) 设为 `warning`。要在 Hugo 无法解析逻辑路径时返回特定 URL，请设置 [`refLinksNotFoundURL`](https://gohugo.io/configuration/all/#reflinksnotfoundurl)。否则，Hugo 返回空字符串。

hugo.

yaml

toml

json

```
refLinksErrorLevel: warning
refLinksNotFoundURL: /not-found/
```

```
refLinksErrorLevel = 'warning'
refLinksNotFoundURL = '/not-found/'
```

```
{
   "refLinksErrorLevel": "warning",
   "refLinksNotFoundURL": "/not-found/"
}
```

## 选项

`lang`
:   (`string`) 目标页面的语言。默认为当前语言。可选。

`outputFormat`
:   (`string`) 目标页面的输出格式。如果目标页面具有当前输出格式且其 [`permalinkable`](https://gohugo.io/configuration/output-formats/#permalinkable) 设置为 `true`，则默认为当前输出格式，否则为目标页面的[主输出格式](https://gohugo.io/quick-reference/glossary/#primary-output-format)。可选。

`path`
:   (`string`) 目标页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。适用[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则。必填。

## 示例

这些示例使用一个从多语言项目中英文站点页面调用的短代码：

```
{{ $opts := dict "path" "/books/book-1" }}
{{ .Ref $opts }} → https://example.org/en/books/book-1/

{{ $opts := dict "path" "/books/book-1" "lang" "de" }}
{{ .Ref $opts }} → https://example.org/de/books/book-1/

{{ $opts := dict "path" "/books/book-1" "lang" "de" "outputFormat" "json" }}
{{ .Ref $opts }} → https://example.org/de/books/book-1/index.json
```
