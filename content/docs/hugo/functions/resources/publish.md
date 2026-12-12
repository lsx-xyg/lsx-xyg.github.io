---
title: "resources.Publish"
weight: 13
---

# resources.Publish

发布给定资源后将其返回。

[v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)

语法
:   resources.Publish RESOURCE

返回值
:   resource.Resource

## 用法

`resources.Publish` 函数把给定资源写入 `public` 目录并返回该资源。它适合在模板流水线中发布资源。若不在流水线中，可以直接使用资源上的 [`Publish`](https://gohugo.io/methods/resource/publish/) 方法，该方法只发布资源、不返回值。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

## 示例

用 `resources.Publish` 函数发布资源，该函数会返回资源：

```
{{ resources.Get "main.js" | js.Build | resources.Publish }}
```

用 `Publish` 方法发布资源，该方法不返回值：

```
{{ (resources.Get "main.js" | js.Build).Publish }}
```
