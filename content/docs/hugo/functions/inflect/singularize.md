---
title: "inflect.Singularize"
weight: 3
---

# inflect.Singularize

按常见英语规则返回给定单词的单数形式。

语法
:   inflect.Singularize INPUT

返回值
:   string

别名
:   singularize

## 用法

`inflect.Singularize` 函数按一套常见英语单数规则返回给定单词的单数形式。如果单词已是单数，函数原样返回。

## 示例

```
{{ inflect.Singularize "cats" }} → cat
{{ inflect.Singularize "boxes" }} → box
{{ inflect.Singularize "categories" }} → category
```

转换不规则名词：

```
{{ inflect.Singularize "children" }} → child
{{ inflect.Singularize "people" }} → person
{{ inflect.Singularize "sheep" }} → sheep
```
