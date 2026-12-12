---
title: "fmt.Errorf"
weight: 1
---

# fmt.Errorf

从模板中记录一条 ERROR 级别的日志。

语法
:   fmt.Errorf FORMAT [INPUT]

返回值
:   string

别名
:   errorf

## 用法

`fmt.Errorf` 函数从模板中记录一条 ERROR 级别的日志。函数按 `FORMAT` 格式化 `INPUT`，把结果写入 ERROR 日志，并让构建失败。函数返回空字符串。

Go [`fmt`](https://pkg.go.dev/fmt) 包的文档说明了格式串的结构与内容。

若希望某些错误可以被屏蔽，请改用 [`fmt.Erroridf`](https://gohugo.io/functions/fmt/erroridf/) 函数。

## 示例

```
{{ fmt.Errorf "The %q shortcode requires a src argument. See %s" .Name .Position }}
```
