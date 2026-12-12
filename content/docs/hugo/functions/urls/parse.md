---
title: "urls.Parse"
weight: 5
---

# urls.Parse

返回从给定 URL 解析得到的 URL 结构。

语法
:   urls.Parse URL

返回值
:   url.URL

## 用法

`urls.Parse` 函数返回从给定 URL 解析得到的 URL 结构。URL 可以是绝对的（以 `https` 等协议开头），也可以是相对的（例如不带主机的路径）。若 URL 不合法，构建会失败。

`url.URL` 对象上可用的方法如下：

`Fragment`
:   （`string`）返回片段，不含开头的 `#`。

`Host`
:   （`string`）返回主机，包含端口（如果有）。

`Hostname`
:   （`string`）返回主机，不含端口。

`IsAbs`
:   （`bool`）报告 URL 是否为绝对 URL，即是否带协议。

`Path`
:   （`string`）返回路径，其中的百分号编码序列已解码。

`Port`
:   （`string`）返回端口；若 URL 未指定端口则返回空字符串。

`Query`
:   （`url.Values`）返回查询参数的映射，每个值都是字符串切片。对该映射使用 `Get` 方法可返回指定键的第一个值，使用 `Has` 方法可判断是否存在指定键。

`RawQuery`
:   （`string`）返回已编码的查询字符串，不含开头的 `?`。

`RequestURI`
:   （`string`）返回已编码的路径与查询字符串。

`Scheme`
:   （`string`）返回协议。

`String`
:   （`string`）返回重新拼装后的 URL。

`url.URL` 对象还有其他方法，详见 Go 标准库 [`net/url`](https://pkg.go.dev/net/url#URL) 包的文档。

## 示例

```
{{ $u := urls.Parse "https://example.org:123/foo?a=6&b=7#bar" }}

{{ $u.String }} → https://example.org:123/foo?a=6&b=7#bar
{{ $u.IsAbs }} → true
{{ $u.Scheme }} → https
{{ $u.Host }} → example.org:123
{{ $u.Hostname }} → example.org
{{ $u.Port }} → 123
{{ $u.RequestURI }} → /foo?a=6&b=7
{{ $u.Path }} → /foo
{{ $u.RawQuery }} → a=6&b=7
{{ $u.Query }} → map[a:[6] b:[7]]
{{ $u.Query.a }} → [6]
{{ $u.Query.Get "a" }} → 6
{{ $u.Query.Has "b" }} → true
{{ $u.Fragment }} → bar
```

相对 URL：

```
{{ $u := urls.Parse "/foo?a=6" }}

{{ $u.IsAbs }} → false
{{ $u.Host }} → "" (empty string)
{{ $u.Path }} → /foo
```

同一个键带有多个值的查询字符串：

```
{{ $u := urls.Parse "https://example.org/?a=6&a=7" }}

{{ $u.Query.a }} → [6 7]
{{ $u.Query.Get "a" }} → 6
```
