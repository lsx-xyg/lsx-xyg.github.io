---
title: "PrevInSection"
---

# PrevInSection

返回同一 section 中位于给定页面之前的常规页面。

语法
:   PAGE.PrevInSection

返回值
:   page.Page

Hugo 按以下排序层级对当前 section 的常规页面排序，从而确定*下一页*和*上一页*：

| 字段 | 优先级 | 排序方向 |
| --- | --- | --- |
| [`weight`](https://gohugo.io/content-management/front-matter/#weight) | 1 | 降序 |
| [`date`](https://gohugo.io/content-management/front-matter/#date) | 2 | 降序 |
| [`linkTitle`](https://gohugo.io/content-management/front-matter/#linktitle) | 3 | 降序 |
| [`path`](https://gohugo.io/methods/page/path/) | 4 | 降序 |

用于确定*下一页*和*上一页*的已排序页面集合独立于其他页面集合，这可能导致意外行为。

例如，使用这个内容结构：

```
content/
├── pages/
│   ├── _index.md
│   ├── page-1.md   <-- front matter: weight = 10
│   ├── page-2.md   <-- front matter: weight = 20
│   └── page-3.md   <-- front matter: weight = 30
└── _index.md
```

以及这些模板：

layouts/section.html

```
{{ range .Pages.ByWeight }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

layouts/page.html

```
{{ with .PrevInSection }}
  <a href="{{ .RelPermalink }}">Previous</a>
{{ end }}

{{ with .NextInSection }}
  <a href="{{ .RelPermalink }}">Next</a>
{{ end }}
```

当你访问 page-2 时：

- `PrevInSection` 方法指向 page-3
- `NextInSection` 方法指向 page-1

要反转*下一页*和*上一页*的含义，你可以在[项目配置](https://gohugo.io/configuration/page/)中更改排序方向，或使用 `Pages` 对象上的 [`Next`](https://gohugo.io/methods/pages/next/) 和 [`Prev`](https://gohugo.io/methods/pages/prev/) 方法以获得更大的灵活性。

## 示例

通过检查页面是否存在来编写防御性代码：

```
{{ with .PrevInSection }}
  <a href="{{ .RelPermalink }}">Previous</a>
{{ end }}

{{ with .NextInSection }}
  <a href="{{ .RelPermalink }}">Next</a>
{{ end }}
```

## 替代方案

在 `Pages` 对象上使用 [`Next`](https://gohugo.io/methods/pages/next/) 和 [`Prev`](https://gohugo.io/methods/pages/prev/) 方法可获得更大的灵活性。
