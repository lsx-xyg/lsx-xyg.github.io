---
title: "strings.FindRE"
weight: 9
---

# strings.FindRE

返回匹配正则表达式的字符串切片。

语法
:   strings.FindRE PATTERN STRING [LIMIT]

返回值
:   []string

别名
:   findRE

## 用法

`strings.FindRE` 函数返回匹配正则表达式的字符串切片。默认查找所有匹配；要限制匹配数量，传入可选的 `LIMIT` 参数。

书写正则表达式时，请用原始[字符串字面量](https://go.dev/ref/spec#String_literals)（反引号）而非解释型字符串字面量（双引号），以简化语法。用解释型字符串字面量时必须转义反斜杠。

Go 的 [`regexp`](https://pkg.go.dev/regexp) 包实现的是 [RE2 语法](https://github.com/google/re2/wiki/Syntax/)。粗略地说，RE2 语法是 [PCRE](https://www.pcre.org/) 所接受语法的一个子集，且有若干[注意事项](https://swtch.com/~rsc/regexp/regexp3.html#caveats)。注意 RE2 不支持 `\C` 转义序列。

可以用 [regex101.com](https://regex101.com/) 编写和测试正则表达式，开始前记得选择 Go 方言。

## 示例

```
{{ strings.FindRE `a.` "paranormal" }} → [ar an al]
{{ strings.FindRE `a.` "paranormal" 2 }} → [ar an]
```

在渲染后的内容中查找所有二级标题（`h2` 元素），其中 `s` 标志让 `.` 也能匹配 `\n`：

```
{{ strings.FindRE `(?s)<h2.*?>.*?</h2>` .Content }}
```
