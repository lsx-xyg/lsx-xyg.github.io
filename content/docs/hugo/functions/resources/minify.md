---
title: "resources.Minify"
weight: 11
---

# resources.Minify

返回给定资源的压缩版本。

语法
:   resources.Minify RESOURCE

返回值
:   resource.Resource

别名
:   minify

## 用法

`resources.Minify` 函数返回给定资源的压缩版本。资源必须是 CSS、JavaScript、JSON、HTML、SVG 或 XML 文件；否则访问返回资源的内容或 URL 时 Hugo 会报错。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

Hugo 使用 [`tdewolff/minify`](https://github.com/tdewolff/minify) 包压缩资源。要修改压缩设置，或对某种文件类型关闭压缩，请[配置 minify](https://gohugo.io/configuration/minify/)。

## 示例

```
{{ with resources.Get "css/main.css" }}
  {{ with resources.Minify . }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ end }}
{{ end }}
```
