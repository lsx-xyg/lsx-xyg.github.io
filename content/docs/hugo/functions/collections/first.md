---
title: "collections.First"
weight: 8
---

# collections.First

返回给定切片或字符串的前 N 个元素。

语法
:   collections.First N SLICE|STRING

返回值
:   any

别名
:   first

## 用法

`collections.First` 函数返回给定切片或字符串的前 `N` 个元素。若 `N` 大于切片或字符串长度，函数返回整个切片或字符串。若 `N` 为零，函数返回空切片或空字符串。

传入字符串时，函数返回前 `N` 个*字节*，而不是前 `N` 个字符。一个字符可能由多个字节组成，因此返回的字符串可能以一个不完整字符结尾。

## 示例

```
{{ slice "a" "b" "c" | collections.First 1 }} → [a]
{{ slice "a" "b" "c" | collections.First 2 }} → [a b]
```

传入字符串：

```
{{ "abc" | collections.First 1 }} → a
{{ "abc" | collections.First 2 }} → ab
```

传入含多字节字符的字符串：

```
{{ "Schön" | collections.First 3 }} → Sch
{{ "Schön" | collections.First 4 }} → Sch\xc3
{{ "Schön" | collections.First 5 }} → Schö
```

传入页面集合：

```
{{ range collections.First 5 .Pages }}
  {{ .Render "summary" }}
{{ end }}
```

先用 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数过滤页面集合，再返回前五个页面：

```
{{ range where .Pages "Section" "articles" | collections.First 5 }}
  {{ .Render "summary" }}
{{ end }}
```
