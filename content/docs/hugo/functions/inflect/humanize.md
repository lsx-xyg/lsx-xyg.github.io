---
title: "inflect.Humanize"
weight: 1
---

# inflect.Humanize

返回输入的人类可读形式，首字母大写。

语法
:   inflect.Humanize INPUT

返回值
:   string

别名
:   humanize

## 用法

`inflect.Humanize` 函数返回输入的人类可读形式，并把首字母大写。它会把连字符和下划线替换为空格，并拆分驼峰式单词。

如果输入是整数或整数的字符串表示，函数会在数字后追加相应的英文序数后缀。

## 示例

```
{{ inflect.Humanize "my-first-post" }} → My first post
{{ inflect.Humanize "my_first_post" }} → My first post
{{ inflect.Humanize "myFirstPost" }} → My first post
```

转换整数与整数的字符串表示：

```
{{ inflect.Humanize "52" }} → 52nd
{{ inflect.Humanize 103 }} → 103rd
```
