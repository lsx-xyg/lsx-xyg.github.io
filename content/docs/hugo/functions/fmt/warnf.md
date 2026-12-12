---
title: "fmt.Warnf"
weight: 6
---

# fmt.Warnf

从模板中记录一条 WARNING 级别的日志。

语法
:   fmt.Warnf FORMAT [INPUT]

返回值
:   string

别名
:   warnf

## 用法

`fmt.Warnf` 函数从模板中记录一条 WARNING 级别的日志。函数按 `FORMAT` 格式化 `INPUT`，把结果写入 WARNING 日志。函数返回空字符串。

Go [`fmt`](https://pkg.go.dev/fmt) 包的文档说明了格式串的结构与内容。

为避免日志被重复的警告刷满，Hugo 对每条唯一的消息只记录一次。用 `fmt.Warnf` 函数调试时，可借助 [`math.Counter`](https://gohugo.io/functions/math/counter/) 函数让每条消息都各不相同，从而每条都能记录。

若希望某些警告可以被屏蔽，请改用 [`fmt.Warnidf`](https://gohugo.io/functions/fmt/warnidf/) 函数。

## 示例

```
{{ fmt.Warnf "The %q shortcode was unable to find %s. See %s" .Name $file .Position }}
```

让调试时的每条消息都唯一：

```
{{ range site.RegularPages }}
  {{ .Section | fmt.Warnf "%#[2]v [%[1]d]" math.Counter }}
{{ end }}
```
