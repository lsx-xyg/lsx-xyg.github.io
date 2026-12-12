---
title: "Name"
---

# Name

返回短代码文件名，不含扩展名。

语法
:   SHORTCODE.Name

返回值
:   string

`Name` 方法有利于错误报告。例如，如果你的短代码需要 “greeting” 参数：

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
