---
title: "hash.XxHash"
weight: 2
---

# hash.XxHash

返回给定字符串的 64 位 xxHash 非加密哈希（十六进制字符串）。

语法
:   hash.XxHash STRING

返回值
:   string

别名
:   xxhash

## 用法

`hash.XxHash` 函数返回给定字符串的 64 位 xxHash 非加密哈希，以十六进制字符串表示。

[xxHash](https://xxhash.com/) 是一种快速的非加密哈希算法。Hugo 使用 [`cespare/xxhash`](https://github.com/cespare/xxhash) 包计算该哈希。

## 示例

```
{{ hash.XxHash "Hello world" }} → c500b0c912b376d8
```
