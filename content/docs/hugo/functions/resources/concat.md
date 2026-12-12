---
title: "resources.Concat"
weight: 2
---

# resources.Concat

返回把给定资源切片连接后创建的资源。

语法
:   resources.Concat TARGETPATH SLICE

返回值
:   resource.Resource

## 用法

`resources.Concat` 函数返回把给定资源切片连接后创建的资源。可用于打包 JavaScript、CSS 等文本资源，每个资源必须具有相同的[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

调用资源的 [`Publish`](https://gohugo.io/methods/resource/publish/)、[`Permalink`](https://gohugo.io/methods/resource/permalink/) 或 [`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 方法，或把资源传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，Hugo 会把资源发布到目标路径。

Hugo 会以目标路径为键在内存中缓存结果。若以相同目标路径再次调用本函数，即使传入的资源切片不同，也会返回缓存中的资源。请为每个打包结果使用唯一的目标路径。

## 参数

`TARGETPATH`
:   （`string`）发布资源的路径，相对于[站点根目录](https://gohugo.io/quick-reference/glossary/#site-root)。

`SLICE`
:   （`resource.Resources` 或 `[]any`）要按顺序连接的资源切片，例如 [`collections.Slice`](https://gohugo.io/functions/collections/slice/)、[`collections.Apply`](https://gohugo.io/functions/collections/apply/) 等函数返回的切片。

    [v0.170.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.170.0)

    `SLICE` 参数现在也接受由资源组成的 `[]any` 切片，例如 `collections.Apply` 函数返回的切片。

## 示例

从资源列表创建切片：

```
{{ $plugins := resources.Get "js/plugins.js" }}
{{ $global := resources.Get "js/global.js" }}
{{ $js := slice $plugins $global | resources.Concat "js/bundle.js" }}
```

从文件路径列表创建切片：

```
{{ $paths := slice "js/plugins.js" "js/global.js" }}
{{ $resources := apply $paths "resources.Get" "." }}
{{ $js := resources.Concat "js/bundle.js" $resources }}
```

从文件路径列表创建切片，跳过不存在的文件：

```
{{ $paths := slice "js/plugins.js" "js/global.js" }}
{{ $resources := slice }}
{{ range $paths }}
  {{ with resources.Get . }}
    {{ $resources = $resources | append . }}
  {{ end }}
{{ end }}
{{ $js := resources.Concat "js/bundle.js" $resources }}
```
