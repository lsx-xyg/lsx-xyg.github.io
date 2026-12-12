---
title: "Permalink"
---

# Permalink

返回给定资源的永久链接，并在过程中发布该资源。

语法
:   RESOURCE.Permalink

返回值
:   string

这适用于[全局资源](/docs/hugo/quick-reference/05-glossary/#global-resource)、[页面资源](/docs/hugo/quick-reference/05-glossary/#page-resource)和[远程资源](/docs/hugo/quick-reference/05-glossary/#remote-resource)。

`Resource` 对象上的 `Permalink` 方法把资源写入 `public` 目录并返回其[永久链接](/docs/hugo/quick-reference/05-glossary/#permalink)。

```
{{ with resources.Get "images/a.jpg" }}
  {{ .Permalink }} → https://example.org/images/a.jpg
{{ end }}
```
