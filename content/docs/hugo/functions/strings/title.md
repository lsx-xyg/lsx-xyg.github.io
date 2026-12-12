---
title: "strings.Title"
weight: 23
---

# strings.Title

返回给定字符串，转为标题大小写。

语法
:   strings.Title STRING

返回值
:   string

别名
:   title

## 用法

`strings.Title` 函数返回给定字符串，转为标题大小写。默认情况下 Hugo 遵循[美联社体例手册](https://www.apstylebook.com/)发布的字母大写规则。要改用其他规则，请修改项目配置中的 [`titleCaseStyle`](https://gohugo.io/configuration/all/#title-case-style) 设置。

## 示例

```
{{ strings.Title "table of contents (TOC)" }} → Table of Contents (TOC)
```
