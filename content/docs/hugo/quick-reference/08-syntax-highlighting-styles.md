---
title: "语法高亮样式"
weight: 8
---

# 语法高亮样式

查阅可应用于代码示例的语法高亮样式。

语法高亮样式定义了代码示例中每个元素的颜色和字体样式，例如关键字、字符串和注释。

Hugo 提供了几种给代码示例添加语法高亮的方式：

- 在模板中使用 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数
- 对任意[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)使用 [`highlight`](https://gohugo.io/shortcodes/highlight/) 短代码
- 在 Markdown 内容格式中使用[围栏代码块](https://gohugo.io/content-management/syntax-highlighting/#fenced-code-blocks)

无论用哪种方式，都可以使用下面任意一种语法高亮样式。

在项目配置中设置默认的语法高亮样式：

```yaml
markup:
  highlight:
    style: monokai
```

```toml
[markup]
  [markup.highlight]
    style = 'monokai'
```

```json
{
   "markup": {
      "highlight": {
         "style": "monokai"
      }
   }
}
```

参见[配置标记（markup）](https://gohugo.io/configuration/markup/#highlight)。

默认情况下，Hugo 使用内联 CSS 样式应用语法高亮。要改用外部 CSS 文件，请在配置中把 [`noClasses`](https://gohugo.io/configuration/markup/#noclasses) 设为 `false`，然后用 [`hugo gen chromastyles`](https://gohugo.io/commands/hugo_gen_chromastyles/) 命令生成样式表。

## 模式

> **v0.164.0 新增**

语法高亮样式是为浅色模式或深色模式显示而设计的。有些浅色模式样式有对应的深色模式版本。使用外部 CSS 样式表时，你可以根据用户偏好或环境在两者之间切换。

下表列出了有深色模式对应版本的浅色模式样式。每个样式名称都链接到本页[画廊](#画廊)部分中它的条目。

| 浅色模式样式 | 深色模式对应版本 |
| --- | --- |
| [catppuccin-latte](#catppuccin-latte) | [catppuccin-mocha](#catppuccin-mocha) |
| [github](#github) | [github-dark](#github-dark) |
| [gruvbox-light](#gruvbox-light) | [gruvbox](#gruvbox) |
| [kanagawa-lotus](#kanagawa-lotus) | [kanagawa-wave](#kanagawa-wave) |
| [modus-operandi](#modus-operandi) | [modus-vivendi](#modus-vivendi) |
| [monokailight](#monokailight) | [monokai](#monokai) |
| [paraiso-light](#paraiso-light) | [paraiso-dark](#paraiso-dark) |
| [rose-pine-dawn](#rose-pine-dawn) | [rose-pine](#rose-pine) |
| [solarized-light](#solarized-light) | [solarized-dark](#solarized-dark) |
| [tokyonight-day](#tokyonight-day) | [tokyonight-night](#tokyonight-night) |
| [xcode](#xcode) | [xcode-dark](#xcode-dark) |

## 画廊

本画廊用不同编程语言编写的代码示例演示了每种语法高亮样式的效果。每种样式都会标注其模式（浅色或深色）。对于有相反模式对应版本的样式，同时列出对应版本的样式。
### abap

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### algol

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### algol\_nu

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### arduino

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### ashen

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### aura-theme-dark

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### aura-theme-dark-soft

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### autumn

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### average

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### base16-snazzy

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### borland

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### bw

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### catppuccin-frappe

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### catppuccin-latte

模式：浅色  
dark mode counterpart: [catppuccin-mocha](https://gohugo.io/quick-reference/syntax-highlighting-styles/#catppuccin-mocha)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### catppuccin-macchiato

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### catppuccin-mocha

模式：深色  
light mode counterpart: [catppuccin-latte](https://gohugo.io/quick-reference/syntax-highlighting-styles/#catppuccin-latte)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### colorful

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### darcula

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### doom-one

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### doom-one2

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### dracula

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### emacs

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### evergarden

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### friendly

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### fruity

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### github

模式：浅色  
dark mode counterpart: [github-dark](https://gohugo.io/quick-reference/syntax-highlighting-styles/#github-dark)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### github-dark

模式：深色  
light mode counterpart: [github](https://gohugo.io/quick-reference/syntax-highlighting-styles/#github)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### gruvbox

模式：深色  
light mode counterpart: [gruvbox-light](https://gohugo.io/quick-reference/syntax-highlighting-styles/#gruvbox-light)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### gruvbox-light

模式：浅色  
dark mode counterpart: [gruvbox](https://gohugo.io/quick-reference/syntax-highlighting-styles/#gruvbox)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### hr\_high\_contrast

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### hrdark

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### igor

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### kanagawa-dragon

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### kanagawa-lotus

模式：浅色  
dark mode counterpart: [kanagawa-wave](https://gohugo.io/quick-reference/syntax-highlighting-styles/#kanagawa-wave)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### kanagawa-wave

模式：深色  
light mode counterpart: [kanagawa-lotus](https://gohugo.io/quick-reference/syntax-highlighting-styles/#kanagawa-lotus)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### lovelace

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### manni

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### modus-operandi

模式：浅色  
dark mode counterpart: [modus-vivendi](https://gohugo.io/quick-reference/syntax-highlighting-styles/#modus-vivendi)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### modus-vivendi

模式：深色  
light mode counterpart: [modus-operandi](https://gohugo.io/quick-reference/syntax-highlighting-styles/#modus-operandi)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### monokai

模式：深色  
light mode counterpart: [monokailight](https://gohugo.io/quick-reference/syntax-highlighting-styles/#monokailight)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### monokailight

模式：浅色  
dark mode counterpart: [monokai](https://gohugo.io/quick-reference/syntax-highlighting-styles/#monokai)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### murphy

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### native

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### nord

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### nordic

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### onedark

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### onesenterprise

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### paraiso-dark

模式：深色  
light mode counterpart: [paraiso-light](https://gohugo.io/quick-reference/syntax-highlighting-styles/#paraiso-light)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### paraiso-light

模式：浅色  
dark mode counterpart: [paraiso-dark](https://gohugo.io/quick-reference/syntax-highlighting-styles/#paraiso-dark)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### pastie

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### perldoc

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### pygments

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rainbow\_dash

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rose-pine

模式：深色  
light mode counterpart: [rose-pine-dawn](https://gohugo.io/quick-reference/syntax-highlighting-styles/#rose-pine-dawn)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rose-pine-dawn

模式：浅色  
dark mode counterpart: [rose-pine](https://gohugo.io/quick-reference/syntax-highlighting-styles/#rose-pine)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rose-pine-moon

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rpgle

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### rrt

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### solarized-dark

模式：深色  
light mode counterpart: [solarized-light](https://gohugo.io/quick-reference/syntax-highlighting-styles/#solarized-light)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### solarized-dark256

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### solarized-light

模式：浅色  
dark mode counterpart: [solarized-dark](https://gohugo.io/quick-reference/syntax-highlighting-styles/#solarized-dark)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### swapoff

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### tango

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### tokyonight-day

模式：浅色  
dark mode counterpart: [tokyonight-night](https://gohugo.io/quick-reference/syntax-highlighting-styles/#tokyonight-night)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### tokyonight-moon

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### tokyonight-night

模式：深色  
light mode counterpart: [tokyonight-day](https://gohugo.io/quick-reference/syntax-highlighting-styles/#tokyonight-day)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### tokyonight-storm

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### trac

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### vim

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### vs

模式：浅色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### vulcan

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### witchhazel

模式：深色

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### xcode

模式：浅色  
dark mode counterpart: [xcode-dark](https://gohugo.io/quick-reference/syntax-highlighting-styles/#xcode-dark)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```

### xcode-dark

模式：深色  
light mode counterpart: [xcode](https://gohugo.io/quick-reference/syntax-highlighting-styles/#xcode)

css

```
body {
  font-size: 16px;  /* comment */
}
```

html

```
<a href="/about.html">Example</a>  <!-- comment -->
```

go-html-template

```
{{ with $.Page.Params.content }}
  {{ . | $.Page.RenderString }}  {{/* comment */}}
{{ end }}
```

javascript

```
if ([1,"one",2,"two"].includes(value)){
  console.log("Number is either 1 or 2.");  // comment
}
```

markdown

```
{{< figure src="kitten.jpg" >}}
[example](https://example.org "An example")  <!-- comment -->
```

toml

```
[params]
bool = true  # comment
string = 'foo'
```
