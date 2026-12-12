---
title: "transform.Markdownify"
weight: 8
---

# transform.Markdownify

返回渲染为 HTML 的给定 Markdown。

语法
:   transform.Markdownify INPUT

返回值
:   template.HTML

别名
:   markdownify

## 用法

`transform.Markdownify` 函数返回渲染为 HTML 的给定 Markdown。

如果渲染结果是单个段落，Hugo 会去掉外层的 `p` 标签以生成行内 HTML。若单个段落也要保留外层 `p` 标签，请改用 `Page` 对象的 [`RenderString`](https://gohugo.io/methods/page/renderstring/) 方法，并把 `display` 选项设为 `block`。

虽然 `transform.Markdownify` 函数在渲染 Markdown 时会遵循 [Markdown 渲染钩子](https://gohugo.io/render-hooks/)，但若渲染钩子需要访问 `.Page` 上下文，请改用 `RenderString` 方法。详见 issue [#9692](https://github.com/gohugoio/hugo/issues/9692)。

## 示例

```
{{ transform.Markdownify "An *emphasized* word" }} → An <em>emphasized</em> word
```

把页面标题渲染为行内 HTML：

```
<h2>{{ .Title | transform.Markdownify }}</h2>
```
