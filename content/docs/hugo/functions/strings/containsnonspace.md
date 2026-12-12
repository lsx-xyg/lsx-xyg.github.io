---
title: "strings.ContainsNonSpace"
weight: 4
---

# strings.ContainsNonSpace

报告给定字符串是否包含 Unicode 定义的非空白字符。

语法
:   strings.ContainsNonSpace STRING

返回值
:   bool

## 用法

`strings.ContainsNonSpace` 函数报告给定字符串是否包含 Unicode 定义的非空白字符。空白字符包括 `\t`、`\n`、`\v`、`\f`、`\r`，以及 [Unicode 空格分隔符](https://www.compart.com/en/unicode/category/Zs)类别中的字符。

## 示例

```
{{ strings.ContainsNonSpace "\n" }} → false
{{ strings.ContainsNonSpace " " }} → false
{{ strings.ContainsNonSpace "\n abc" }} → true
```
