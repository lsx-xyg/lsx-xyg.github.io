---
title: "inflect.Pluralize"
weight: 2
---

# inflect.Pluralize

按常见英语规则返回给定单词的复数形式。

语法
:   inflect.Pluralize INPUT

返回值
:   string

别名
:   pluralize

## 用法

`inflect.Pluralize` 函数按一套常见英语复数规则返回给定单词的复数形式。如果单词已是复数，函数原样返回。

## 示例

```
{{ inflect.Pluralize "cat" }} → cats
{{ inflect.Pluralize "box" }} → boxes
{{ inflect.Pluralize "category" }} → categories
```

转换不规则名词：

```
{{ inflect.Pluralize "child" }} → children
{{ inflect.Pluralize "person" }} → people
{{ inflect.Pluralize "sheep" }} → sheep
```
