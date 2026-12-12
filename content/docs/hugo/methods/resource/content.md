---
title: "Content"
---

# Content

返回给定资源的内容。

语法
:   RESOURCE.Content

返回值
:   any

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

当[资源类型](https://gohugo.io/methods/resource/resourcetype/)为 `page` 时，`Resource` 对象上的 `Content` 方法返回 `template.HTML`，否则返回 `string`。

assets/quotations/kipling.txt

```
He travels the fastest who travels alone.
```

获取内容：

```
{{ with resources.Get "quotations/kipling.txt" }}
  {{ .Content }} → He travels the fastest who travels alone.
{{ end }}
```

获取字节大小：

```
{{ with resources.Get "quotations/kipling.txt" }}
  {{ .Content | len }} → 42
{{ end }}
```

创建行内图像：

```
{{ with resources.Get "images/a.jpg" }}
  <img src="data:{{ .MediaType.Type }};base64,{{ .Content | base64Encode }}">
{{ end }}
```

创建行内 CSS：

```
{{ with resources.Get "css/style.css" }}
  <style>{{ .Content | safeCSS }}</style>
{{ end }}
```

创建行内 JavaScript：

```
{{ with resources.Get "js/script.js" }}
  <script>{{ .Content | safeJS }}</script>
{{ end }}
```
