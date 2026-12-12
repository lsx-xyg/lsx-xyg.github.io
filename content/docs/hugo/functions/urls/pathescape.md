---
title: "urls.PathEscape"
weight: 6
---

# urls.PathEscape

返回对特殊字符和保留分隔符做百分号编码后的给定字符串，使其可安全用作 URL 路径中的一个片段。

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

语法
:   urls.PathEscape INPUT

返回值
:   string

## 用法

`urls.PathEscape` 函数返回对特殊字符和保留分隔符做百分号编码后的给定字符串，使其可安全用作 URL 路径中的一个片段。函数会编码斜杠（`/`）和问号（`?`），因此不要把完整路径传给本函数，应改为对路径的每个片段分别编码。

[`urls.PathUnescape`](https://gohugo.io/functions/urls/pathunescape/) 函数执行相反的转换。

## 示例

```
{{ urls.PathEscape "my café" }} → my%20caf%C3%A9
{{ urls.PathEscape "a/b?c" }} → a%2Fb%3Fc
```
