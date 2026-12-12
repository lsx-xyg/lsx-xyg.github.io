---
title: "collections.After"
weight: 1
---

# collections.After

返回一个切片，其中包含给定切片中前 N 个元素之后的所有元素。

语法
:   collections.After N SLICE

返回值
:   []any

别名
:   after

## 用法

`collections.After` 函数返回一个切片，其中包含给定切片中前 `N` 个元素之后的所有元素。若 `N` 大于或等于切片长度，函数返回空切片。

可以把本函数与 [`collections.First`](https://gohugo.io/functions/collections/first/) 函数搭配使用，从切片中段取出一段连续元素。

## 示例

```
{{ $s := slice "a" "b" "c" "d" }}
{{ collections.After 2 $s }} → [c d]
{{ collections.After 0 $s }} → [a b c d]
{{ collections.After 4 $s }} → []
```

从切片中段返回一段连续元素：

```
{{ $s := slice "a" "b" "c" "d" }}
{{ collections.After 1 $s | first 2 }} → [b c]
```

在一个列表中渲染最近发布的页面，在另一个列表中渲染紧随其后的三个页面：

```
{{ $pages := .Pages.ByPublishDate.Reverse }}

<h2>Featured</h2>
<ul>
  {{ range first 1 $pages }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>

<h2>Recent</h2>
<ul>
  {{ range collections.After 1 $pages | first 3 }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```
