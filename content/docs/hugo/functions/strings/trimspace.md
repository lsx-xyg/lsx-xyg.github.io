---
title: "strings.TrimSpace"
weight: 30
---

# strings.TrimSpace

返回给定字符串，删除 Unicode 定义的首尾空白。

语法
:   strings.TrimSpace STRING

返回值
:   string

## 用法

`strings.TrimSpace` 函数返回给定字符串，删除 Unicode 定义的首尾空白。空白字符包括 `\t`、`\n`、`\v`、`\f`、`\r`，以及 [Unicode 空格分隔符](https://www.compart.com/en/unicode/category/Zs)类别中的字符。

## 示例

```
{{ strings.TrimSpace "\n\r\t   foo   \n\r\t" }} → foo
```
