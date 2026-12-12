---
title: "path.Split"
weight: 7
---

# path.Split

在最后一个斜杠之后立即拆分给定路径，返回目录与文件名两部分。

语法
:   path.Split PATH

返回值
:   paths.DirFile

## 用法

`path.Split` 函数返回一个 `DirFile` 对象，其中包含给定路径的目录部分与文件名部分，拆分点在最后一个斜杠之后。可以在 `DirFile` 对象上使用这些方法：

`Dir`
:   （`string`）返回目录部分，含末尾斜杠。若路径不含斜杠，返回空字符串。

`File`
:   （`string`）返回文件名部分。若路径以斜杠结尾，返回空字符串。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ $dirFile := path.Split "a/news.html" }}
{{ $dirFile.Dir }} → a/
{{ $dirFile.File }} → news.html

{{ $dirFile := path.Split "a/b/c" }}
{{ $dirFile.Dir }} → a/b/
{{ $dirFile.File }} → c
```

不含斜杠的路径：

```
{{ $dirFile := path.Split "news.html" }}
{{ $dirFile.Dir }} → "" (empty string)
{{ $dirFile.File }} → news.html
```

以斜杠结尾的路径：

```
{{ $dirFile := path.Split "a/b/" }}
{{ $dirFile.Dir }} → a/b/
{{ $dirFile.File }} → "" (empty string)
```
