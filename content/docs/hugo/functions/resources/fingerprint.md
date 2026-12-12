---
title: "resources.Fingerprint"
weight: 5
---

# resources.Fingerprint

返回对给定资源的内容做密码学哈希后得到的带指纹资源。

语法
:   resources.Fingerprint [ALGORITHM] RESOURCE

返回值
:   resource.Resource

别名
:   fingerprint

## 用法

`resources.Fingerprint` 函数返回对给定资源的内容做密码学哈希后得到的带指纹资源。它最常用于 CSS 和 JavaScript 资源，但也适用于任何资源类型。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

对资源内容哈希之后：

- [`Permalink`](https://gohugo.io/methods/resource/permalink/) 和 [`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 方法返回的值会包含哈希值。
- [`Data.Integrity`](https://gohugo.io/methods/resource/data/) 方法返回[子资源完整性](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity)（SRI）值，由哈希算法名、一个连字符和 base64 编码的哈希值组成。

## 参数

`ALGORITHM`
:   （`string`）哈希算法，取值为 `md5`、`sha256`、`sha384` 或 `sha512`。默认 `sha256`。文件名与 SRI 值使用同一算法，浏览器不接受 `md5` 用于 SRI。

`RESOURCE`
:   （`resource.Resource`）要计算指纹的资源。

## 示例

```
{{ with resources.Get "js/main.js" }}
  {{ with resources.Fingerprint "sha256" . }}
    <script src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous"></script>
  {{ end }}
{{ end }}
```

Hugo 渲染出的结果类似：

```
<script src="https://gohugo.io/js/main.62e...df1.js" integrity="sha256-Yuh...rfE=" crossorigin="anonymous"></script>
```
