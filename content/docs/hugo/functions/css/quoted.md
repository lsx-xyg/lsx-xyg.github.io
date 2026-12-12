---
title: "css.Quoted"
weight: 4
---

# css.Quoted

返回给定字符串，并把其数据类型标记为在 CSS 中必须加引号。

语法
:   css.Quoted STRING

返回值
:   css.QuotedString

## 用法

`css.Quoted` 函数返回给定字符串，并把其数据类型标记为在 CSS 中使用时必须加引号。本函数只能在 [`css.Build`](https://gohugo.io/functions/css/build/#vars) 或 [`css.Sass`](https://gohugo.io/functions/css/sass/#vars) 函数 `vars` 选项所传的映射中使用。

把 `vars` 映射传给 `css.Sass` 函数时，Hugo 会用正则表达式识别 `24px`、`#FF0000` 这类常见的带类型 CSS 值。用 `css.Quoted` 函数可以绕过这种类型推断，把该值当作带引号的字符串。

把 `vars` 映射传给 `css.Build` 函数时，用 `css.Quoted` 函数可把某个值当作带引号的字符串，最常用于 `font-family` 名称或 `content` 属性。

## 示例

本示例把 `content` 属性的值以带引号字符串的形式注入：

```
{{ $vars := dict
  "ol-li-after" ("6" | css.Quoted)
  "ul-li-after" ("7" | css.Quoted)
}}

{{ $opts := dict "vars" $vars }}
{{ with resources.Get "sass/main.scss" | css.Sass $opts }}
  <link rel="stylesheet" href="{{ .RelPermalink }}">
{{ end }}
```

在样式表中使用 `hugo:vars` 标识符：

```
@use "hugo:vars" as h;

ol li::after {
  content: h.$ol-li-after;
}

ul li::after {
  content: h.$ul-li-after;
}
```

生成的 CSS，其中字符串带引号：

```
ol li::after {
  content: "6";
}

ul li::after {
  content: "7";
}
```
