---
title: "IsNamedParams"
---

# IsNamedParams

报告短代码调用是否使用命名参数。

语法
:   SHORTCODE.IsNamedParams

返回值
:   bool

要同时支持调用短代码时的位置参数和命名参数，请使用 `IsNamedParams` 方法判断短代码是如何被调用的。

使用这个*短代码*模板：

layouts/\_shortcodes/myshortcode.html

```
{{ if .IsNamedParams }}
  {{ printf "%s %s." (.Get "greeting") (.Get "firstName") }}
{{ else }}
  {{ printf "%s %s." (.Get 0) (.Get 1) }}
{{ end }}
```

这两个调用返回相同的值：

content/about.md

```
{{</* myshortcode greeting="Hello" firstName="world" */>}}
{{</* myshortcode "Hello" "world" */>}}
```
