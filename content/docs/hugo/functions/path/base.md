---
title: "path.Base"
weight: 1
---

# path.Base

返回给定路径的最后一个元素。

语法
:   path.Base PATH

返回值
:   string

## 用法

`path.Base` 函数返回给定路径的最后一个元素。函数在提取最后一个元素之前会先去掉末尾的斜杠。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ path.Base "a/news.html" }} → news.html
{{ path.Base "news.html" }} → news.html
{{ path.Base "a/b/c" }} → c
{{ path.Base "/x/y/z/" }} → z
```

空路径，以及只含斜杠的路径：

```
{{ path.Base "" }} → .
{{ path.Base "/" }} → /
```
