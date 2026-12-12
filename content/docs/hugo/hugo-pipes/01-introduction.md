---
title: "简介"
weight: 1
---

# Hugo Pipes

Hugo Pipes 是 Hugo 的资源处理函数集合。

## 在 assets 中查找资源

这里讨论的是全局资源和远程资源。

全局资源（global resource）
:   `assets` 目录中的文件，或任何[挂载](https://gohugo.io/configuration/module/#mounts)到 `assets` 目录中的文件。

远程资源（remote resource）
:   远程服务器上的文件，可通过 HTTP 或 HTTPS 访问。

对于 `.Page` 作用域的资源，参见[页面资源](https://gohugo.io/content-management/page-resources/)一节。

## 获取资源

要用 Hugo Pipes 处理某个资源，必须先把该资源取出来。

对于全局资源，使用：

- [`resources.ByType`](https://gohugo.io/functions/resources/bytype/)
- [`resources.Get`](https://gohugo.io/functions/resources/get/)
- [`resources.GetMatch`](https://gohugo.io/functions/resources/getmatch/)
- [`resources.Match`](https://gohugo.io/functions/resources/match/)

对于远程资源，使用：

- [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/)

## 复制资源

参见 [`resources.Copy`](https://gohugo.io/functions/resources/copy/) 函数。

## assets 目录

资源文件必须位于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `assets` 目录中。

## 资源发布

当你调用 `.Permalink`、`.RelPermalink` 或 `.Publish`，或把资源传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，Hugo 会把资源发布到 `public` 目录。你可以用 `.Content` 把资源内联。

## Go Pipes

为提高可读性，本文档中的 Hugo Pipes 示例将使用 [Go Pipes](https://gohugo.io/templates/introduction/#pipes) 编写：

```
{{ $style := resources.Get "sass/main.scss" | css.Sass | resources.Minify | resources.Fingerprint }}
<link rel="stylesheet" href="{{ $style.Permalink }}">
```

## 缓存

Hugo Pipes 的调用会基于整个*管道链*（pipe chain）进行缓存。

管道链的示例：

```
{{ $mainJs := resources.Get "js/main.js" | js.Build "main.js" | minify | fingerprint }}
```

该管道链在一次构建中只在第一次遇到时调用，其余情况下结果都从内存[缓存](https://gohugo.io/quick-reference/glossary/#cache)中加载。因此，Hugo Pipes 可以用在被执行数千次甚至数百万次的模板中，而不会对构建性能产生负面影响。

[`css.PostCSS`](https://gohugo.io/functions/css/postcss/) 和 [`css.Sass`](https://gohugo.io/functions/css/sass/) 函数还会把它们的结果写入 [`assets`](https://gohugo.io/configuration/caches/#assets) 文件缓存中的磁盘，如其参考页所述。
