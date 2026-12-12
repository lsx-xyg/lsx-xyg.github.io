---
title: "safe.URL"
weight: 6
---

# safe.URL

把给定的字符串声明为安全的 URL 或 URL 片段。

语法
:   safe.URL INPUT

返回值
:   template.URL

别名
:   safeURL

## 用法

`safe.URL` 函数把给定的字符串声明为安全的 URL 或 URL 片段。Hugo 认为协议不是 `http`、`https`、`mailto` 的 URL 都不安全。如果不做安全声明，Hugo 会把不安全的 URL 替换为 `#ZgotmplZ`；做了安全声明，Hugo 仍会对 URL 中的空格等字符做编码。细节见 [Go 文档](https://pkg.go.dev/html/template#URL)。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ $href := "irc://irc.freenode.net/#golang" }}
<a href="{{ $href }}">IRC</a>
<a href="{{ $href | safe.URL }}">IRC</a>
```

渲染结果：

```
<a href="#ZgotmplZ">IRC</a>
<a href="irc://irc.freenode.net/#golang">IRC</a>
```
