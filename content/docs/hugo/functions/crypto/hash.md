---
title: "crypto.Hash"
weight: 1
---

# crypto.Hash

用给定的哈希算法返回输入的校验和，编码为十六进制字符串。

语法
:   crypto.Hash [ALGORITHM] INPUT

返回值
:   string

## 用法

`crypto.Hash` 函数用给定的哈希算法返回输入的校验和，编码为十六进制字符串。

它支持的算法与已指纹化资源的 [`.Data.Integrity`](https://gohugo.io/methods/resource/data/) 中[子资源完整性](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity)（SRI）哈希所用的算法一致。把 `crypto.Hash` 与 [`encoding.HexDecode`](https://gohugo.io/functions/encoding/hexdecode/)、[`encoding.Base64Encode`](https://gohugo.io/functions/encoding/base64encode/) 组合，即可由字符串构造 SRI 哈希。

## 参数

`ALGORITHM`
:   （`string`）哈希算法，取 `md5`、`sha1`、`sha256`、`sha384`、`sha512` 之一。默认 `sha256`。

`INPUT`
:   （`string`）要计算哈希的值。

## 示例

指定算法：

```
{{ crypto.Hash "sha256" "Hello world" }} → 64ec88ca00b268e5ba1a35678a1b5316d212f4f366b2477232534a8aeca37f3c
{{ "Hello world" | crypto.Hash "sha512" }} → b7f783baed8297f0db917462184ff4f08e69c2d5e5f79a942600f9725f58ce1f29c18139bf80b06c0fff2bdd34738452ecf40c488c22a7e3d80cdf6f9c1c0d47
```

不指定算法：

```
{{ "Hello world" | crypto.Hash }} → 64ec88ca00b268e5ba1a35678a1b5316d212f4f366b2477232534a8aeca37f3c
```

由字符串构造 SRI 哈希：

```
{{ $algo := "sha256" }}
{{ printf "%s-%s" $algo ("Hello world" | crypto.Hash $algo | encoding.HexDecode | base64Encode) }} → sha256-ZOyIygCyaOW6GjVnihtTFtIS9PNmskdyMlNKiuyjfzw=
```
