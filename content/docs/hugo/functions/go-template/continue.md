---
title: "continue"
weight: 4
---

# continue

停止最内层的 range 迭代，并继续下一次迭代。

语法
:   continue

## 用法

`continue` 语句停止最内层的 [`range`](https://gohugo.io/functions/go-template/range/) 迭代，并继续下一次迭代。若要停止当前迭代并跳过其余迭代，请使用 [`break`](https://gohugo.io/functions/go-template/break/) 语句。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $s }}
  {{ if eq . "bar" }}
    {{ continue }}
  {{ end }}
  <p>{{ . }}</p>
{{ end }}
```

渲染输出：

```
<p>foo</p>
<p>baz</p>
```
