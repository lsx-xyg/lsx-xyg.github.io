---
title: "resources.ExecuteAsTemplate"
weight: 4
---

# resources.ExecuteAsTemplate

返回由模板创建的资源，模板以给定上下文解析并执行。

语法
:   resources.ExecuteAsTemplate TARGETPATH CONTEXT RESOURCE

返回值
:   resource.Resource

## 用法

`resources.ExecuteAsTemplate` 函数返回由模板创建的资源，模板以给定上下文解析并执行。`RESOURCE` 提供模板内容，`CONTEXT` 是传入模板的[上下文](https://gohugo.io/quick-reference/glossary/#context)，`TARGETPATH` 是发布资源的路径，相对于[站点根目录](https://gohugo.io/quick-reference/glossary/#site-root)。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

模板必须以资源的形式提供，因此不能直接使用 `layouts` 目录中的文件。请把文件放在 `assets` 目录或[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)中，或用 [`resources.FromString`](https://gohugo.io/functions/resources/fromstring/) 函数从字符串创建资源。

Hugo 不会转义模板输出的值。如果模板输出内容文件中的值（例如标题或 front matter 字段），内容作者就可能向发布文件中注入代码。在把结果作为 HTML 发布前，请让每个值先经过 [`transform.HTMLEscape`](https://gohugo.io/functions/transform/htmlescape/) 函数；作为 JavaScript 发布前，先经过 [`encoding.Jsonify`](https://gohugo.io/functions/encoding/jsonify/) 函数。不要在 CSS 中输出这些值。

调用资源的 [`Publish`](https://gohugo.io/methods/resource/publish/)、[`Permalink`](https://gohugo.io/methods/resource/permalink/) 或 [`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 方法，或把资源传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，Hugo 会把资源发布到目标路径。

Hugo 会以资源和目标路径（而非上下文）为键在内存中缓存结果。若用相同的资源和目标路径、但不同的上下文再次调用本函数，会返回缓存中的资源。请为每个上下文使用唯一的目标路径。

## 示例

下面的示例用项目配置中的值填充一个 CSS 文件，该文件包含模板动作：

`assets/css/template.css`

```
body {
  background-color: {{ site.Params.style.bg_color }};
  color: {{ site.Params.style.text_color }};
}
```

项目配置中包含这些值：

`hugo.yaml`

```
params:
  style:
    bg_color: '#fefefe'
    text_color: '#222'
```

`hugo.toml`

```
[params]
  [params.style]
    bg_color = '#fefefe'
    text_color = '#222'
```

`hugo.json`

```
{
   "params": {
      "style": {
         "bg_color": "#fefefe",
         "text_color": "#222"
      }
   }
}
```

下面的模板把 CSS 文件作为资源取出，以当前页面为上下文把它作为模板执行，并把结果发布到 `css/main.css`：

`layouts/baseof.html`

```
{{ with resources.Get "css/template.css" }}
  {{ with resources.ExecuteAsTemplate "css/main.css" $ . }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ end }}
{{ end }}
```

Hugo 发布出这个文件：

`public/css/main.css`

```
body {
  background-color: #fefefe;
  color: #222;
}
```
