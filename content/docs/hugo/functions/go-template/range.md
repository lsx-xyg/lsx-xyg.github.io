---
title: "range"
weight: 12
---

# range

遍历非空集合，把上下文（点）依次绑定到各元素，并执行该块。

语法
:   range COLLECTION

## 用法

`range` 语句遍历非空集合，把[上下文](https://gohugo.io/quick-reference/glossary/#context)（点）依次绑定到各元素，并执行该块。集合可以是切片、映射或整数。

- 对切片迭代时，Hugo 按顺序遍历元素。
- 对映射迭代时，Hugo 按键排序后再遍历元素。
- 对正整数 `n` 迭代时，Hugo 会执行该块 `n` 次。上下文从 0 开始，每次迭代加 1。若整数为 0 或负数，Hugo 不执行该块。

集合为空时，可用 [`else`](https://gohugo.io/functions/go-template/else/) 语句执行备选分支。在块内，可用 [`continue`](https://gohugo.io/functions/go-template/continue/) 语句停止当前迭代并继续下一次迭代，或用 [`break`](https://gohugo.io/functions/go-template/break/) 语句停止当前迭代并跳过其余迭代。

在块内，上下文是当前元素，而不是传入模板的上下文。例如，在*页面*模板顶部，上下文是一个 `Page` 对象；但在遍历字符串切片的 `range` 块内，上下文是一个字符串。要在块内访问[模板上下文](https://gohugo.io/templates/introduction/#template-context)，请使用 `$`。

要写出有效的模板，必须理解[上下文](https://gohugo.io/templates/introduction/#context)的工作方式。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

以下示例演示对不同数据类型的遍历。

### 标量切片

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $s }}
  <p>{{ . }}</p>
{{ end }}
```

渲染输出：

```
<p>foo</p>
<p>bar</p>
<p>baz</p>
```

把每个元素赋给一个变量：

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $v := $s }}
  <p>{{ $v }}</p>
{{ end }}
```

渲染输出：

```
<p>foo</p>
<p>bar</p>
<p>baz</p>
```

把索引和元素分别赋给变量：

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $k, $v := $s }}
  <p>{{ $k }}: {{ $v }}</p>
{{ end }}
```

渲染输出：

```
<p>0: foo</p>
<p>1: bar</p>
<p>2: baz</p>
```

配合 `else` 语句：

```
{{ $s := slice }}
{{ range $s }}
  <p>{{ . }}</p>
{{ else }}
  <p>The collection is empty</p>
{{ end }}
```

渲染输出：

```
<p>The collection is empty</p>
```

在块内访问模板上下文：

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $s }}
  <p>{{ . }} is on the {{ $.Title }} page</p>
{{ end }}
```

### 映射切片

```
{{ $m := slice
  (dict "name" "John" "age" 30)
  (dict "name" "Will" "age" 28)
  (dict "name" "Joey" "age" 24)
}}
{{ range $m }}
  <p>{{ .name }} is {{ .age }}</p>
{{ end }}
```

渲染输出：

```
<p>John is 30</p>
<p>Will is 28</p>
<p>Joey is 24</p>
```

### 页面切片

```
{{ range where site.RegularPages "Type" "articles" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

渲染输出：

```
<h2><a href="/articles/article-3/">Article 3</a></h2>
<h2><a href="/articles/article-2/">Article 2</a></h2>
<h2><a href="/articles/article-1/">Article 1</a></h2>
```

### 映射

```
{{ $m := dict "name" "John" "age" 30 }}
{{ range $k, $v := $m }}
  <p>key = {{ $k }} value = {{ $v }}</p>
{{ end }}
```

渲染输出，按键排序：

```
<p>key = age value = 30</p>
<p>key = name value = John</p>
```

### 整数

```
{{ $s := slice }}
{{ range 3 }}
  {{ $s = $s | append . }}
{{ end }}
{{ $s }} → [0 1 2]
```

只迭代一次：

```
{{ $s := slice }}
{{ range 1 }}
  {{ $s = $s | append . }}
{{ end }}
{{ $s }} → [0]
```

循环到满足 `break` 条件为止，并用 [`math.MaxInt64`](https://gohugo.io/functions/math/maxint64/) 函数设置最大迭代次数：

```
{{ $n := 1 }}
{{ range math.MaxInt64 }}
  {{ if gt $n 1000 }}
    {{ break }}
  {{ end }}
  {{ $n = mul $n 2 }}
{{ end }}
{{ $n }} → 1024
```
