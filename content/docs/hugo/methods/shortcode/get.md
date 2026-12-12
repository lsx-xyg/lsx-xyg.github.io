---
title: "Get"
---

# Get

返回指定参数的值。

语法
:   SHORTCODE.Get ARG

返回值
:   any

按位置或按名称指定参数。在 Markdown 中调用短代码时，要么使用位置参数，要么使用命名参数，不要混用。

有些短代码支持位置参数，有些支持命名参数，还有些两者都支持。用法细节请参阅相应短代码的文档。

## 位置参数

这个短代码调用使用位置参数：

content/about.md

```
{{</* myshortcode "Hello" "world" */>}}
```

按位置取回参数：

layouts/\_shortcodes/myshortcode.html

```
{{ printf "%s %s." (.Get 0) (.Get 1) }} → Hello world.
```

## 命名参数

这个短代码调用使用命名参数：

content/about.md

```
{{</* myshortcode greeting="Hello" firstName="world" */>}}
```

按名称取回参数：

layouts/\_shortcodes/myshortcode.html

```
{{ printf "%s %s." (.Get "greeting") (.Get "firstName") }} → Hello world.
```

参数名区分大小写。
