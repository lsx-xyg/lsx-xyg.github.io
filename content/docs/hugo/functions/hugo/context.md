---
title: "hugo.Context"
weight: 3
---

# hugo.Context

返回一个 Context 对象，用于访问取决于 Hugo 如何渲染当前内容的值。

语法
:   hugo.Context

返回值
:   hugo.Context

## 用法

`hugo.Context` 函数返回一个 `Context` 对象，用于访问那些取决于 Hugo 如何渲染当前内容的值。目前唯一的取值是标记作用域（markup scope），即你在 `Page` 对象上调用 [`Markup`](https://gohugo.io/methods/page/markup/) 方法时设置的[递归缓存键](https://gohugo.io/methods/page/markup/#scope)。

多数项目不需要命名作用域。只有当你在多个位置渲染同一页面的完整内容，并且某个*短代码*或*渲染钩子*模板必须在每个位置产生不同输出时，才需要它。每个命名作用域都会重新渲染内容，从而增加构建时间。参见 `Page` 对象的 [`Markup`](https://gohugo.io/methods/page/markup/) 方法。

在 `Context` 对象上使用该方法：

`MarkupScope`
:   （`string`）返回 Hugo 渲染当前内容所处作用域的名称。当 Hugo 在[默认作用域](https://gohugo.io/methods/page/markup/#usage)中渲染内容，或在内容渲染之外调用该方法时，返回空字符串。

在*短代码*和[渲染钩子](https://gohugo.io/quick-reference/glossary/#render-hook)模板，以及它们调用的*局部*模板中使用 `MarkupScope` 方法，可根据作用域改变输出。该作用域同样适用于嵌套内容。参见[作用域](https://gohugo.io/methods/page/markup/#scope)。

## 示例

本示例在名为 `home` 的作用域中渲染每个页面的内容：

layouts/home.html

```
{{ range site.RegularPages | first 10 }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ (.Markup "home").Render.Content }}
{{ end }}
```

当 Hugo 在 `home` 作用域中渲染内容时，改变*短代码*模板的输出：

layouts/_shortcodes/video.html

```
{{ if eq hugo.Context.MarkupScope "home" }}
  <a href="{{ .Get 0 }}">Watch the video</a>
{{ else }}
  <video src="{{ .Get 0 }}" controls></video>
{{ end }}
```

Hugo 在首页渲染指向视频的链接，而在每篇文章页渲染嵌入的视频播放器。

不要用 `Page` 对象判断 Hugo 在哪里渲染内容。在*短代码*或*渲染钩子*模板中，`Page` 对象是拥有该内容的页面，而不是正在渲染的页面，因此 `IsHome`、`Path`、`Title` 等方法在每个作用域中都会返回相同的值。
