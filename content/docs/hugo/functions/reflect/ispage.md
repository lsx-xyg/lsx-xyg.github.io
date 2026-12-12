---
title: "reflect.IsPage"
weight: 5
---

# reflect.IsPage

报告给定值是否为 Page 对象。

[v0.154.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.0)

语法
:   reflect.IsPage INPUT

返回值
:   bool

## 用法

`reflect.IsPage` 函数报告给定值是否为 `Page` 对象。

## 示例

`layouts/page.html`

```
{{ with site.GetPage "/examples" }}
  {{ reflect.IsPage . }} → true
{{ end }}

{{ with site }}
  {{ reflect.IsPage . }} → false
{{ end }}
```
