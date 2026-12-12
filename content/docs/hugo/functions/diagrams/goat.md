---
title: "diagrams.Goat"
weight: 1
---

# diagrams.Goat

用给定的 [GoAT](https://github.com/bep/goat) 标记创建 `SVGDiagram` 对象。

语法
:   diagrams.Goat MARKUP

返回值
:   diagrams.SVGDiagram

## 用法

`diagrams.Goat` 函数用给定的 [GoAT](https://github.com/bep/goat) 标记创建 `SVGDiagram` 对象。

Hugo 在 Markdown 中通过[内嵌代码块渲染钩子](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-codeblock-goat.html)渲染 GoAT 图表，详见[图表](https://gohugo.io/content-management/diagrams/)。要自定义渲染方式，可在自己的[代码块渲染钩子](https://gohugo.io/render-hooks/code-blocks/)中调用该函数。

`SVGDiagram` 对象上有下列方法：

`Height`
:   （`int`）返回渲染后图表的高度，单位为像素。

`Inner`
:   （`template.HTML`）返回 SVG 子元素，不含外层 `svg` 元素，便于你自己包一层容器。

`Width`
:   （`int`）返回渲染后图表的宽度，单位为像素。

`Wrapped`
:   （`template.HTML`）返回包在 `svg` 元素中的 SVG 子元素。

## 示例

这个代码块渲染钩子把每个 GoAT 图表放在 `figure` 元素中，并使用代码块的 `class`、`id`、`caption` 属性（如果存在）：

layouts/\_markup/render-codeblock-goat.html

````
{{ $caption := or .Attributes.caption "" }}
{{ $class := or .Attributes.class "diagram" }}
{{ $id := or .Attributes.id (printf "diagram-%d" (add 1 .Ordinal)) }}

<figure id="{{ $id }}">
  {{ with diagrams.Goat (trim .Inner "\n\r") }}
    <svg class="{{ $class }}" width="{{ .Width }}" height="{{ .Height }}" xmlns="http://www.w3.org/2000/svg" version="1.1">
      {{ .Inner }}
    </svg>
  {{ end }}
  {{ with $caption }}
    <figcaption>{{ . }}</figcaption>
  {{ end }}
</figure>
````

带 `class` 和 `caption` 属性的 GoAT 代码块：

content/example.md

````
```goat {class="foo" caption="Diagram 1: Example"}
.---.     .-.       .-.       .-.     .---.
| A +--->| 1 |<--->| 2 |<--->| 3 |<---+ B |
'---'     '-'       '+'       '+'     '---'
```
````

渲染出的 HTML：

```
<figure id="diagram-1">
  <svg class="foo" width="352" height="57" xmlns="http://www.w3.org/2000/svg" version="1.1">
    ...
  </svg>
  <figcaption>Diagram 1: Example</figcaption>
</figure>
```

用 CSS 为 SVG 添加样式：

```
svg.foo {
  font-family: "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif;
}
```
