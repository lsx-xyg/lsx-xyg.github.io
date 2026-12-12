---
title: "Publish"
---

# Publish

发布给定资源。

语法
:   RESOURCE.Publish

返回值
:   nil

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

`Resource` 对象上的 `Publish` 方法把给定资源写入 `public` 目录。

此示例使用 [`resources.FromString`](https://gohugo.io/functions/resources/fromstring/) 从字符串创建资源，然后发布它：

layouts/baseof.html

```
{{ $content := printf "Contact: mailto:%s\n" site.Params.email }}
{{ with resources.FromString ".well-known/security.txt" $content }}
  {{ .Publish }}
{{ end }}
```

`Permalink` 和 `RelPermalink` 方法也会发布资源。`Publish` 是不返回值的便捷发布方法。例如，这样写：

```
{{ $resource.Publish }}
```

不要这样写：

```
{{ $noop := $resource.Permalink }}
```

要在流水线中发布资源，请改用 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数。
