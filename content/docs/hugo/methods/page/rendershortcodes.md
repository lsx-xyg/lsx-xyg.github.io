---
title: "RenderShortcodes"
---

# RenderShortcodes

返回给定页面的内容，其中所有短代码都已渲染，同时保留外围标记。

语法
:   PAGE.RenderShortcodes

返回值
:   template.HTML

在*短代码*模板中使用此方法，可由多个内容文件组合成一个页面，同时为脚注和目录保留全局上下文。

例如：

layouts/\_shortcodes/include.html

```
{{ with .Get 0 }}
  {{ with $.Page.GetPage . }}
    {{- .RenderShortcodes }}
  {{ else }}
    {{ errorf "The %q shortcode was unable to find %q. See %s" $.Name . $.Position }}
  {{ end }}
{{ else }}
  {{ errorf "The %q shortcode requires a positional parameter indicating the logical path of the page to include. See %s" .Name .Position }}
{{ end }}
```

然后在 Markdown 中调用该短代码：

content/about.md

```
{{%/* include "/snippets/services" */%}}
{{%/* include "/snippets/values" */%}}
{{%/* include "/snippets/leadership" */%}}
```

每个包含的 Markdown 文件都可以包含对其他短代码的调用。

要在命名作用域中渲染短代码，请在 `Page` 对象上调用 [`Markup.RenderShortcodes`](https://gohugo.io/methods/page/markup/#rendershortcodes)。

## 短代码写法

在上面的示例中，理解调用短代码时使用的两种定界符之间的区别很重要：

- `{{</* myshortcode */>}}` 告诉 Hugo 渲染后的短代码不需要进一步处理。例如，短代码内容是 HTML。
- `{{%/* myshortcode */%}}` 告诉 Hugo 渲染后的短代码需要进一步处理。例如，短代码内容是 Markdown。

将后者用于上面描述的 “include” 短代码。

## 进一步说明

要理解 `RenderShortcodes` 方法的返回值，考虑这个内容文件

content/about.md

```
+++
title = 'About'
date = 2023-10-07T12:28:33-07:00
+++

{{</* ref "privacy" */>}}

An *emphasized* word.
```

使用这段模板代码：

```
{{ $p := site.GetPage "/about" }}
{{ $p.RenderShortcodes }}
```

Hugo 渲染结果为：

```
https://example.org/privacy/

An *emphasized* word.
```

注意，内容文件中的短代码被渲染了，但周围的 Markdown 被保留了下来。

## 限制

`.RenderShortcodes` 的主要用途是包含 Markdown 内容。如果你在 Markdown 中的 `HTML` 块内使用 `.RenderShortcodes`，会得到类似这样的警告：

```
WARN .RenderShortcodes detected inside HTML block in "/content/mypost.md"; this may not be what you intended ...
```

如果你确实想要这样，可以关掉上面的警告。
