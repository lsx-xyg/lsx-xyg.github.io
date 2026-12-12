---
title: "page"
weight: 1
---

# page

返回传给顶层模板的 `Page` 对象，可在任意上下文中访问。

语法
:   page

返回值
:   page.Page

## 用法

`page` 函数返回传给顶层模板的 `Page` 对象，可在任意上下文中访问。

不要在短代码、由短代码调用的局部模板，以及被 [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数缓存的局部模板中使用全局 `page` 函数，原因见[示例](https://gohugo.io/functions/global/page/#examples)。

Hugo 把 `Page` 对象作为数据上下文传给顶层模板，因此在模板中可以用 `.` 访问当前页面：

layouts/page.html

```
{{ .Title }}
```

但[局部模板](https://gohugo.io/quick-reference/glossary/#partial-template)只能拿到传给它的数据。要在局部模板中访问 `Page` 对象，必须显式传入：或作为上下文，或与其他值一起放进映射。

把 `Page` 对象作为上下文传入：

layouts/page.html

```
{{ partial "foo.html" . }}
```

layouts/\_partials/foo.html

```
{{ .Title }}
```

把 `Page` 对象与其他值一起放进映射传入：

layouts/page.html

```
{{ partial "foo.html" (dict "page" . "color" "red") }}
```

layouts/\_partials/foo.html

```
{{ .page.Title }}
{{ .color }}
```

当上下文中没有 `Page` 对象时，可以改用全局 `page` 函数：

layouts/page.html

```
{{ partial "foo.html" (dict "color" "red") }}
```

layouts/\_partials/foo.html

```
{{ page.Title }}
{{ .color }}
```

## 示例

下列示例展示了常见的坑以及规避方式。

### 注意顶层上下文

内容结构如下：

```
content/
├── posts/
│   ├── post-1.md
│   ├── post-2.md
│   └── post-3.md
└── _index.md      <-- title is "My Home Page"
```

主页模板中的代码如下：

layouts/home.html

```
{{ range site.Sections }}
  {{ range .Pages }}
    {{ page.Title }}
  {{ end }}
{{ end }}
```

渲染结果为：

```
My Home Page
My Home Page
My Home Page
```

上例中，全局 `page` 函数访问的是传入主页模板的 `Page` 对象，而不是被遍历页面的 `Page` 对象。要访问被遍历的页面，请使用点：

layouts/home.html

```
{{ range site.Sections }}
  {{ range .Pages }}
    {{ .Title }}
  {{ end }}
{{ end }}
```

### 注意缓存

Hugo 只渲染一次页面内容（包括其中的短代码）并缓存结果。如果在短代码中使用全局 `page` 函数，而又有两个或更多模板渲染该页面内容，缓存的内容就可能出错。

看这个 section 模板：

layouts/section.html

```
{{ range .Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ .Summary }}
{{ end }}
```

调用 [`Summary`](https://gohugo.io/methods/page/summary/) 方法时，Hugo 会渲染页面内容（含短代码）。此时短代码内的全局 `page` 函数访问的是 section 页面的 `Page` 对象，而不是内容页面。

如果 Hugo 先渲染 section 页面再渲染内容页面，缓存的内容就是错的，而并发执行让你无法控制渲染顺序。在短代码中，应改用 `Shortcode` 对象的 [`Page`](https://gohugo.io/methods/shortcode/page/) 方法。
