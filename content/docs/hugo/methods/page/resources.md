---
title: "Resources"
---

# Resources

返回页面资源集合。

语法
:   PAGE.Resources

返回值
:   resource.Resources

## 用法

`Page` 对象上的 `Resources` 方法返回给定页面拥有的[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)集合，按文件路径排序。集合中每个元素都是一个 [`Resource`](https://gohugo.io/methods/resource/) 对象。

要处理全局或远程资源，请改用 [`resources`](https://gohugo.io/functions/resources/) 函数，如[页面、全局和远程资源](https://gohugo.io/content-management/page-resources/#page-global-and-remote-resources)所述。

在 `Resources` 方法返回的集合上使用这些方法：

`ByType`
:   (`resource.Resources`) 返回给定[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)的页面资源集合，如 `image`、`text`、`audio`、`video`、`application` 或 `page`。若未找到则返回空集合。要按类型获取全局资源，请使用 [`resources.ByType`](https://gohugo.io/functions/resources/bytype/) 函数。

`Get`
:   (`resource.Resource`) 返回具有给定路径的页面资源，路径相对于页面包；若未找到则返回 `nil`。路径不区分大小写。要获取全局资源，请使用 [`resources.Get`](https://gohugo.io/functions/resources/get/) 函数。

`GetMatch`
:   (`resource.Resource`) 返回第一个（按文件路径排序）路径匹配给定[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)的页面资源；若未找到则返回 `nil`。要获取全局资源，请使用 [`resources.GetMatch`](https://gohugo.io/functions/resources/getmatch/) 函数。

`Match`
:   (`resource.Resources`) 返回路径匹配给定 glob 模式的页面资源集合，若未找到则返回空集合。要获取全局资源，请使用 [`resources.Match`](https://gohugo.io/functions/resources/match/) 函数。

`Mount`
:   (`resource.ResourceGetter`) 挂载给定资源，从基础路径（第一个参数）重新映射到目标路径（第二个参数），并返回一个[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。目标中的前导斜杠表示绝对路径。相对目标路径让你可以相对于另一组资源挂载资源，例如[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)。

使用 `GetMatch` 和 `Match` 方法时，Hugo 用不区分大小写的 glob 模式确定匹配。在模式中，`*` 匹配除路径分隔符外的任意字符序列，`**` 匹配包括路径分隔符在内的任意字符序列。例如，`images/*` 匹配 `images/a.jpg` 但不匹配 `images/sub/d.jpg`，而 `images/**` 两者都匹配。[glob 模式参考指南](https://gohugo.io/quick-reference/glob-patterns/)描述了其他语法规则。

如果你在 front matter 中设置了页面资源的 `name`，就可以用新名称配合 `Get`、`GetMatch` 和 `Match` 方法使用，如[页面资源元数据](https://gohugo.io/content-management/page-resources/#metadata)所述。

## 示例

这些示例使用这个内容结构：

```
content/
└── posts/
    └── post-1/
        ├── data/
        │   └── books.json
        ├── images/
        │   ├── a.jpg
        │   ├── b.jpg
        │   └── c.png
        ├── index.md
        └── notes.md
```

使用 `ByType` 方法渲染每一张图像。使用这个内容结构时，该方法返回 `images/a.jpg`、`images/b.jpg` 和 `images/c.png`：

```
{{ range .Resources.ByType "image" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

渲染一张图像，用 `Get` 方法获取 `images/a.jpg`：

```
{{ with .Resources.Get "images/a.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

渲染第一张图像，用 `GetMatch` 方法获取 `images/a.jpg`：

```
{{ with .Resources.GetMatch "images/*.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

渲染每一张图像，用 `Match` 方法获取 `images/a.jpg` 和 `images/b.jpg`：

```
{{ range .Resources.Match "images/*.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

挂载一个相对于页面包的全局资源目录，使用 `Mount` 方法：

```
{{ $common := resources.Match "/js/headlessui/*.*" }}
{{ $importContext := (slice $.Page ($common.Mount "/js/headlessui" ".")) }}
```
