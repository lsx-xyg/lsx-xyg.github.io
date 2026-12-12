---
title: "strings.FindRESubmatch"
weight: 10
---

# strings.FindRESubmatch

返回正则表达式及其子表达式的所有连续匹配构成的切片。

语法
:   strings.FindRESubmatch PATTERN STRING [LIMIT]

返回值
:   [][]string

别名
:   findRESubmatch

## 用法

`strings.FindRESubmatch` 函数返回正则表达式的所有连续匹配构成的切片。每个元素是一个字符串切片，存放最左匹配的文本，以及各子表达式（若有）的匹配结果。

若某个子表达式匹配到空字符串，或未参与匹配，其对应元素为空字符串。

默认查找所有匹配；要限制匹配数量，传入可选的 `LIMIT` 参数。返回 `nil` 表示没有匹配。

书写正则表达式时，请用原始[字符串字面量](https://go.dev/ref/spec#String_literals)（反引号）而非解释型字符串字面量（双引号），以简化语法。用解释型字符串字面量时必须转义反斜杠。

Go 的 [`regexp`](https://pkg.go.dev/regexp) 包实现的是 [RE2 语法](https://github.com/google/re2/wiki/Syntax/)。粗略地说，RE2 语法是 [PCRE](https://www.pcre.org/) 所接受语法的一个子集，且有若干[注意事项](https://swtch.com/~rsc/regexp/regexp3.html#caveats)。注意 RE2 不支持 `\C` 转义序列。

可以用 [regex101.com](https://regex101.com/) 编写和测试正则表达式，开始前记得选择 Go 方言。

## 示例

```
{{ strings.FindRESubmatch `a(x+)b` "-axb-axxb-" }} → [[axb x] [axxb xx]]
{{ strings.FindRESubmatch `a(x+)b` "-axb-axxb-" 1 }} → [[axb x]]
{{ strings.FindRESubmatch `a(x+)b` "-ab-" }} → []
```

含两个链接的 Markdown：

content/example.md

```
- [Example](https://example.org)
- [Hugo](https://gohugo.io)
```

在渲染后的内容中捕获每个链接的文本与目标地址：

```
{{ $regex := `<a\s+href="(.+?)">(.+?)</a>` }}
{{ range strings.FindRESubmatch $regex .Content }}
  {{ index . 2 }}: {{ index . 1 }}
{{ end }}
```

渲染结果：

```
Example: https://example.org
Hugo: https://gohugo.io
```
