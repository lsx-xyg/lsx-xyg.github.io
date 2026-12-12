---
title: "RelPermalink"
---

# RelPermalink

返回给定资源的相对永久链接，并在过程中发布该资源。

语法
:   RESOURCE.RelPermalink

返回值
:   string

这适用于[全局资源](/docs/hugo/quick-reference/05-glossary/#global-resource)、[页面资源](/docs/hugo/quick-reference/05-glossary/#page-resource)和[远程资源](/docs/hugo/quick-reference/05-glossary/#remote-resource)。

`Resource` 对象上的 `RelPermalink` 方法把资源写入 `public` 目录并返回其[相对永久链接](/docs/hugo/quick-reference/05-glossary/#relative-permalink)。

```
{{ with resources.Get "images/a.jpg" }}
  {{ .RelPermalink }} → /images/a.jpg
{{ end }}
```
