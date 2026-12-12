---
title: "path.Ext"
weight: 5
---

# path.Ext

返回给定路径的文件扩展名。

语法
:   path.Ext PATH

返回值
:   string

## 用法

`path.Ext` 函数返回给定路径的文件扩展名。扩展名是从路径中以斜杠分隔的最后一个元素里、最后一个点开始的后缀。若最后一个元素不含点，函数返回空字符串。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ path.Ext "a/b/c/news.html" }} → .html
{{ path.Ext "archive.tar.gz" }} → .gz
{{ path.Ext ".gitignore" }} → .gitignore
```

最后一个元素不含点的路径：

```
{{ path.Ext "a/b/c/news" }} → "" (empty string)
{{ path.Ext "a.b/c" }} → "" (empty string)
```
