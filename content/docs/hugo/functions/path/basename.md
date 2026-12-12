---
title: "path.BaseName"
weight: 2
---

# path.BaseName

返回给定路径的最后一个元素，并去掉扩展名（若存在）。

语法
:   path.BaseName PATH

返回值
:   string

## 用法

`path.BaseName` 函数返回给定路径的最后一个元素，并去掉扩展名（若存在）。扩展名是从最后一个元素中最后一个点开始的后缀，也就是 [`path.Ext`](https://gohugo.io/functions/path/ext/) 函数返回的部分。函数只去掉这一段后缀，因此像 `.gitignore` 这样的最后一个元素会得到空字符串。

函数在提取最后一个元素之前会先去掉末尾的斜杠。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ path.BaseName "a/news.html" }} → news
{{ path.BaseName "news.html" }} → news
{{ path.BaseName "a/b/c" }} → c
{{ path.BaseName "/x/y/z/" }} → z
```

含多个点或以点开头的最后一个元素：

```
{{ path.BaseName "archive.tar.gz" }} → archive.tar
{{ path.BaseName ".gitignore" }} → "" (empty string)
```

空路径，以及只含斜杠的路径：

```
{{ path.BaseName "" }} → .
{{ path.BaseName "/" }} → /
```
