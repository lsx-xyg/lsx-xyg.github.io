---
title: "RenderString"
---

# RenderString

把给定的标记文本渲染为 HTML 后返回。

语法
:   PAGE.RenderString [OPTIONS] MARKUP

返回值
:   template.HTML

`Page` 对象上的 `RenderString` 方法把标记渲染为 HTML。

```
{{ $s := "An *emphasized* word" }}
{{ $s | .RenderString }} → An <em>emphasized</em> word
```

要在命名作用域中渲染标记，请在 `Page` 对象上调用 [`Markup.RenderString`](https://gohugo.io/methods/page/markup/#renderstring)。

## 选项

`Page` 对象上的 `RenderString` 方法接受一个 options map。

`display`
:   (`string`) 指定 `inline` 或 `block`。若为 `inline`，则从短片段中移除包围的 `p` 标签。默认为 `inline`。

`markup`
:   (`string`) 为提供的标记指定一个[标记标识符](https://gohugo.io/content-management/formats/#classification)。默认为 `markup` front matter 值，若未定义则回退到从页面文件扩展名派生的值。

## 示例

以块显示模式把 Markdown 内容渲染为 HTML：

```
{{ $opts := dict "display" "block" }}
{{ $s | .RenderString $opts }} → <p>An <em>emphasized</em> word</p>
```

以块显示模式渲染 [Pandoc](https://gohugo.io/content-management/formats/#pandoc) 内容为 HTML：

```
{{ $s := "H~2~O" }}

{{ $opts := dict "markup" "pandoc" "display" "block" }}
{{ $s | .RenderString $opts }} → H<sub>2</sub>O
```
