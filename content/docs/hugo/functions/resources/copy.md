---
title: "resources.Copy"
weight: 3
---

# resources.Copy

返回具有新目标路径的给定资源的副本。

语法
:   resources.Copy TARGETPATH RESOURCE

返回值
:   resource.Resource

## 用法

`resources.Copy` 函数返回具有新目标路径的给定 `RESOURCE` 的副本。可用于以不同的文件名或在不同目录中发布资源。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

调用副本的 [`Publish`](https://gohugo.io/methods/resource/publish/)、[`Permalink`](https://gohugo.io/methods/resource/permalink/) 或 [`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 方法，或把副本传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，Hugo 会把副本发布到相对于[站点根目录](https://gohugo.io/quick-reference/glossary/#site-root)的 `TARGETPATH`。

复制[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)时，`Permalink` 和 `RelPermalink` 方法返回副本的 URL 但不会发布副本，Hugo 也不会报错。在 [issue #10584](https://github.com/gohugoio/hugo/issues/10584) 解决之前，请调用 `Publish` 方法，或把副本传给 `resources.Publish` 函数来完成发布。

Hugo 会以目标路径为键在内存中缓存结果。若以相同目标路径再次调用本函数，即使传入的资源不同，也会返回缓存中的资源。请为每个副本使用唯一的目标路径。

## 示例

复制全局资源：

```
{{ with resources.Get "images/a.jpg" }}
  {{ with resources.Copy "img/new-image-name.jpg" . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

复制页面资源，并用 `resources.Publish` 函数发布副本：

```
{{ with .Resources.Get "images/a.jpg" }}
  {{ with resources.Copy "img/new-image-name.jpg" . | resources.Publish }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
