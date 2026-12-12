---
title: "urls.JoinPath"
weight: 4
---

# urls.JoinPath

返回把给定元素连接、并解析当前目录或上级目录引用后得到的 URL。

语法
:   urls.JoinPath ELEMENT...

返回值
:   string

## 用法

`urls.JoinPath` 函数返回把给定元素连接、并解析 `./`、`../` 等当前目录或上级目录引用后得到的 URL。函数会在需要处补上斜杠，并对 URL 路径中不合法的字符做百分号编码。若不传任何参数，函数返回空字符串。

如果第一个元素是绝对 URL，函数会把其余元素连接到它的路径上，并保留其查询字符串和片段。若第一个元素不是合法 URL，构建会失败。

与 [`path.Join`](https://gohugo.io/functions/path/join/) 函数不同，`urls.JoinPath` 会保留连续的起始斜杠。

## 参数

`ELEMENT`
:   （`slice` 或 `string`）一个或多个 URL 元素。若传入切片，函数会连接切片中的每个元素。

## 示例

```
{{ urls.JoinPath "a" "b" }} → a/b
{{ urls.JoinPath "/a" "b" }} → /a/b
{{ urls.JoinPath "https://example.org" "b" }} → https://example.org/b
{{ urls.JoinPath "https://example.org/a/" "b/" }} → https://example.org/a/b/
{{ urls.JoinPath "a" "b c" }} → a/b%20c
```

指向当前目录或上级目录的元素：

```
{{ urls.JoinPath "a" "./b" }} → a/b
{{ urls.JoinPath "a" "../b" }} → b
{{ urls.JoinPath "https://example.org/a/" "../../b" }} → https://example.org/b
```

带查询字符串和片段的绝对 URL：

```
{{ urls.JoinPath "https://example.org/a?x=1#y" "b" }} → https://example.org/a/b?x=1#y
```

空参数与连续的起始斜杠：

```
{{ urls.JoinPath }} → "" (empty string)
{{ urls.JoinPath "" }} → /
{{ urls.JoinPath "//a" "b" }} → //a/b
```

连接切片中的元素：

```
{{ urls.JoinPath (slice "a" "b") "c" }} → a/b/c
```
