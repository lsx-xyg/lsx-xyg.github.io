---
title: "strings.ReplaceRE"
weight: 18
---

# strings.ReplaceRE

返回给定字符串，把正则表达式的所有匹配替换为替换模式。

语法
:   strings.ReplaceRE PATTERN REPLACEMENT STRING [LIMIT]

返回值
:   string

别名
:   replaceRE

## 用法

`strings.ReplaceRE` 函数返回给定字符串，把正则表达式的所有匹配替换为替换模式。要限制替换次数，传入可选的 `LIMIT` 参数。在 `REPLACEMENT` 中可用 `$1`、`$2` 等插入正则表达式各捕获组的内容。

书写正则表达式时，请用原始[字符串字面量](https://go.dev/ref/spec#String_literals)（反引号）而非解释型字符串字面量（双引号），以简化语法。用解释型字符串字面量时必须转义反斜杠。

Go 的 [`regexp`](https://pkg.go.dev/regexp) 包实现的是 [RE2 语法](https://github.com/google/re2/wiki/Syntax/)。粗略地说，RE2 语法是 [PCRE](https://www.pcre.org/) 所接受语法的一个子集，且有若干[注意事项](https://swtch.com/~rsc/regexp/regexp3.html#caveats)。注意 RE2 不支持 `\C` 转义序列。

可以用 [regex101.com](https://regex101.com/) 编写和测试正则表达式，开始前记得选择 Go 方言。

## 示例

```
{{ $s := "a-b--c---d" }}
{{ strings.ReplaceRE `(-{2,})` "-" $s }} → a-b-c-d
```

限制替换次数：

```
{{ $s := "a-b--c---d" }}
{{ strings.ReplaceRE `(-{2,})` "-" $s 1 }} → a-b-c---d
```

插入捕获组的内容：

```
{{ $s := "http://gohugo.io/docs" }}
{{ strings.ReplaceRE "^https?://([^/]+).*" "$1" $s }} → gohugo.io
```
