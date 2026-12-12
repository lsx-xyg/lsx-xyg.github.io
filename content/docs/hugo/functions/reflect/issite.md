---
title: "reflect.IsSite"
weight: 7
---

# reflect.IsSite

报告给定值是否为 Site 对象。

[v0.154.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.0)

语法
:   reflect.IsSite INPUT

返回值
:   bool

## 用法

`reflect.IsSite` 函数报告给定值是否为 `Site` 对象。

## 示例

`layouts/page.html`

```
{{ with site }}
  {{ reflect.IsSite . }} → true
{{ end }}

{{ with site.GetPage "/examples" }}
  {{ reflect.IsSite . }} → false
{{ end }}
```
