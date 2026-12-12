---
title: "Position"
---

# Position

返回调用该短代码的文件名与位置。

语法
:   SHORTCODE.Position

返回值
:   text.Position

`Position` 方法返回一个 [`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position) 对象，包含调用短代码的文件名、行号和列号。`text.Position` 对象有自己的方法，你可以更改 Hugo 打印它的方式。

计算位置可能开销较大，因此只在记录错误或警告时调用此方法。例如，如果你的短代码需要 “greeting” 参数：

layouts/\_shortcodes/myshortcode.html

```
{{ $greeting := "" }}
{{ with .Get "greeting" }}
  {{ $greeting = . }}
{{ else }}
  {{ errorf "The %q shortcode requires a 'greeting' argument. See %s" .Name .Position }}
{{ end }}
```

若缺少 “greeting” 参数，Hugo 会抛出错误信息并使构建失败：

```
ERROR The "myshortcode" shortcode requires a 'greeting' argument. See "/home/user/project/content/about.md:11:1"
```
