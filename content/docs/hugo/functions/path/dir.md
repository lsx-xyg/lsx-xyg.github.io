---
title: "path.Dir"
weight: 4
---

# path.Dir

返回给定路径除最后一个元素之外的部分。

语法
:   path.Dir PATH

返回值
:   string

## 用法

`path.Dir` 函数返回给定路径除最后一个元素之外的部分，通常就是该路径所在的目录。去掉最后一个元素后，函数按 [`path.Clean`](https://gohugo.io/functions/path/clean/) 函数所述清理结果，从而去掉末尾的斜杠。

若路径为空或不含斜杠，函数返回 `.`。若路径只由若干斜杠加一个元素组成，函数返回 `/`。其他情况下，返回的路径不以斜杠结尾。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ path.Dir "a/news.html" }} → a
{{ path.Dir "a/b/c" }} → a/b
{{ path.Dir "/a/b/c" }} → /a/b
{{ path.Dir "/a/b/c/" }} → /a/b/c
```

只有一个元素或没有元素的路径：

```
{{ path.Dir "news.html" }} → .
{{ path.Dir "/news.html" }} → /
{{ path.Dir "" }} → .
```
