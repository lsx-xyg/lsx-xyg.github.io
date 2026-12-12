---
title: "templates.Exists"
weight: 3
---

# templates.Exists

报告相对于 `layouts` 目录的给定路径上是否存在模板文件。

语法
:   templates.Exists PATH

返回值
:   bool

## 用法

`templates.Exists` 函数报告相对于 `layouts` 目录的给定路径上是否存在模板文件。`PATH` 中要包含文件扩展名，例如 `_partials/footer.html`。

函数会搜索[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `layouts` 目录，以及[内嵌模板](https://gohugo.io/quick-reference/glossary/#embedded-template)。

可以在调用模板之前先用它做检查，例如模板路径是由页面数据拼出来的时候。

## 示例

下列示例在存在以页面内容类型命名的局部模板时调用它，否则调用一个默认的局部模板：

```
{{ $partialPath := printf "headers/%s.html" .Type }}
{{ if templates.Exists (printf "_partials/%s" $partialPath) }}
  {{ partial $partialPath . }}
{{ else }}
  {{ partial "headers/default.html" . }}
{{ end }}
```
