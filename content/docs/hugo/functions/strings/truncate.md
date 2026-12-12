---
title: "strings.Truncate"
weight: 32
---

# strings.Truncate

把给定字符串截断到最大长度：在单词边界处断开，且不留未闭合的 HTML 标签。

语法
:   strings.Truncate LENGTH [ELLIPSIS] STRING

返回值
:   any

别名
:   truncate

## 用法

`strings.Truncate` 函数把给定字符串截断到最大长度：在单词边界处断开，且不留未闭合的 HTML 标签。若 `STRING` 超过 `LENGTH` 个字符，函数在结果末尾追加 `ELLIPSIS`；省略 `ELLIPSIS` 时追加一个空格加一个水平省略号。

返回类型取决于 `STRING` 与 `ELLIPSIS` 的类型：只要其中一个是 `template.HTML`，函数就返回 `template.HTML`，否则返回 `string`。

截断被标记为安全 HTML 的值（例如 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数的返回值）时，`strings.Truncate` 会把因截断而留下的标签补齐闭合，而不是从标签中间切断。

若你有一个含 HTML 标签的原始字符串、希望按 HTML 处理，请先用 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数转换。否则 `strings.Truncate` 会把标签当作普通文本，Hugo 在 HTML 模板中输出时会对其转义。

## 示例

```
{{ "Hugo is a static site generator" | strings.Truncate 20 }} → Hugo is a static …
{{ "Hugo is a static site generator" | strings.Truncate 10 "..." }} → Hugo is a...
```

截断被标记为安全 HTML 的值：

```
{{ "<em>Keep my HTML</em>" | safeHTML | strings.Truncate 10 }} → <em>Keep my …</em>
```
