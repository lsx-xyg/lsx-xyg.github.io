---
title: "collections.Shuffle"
weight: 21
---

# collections.Shuffle

随机排列给定切片中的元素顺序，返回新切片。

语法
:   collections.Shuffle SLICE

返回值
:   []any

别名
:   shuffle

## 用法

`collections.Shuffle` 函数随机排列给定切片中的元素顺序，返回新切片。每次构建的结果都可能不同。

要从页面集合中随机选择页面，[`collections.D`](https://gohugo.io/functions/collections/d/) 函数更快，并且可以用种子值控制结果。

## 示例

```
{{ collections.Shuffle (slice "a" "b" "c") }} → [b a c]
```

渲染五个随机页面的列表：

```
<ul>
  {{ range site.RegularPages | collections.Shuffle | first 5 }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```
