---
title: "css.Unquoted"
weight: 7
---

# css.Unquoted

返回给定字符串，并把其数据类型标记为在 CSS 中不得加引号。

语法
:   css.Unquoted STRING

返回值
:   css.UnquotedString

## 用法

`css.Unquoted` 函数返回给定字符串，并把其数据类型标记为在 CSS 中使用时不得加引号。本函数只能在 [`css.Sass`](https://gohugo.io/functions/css/sass/#vars) 函数 `vars` 选项所传的映射中使用。

把 `vars` 映射传给 `css.Sass` 函数时，Hugo 会用正则表达式识别 `24px`、`#FF0000` 这类常见的带类型 CSS 值。用 `css.Unquoted` 函数可以绕过这种类型推断，把该值当作不带引号的字符串。

## 示例

本示例以不带引号的方式注入 `font-family` 属性的值：

```
{{ $vars := dict
  "font-main" ("sans-serif" | css.Unquoted)
}}

{{ $opts := dict "vars" $vars }}
{{ with resources.Get "sass/main.scss" | css.Sass $opts }}
  <link rel="stylesheet" href="{{ .RelPermalink }}">
{{ end }}
```

在样式表中使用 `hugo:vars` 标识符：

```
@use "hugo:vars" as h;

body {
  font-family: h.$font-main;
}
```

生成的 CSS，其中字符串不带引号：

```
body {
  font-family: sans-serif;
}
```
