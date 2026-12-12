---
title: "短代码模板"
weight: 4
---

# 短代码模板

创建自定义短代码，简化并标准化内容创作。

在创建自定义短代码之前，请阅读[内容管理](https://gohugo.io/content-management/shortcodes/)部分的[短代码](https://gohugo.io/content-management/shortcodes/)页面。理解其使用细节有助于你设计和创建更好的模板。

## 简介

Hugo 为许多常见任务提供了[内置短代码](https://gohugo.io/shortcodes/)，但你很可能需要为更具体的需求创建自己的短代码。你可能开发的自定义短代码示例包括：

- 音频播放器
- 视频播放器
- 图片画廊
- 图表
- 地图
- 表格
- 以及许多其它自定义元素

## 目录结构

在 `layouts/_shortcodes` 目录中创建*短代码*模板，可以直接放在根部，也可以组织到子目录中。

```
layouts/
└── s/
    ├── diagrams/
    │   ├── kroki.html
    │   └── plotly.html
    ├── media/
    │   ├── audio.html
    │   ├── gallery.html
    │   └── video.html
    ├── capture.html
    ├── column.html
    ├── include.html
    └── row.html
```

调用子目录中的短代码时，指定其相对于 `_shortcodes` 目录的路径，不包括文件扩展名。

```
{{</* media/audio path=/audio/podcast/episode-42.mp3 */>}}
```

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)，根据短代码名称、模板位置、当前页面种类、当前输出格式和当前语言来选择*短代码*模板。

当以 `html` 以外的输出格式（如 `rss`）渲染页面时，如果存在对应输出格式的短代码模板（如 `layouts/_shortcodes/example.rss.xml`），Hugo 会使用它。否则，Hugo 使用 `html` 模板（如 `layouts/_shortcodes/example.html`）。

要以纯文本媒体类型渲染短代码模板（如 `layouts/_shortcodes/example.txt`）并输出到 HTML 中，需用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用它，如 `{{%/* example */%}}`。Hugo 不会对用标准记法调用的短代码使用这些模板。

## 方法

在你的*短代码*模板中使用这些方法。有关细节和示例，请参阅每个方法的文档。

[`Get`](https://gohugo.io/methods/shortcode/get/)
:   返回给定参数的值。

[`Inner`](https://gohugo.io/methods/shortcode/inner/)
:   返回开始和结束短代码标签之间的内容，适用于短代码调用包含结束标签的情况。

[`InnerDeindent`](https://gohugo.io/methods/shortcode/innerdeindent/)
:   返回开始和结束短代码标签之间的内容，并移除缩进，适用于短代码调用包含结束标签的情况。

[`IsNamedParams`](https://gohugo.io/methods/shortcode/isnamedparams/)
:   报告短代码调用是否使用命名参数。

[`Name`](https://gohugo.io/methods/shortcode/name/)
:   返回短代码文件名，不包括文件扩展名。

[`Ordinal`](https://gohugo.io/methods/shortcode/ordinal/)
:   返回短代码相对于其父级的从零开始的序号。

[`Page`](https://gohugo.io/methods/shortcode/page/)
:   返回调用短代码的 Page 对象。

[`Params`](https://gohugo.io/methods/shortcode/params/)
:   返回短代码参数的集合。

[`Parent`](https://gohugo.io/methods/shortcode/parent/)
:   在嵌套短代码中返回父短代码上下文。

[`Position`](https://gohugo.io/methods/shortcode/position/)
:   返回调用短代码的文件名和位置。

[`Ref`](https://gohugo.io/methods/shortcode/ref/)
:   返回具有给定逻辑路径的页面的绝对 URL。

[`RelRef`](https://gohugo.io/methods/shortcode/relref/)
:   返回具有给定逻辑路径的页面的相对 URL。

[`Site`](https://gohugo.io/methods/shortcode/site/)
:   返回 Site 对象。

[`Store`](https://gohugo.io/methods/shortcode/store/)
:   返回一个持久化的数据结构，用于存储和操作带键的值，作用域为当前短代码。

## 示例

这些示例的复杂度从简单到中等偏高级不等，其中一些为了清晰起见做了简化。

### 插入年份

创建一个插入当前年份的短代码：

layouts/\_shortcodes/year.html

```
{{- now.Format "2006" -}}
```

然后在标记中调用该短代码：

content/example.md

```
This is {{</* year */>}}, and look at how far we've come.
```

这个短代码既可以行内使用，也可以作为独占一行的块使用。如果某个短代码可能行内使用，应使用带连字符的[模板动作](https://gohugo.io/quick-reference/glossary/#template-action)定界符去除周围的[空白](https://gohugo.io/templates/introduction/#whitespace)。

### 插入图片

此示例假设有如下内容结构，其中 `content/example/index.md` 是一个[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)，包含一个或多个[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)。

```
content/
├── example/
│   ├── a.jpg
│   └── index.md
└── _index.md
```

创建一个短代码，把图片捕获为页面资源，调整到给定宽度，转换为 WebP 格式，并添加 `alt` 属性：

layouts/\_shortcodes/image.html

```
{{- with .Page.Resources.Get (.Get "path") }}
  {{- with .Process (printf "resize %dx webp" ($.Get "width")) -}}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="{{ $.Get "alt" }}">
  {{- end }}
{{- end -}}
```

然后在标记中调用该短代码：

content/example/index.md

```
{{</* image path=a.jpg width=300 alt="A white kitten" */>}}
```

上面的例子使用了：

- [`with`](https://gohugo.io/functions/go-template/with/) 语句在每次成功操作后重新绑定[上下文](https://gohugo.io/quick-reference/glossary/#context)
- [`Get`](https://gohugo.io/methods/shortcode/get/) 方法按名称检索参数
- `$` 访问模板上下文

请务必透彻理解上下文的概念。新手最常犯的模板错误都与上下文有关。

在[模板简介](https://gohugo.io/templates/introduction/)中阅读更多关于上下文的内容。

### 添加错误处理

前面的例子虽然可用，但如果图片缺失会静默失败，如果缺少必需参数也不会优雅退出。我们添加错误处理来解决这些问题：

layouts/\_shortcodes/image.html

```
{{- with .Get "path" }}
  {{- with $r := $.Page.Resources.Get ($.Get "path") }}
    {{- with $.Get "width" }}
      {{- with $r.Process (printf "resize %dx webp" ($.Get "width" )) }}
        {{- $alt := or ($.Get "alt") "" -}}
        <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="{{ $alt }}">
      {{- end }}
    {{- else }}
      {{- errorf "The %q shortcode requires a 'width' argument: see %s" $.Name $.Position }}
    {{- end }}
  {{- else }}
    {{- warnf "The %q shortcode was unable to find %s: see %s" $.Name ($.Get "path") $.Position }}
  {{- end }}
{{- else }}
  {{- errorf "The %q shortcode requires a 'path' argument: see %s" .Name .Position }}
{{- end -}}
```

如果作者忽略提供 `path` 或 `width` 参数，该模板会抛出错误并优雅地使构建失败；如果在指定路径找不到图片，会发出警告。如果作者没有提供 `alt` 参数，`alt` 属性会被设为空字符串。

[`Name`](https://gohugo.io/methods/shortcode/name/) 和 [`Position`](https://gohugo.io/methods/shortcode/position/) 方法为错误和警告提供了有用的上下文。例如，缺少 `width` 参数会导致短代码抛出如下错误：

```
ERROR The "image" shortcode requires a 'width' argument: see "/home/user/project/content/example/index.md:7:1"
```

### 位置参数

短代码参数可以是[命名参数或位置参数](https://gohugo.io/content-management/shortcodes/#arguments)。前面我们使用了命名参数；下面探讨位置参数。这是示例的命名参数版本：

content/example/index.md

```
{{</* image path=a.jpg width=300 alt="A white kitten" */>}}
```

下面是使用位置参数的调用方式：

content/example/index.md

```
{{</* image a.jpg 300 "A white kitten" */>}}
```

使用从零开始的键调用 `Get` 方法，我们在模板中用描述性的名称初始化变量：

layouts/\_shortcodes/image.html

```
{{ $path := .Get 0 }}
{{ $width := .Get 1 }}
{{ $alt := .Get 2 }}
```

位置参数适合参数少（一两个）且频繁使用的短代码。因为你会经常使用它们，参数顺序很容易记住。对于不常用的短代码，或参数超过两个的短代码，命名参数能提高可读性并减少出错机会。

### 命名或位置皆可

你可以创建一个同时接受命名参数和位置参数的短代码，但不能混用。使用 [`IsNamedParams`](https://gohugo.io/methods/shortcode/isnamedparams/) 方法判断短代码调用使用的是命名参数还是位置参数：

layouts/\_shortcodes/image.html

```
{{ $path := cond (.IsNamedParams) (.Get "path") (.Get 0) }}
{{ $width := cond (.IsNamedParams) (.Get "width") (.Get 1) }}
{{ $alt := cond (.IsNamedParams) (.Get "alt") (.Get 2) }}
```

这个例子使用 `cond`（[`compare.Conditional`](https://gohugo.io/functions/compare/conditional/) 函数的别名）：如果 `IsNamedParams` 返回 `true` 就按名称获取参数，否则按位置获取。

### 参数集合

使用 [`Params`](https://gohugo.io/methods/shortcode/params/) 方法以集合形式访问参数。

使用命名参数时，`Params` 方法返回一个映射：

content/example/index.md

```
{{</* image path=a.jpg width=300 alt="A white kitten" */>}}
```

layouts/\_shortcodes/image.html

```
{{ .Params.path }} → a.jpg
{{ .Params.width }} → 300
{{ .Params.alt }} → A white kitten
```

使用位置参数时，`Params` 方法返回一个切片：

content/example/index.md

```
{{</* image a.jpg 300 "A white kitten" */>}}
```

layouts/\_shortcodes/image.html

```
{{ index .Params 0 }} → a.jpg
{{ index .Params 1 }} → 300
{{ index .Params 2 }} → A white kitten
```

把 `Params` 方法与 [`collections.IsSet`](https://gohugo.io/functions/collections/isset/) 函数结合使用，可以判断某个参数是否被设置，即使其值为假值。

### 内部内容

使用 [`Inner`](https://gohugo.io/methods/shortcode/inner/) 方法提取短代码标签包围的内容。这个例子演示如何同时向短代码传递内容和标题。短代码随后生成一个 `div` 元素，其中包含一个 `h2` 元素（显示标题）和提供的内容。

content/example.md

```
{{</* contrived title="A Contrived Example" */>}}
This is a **bold** word, and this is an _emphasized_ word.
{{</* /contrived  */>}}
```

layouts/\_shortcodes/contrived.html

```
<div class="contrived">
  <h2>{{ .Get "title" }}</h2>
  {{ .Inner | .Page.RenderString }}
</div>
```

前面的例子使用[标准记法](https://gohugo.io/content-management/shortcodes/#notation)调用短代码，因此需要用 [`RenderString`](https://gohugo.io/methods/page/renderstring/) 方法处理内部内容，把 Markdown 转换为 HTML。使用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用短代码时，这种转换是不必要的。

### 嵌套

当所讨论的短代码在父短代码的上下文中被调用时，[`Parent`](https://gohugo.io/methods/shortcode/parent/) 方法提供对父短代码上下文的访问。这提供了一种继承模型。

下面的例子是人为构造的，但演示了这一概念。假设你有一个 `gallery` 短代码，它接受一个名为 `class` 的参数：

layouts/\_shortcodes/gallery.html

```
<div class="{{ .Get "class" }}">
  {{ .Inner }}
</div>
```

你还有一个 `img` 短代码，只有一个名为 `src` 的参数，你想在 `gallery` 和其它短代码内部调用它，让父级定义每个 `img` 的上下文：

layouts/\_shortcodes/img.html

```
{{ $src := .Get "src" }}
{{ with .Parent }}
  <img src="{{ $src }}" class="{{ .Get "class" }}-image">
{{ else }}
  <img src="{{ $src }}">
{{ end }}
```

然后你可以在内容中这样调用短代码：

content/example.md

```
{{</* gallery class="content-gallery" */>}}
  {{</* img src="https://gohugo.io/images/one.jpg" */>}}
  {{</* img src="https://gohugo.io/images/two.jpg" */>}}
{{</* /gallery */>}}
{{</* img src="https://gohugo.io/images/three.jpg" */>}}
```

这将输出如下 HTML。注意前两个 `img` 短代码如何继承通过调用父 `gallery` 设置的 `content-gallery` 的 `class` 值，而第三个 `img` 只使用 `src`：

```
<div class="content-gallery">
  <img src="https://gohugo.io/images/one.jpg" class="content-gallery-image">
  <img src="https://gohugo.io/images/two.jpg" class="content-gallery-image">
</div>
<img src="https://gohugo.io/images/three.jpg">
```

### 渲染顺序

调用短代码所使用的[记法](https://gohugo.io/content-management/shortcodes/#notation)决定了它相对于 Markdown 渲染的执行时机：

1. 使用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用的短代码在 Markdown 渲染器之前执行，按文档顺序。
2. Markdown 渲染器运行。
3. 使用[标准记法](https://gohugo.io/content-management/shortcodes/#notation)调用的短代码在 Markdown 渲染器之后执行，按文档顺序。

这意味着，一个使用标准记法调用、在文档中靠前出现的短代码，仍然会在一个使用 Markdown 记法调用、靠后出现的短代码之后执行。

在每个阶段内，同一嵌套层级的短代码按文档顺序从上到下执行。当短代码嵌套时，Hugo 从内向外渲染它们：每个嵌套短代码都在其父级之前执行。父级将所有嵌套短代码的完整渲染输出作为其 [`Inner`](https://gohugo.io/methods/shortcode/inner/) 内容接收。

例如，给定：

content/example.md

```
{{</* outer */>}}
  {{</* inner-a */>}}
  {{</* inner-b */>}}
{{</* /outer */>}}
{{</* standalone */>}}
```

Hugo 按如下顺序渲染：

1. `inner-a`
2. `inner-b`
3. `outer`（接收 `inner-a` 和 `inner-b` 的渲染输出作为 `.Inner`）
4. `standalone`

### 其它示例

作为参考，可以研究 Hugo 的内置短代码。[GitHub](https://github.com/gohugoio/hugo/tree/master/tpl/tplimpl/embedded/templates/_shortcodes) 上提供的源代码是一个有用的模型。

## 检测

[`HasShortcode`](https://gohugo.io/methods/page/hasshortcode/) 方法允许你检查某个页面上是否调用了特定短代码。例如，考虑一个自定义的 `audio` 短代码：

content/example.md

```
{{</* audio src=/audio/test.mp3 */>}}
```

你可以在*基础*模板中使用 `HasShortcode` 方法，在页面使用了 `audio` 短代码时有条件地加载 CSS：

layouts/baseof.html

```
<head>
  {{ if .HasShortcode "audio" }}
    <link rel="stylesheet" href="/css/audio.css">
  {{ end }}
</head>
```
