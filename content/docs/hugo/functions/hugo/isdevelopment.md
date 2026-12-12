---
title: "hugo.IsDevelopment"
weight: 9
---

# hugo.IsDevelopment

报告当前运行环境是否为“development”。

语法
:   hugo.IsDevelopment

返回值
:   bool

## 用法

`hugo.IsDevelopment` 函数报告当前运行的[环境](https://gohugo.io/quick-reference/glossary/#environment)是否为 `development`，这是运行 `hugo server` 命令时的默认环境。要获取当前运行环境的名称，请使用 [`hugo.Environment`](https://gohugo.io/functions/hugo/environment/) 函数。

## 示例

```
{{ hugo.IsDevelopment }} → true/false
```
