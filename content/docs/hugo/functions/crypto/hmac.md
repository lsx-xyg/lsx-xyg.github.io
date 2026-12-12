---
title: "crypto.HMAC"
weight: 2
---

# crypto.HMAC

返回使用密钥对消息签名的密码学哈希。

语法
:   crypto.HMAC HASH\_TYPE KEY MESSAGE [ENCODING]

返回值
:   string

别名
:   hmac

## 用法

`crypto.HMAC` 函数返回使用密钥对消息签名的密码学哈希。默认返回十六进制字符串；把 `ENCODING` 设为 `binary` 可返回原始字节，再传给 [`encoding.Base64Encode`](https://gohugo.io/functions/encoding/base64encode/) 等编码函数。

## 参数

`HASH_TYPE`
:   （`string`）哈希算法，取 `md5`、`sha1`、`sha256`、`sha512` 之一。

`KEY`
:   （`string`）密钥。

`MESSAGE`
:   （`string`）要签名的消息。

`ENCODING`
:   （`string`）返回值的编码方式，取 `hex` 或 `binary`。默认 `hex`。

## 示例

```
{{ crypto.HMAC "sha256" "Secret key" "Secret message" }} → 5cceb491f45f8b154e20f3b0a30ed3a6ff3027d373f85c78ffe8983180b03c84
{{ crypto.HMAC "sha256" "Secret key" "Secret message" "hex" }} → 5cceb491f45f8b154e20f3b0a30ed3a6ff3027d373f85c78ffe8983180b03c84
```

把二进制结果编码为 base64：

```
{{ crypto.HMAC "sha256" "Secret key" "Secret message" "binary" | base64Encode }} → XM60kfRfixVOIPOwow7Tpv8wJ9Nz+Fx4/+iYMYCwPIQ=
```
