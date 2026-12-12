---
title: "IndexOf"
---

# IndexOf

返回给定页面在给定页面集合中的下标，从 0 开始。

语法
:   PAGES.IndexOf PAGE

返回值
:   int

[v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)

如果给定页面不在页面集合中，`IndexOf` 方法返回 `-1`。

使用这个内容结构：

```
content/
├── posts/
│   ├── _index.md
│   ├── post-1.md   <-- front matter: weight = 10
│   ├── post-2.md   <-- front matter: weight = 20
│   └── post-3.md   <-- front matter: weight = 30
└── _index.md
```

以及这个模板：

layouts/posts/page.html

```
{{ $pages := .CurrentSection.Pages.ByWeight }}
{{ $index := add ($pages.IndexOf .) 1 }}
<p>This is post {{ $index }} of {{ $pages.Len }} in {{ .CurrentSection.LinkTitle }}.</p>
```

当你访问 post-2 时，Hugo 渲染为：

```
<p>This is post 2 of 3 in Posts.</p>
```

你也可以使用 `IndexOf` 方法构建上一页和下一页导航链接。结合 [`index`](https://gohugo.io/functions/collections/indexfunction/) 和 [`add`](https://gohugo.io/functions/math/add/)/[`sub`](https://gohugo.io/functions/math/sub/) 函数，可用它获取同一页面集合中的上一页和下一页：

```
{{ $pages := .CurrentSection.Pages.ByWeight }}
{{ $index := $pages.IndexOf . }}

{{ if ge $index 0 }}
  {{ with index $pages (add $index 1) }}
    <a href="{{ .RelPermalink }}">Previous</a>
  {{ end }}

  {{ with index $pages (sub $index 1) }}
    <a href="{{ .RelPermalink }}">Next</a>
  {{ end }}
{{ end }}
```

这等同于使用 [`Prev`](https://gohugo.io/methods/pages/prev/) 和 [`Next`](https://gohugo.io/methods/pages/next/) 方法：

```
{{ $pages := .CurrentSection.Pages.ByWeight }}

{{ with $pages.Prev . }}
  <a href="{{ .RelPermalink }}">Previous</a>
{{ end }}

{{ with $pages.Next . }}
  <a href="{{ .RelPermalink }}">Next</a>
{{ end }}
```

与 `Prev` 和 `Next` 不同，`IndexOf` 方式还能给出页面在集合中的位置，如本页面开头的示例所示。
