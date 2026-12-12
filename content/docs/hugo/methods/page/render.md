---
title: "Render"
---

# Render

以给定页面为上下文（或传入可选的上下文参数）渲染视图模板并返回结果。

语法
:   PAGE.Render VIEW [CONTEXT]

返回值
:   template.HTML

`Page` 对象上的 `Render` 方法以给定页面作为[上下文](https://gohugo.io/quick-reference/glossary/#context)渲染一个[视图模板](https://gohugo.io/templates/types/#view)，或使用可选的 context 参数。

[v0.164.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.164.0)

`VIEW` 参数现在支持以斜杠分隔的目录路径。

[v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)

此方法现在接受一个可选的 `CONTEXT` 参数。

`VIEW` 参数是一个 *view* 模板的名称，可选地以斜杠分隔的目录路径作为前缀。不要包含文件扩展名。Hugo 通过[模板查找顺序](https://gohugo.io/templates/lookup-order/)解析模板，因此同一个 `VIEW` 值可能映射到不同的模板，具体取决于正在渲染的页面。

默认情况下，Hugo 在渲染模板时把 `Page` 对象作为上下文（圆点）传递。要传递不同的上下文，请提供可选的 `CONTEXT` 参数。

## 示例

以下示例演示带与不带自定义 context 参数调用此方法。

### 默认上下文

当不带 context 参数调用时，`Page` 对象就是模板中的上下文：

layouts/home.html

```
<ul>
  {{ range site.RegularPages }}
    <li>{{ .Render "_views/summary" }}</li>
  {{ end }}
</ul>
```

layouts/\_views/summary.html

```
<a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
```

### 自定义上下文

要向 view 模板传递额外数据，请提供自定义 context 参数。此示例传递一个 map 作为上下文，把 `Page` 对象与一个额外的键值对组合：

layouts/home.html

```
<div>
  {{ range site.RegularPages }}
    {{ .Render "_views/card" (dict "page" . "class" "featured") }}
  {{ end }}
</div>
```

layouts/\_views/card.html

```
<div class="card {{ .class }}">
  <h2><a href="{{ .page.RelPermalink }}">{{ .page.LinkTitle }}</a></h2>
  {{ .page.Summary }}
</div>
```

## 组织方式

作为最佳实践，请把 *view* 模板集中放在一个专用子目录中。Hugo 不会像对 `_partials`、`_shortcodes` 和 `_markup` 那样为 *view* 模板保留目录名。下面的示例使用 `_views`，其中下划线前缀使其与其他路径段区分开来并传达其用途，但使用名为 `foo` 的目录同样可行。

以下示例使用路径段把 *view* 模板组织到一个专用子目录中：

```
layouts/
├── _views/
│   └── summary.html
├── books/
│   └── _views/
│       └── summary.html
├── baseof.html
├── home.html
├── page.html
├── section.html
├── taxonomy.html
└── term.html
```

以及这个模板：

layouts/home.html

```
<ul>
  {{ range site.RegularPages }}
    {{ .Render "_views/summary" }}
  {{ end }}
</ul>
```

渲染 `books` 类型的内容时，`Render` 方法会调用：

```
layouts/books/_views/summary.html
```

对于其他所有页面，`Render` 方法会调用：

```
layouts/_views/summary.html
```

## 注释

虽然类似于 [`partial`](https://gohugo.io/functions/partials/include/) 函数，但有关键区别。

| `Render` 方法 | `partials.Include` 函数 |
| --- | --- |
| 默认情况下，`Page` 对象是上下文。你可以传入可选的 `CONTEXT` 参数替换它，从而可以传入对象、切片、map 和标量的组合。 | 没有默认上下文。你可以传入可选的 `CONTEXT` 参数，从而可以传入对象、切片、map 和标量的组合。 |
| Hugo 通过[模板查找顺序](https://gohugo.io/templates/lookup-order/)自动解析模板，可针对任何页面类型、内容类型、逻辑路径、语言或输出格式。 | Hugo 搜索匹配模板时不考虑当前页面类型、内容类型、逻辑路径、语言或输出格式。 |
| 你可以把模板放在 `layouts` 目录内的任意层级。 | 你必须把模板放在 `layouts/_partials` 目录内。 |
| 没有缓存变体。 | [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数是缓存变体。 |
