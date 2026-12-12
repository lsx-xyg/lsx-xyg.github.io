---
title: "fmt.Printf"
weight: 4
---

# fmt.Printf

返回按给定格式串格式化后的字符串。

语法
:   fmt.Printf FORMAT [INPUT]

返回值
:   string

别名
:   printf

## 用法

`fmt.Printf` 函数返回按给定格式串格式化后的字符串。函数把 `FORMAT` 中的每个动词（如 `%s` 或 `%d`）替换为 `INPUT` 中对应的值。

Go [`fmt`](https://pkg.go.dev/fmt) 包的文档说明了格式串的结构与内容。

## 示例

```
{{ $var := "world" }}
{{ fmt.Printf "Hello %s." $var }} → Hello world.
```

格式化浮点数：

```
{{ $pi := 3.14159265 }}
{{ fmt.Printf "Pi is approximately %.2f." $pi }} → Pi is approximately 3.14.
```

用 [`safe.HTMLAttr`](https://gohugo.io/functions/safe/htmlattr/) 函数生成 HTML 属性：

```
{{ $desc := "Eat at Joe's" }}
<meta name="description" {{ fmt.Printf "content=%q" $desc | safeHTMLAttr }}>
```

渲染结果：

```
<meta name="description" content="Eat at Joe's">
```
