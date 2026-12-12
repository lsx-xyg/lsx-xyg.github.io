---
title: "IsDescendant"
---

# IsDescendant

报告 PAGE1 是否为 PAGE2 的后代。

语法
:   PAGE1.IsDescendant PAGE2

返回值
:   bool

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

渲染 `auctions` 页面时：

```
{{ with site.GetPage "/" }}
  {{ $.IsDescendant . }} → true
{{ end }}

{{ with site.GetPage "/auctions" }}
  {{ $.IsDescendant . }} → false
{{ end }}

{{ with site.GetPage "/auctions/2023-11" }}
  {{ $.IsDescendant . }} → false
{{ end }}

{{ with site.GetPage "/auctions/2023-11/auction-2" }}
  {{ $.IsDescendant . }} → false
{{ end }}
```

在上面的示例中，我们使用 [`with`](https://gohugo.io/functions/go-template/with/) 语句编写防御性代码，如果页面不存在则不返回任何内容。通过添加 [`else`](https://gohugo.io/functions/go-template/else/) 子句，我们可以做一些错误报告：

```
{{ $path := "/auctions/2023-11" }}
{{ with site.GetPage $path }}
  {{ $.IsDescendant . }} → true
{{ else }}
  {{ errorf "Unable to find the section with path %s" $path }}
{{ end }}
```

## 理解上下文

在 `with` 块内，[上下文](https://gohugo.io/quick-reference/glossary/#context)（圆点）是 section 的 `Page` 对象，而不是传入模板的 `Page` 对象。如果我们使用这样的语法：

```
{{ with site.GetPage "/auctions" }}
  {{ .IsDescendant . }} → true
{{ end }}
```

渲染 `auction-1` 页面时结果会出错，因为我们把 section 页面与它自身比较。使用 `$` 可获取传入模板的上下文。

```
{{ with site.GetPage "/auctions" }}
  {{ $.IsDescendant . }} → true
{{ end }}
```

要编写有效的模板，你必须理解 [context](https://gohugo.io/templates/introduction/#context) 的工作方式。
