---
title: "urls.URLize"
weight: 12
---

# urls.URLize

返回经过清理、可用于 URL 的给定字符串。

语法
:   urls.URLize INPUT

返回值
:   string

别名
:   urlize

## 用法

`urls.URLize` 函数返回经过清理、可用于 URL 的给定字符串。函数把每段连续空白替换为连字符，去掉首尾空白，并删除大部分标点；随后把结果转为小写，并对非 ASCII 字符做百分号编码。

若要在编码前移除重音符号，请在项目配置中把 [`removePathAccents`](https://gohugo.io/configuration/all/#removepathaccents) 设为 `true`。若要保留原有大小写，请把 [`disablePathToLower`](https://gohugo.io/configuration/all/#disablepathtolower) 设为 `true`。

若要清理字符串以便用在 HTML `id` 属性中，请改用 [`urls.Anchorize`](https://gohugo.io/functions/urls/anchorize/) 函数。

## 示例

使用默认设置：

```
{{ urls.URLize "Hello, World!" }} → hello-world
{{ urls.URLize "a b   c" }} → a-b-c
{{ urls.URLize "main.go" }} → main.go
{{ urls.URLize "Les Misérables" }} → les-mis%C3%A9rables
```

包含 `#` 或 `%` 字符的字符串：

```
{{ urls.URLize "C#" }} → c
{{ urls.URLize "C# 101" }} → c#-101
{{ urls.URLize "50%" }} → 50
```

`disablePathToLower` 设为 `true` 时：

```
{{ urls.URLize "Hello, World!" }} → Hello-World
{{ urls.URLize "Les Misérables" }} → Les-Mis%C3%A9rables
```

`removePathAccents` 设为 `true` 时：

```
{{ urls.URLize "Les Misérables" }} → les-miserables
```

与 `urls.Anchorize` 的结果对照：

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
