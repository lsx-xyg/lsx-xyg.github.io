---
title: "hash.FNV32a"
weight: 1
---

# hash.FNV32a

返回给定字符串的 32 位 FNV 非加密哈希。

语法
:   hash.FNV32a STRING

返回值
:   int

## 用法

`hash.FNV32a` 函数返回给定字符串的 32 位 FNV（Fowler-Noll-Vo）非加密哈希。

## 示例

```
{{ hash.FNV32a "Hello world" }} → 1498229191
```
