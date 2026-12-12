---
title: "path.Join"
weight: 6
---

# path.Join

把各路径元素拼接成一个路径，返回等价的最短路径名。

语法
:   path.Join ELEMENT...

返回值
:   string

## 用法

`path.Join` 函数把各路径元素拼接成一个路径，返回等价的最短路径名。函数在需要处为元素之间补上斜杠，然后按 [`path.Clean`](https://gohugo.io/functions/path/clean/) 函数所述清理结果。函数忽略空元素；若所有元素都为空，返回空字符串。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

与 [`urls.JoinPath`](https://gohugo.io/functions/urls/joinpath/) 函数不同，`path.Join` 会去掉开头连续出现的斜杠。

## 参数

`ELEMENT`
:   （`slice` 或 `string`）一个或多个路径元素。若传入切片，函数会拼接切片中的每个元素。

## 示例

```
{{ path.Join "partial" "news.html" }} → partial/news.html
{{ path.Join "partial/" "news.html" }} → partial/news.html
{{ path.Join "foo/bar" "baz" }} → foo/bar/baz
{{ path.Join "foo" "bar" "baz" }} → foo/bar/baz
```

空元素，以及指代当前目录或上级目录的元素：

```
{{ path.Join "foo" "" "baz" }} → foo/baz
{{ path.Join "foo" "." "baz" }} → foo/baz
{{ path.Join "foo" ".." "baz" }} → baz
{{ path.Join "/.." "foo" ".." "baz" }} → /baz
```

拼接切片中的各元素：

```
{{ path.Join (slice "a" "b") "c" }} → a/b/c
```
