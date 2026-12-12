---
title: "Partial 装饰器"
weight: 9
---

# Partial 装饰器

使用 partial 装饰器创建可复用的包装组件，用于包围和组合模板内容。

[v0.154.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.0)

## 概述

*partial 装饰器*是一种特殊类型的[*partial 模板*](https://gohugo.io/quick-reference/glossary/#partial-template)，充当[*包装组件*](https://gohugo.io/quick-reference/glossary/#wrapper-component)。标准的 partial 模板在固定模板内渲染数据，而装饰器则使用组合的方式来包围整个内容块。它使用 [`templates.Inner`](https://gohugo.io/functions/templates/inner/) 函数作为占位符，定义把外部内容注入到包装器布局中的哪个位置。

这种方式在两个文件之间建立了一种连接。调用方模板提供一段代码块，而 partial 装饰器决定这段代码出现的位置。这使得 *partial* 模板能够包裹内容，而无需知道被包围块的具体标记或内部逻辑。

## 实现

要使用 partial 装饰器，需在模板中使用块式调用。[`with`](https://gohugo.io/functions/go-template/with/) 语句是启动 *partial* 模板并为内容创建容器所必需的。这个块可以包含任意有效的模板代码，包括页面方法和函数。

layouts/home.html

```
{{ with partial "components/wrapper.html" . }}
  <p>Everything in this block will be wrapped.</p>
  <p>{{ .Content | transform.Plainify | strings.Truncate 200 }}</p>
{{ end }}
```

在 *partial* 模板内部，把 [`templates.Inner`](https://gohugo.io/functions/templates/inner/) 函数调用放在被包裹内容应该出现的位置。

layouts/\_partials/components/wrapper.html

```
<div class="wrapper-styling">
  {{ templates.Inner . }}
</div>
```

`with` 语句创建了一个新的[作用域](https://gohugo.io/quick-reference/glossary/#scope)。在 `with` 块之外定义的变量在块内不可用。要在被包裹的内容中使用外部数据，必须确保它是传入 *partial* 模板调用的[上下文](https://gohugo.io/quick-reference/glossary/#context)的一部分。

`templates.Inner` 函数需要一个上下文参数，它决定被包裹块中点号（`.`）的值。要使用传给 *partial* 模板的上下文，传入点号即可，如 `{{ templates.Inner . }}`。以这种方式传递上下文，可以让被包裹的内容访问正确的数据，即使它嵌套在多层包装器内部。

partial 装饰器可以多次调用 `templates.Inner` 函数，比如在 `range` 语句中，为集合中的每个项渲染被包裹的内容。参见[重复执行](https://gohugo.io/templates/partial-decorators/#repeated-execution)的示例。

## 组合的好处

使用 partial 装饰器构建包装组件有几个优点：

- 它消除了在封装一段代码时，为开始标签和结束标签分别使用独立 *partial* 模板的需要。
- 它避免了参数膨胀，因为标准 *partial* 模板不再需要一个冗长的参数列表来考虑其中内容的每一种可能变化。
- 它实现了干净的组合，被包裹的块可以执行任意模板逻辑，而包装器无需接收或处理这些数据。

这种方式把容器逻辑与内容逻辑分离开来。包装器处理结构性要求，如特定的类层级或 CSS grid 容器。调用方模板保留对内部标记和数据显示方式的控制。

## 示例

### 嵌套包装器

下面的模板演示如何嵌套三个包装组件：section、column 和 card，同时逐层传递上下文。

*home* 模板通过调用 section、column 和 card 的 *partial* 模板作为装饰器来启动这个结构：

layouts/home.html

```
{{ $ctx := dict
  "page" .
  "label" "Recent Posts"
  "pageCollection" ((site.GetPage "/posts").RegularPages)
}}

{{ with partial "components/section.html" $ctx }}
  <div class="grid-wrapper">
    {{ range .pageCollection }}
      {{ with partial "components/column.html" (dict "page" . "class" "col-half") }}
        {{ with partial "components/card.html" (dict "page" .page "url" .page.RelPermalink "title" .page.LinkTitle) }}
          <p>
            {{ .page.Content | plainify | strings.Truncate 240 }}
          </p>
        {{ end }}
      {{ end }}
    {{ end }}
  </div>
{{ end }}
```

section 组件提供一个语义容器和一个可选的标题：

layouts/\_partials/components/section.html

```
<section class="content-section">
  {{ with .label }}
    <h2 class="section-label">{{ . }}</h2>
  {{ end }}
  <div class="section-content">
    {{ templates.Inner . }}
  </div>
</section>
```

column 组件通过应用 CSS 类来管理布局宽度：

layouts/\_partials/components/column.html

```
<div class="{{ .class | default `column-default` }}">
  {{ templates.Inner . }}
</div>
```

card 组件为内容定义视觉边界：

layouts/\_partials/components/card.html

```
<div class="card">
  {{ with .title }}
    <h2 class="card-title">
      {{ if $.url }}
        <a href="{{ $.url }}">{{ . }}</a>
      {{ else }}
        {{ . }}
      {{ end }}
    </h2>
  {{ end }}

  <div class="card-body">
    {{ templates.Inner . }}
  </div>

  {{ with .url }}
    <div class="card-footer">
      <a href="{{ . }}">Read more</a>
    </div>
  {{ end }}
</div>
```

### 重复执行

partial 装饰器可以把被包裹的内容执行零次或多次。在 `range` 语句中调用 `templates.Inner` 函数，可以为集合中的每个项重复同一个块，并把当前项作为上下文传入。调用方模板定义单个项的标记，partial 装饰器控制迭代和周围的结构。

*home* 模板把一个页面集合传给 grid 组件，并定义单个 card 的标记：

layouts/home.html

```
{{ $ctx := dict
  "label" "Recent Posts"
  "pageCollection" ((site.GetPage "/posts").RegularPages)
}}

{{ with partial "components/grid.html" $ctx }}
  {{ with partial "components/card.html" (dict "page" . "url" .RelPermalink "title" .LinkTitle) }}
    <p>
      {{ .page.Content | plainify | strings.Truncate 240 }}
    </p>
  {{ end }}
{{ end }}
```

grid 组件遍历页面集合，对每个页面执行一次被包裹的内容：

layouts/\_partials/components/grid.html

```
<section class="content-section">
  {{ with .label }}
    <h2 class="section-label">{{ . }}</h2>
  {{ end }}
  <div class="grid-wrapper">
    {{ range .pageCollection }}
      {{ templates.Inner . }}
    {{ end }}
  </div>
</section>
```

在被包裹的块内部，点号（`.`）是每次迭代中的当前页面。card 组件与[上一个示例](https://gohugo.io/templates/partial-decorators/#nested-wrappers)中的相同。
