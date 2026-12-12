---
title: "InSection"
---

# InSection

报告给定页面是否位于指定 section 中。

语法
:   PAGE.InSection SECTION

返回值
:   bool

*section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

`Page` 对象上的 `InSection` 方法报告给定页面是否位于给定 section 中。注意，把页面与其同级页面比较时该方法返回 `true`。

## 基本用法

使用这个内容结构：

```
content/
├── auctions/
│   ├── 2023-11/
│   │   ├── _index.md
│   │   ├── auction-1.md
│   │   └── auction-2.md
│   ├── 2023-12/
│   │   ├── _index.md
│   │   ├── auction-3.md
│   │   └── auction-4.md
│   ├── _index.md
│   ├── bidding.md
│   └── payment.md
└── _index.md
```

渲染 `auction-1` 页面时：

```
{{ with site.GetPage "/" }}
  {{ $.InSection . }} → false
{{ end }}

{{ with site.GetPage "/auctions" }}
  {{ $.InSection . }} → false
{{ end }}

{{ with site.GetPage "/auctions/2023-11" }}
  {{ $.InSection . }} → true
{{ end }}

{{ with site.GetPage "/auctions/2023-11/auction-2" }}
  {{ $.InSection . }} → true
{{ end }}
```

在上面的示例中，我们使用 [`with`](https://gohugo.io/functions/go-template/with/) 语句编写防御性代码，如果页面不存在则不返回任何内容。通过添加 [`else`](https://gohugo.io/functions/go-template/else/) 子句，我们可以做一些错误报告：

```
{{ $path := "/auctions/2023-11" }}
{{ with site.GetPage $path }}
  {{ $.InSection . }} → true
{{ else }}
  {{ errorf "Unable to find the section with path %s" $path }}
{{ end }}
```

## 理解上下文

在 `with` 块内，[上下文](https://gohugo.io/quick-reference/glossary/#context)（圆点）是 section 的 `Page` 对象，而不是传入模板的 `Page` 对象。如果我们使用这样的语法：

```
{{ with site.GetPage "/auctions" }}
  {{ .InSection . }} → true
{{ end }}
```

渲染 `auction-1` 页面时结果会出错，因为我们把 section 页面与它自身比较。使用 `$` 可获取传入模板的上下文。

```
{{ with site.GetPage "/auctions" }}
  {{ $.InSection . }} → true
{{ end }}
```

要编写有效的模板，你必须理解 [context](https://gohugo.io/templates/introduction/#context) 的工作方式。
