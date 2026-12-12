---
title: "encoding.Jsonify"
weight: 5
---

# encoding.Jsonify

把给定对象编码为 JSON。

语法
:   encoding.Jsonify [OPTIONS] INPUT

返回值
:   template.HTML

别名
:   jsonify

## 用法

`encoding.Jsonify` 函数把给定对象编码为 JSON。默认输出单行紧凑 JSON，并转义 JSON 引号字符串内的 HTML 字符。要改变这一行为，传入一个 `OPTIONS` 映射。

## 选项

`encoding.Jsonify` 函数接受一个选项映射。

`indent`
:   （`string`）每一级缩进使用的字符串。设置该选项或 `prefix` 选项后，函数会让每个 JSON 元素独占一行。默认为空字符串。

`noHTMLEscape`
:   （`bool`）是否禁用 JSON 引号字符串内 HTML 字符的转义。默认情况下，函数把 `&`、`<`、`>` 转义为 `\u0026`、`\u003c`、`\u003e`，以避免把 JSON 嵌入 HTML 时可能出现的安全问题。默认 `false`。

`prefix`
:   （`string`）除第一行外，每行行首放置的字符串。默认为空字符串。

## 示例

```
{{ dict "a" 1 "b" (slice "x" "y") | encoding.Jsonify }} → {"a":1,"b":["x","y"]}
```

缩进输出：

```
{{ dict "a" 1 "b" (slice "x" "y") | encoding.Jsonify (dict "indent" "  ") }}
```

渲染结果：

```
{
  "a": 1,
  "b": [
    "x",
    "y"
  ]
}
```

对比开启与关闭 HTML 转义：

```
{{ dict "title" "Lilo & Stitch" | encoding.Jsonify }} → {"title":"Lilo \u0026 Stitch"}
{{ dict "title" "Lilo & Stitch" | encoding.Jsonify (dict "noHTMLEscape" true) }} → {"title":"Lilo & Stitch"}
```
