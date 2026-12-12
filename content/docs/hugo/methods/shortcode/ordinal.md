---
title: "Ordinal"
---

# Ordinal

返回短代码相对于其父级的序号，从 0 开始。

语法
:   SHORTCODE.Ordinal

返回值
:   int

`Ordinal` 方法返回短代码相对于其父级的从零开始的序号。如果父级是页面本身，则该序号表示此短代码在页面内容中的位置。

无论具体是哪种短代码类型，Hugo 都会在每次调用时递增序号。这意味着序号值是在给定页面内所有短代码之间顺序跟踪的。

此方法可用于多种用途，例如当同一页面多次（两次或以上）调用短代码时分配唯一的元素 ID。例如：

content/about.md

```
{{</* img src="images/a.jpg" */>}}

{{</* img src="images/b.jpg" */>}}
```

这个短代码执行错误检查，然后渲染一个带唯一 `id` 属性的 HTML `img` 元素：

layouts/\_shortcodes/img.html

```
{{ $src := "" }}
{{ with .Get "src" }}
  {{ $src = . }}
  {{ with resources.Get $src }}
    {{ $id := printf "img-%03d" $.Ordinal }}
    <img id="{{ $id }}" src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    {{ errorf "The %q shortcode was unable to find %s. See %s" $.Name $src $.Position }}
  {{ end }}
{{ else }}
  {{ errorf "The %q shortcode requires a 'src' argument. See %s" .Name .Position }}
{{ end }}
```

Hugo 把页面渲染为：

```
<img id="img-000" src="https://gohugo.io/images/a.jpg" width="600" height="400" alt="">
<img id="img-001" src="https://gohugo.io/images/b.jpg" width="600" height="400" alt="">
```

在上面的 *shortcode* 模板中，[`with`](https://gohugo.io/functions/go-template/with/) 语句用于创建条件块。请记住 `with` 语句把上下文（圆点）绑定到其表达式。在 `with` 块内，短代码方法调用前要加 `$` 以访问传入模板的顶层上下文。
