---
title: "urls.PathUnescape"
weight: 7
---

# urls.PathUnescape

返回把所有百分号编码序列替换为对应未转义字符后的给定字符串。

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

语法
:   urls.PathUnescape INPUT

返回值
:   string

## 用法

`urls.PathUnescape` 函数返回把所有百分号编码序列替换为对应未转义字符后的给定字符串。可用它解码 URL 路径中的一个片段。函数不会把加号（`+`）替换为空格。若字符串包含非法的百分号编码序列，构建会失败。

[`urls.PathEscape`](https://gohugo.io/functions/urls/pathescape/) 函数执行相反的转换。

## 示例

```
{{ urls.PathUnescape "my%20caf%C3%A9" }} → my café
{{ urls.PathUnescape "A%2Fb%2Fc%3Fd=%C3%A9&f=g+h" }} → A/b/c?d=é&f=g+h
```
