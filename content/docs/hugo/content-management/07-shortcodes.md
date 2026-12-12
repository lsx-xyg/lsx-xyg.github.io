---
title: "短代码"
weight: 7
---

# 短代码

使用内置、自定义或行内短代码把视频、图片和社交媒体嵌入等元素插入到内容中。

## 简介

*短代码*是在标记中调用的[*模板*](https://gohugo.io/quick-reference/glossary/#template)，接受任意数量的[*参数*](https://gohugo.io/quick-reference/glossary/#argument)。你可以对任何[*内容格式*](https://gohugo.io/quick-reference/glossary/#content-format)使用短代码，把视频、图片和社交媒体嵌入等元素插入到内容中。

短代码有三种类型：内置、自定义和行内。

## 内置

Hugo 的内置短代码是应用程序内预定义的模板。具体使用说明和可用参数请参阅每个短代码的文档。

[Details](https://gohugo.io/shortcodes/details/)
:   使用 details 短代码在内容中插入 HTML details 元素。

[Figure](https://gohugo.io/shortcodes/figure/)
:   使用 figure 短代码在内容中插入 HTML figure 元素。

[Highlight](https://gohugo.io/shortcodes/highlight/)
:   使用 highlight 短代码在内容中插入语法高亮的代码。

[Instagram](https://gohugo.io/shortcodes/instagram/)
:   使用 instagram 短代码在内容中嵌入 Instagram 帖子。

[Param](https://gohugo.io/shortcodes/param/)
:   使用 param 短代码在内容中插入 front matter 或项目配置中的参数。

[QR](https://gohugo.io/shortcodes/qr/)
:   使用 qr 短代码在内容中插入二维码。

[Ref](https://gohugo.io/shortcodes/ref/)
:   使用 ref 短代码插入具有给定逻辑路径的页面的绝对 URL。

[Relref](https://gohugo.io/shortcodes/relref/)
:   使用 relref 短代码插入具有给定逻辑路径的页面的相对 URL。

[Vimeo](https://gohugo.io/shortcodes/vimeo/)
:   使用 vimeo 短代码在内容中嵌入 Vimeo 视频。

[X](https://gohugo.io/shortcodes/x/)
:   使用 x 短代码在内容中嵌入 X 帖子。

[YouTube](https://gohugo.io/shortcodes/youtube/)
:   使用 youtube 短代码在内容中嵌入 YouTube 视频。

## 自定义

创建自定义短代码以简化和标准化内容创作。例如，下面的*短代码*模板使用[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)生成一个音频播放器：

layouts/\_shortcodes/audio.html

```
{{ with resources.Get (.Get "src") }}
  <audio controls preload="auto" src="{{ .RelPermalink }}"></audio>
{{ end }}
```

然后在标记中调用该短代码：

content/example.md

```
{{</* audio src=/audio/test.mp3 */>}}
```

在[短代码模板](https://gohugo.io/templates/shortcode/)部分了解更多关于创建短代码的内容。

## 行内

行内短代码是在内容中定义的*短代码*模板。

Hugo 的安全模型基于这样一个前提：模板和配置作者是可信的，但内容作者不可信。这个模型使生成的 HTML 输出能够防止代码注入。

为符合此安全模型，在内容中创建*短代码*模板默认是禁用的。如果你信任内容作者，可以在项目配置中启用此功能：

hugo.yaml

```
security:
  enableInlineShortcodes: true
```

hugo.toml

```
[security]
  enableInlineShortcodes = true
```

hugo.json

```
{
   "security": {
      "enableInlineShortcodes": true
   }
}
```

更多信息参见[配置安全](https://gohugo.io/configuration/security/)。

下面的例子演示一个行内短代码 `date.inline`，它接受一个位置参数：日期/时间[布局字符串](https://gohugo.io/functions/time/format/#layout-string)。

content/example.md

```
Today is
{{</* date.inline ":date_medium" */>}}
  {{- now | time.Format (.Get 0) -}}
{{</* /date.inline */>}}.

Today is {{</* date.inline ":date_full" */>}}.
```

在上面的例子中，行内短代码执行了两次：一次是在定义时，另一次是在随后调用时。Hugo 将其渲染为：

```
<p>Today is Jan 30, 2025.</p>
<p>Today is Thursday, January 30, 2025</p>
```

行内短代码在与普通*短代码*模板相同的上下文中处理其内部内容，使你可以使用任何可用的[短代码方法](https://gohugo.io/templates/shortcode/#methods)。

你不能[嵌套](https://gohugo.io/content-management/shortcodes/#nesting)行内短代码。

在[短代码模板](https://gohugo.io/templates/shortcode/)部分了解更多关于创建短代码的内容。

## 调用

短代码调用涉及三个语法元素：标签、参数和记法。

### 标签

某些短代码期望在开始和结束标签之间有内容。例如，内置的 [`details`](https://gohugo.io/shortcodes/details/) 短代码需要开始和结束标签：

```
{{</* details summary="See the details" */>}}
This is a **bold** word.
{{</* /details */>}}
```

某些短代码不接受内容。例如，内置的 [`instagram`](https://gohugo.io/shortcodes/instagram/) 短代码需要一个*位置*参数：

```
{{</* instagram CxOWiQNP2MO */>}}
```

某些短代码可选地接受内容。例如，你可以带内容调用内置的 [`qr`](https://gohugo.io/shortcodes/qr/) 短代码：

```
{{</* qr */>}}
https://gohugo.io
{{</* /qr */>}}
```

或者使用带尾部斜杠的自闭合语法，把文本作为参数传递：

```
{{</* qr text=https://gohugo.io */>}}
```

具体使用说明和可用参数请参阅每个短代码的文档。

### 参数

短代码参数可以是*命名*参数或*位置*参数。

命名参数作为区分大小写的键值对传递，如下面使用内置 [`figure`](https://gohugo.io/shortcodes/figure/) 短代码的例子所示。例如 `src` 参数是必需的。

```
{{</* figure src=/images/kitten.jpg */>}}
```

而位置参数由它们的位置决定。例如，内置的 `instagram` 短代码期望第一个参数是 Instagram 帖子 ID。

```
{{</* instagram CxOWiQNP2MO */>}}
```

短代码参数用空格分隔，包含内部空格的参数必须加引号。

```
{{</* figure src=/images/kitten.jpg alt="A white kitten" */>}}
```

短代码接受[标量](https://gohugo.io/quick-reference/glossary/#scalar)参数，即[字符串](https://gohugo.io/quick-reference/glossary/#string)、[整数](https://gohugo.io/quick-reference/glossary/#integer)、[浮点数](https://gohugo.io/quick-reference/glossary/#floating-point)或[布尔值](https://gohugo.io/quick-reference/glossary/#boolean)之一。

```
{{</* my-shortcode name="John Smith" age=24 married=false */>}}
```

为提高可读性，你可以在给短代码提供多个参数时选择使用多行：

```
{{</* figure
  src=/images/kitten.jpg
  alt="A white kitten"
  caption="This is a white kitten"
  loading=lazy
*/>}}
```

如果需要传递多行字符串，可使用[原始字符串字面量](https://gohugo.io/quick-reference/glossary/#raw-string-literal)：

```
{{</* myshortcode `This is some <b>HTML</b>,
and a new line with a "quoted string".` */>}}
```

短代码可以接受命名参数、位置参数或两者皆可，但在单次短代码调用中必须只用命名参数或只用位置参数；不允许混用。

具体使用说明和可用参数请参阅每个短代码的文档。

### 记法

短代码可以用两种不同的记法调用，区别在于它们的标签定界符。

| 记法 | 示例 |
| --- | --- |
| Markdown | `{{%/* foo */%}} ## Section 1 {{%/* /foo */%}}` |
| 标准 | `{{</* foo */>}} ## Section 2 {{</* /foo */>}}` |

#### Markdown 记法

Hugo 在页面内容被 Markdown 渲染器渲染之前处理短代码。这意味着，例如，Markdown 记法短代码内的 Markdown 标题会被包含在调用 `Page` 对象上的 [`TableOfContents`](https://gohugo.io/methods/page/tableofcontents/) 方法时生成的目录中。

当你用短代码提供 Markdown 链接或图片的目标地址时，用 Markdown 记法调用它。链接和图片[渲染钩子](https://gohugo.io/render-hooks/)随后会接收短代码的输出作为目标地址。

#### 标准记法

使用标准记法时，Hugo 单独处理短代码，在 Markdown 渲染之后把输出合并到页面内容中。这意味着，例如，标准记法短代码内的 Markdown 标题不会被包含在调用 `Page` 对象上的 `TableOfContents` 方法时生成的目录中。

举例说明，给定这个*短代码*模板：

layouts/\_shortcodes/foo.html

```
{{ .Inner }}
```

以及这段 Markdown：

content/example.md

```
{{%/* foo */%}} ## Section 1 {{%/* /foo */%}}

{{</* foo */>}} ## Section 2 {{</* /foo */>}}
```

Hugo 渲染出如下 HTML：

```
<h2 id="heading">Section 1</h2>

## Section 2
```

在上面，"Section 1" 会被包含在调用 `TableOfContents` 方法时生成的目录中，而 "Section 2" 不会。

当你用标准记法短代码提供 Markdown 链接或图片的目标地址时，链接和图片渲染钩子收到的是占位符而不是短代码的输出。Hugo 在渲染后替换占位符，所以 HTML 是正确的，但检查目标地址的渲染钩子会产生意外的结果。

使用哪种记法由短代码作者决定。具体使用说明和可用参数请参阅每个短代码的文档。

## 嵌套

短代码（[行内](https://gohugo.io/content-management/shortcodes/#inline)短代码除外）可以嵌套，形成父子关系。例如，一个 gallery 短代码可能包含多个 image 短代码：

content/example.md

```
{{</* gallery class="content-gallery" */>}}
  {{</* image src="https://gohugo.io/images/a.jpg" */>}}
  {{</* image src="https://gohugo.io/images/b.jpg" */>}}
  {{</* image src="https://gohugo.io/images/c.jpg" */>}}
{{</* /gallery */>}}
```

短代码模板部分提供了关于[嵌套](https://gohugo.io/templates/shortcode/#nesting)和[渲染顺序](https://gohugo.io/templates/shortcode/#rendering-order)的详细解释和示例。
