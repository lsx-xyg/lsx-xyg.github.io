---
title: "resources.GetMatch"
weight: 8
---

# resources.GetMatch

返回路径匹配给定 glob 模式的第一个全局资源，找不到时返回 nil。

语法
:   resources.GetMatch PATTERN

返回值
:   resource.Resource

## 用法

`resources.GetMatch` 函数返回路径匹配给定 [glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)的第一个[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)，找不到时返回 `nil`。路径相对于 `assets` 目录。

本函数只处理[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)。若要处理页面资源，请使用 `Page` 对象上对应的 [`Resources`](https://gohugo.io/methods/page/resources/) 方法。

Hugo 使用不区分大小写的 glob 模式进行匹配。模式中的 `*` 匹配任意字符序列但不跨路径分隔符，`**` 匹配任意字符序列且可跨路径分隔符。例如 `images/*` 匹配 `images/a.jpg`，但不匹配 `images/sub/d.jpg`；而 `images/**` 两者都匹配。其他语法规则见 [glob 模式参考](https://gohugo.io/quick-reference/glob-patterns/)。

## 示例

渲染 `images` 目录中第一个扩展名为 `.jpg` 的文件：

```
{{ with resources.GetMatch "images/*.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

渲染 `images` 目录及其子目录中第一个扩展名为 `.jpg` 的文件：

```
{{ with resources.GetMatch "images/**.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```
