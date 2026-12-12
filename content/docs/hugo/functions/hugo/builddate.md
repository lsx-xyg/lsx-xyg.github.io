---
title: "hugo.BuildDate"
weight: 1
---

# hugo.BuildDate

返回 Hugo 二进制的编译日期。

语法
:   hugo.BuildDate

返回值
:   string

## 用法

`hugo.BuildDate` 函数返回 Hugo 二进制的编译日期，格式符合 [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339)。

## 示例

```
{{ hugo.BuildDate }} → 2023-11-01T17:57:00Z
```
