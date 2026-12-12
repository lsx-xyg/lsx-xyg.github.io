---
title: "hugo.Version"
weight: 17
---

# hugo.Version

返回 Hugo 二进制的当前版本。

语法
:   hugo.Version

返回值
:   hugo.VersionString

## 用法

`hugo.Version` 函数返回 Hugo 二进制的当前版本。把返回值交给 [`compare.Ge`](https://gohugo.io/functions/compare/ge/)、[`compare.Lt`](https://gohugo.io/functions/compare/lt/) 等比较函数，即可按语义版本的优先级而不是字符串顺序比较版本。

## 示例

```
{{ hugo.Version }} → 0.172.0
```

比较版本：

```
{{ ge hugo.Version "0.99.0" }} → true
{{ lt hugo.Version "0.200.0" }} → true
```
