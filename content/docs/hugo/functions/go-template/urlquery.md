---
title: "urlquery"
weight: 16
---

# urlquery

返回其参数文本表示的转义值，形式适合嵌入 URL 查询串。

语法
:   urlquery VALUE [VALUE...]

返回值
:   string

## 用法

`urlquery` 函数返回其参数文本表示的转义值，形式适合嵌入 URL 查询串。传入多个参数时，函数先不带分隔符地把它们拼接起来，再对结果转义。函数把每个空格编码为加号（`+`）。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ urlquery "https://example.com" }} → https%3A%2F%2Fexample.com
{{ urlquery "a b" }} → a+b
{{ urlquery "https://" "example.com" }} → https%3A%2F%2Fexample.com
```

在链接中使用结果：

```
{{ $u := urlquery "https://" "example.com" | safeURL }}
<a href="https://example.org?url={{ $u }}">Link</a>
```

渲染输出：

```
<a href="https://example.org?url=https%3A%2F%2Fexample.com">Link</a>
```
