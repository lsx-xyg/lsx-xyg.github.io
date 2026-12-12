---
title: "resources.Get"
weight: 7
---

# resources.Get

返回给定路径的全局资源，找不到时返回 nil。

语法
:   resources.Get PATH

返回值
:   resource.Resource

## 用法

`resources.Get` 函数返回给定 `PATH` 的[全局资源](/docs/hugo/quick-reference/05-glossary/#global-resource)，找不到时返回 `nil`。路径相对于 `assets` 目录。若路径为空字符串，函数同样返回 `nil`。

本函数只处理[全局资源](/docs/hugo/quick-reference/05-glossary/#global-resource)。若要处理页面资源，请使用 `Page` 对象上对应的 [`Resources`](/docs/hugo/methods/page/resources/) 方法。

## 示例

```
{{ with resources.Get "images/a.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```
