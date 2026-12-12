---
title: "debug.Dump"
weight: 1
---

# debug.Dump

返回对象转储后的字符串。

语法
:   debug.Dump VALUE

返回值
:   string

## 用法

`debug.Dump` 函数把对象转储为字符串返回。函数会把给定值编码为 JSON，用两个空格缩进嵌套元素，并对映射的键排序。如果值无法编码为 JSON，函数改为返回一条错误信息。

该函数的输出可能随版本变化，仅用于调试。

## 示例

```
<pre>{{ debug.Dump hugo.Data.books }}</pre>
```

渲染结果：

```
[
  {
    "author": "Victor Hugo",
    "rating": 4,
    "title": "The Hunchback of Notre Dame"
  },
  {
    "author": "Victor Hugo",
    "rating": 5,
    "title": "Les Misérables"
  }
]
```
