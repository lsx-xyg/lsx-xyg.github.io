---
title: "break"
weight: 3
---

# break

停止最内层的 range 迭代，并跳过其余迭代。

语法
:   break

## 用法

`break` 语句停止最内层的 [`range`](https://gohugo.io/functions/go-template/range/) 迭代，并跳过其余迭代。若要停止当前迭代并继续下一次迭代，请使用 [`continue`](https://gohugo.io/functions/go-template/continue/) 语句。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $s }}
  {{ if eq . "bar" }}
    {{ break }}
  {{ end }}
  <p>{{ . }}</p>
{{ end }}
```

渲染输出：

```
<p>foo</p>
```
