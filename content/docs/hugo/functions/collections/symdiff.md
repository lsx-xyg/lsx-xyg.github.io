---
title: "collections.SymDiff"
weight: 24
---

# collections.SymDiff

返回两个给定切片的对称差。

语法
:   collections.SymDiff SLICE1 SLICE2

返回值
:   []any

别名
:   symdiff

## 用法

`collections.SymDiff` 函数返回两个给定切片的[对称差](https://en.wikipedia.org/wiki/Symmetric_difference)。对称差包含只出现在其中一个切片中、而不出现在两者中的元素。函数不会排序返回的切片。

## 示例

```
{{ collections.SymDiff (slice 1 2 3) (slice 3 4) }} → [4 1 2]
```

使用[链式管道](https://gohugo.io/quick-reference/glossary/#chained-pipeline)：

```
{{ slice 1 2 3 | collections.SymDiff (slice 3 4) }} → [1 2 4]
```
