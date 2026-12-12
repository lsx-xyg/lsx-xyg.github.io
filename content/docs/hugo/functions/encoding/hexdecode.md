---
title: "encoding.HexDecode"
weight: 3
---

# encoding.HexDecode

返回给定内容的十六进制解码结果。

语法
:   encoding.HexDecode INPUT

返回值
:   string

## 用法

`encoding.HexDecode` 函数返回给定内容的十六进制解码结果。如果输入不是合法的十六进制字符串，函数会抛出错误。反向操作用 [`encoding.HexEncode`](https://gohugo.io/functions/encoding/hexencode/) 函数。

## 示例

```
{{ "48656c6c6f20776f726c64" | encoding.HexDecode }} → Hello world
```
