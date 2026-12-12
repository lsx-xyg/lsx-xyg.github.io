---
title: "crypto.SHA1"
weight: 4
---

# crypto.SHA1

返回输入的 SHA1 校验和，编码为十六进制字符串。

语法
:   crypto.SHA1 INPUT

返回值
:   string

别名
:   sha1

## 用法

`crypto.SHA1` 函数返回给定输入的 SHA1 校验和，编码为十六进制字符串。

## 示例

```
{{ crypto.SHA1 "Hello world" }} → 7b502c3a1f48c8609ae212cdfb639dee39673f5e
```
