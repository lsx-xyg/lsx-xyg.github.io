---
title: "encoding.Base64Encode"
weight: 2
---

# encoding.Base64Encode

返回给定内容的 base64 编码结果。

语法
:   encoding.Base64Encode INPUT

返回值
:   string

别名
:   base64Encode

## 用法

`encoding.Base64Encode` 函数返回给定内容的 base64 编码结果。编码前函数会先把输入转换为字符串。反向操作用 [`encoding.Base64Decode`](https://gohugo.io/functions/encoding/base64decode/) 函数。

## 示例

```
{{ "Hugo" | encoding.Base64Encode }} → SHVnbw==
{{ 42 | encoding.Base64Encode }} → NDI=
```
