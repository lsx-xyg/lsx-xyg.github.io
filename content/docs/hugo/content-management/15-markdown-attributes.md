---
title: "Markdown 属性"
weight: 15
---

# Markdown 属性

使用 Markdown 属性在把 Markdown 渲染为 HTML 时添加 HTML 属性。

## 概述

Hugo 支持图片和块级元素上的 Markdown 属性，包括块引用、围栏代码块、标题、水平线、列表、段落和表格。

例如：

```
This is a paragraph.
{class="foo bar" id="baz"}
```

对于 `class` 和 `id` 属性，你也可以使用简写形式：

```
This is a paragraph.
{.foo .bar #baz}
```

Hugo 把上面两个例子都渲染为：

```
<p class="foo bar" id="baz">This is a paragraph.</p>
```

对于 `class` 和 `id` 属性，无论使用长形式还是简写形式，结果值都可通过[渲染钩子模板](https://gohugo.io/render-hooks/introduction/)中的 `Attributes` 方法获得。例如：

```
{{ .Attributes.class }} → foo bar
{{ .Attributes.id }} → baz
```

## 块级元素

更新项目配置，为块级元素启用 Markdown 属性。

hugo.yaml

```
markup:
  goldmark:
    parser:
      attribute:
        block: true
        title: true
```

hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.parser]
      [markup.goldmark.parser.attribute]
        block = true
        title = true
```

hugo.json

```
{
   "markup": {
      "goldmark": {
         "parser": {
            "attribute": {
               "block": true,
               "title": true
            }
         }
      }
   }
}
```

## 独立图片

默认情况下，当 [Goldmark](https://github.com/yuin/goldmark) Markdown 渲染器遇到一个独立图片元素（同一行上没有其它元素或文本）时，它会按照 [CommonMark](https://spec.commonmark.org/current/) 规范把图片元素包裹在一个段落元素中。

如果你把一个属性列表放在图片元素下方，Hugo 会把属性应用到包裹的段落上，而不是图片上。

要把属性应用到独立图片元素，必须禁用默认的包裹行为：

hugo.yaml

```
markup:
  goldmark:
    parser:
      wrapStandAloneImageWithinParagraph: false
```

hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.parser]
      wrapStandAloneImageWithinParagraph = false
```

hugo.json

```
{
   "markup": {
      "goldmark": {
         "parser": {
            "wrapStandAloneImageWithinParagraph": false
         }
      }
   }
}
```

## 用法

你可以添加[全局 HTML 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes)，或特定于当前元素类型的 HTML 属性。与其内容安全模型一致，Hugo 会移除 HTML 事件属性，如 `onclick` 和 `onmouseover`。

你也可以使用其它键添加属性，如 `foo`。渲染钩子会通过 `Attributes` 方法接收这些属性以及 HTML 属性。没有渲染钩子时，Hugo 会在围栏代码块、标题和表格上保留这些属性，但会从块引用、水平线、图片、列表和段落上移除它们。要添加 Hugo 会在每个元素上保留的自定义属性，可使用 `data-*` 属性，如 `data-foo`。

在围栏代码块内，Hugo 把 `style` 属性解释为语法高亮[选项](https://gohugo.io/functions/transform/highlight/#options-1)，而不是全局 HTML 属性。

属性列表由一个或多个键值对组成，用空格或逗号分隔，并用大括号包裹。包含空格的字符串值必须加引号。与 HTML 不同，布尔属性必须同时具有键和值。

例如：

```
> This is a blockquote.
{class="foo bar" hidden=hidden}
```

Hugo 将其渲染为：

```
<blockquote class="foo bar" hidden="hidden">
  <p>This is a blockquote.</p>
</blockquote>
```

在大多数情况下，把属性列表放在标记元素下方。对于标题和围栏代码块，把属性列表放在右侧。

| 元素 | 属性列表的位置 |
| --- | --- |
| 块引用 | 下方 |
| 围栏代码块 | 右侧 |
| 标题 | 右侧 |
| 水平线 | 下方 |
| 图片 | 下方 |
| 列表 | 下方 |
| 段落 | 下方 |
| 表格 | 下方 |

例如：

```
## Section 1 {class=foo}

```sh {class=foo linenos=inline}
declare a=1
echo "${a}"
```

This is a paragraph.
{class=foo}
```

如上所示，围栏代码块的属性列表不限于 HTML 属性。你还可以通过传递[这些选项](https://gohugo.io/functions/transform/highlight/#options-1)中的一个或多个来配置语法高亮。
