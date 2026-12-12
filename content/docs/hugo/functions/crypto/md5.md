---
title: "crypto.MD5"
weight: 3
---

# crypto.MD5

返回输入的 MD5 校验和，编码为十六进制字符串。

语法
:   crypto.MD5 INPUT

返回值
:   string

别名
:   md5

## 用法

`crypto.MD5` 函数返回给定输入的 MD5 校验和，编码为十六进制字符串。

## 示例

```
{{ crypto.MD5 "Hello world" }} → 3e25960a79dbc69b674cd4ec67a72c62
```
