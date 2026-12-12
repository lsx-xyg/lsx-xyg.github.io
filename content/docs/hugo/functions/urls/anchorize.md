---
title: "urls.Anchorize"
weight: 3
---

# urls.Anchorize

返回经过清理、可用于 HTML id 属性的给定字符串。

语法
:   urls.Anchorize INPUT

返回值
:   string

别名
:   anchorize

## 用法

`urls.Anchorize` 函数返回经过清理、可用于 HTML `id` 属性的给定字符串。清理策略与 Hugo 为标题生成 `id` 属性时相同，由项目配置中的 [`autoIDType`](https://gohugo.io/configuration/markup/#parserautoidtype) 设置决定，默认策略为 `github`。

若要清理字符串以便用在 URL 中，请改用 [`urls.URLize`](https://gohugo.io/functions/urls/urlize/) 函数。

## 示例

`autoIDType` 为默认值 `github` 时：

```
{{ urls.Anchorize "Hello, World!" }} → hello-world
{{ urls.Anchorize "a b   c" }} → a-b---c
{{ urls.Anchorize "main.go" }} → maingo
{{ urls.Anchorize "Les Misérables" }} → les-misérables
```

`autoIDType` 为 `github-ascii` 时：

```
{{ urls.Anchorize "Hello, World!" }} → hello-world
{{ urls.Anchorize "a b   c" }} → a-b---c
{{ urls.Anchorize "main.go" }} → maingo
{{ urls.Anchorize "Les Misérables" }} → les-miserables
```

`autoIDType` 为 `blackfriday` 时：

```
{{ urls.Anchorize "Hello, World!" }} → hello-world
{{ urls.Anchorize "a b   c" }} → a-b-c
{{ urls.Anchorize "main.go" }} → main-go
{{ urls.Anchorize "Les Misérables" }} → les-misérables
```

使用默认策略，与 `urls.URLize` 的结果对照：

```
{{ $s := "A B C" }}
{{ urls.Anchorize $s }} → a-b-c
{{ urls.URLize $s }} → a-b-c

{{ $s := "a b   c" }}
{{ urls.Anchorize $s }} → a-b---c
{{ urls.URLize $s }} → a-b-c

{{ $s := "< a, b, & c >" }}
{{ urls.Anchorize $s }} → -a-b--c-
{{ urls.URLize $s }} → a-b-c

{{ $s := "main.go" }}
{{ urls.Anchorize $s }} → maingo
{{ urls.URLize $s }} → main.go

{{ $s := "Hugö" }}
{{ urls.Anchorize $s }} → hugö
{{ urls.URLize $s }} → hug%C3%B6
```
