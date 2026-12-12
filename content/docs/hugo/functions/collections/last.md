---
title: "collections.Last"
weight: 15
---

# collections.Last

返回给定切片或字符串的最后 N 个元素。

语法
:   collections.Last N SLICE|STRING

返回值
:   any

别名
:   last

## 用法

`collections.Last` 函数返回给定切片或字符串的最后 `N` 个元素。若 `N` 大于切片或字符串长度，函数返回整个切片或字符串。若 `N` 为零，函数返回空切片或空字符串。

传入字符串时，函数返回最后 `N` 个*字节*，而不是最后 `N` 个字符。一个字符可能由多个字节组成，因此返回的字符串可能以一个不完整字符开头。

## 示例

```
{{ slice "a" "b" "c" | collections.Last 1 }} → [c]
{{ slice "a" "b" "c" | collections.Last 2 }} → [b c]
```

传入字符串：

```
{{ "abc" | collections.Last 1 }} → c
{{ "abc" | collections.Last 2 }} → bc
```

传入含多字节字符的字符串：

```
{{ "Schön" | collections.Last 1 }} → n
{{ "Schön" | collections.Last 2 }} → \xb6n
{{ "Schön" | collections.Last 3 }} → ön
```

传入页面集合：

```
{{ range collections.Last 5 .Pages }}
  {{ .Render "summary" }}
{{ end }}
```

先用 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数过滤页面集合，再返回最后五个页面：

```
{{ range where .Pages "Section" "articles" | collections.Last 5 }}
  {{ .Render "summary" }}
{{ end }}
```
