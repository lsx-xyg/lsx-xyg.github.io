---
title: "block"
weight: 2
---

# block

定义一个模板并在原地执行它。

语法
:   block NAME CONTEXT

## 用法

`block` 语句定义一个模板并在原地执行，相当于先用 [`define`](https://gohugo.io/functions/go-template/define/) 语句定义模板，再用 [`template`](https://gohugo.io/functions/go-template/template/) 语句在原地执行。例如下面的代码使用了 `block` 语句：

```
{{ block "name" . }} T1 {{ end }}
```

改用 `define` 与 `template` 语句可以得到相同结果：

```
{{ define "name" }} T1 {{ end }}
{{ template "name" . }}
```

在[基础](https://gohugo.io/templates/types/#base)模板中用 `block` 语句定义页面某个区块的默认内容。要替换默认内容，可在另一个模板中用 `define` 语句重新定义该区块。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

这个*基础*模板定义了名为 `main` 的 block 并给出默认内容。*页面*模板和*节*模板各自重新定义了该区块：

layouts/baseof.html

```
<body>
  <main>
    {{ block "main" . }}
      {{ print "default value if 'main' template is empty" }}
    {{ end }}
  </main>
</body>
```

layouts/page.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
{{ end }}
```

layouts/section.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```
