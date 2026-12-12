---
title: "encoding.HexEncode"
weight: 4
---

# encoding.HexEncode

返回给定内容的十六进制编码结果。

语法
:   encoding.HexEncode INPUT

返回值
:   string

## 用法

`encoding.HexEncode` 函数返回给定内容的十六进制编码结果。编码前函数会先把输入转换为字符串。反向操作用 [`encoding.HexDecode`](https://gohugo.io/functions/encoding/hexdecode/) 函数。

## 示例

```
{{ "Hello world" | encoding.HexEncode }} → 48656c6c6f20776f726c64
```
