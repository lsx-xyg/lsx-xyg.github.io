---
title: "len"
weight: 9
---

# len

返回字符串、切片、映射或集合的长度。

语法
:   len VALUE

返回值
:   int

## 用法

`len` 函数返回字符串、切片、映射或[集合](/docs/hugo/quick-reference/05-glossary/#collection)的长度。对字符串而言，返回的是字节数而不是字符数。要统计字符串中的字符数，请使用 [`strings.RuneCount`](/docs/hugo/functions/strings/runecount/) 函数。

要统计页面集合中的页面数，也可以使用 `Pages` 对象的 [`Len`](/docs/hugo/methods/pages/len/) 方法。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ "ab" | len }} → 2
{{ ""   | len }} → 0
```

配合切片：

```
{{ slice "a" "b" | len }} → 2
{{ slice         | len }} → 0
```

配合映射：

```
{{ dict "a" 1 "b" 2 | len }} → 2
{{ dict             | len }} → 0
```

配合页面集合：

```
{{ site.RegularPages | len }} → 42
```

配合含多字节字符的字符串：

```
{{ "café" | len }} → 5
```

在 `Pages` 对象上使用 `Len` 方法：

```
{{ site.RegularPages.Len }} → 42
```
